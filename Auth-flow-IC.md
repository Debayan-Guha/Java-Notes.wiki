
# Employee Login Flow — Spring Boot Billing Application

## 1. Complete Login Flow

This application supports two login paths:
- **Without MFA:** Email + Password → Access Token + Refresh Token
- **With MFA:** Email + Password → OTP Verification → Access Token + Refresh Token

```mermaid
flowchart TD
    A([Employee]) --> B[Enter Email and Password]
    B --> C[Login Controller]
    C --> D[TokenService.login]
    D --> E[Find Employee by Email in Database]

    E --> F{Employee Found?}
    F -- No --> X[Invalid Credentials]
    F -- Yes --> G[Decrypt Stored Password using AES]

    G --> H{Password Matches?}
    H -- No --> X
    H -- Yes --> I{MFA Enabled?}

    I -- No --> M[createToken]
    I -- Yes --> J[loginWithMfa]

    J --> K[Generate 4-Digit OTP]
    K --> L[Generate Challenge ID]
    L --> N[Save OTP and Employee ID in Redis]
    N --> O[Set OTP Expiry to 5 Minutes]
    O --> P[Return MFA Required and Challenge ID]
    P --> Q[Employee Submits OTP]
    Q --> R[verifyMfaOtp]
    R --> S{Challenge Exists and OTP Matches?}

    S -- No --> T[Reject OTP]
    S -- Yes --> U[Delete MFA Challenge from Redis]
    U --> V[Fetch Employee from Database]
    V --> M

    M --> W[Generate Session ID]
    W --> Y[Generate JWT Access Token]
    Y --> Z[Generate Refresh Token]
    Z --> AA[Save Session ID in Redis]
    AA --> AB[Save Refresh Token Data in Redis]
    AB --> AC[Return Access Token and Refresh Token]
    AC --> AD([Employee Logged In])

    style X fill:#ffcccc,stroke:#cc0000,color:#000
    style T fill:#ffcccc,stroke:#cc0000,color:#000
    style AD fill:#ccffcc,stroke:#008000,color:#000
```

## 2. Detailed Login Flow — Step by Step

### Step 1: Employee Sends Login Request

The employee enters their email and password in the frontend.

Example request:

```json
{
  "email": "employee@example.com",
  "password": "MyPassword123"
}
```

The frontend sends the request to the login endpoint. The login controller receives the request as an `EmployeeLoginRequestDto` and passes it to `TokenService.login()`.

### Step 2: Find Employee in Database

```java
EmployeeAuthEntity entity = employeeAuthDbService
    .findByEmail(dto.getEmail().toLowerCase())
    .orElseThrow(() ->
        new CredentialMismatchException(
            AuthMessage.INVALID_CREDENTIALS
        )
    );
```

**What happens?**

1. The email is converted to lowercase.
2. `EmployeeAuthDbService` retrieves the employee record from the database.
3. The result is stored in `EmployeeAuthEntity`.
4. If no employee exists, login fails with an invalid-credentials error.

`EmployeeAuthEntity` contains employee authentication details, including the employee ID, stored password and MFA setting.

### Step 3: Verify Password

```java
if (!dto.getPassword().equals(aes.decrypt(entity.getPassword()))) {
    throw new CredentialMismatchException(
        AuthMessage.INVALID_CREDENTIALS
    );
}
```

**What happens?**

1. The application decrypts the stored password using AES.
2. It compares the decrypted password with the password submitted by the employee.
3. If they do not match, login fails.
4. If they match, the application checks whether MFA is enabled.

**Important:** This is how your current code works. For a production authentication system, passwords should normally be stored using a password-hashing algorithm such as BCrypt or Argon2 rather than reversible encryption.

### Step 4: Check Whether MFA Is Enabled

```java
if (entity.isMfa()) {
    return loginWithMfa(entity);
}

return createToken(entity);
```

There are two possible paths:

- **MFA disabled:** The application directly generates the tokens.
- **MFA enabled:** The application generates an OTP challenge and waits for OTP verification before generating tokens.

---

## 3. MFA Login Flow

```mermaid
sequenceDiagram
    actor Employee
    participant Controller as Login Controller
    participant TS as TokenService
    participant DB as Database
    participant Redis

    Employee->>Controller: Submit email and password
    Controller->>TS: login(dto)
    TS->>DB: Find employee by email
    DB-->>TS: EmployeeAuthEntity
    TS->>TS: Decrypt and compare password
    TS->>TS: Check MFA enabled
    TS->>TS: Generate OTP and challengeId
    TS->>Redis: Save OTP + employeeId with 5-minute TTL
    TS-->>Controller: MFA required + challengeId
    Controller-->>Employee: Ask for OTP

    Note over TS,Redis: Email/SMS delivery is TODO in current code

    Employee->>Controller: Submit challengeId + OTP
    Controller->>TS: verifyMfaOtp(dto)
    TS->>Redis: Retrieve MFA challenge
    Redis-->>TS: OTP + employeeId
    TS->>TS: Validate OTP

    alt OTP invalid or challenge missing
        TS-->>Controller: Reject request
        Controller-->>Employee: OTP error
    else OTP valid
        TS->>Redis: Delete MFA challenge
        TS->>DB: Fetch employee by employeeId
        DB-->>TS: EmployeeAuthEntity
        TS->>TS: createToken(entity)
        TS-->>Controller: Access token + refresh token
        Controller-->>Employee: Login successful
    end
```

### Step 5: Generate OTP and Challenge ID

Inside `loginWithMfa()`:

```java
long otp = Long.parseLong(
    String.valueOf(1_000 + OTP_RANDOM.nextInt(9_000))
);

String challengeId = "chal_" +
    java.util.UUID.randomUUID().toString();
```

- `SecureRandom` generates a four-digit OTP from `1000` to `9999`.
- `challengeId` uniquely identifies the MFA challenge.
- The challenge ID is returned to the frontend so the verification request can refer to the same challenge.

### Step 6: Store MFA Challenge in Redis

The application saves an `MfaChallengeDataDto` containing the OTP and employee ID.

```java
cachedService.saveResponse(
    CacheKeys.Auth.mfaChallenge(challengeId),
    challengeData,
    Duration.ofMinutes(5)
);
```

Redis stores the challenge temporarily.

Conceptually, the stored data looks like this:

```text
Key:
mfaChallenge(challengeId)

Value:
{
    otp: 4821,
    empId: "EMP101"
}

TTL:
5 minutes
```

The values above are illustrative.

**Why Redis?** The application can retrieve the challenge quickly without storing temporary OTP challenges permanently in the database.

Your current code has a TODO for sending the OTP through an email or SMS notification service. The challenge is saved, but the delivery integration still needs to be implemented.

### Step 7: Return MFA Challenge to Frontend

The response indicates that MFA is required.

```json
{
  "mfaRequired": true,
  "challengeId": "chal-generated-uuid"
}
```

The frontend should display an OTP input screen instead of treating the employee as fully logged in.

No access token or refresh token is issued at this stage.

### Step 8: Verify OTP

The employee submits the challenge ID and OTP.

```java
MfaChallengeDataDto challengeData =
    cachedService.getFromCache(
        CacheKeys.Auth.mfaChallenge(dto.getChallengeId()),
        MfaChallengeDataDto.class
    );
```

The service checks two conditions:

1. The challenge must exist in Redis.
2. The submitted OTP must match the stored OTP.

If either condition fails, the service throws an OTP-related exception.

If both conditions pass, the challenge is deleted:

```java
cachedService.deleteCacheByKey(
    CacheKeys.Auth.mfaChallenge(dto.getChallengeId())
);
```

The service then fetches the employee from the database using the employee ID stored in the challenge and calls `createToken(entity)`.

**Important:** Your current code does not implement an OTP attempt limit or rate limiting. These should be added to protect against brute-force attempts.

---

## 4. Access Token and Refresh Token Generation

After successful password verification without MFA, or successful OTP verification with MFA, the application executes `createToken()`.

```mermaid
flowchart TD
    A[createToken EmployeeAuthEntity] --> B[Generate Unique Session ID]
    B --> C[Generate JWT Access Token]
    C --> D[Generate Refresh Token]
    D --> E[Save Employee Session ID in Redis]
    E --> F[Save Refresh Token Data in Redis]
    F --> G[Return Both Tokens to Frontend]
    G --> H([Login Successful])

    style H fill:#ccffcc,stroke:#008000,color:#000
```

### Step 9: Generate Session ID

```java
String sessionId = "sess_" +
    java.util.UUID.randomUUID().toString();
```

The application creates a unique session ID for the employee's login session.

This session ID is used to associate the JWT access token and refresh token with the active session.

### Step 10: Generate JWT Access Token

```java
String accessToken = jwtUtil.generateToken(
    entity.getEmpId(),
    entity.getRoles(),
    sessionId
);
```

The `JwtUtil` class generates a JWT using the employee ID, roles and session ID.

Conceptually, its claims include:

```json
{
  "sub": "EMP101",
  "roles": ["EMPLOYEE"],
  "sessionId": "sess-generated-uuid",
  "exp": "Configured expiration timestamp"
}
```

This is an illustrative payload; the exact claims and expiry depend on your `JwtUtil` implementation.

The access token is sent with subsequent protected API requests. The server uses it to identify the employee, read the roles and validate the session.

### Step 11: Generate Refresh Token

```java
String refreshToken = "refr_" +
    java.util.UUID.randomUUID().toString();
```

The refresh token is used to obtain a new access token when required, without asking the employee to enter their password again.

Unlike the access token, your refresh token is an opaque, randomly generated string. The application looks up its associated data in Redis.

### Step 12: Save the Active Session in Redis

```java
cachedService.saveResponse(
    CacheKeys.Auth.userSession(entity.getEmpId()),
    sessionId,
    Duration.ofMillis(
        jwtProperties.getRefreshTokenTtlMillisecond()
    )
);
```

Conceptually:

```text
Key:   userSession(EMP101)
Value: sess-generated-uuid
TTL:   Configured refresh-token TTL
```

This entry identifies the currently active session for the employee.

### Step 13: Save Refresh Token Data in Redis

```java
RefreshTokenDataDto data =
    RefreshTokenDataDto.builder()
        .empId(entity.getEmpId())
        .sessionId(sessionId)
        .build();
```

The application stores this data against the refresh token:

```text
Key:   refreshToken(refr-generated-uuid)
Value: {
         empId: EMP101,
         sessionId: sess-generated-uuid
       }
TTL:   Configured refresh-token TTL
```

Both Redis entries use the configured refresh-token TTL.

### Step 14: Return Login Response

```java
return ApiResponseWrapper.build(
    ApiResponseStatus.SUCCESS,
    AuthMessage.LOGIN_SUCCESS,
    EmployeeLoginResponseDto.builder()
        .mfaRequired(false)
        .accessToken(accessToken)
        .refreshToken(refreshToken)
        .build()
);
```

The frontend receives the access token and refresh token and can proceed to the application's protected functionality.

---

## 5. What Happens When the Employee Calls a Protected API?

```mermaid
sequenceDiagram
    actor Employee
    participant API as Protected API
    participant TS as TokenService
    participant JWT as JwtUtil
    participant Redis

    Employee->>API: Request + Authorization Bearer JWT
    API->>TS: verifyAccessToken(accessToken)
    TS->>JWT: extractAllClaims(accessToken)
    JWT-->>TS: Claims including subject and sessionId
    TS->>Redis: Get userSession(employeeId)
    Redis-->>TS: Current sessionId

    alt Session missing or IDs do not match
        TS-->>API: INVALID_SESSION
        API-->>Employee: Reject request
    else Session IDs match
        TS-->>API: Token/session check passed
        API-->>Employee: Continue protected request
    end
```

### Step 15: Extract Claims From JWT

Your `verifyAccessToken()` method calls:

```java
Claims claims = jwtUtil.extractAllClaims(accessToken);

String sessionId = claims.get("sessionId", String.class);
String empId = claims.getSubject();
```

- `getSubject()` retrieves the employee ID from the JWT subject claim.
- `get("sessionId", String.class)` retrieves the session ID.

The method catches exceptions from claim extraction and maps them to a token-expired error.

**Important:** The `jwtUtil.verifyToken(accessToken)` call is commented out in your current code. Ensure `extractAllClaims()` itself validates the JWT signature and expiry. Otherwise, the application could accept invalid or expired tokens.

### Step 16: Validate the Active Session Against Redis

```java
String cachedSessionId =
    cachedService.getFromCache(
        CacheKeys.Auth.userSession(empId),
        String.class
    );

if (cachedSessionId == null ||
    !cachedSessionId.equals(sessionId)) {
    throw new CredentialMismatchException(
        AuthMessage.INVALID_SESSION
    );
}
```

The service compares the session ID from the JWT with the session ID stored in Redis.

- If the session IDs match, this session check passes.
- If the Redis entry is missing, the session is no longer active.
- If the IDs differ, the token belongs to an old or invalidated session.

This Redis check allows the application to invalidate an otherwise unexpired JWT by replacing or removing the corresponding session entry.

---

## 6. Refresh Token Flow — When the Access Token Needs Renewal

```mermaid
flowchart TD
    A([Access Token Needs Renewal]) --> B[Frontend Sends Refresh Token]
    B --> C[TokenService.refreshToken]
    C --> D{Starts with refr_?}

    D -- No --> X[Reject Invalid Refresh Token]
    D -- Yes --> E[Retrieve Refresh Token Data from Redis]
    E --> F{Token Data Exists?}
    F -- No --> X
    F -- Yes --> G[Retrieve Current Employee Session from Redis]
    G --> H{Session ID Matches?}

    H -- No --> I[Delete Old Refresh Token Entry]
    I --> Y[Reject Invalid Session]
    H -- Yes --> J[Fetch Employee from Database]
    J --> K{Employee Exists?}
    K -- No --> Z[Reject Invalid Credentials]
    K -- Yes --> L[Delete Old Refresh Token]
    L --> M[Call createToken]
    M --> N[Generate New Session ID]
    N --> O[Generate New Access Token]
    O --> P[Generate New Refresh Token]
    P --> Q[Save New Session and Refresh Token in Redis]
    Q --> R[Return New Token Pair]
    R --> S([Continue Using Application])

    style X fill:#ffcccc,stroke:#cc0000,color:#000
    style Y fill:#ffcccc,stroke:#cc0000,color:#000
    style Z fill:#ffcccc,stroke:#cc0000,color:#000
    style S fill:#ccffcc,stroke:#008000,color:#000
```

### Step 17: Validate the Incoming Refresh Token

First, the service checks the token prefix:

```java
if (!incomingRefreshToken.startsWith("refr_")) {
    throw new CredentialMismatchException(
        AuthMessage.INVALID_REFRESH_TOKEN
    );
}
```

Next, it retrieves the refresh token data from Redis. If the token is missing or expired, the refresh request is rejected.

The prefix check alone does not prove that a token is valid; the Redis lookup provides the stored token association.

### Step 18: Validate the Session

The service retrieves the employee's active session and compares it with the session ID associated with the refresh token.

```text
Refresh token data:
    empId = EMP101
    sessionId = sess-old

Current Redis session:
    sess-old

Result:
    Session matches → Continue
```

If the current session is missing or differs, the service deletes the stale refresh token entry and rejects the request.

### Step 19: Fetch Employee and Rotate Tokens

The service retrieves the employee record from the database.

If the employee exists, the old refresh token is deleted and `createToken(entity)` generates a new token pair and a new session ID.

```text
BEFORE REFRESH

Access Token  = access-old
Refresh Token = refr-old
Session ID    = sess-old

AFTER REFRESH

Access Token  = access-new
Refresh Token = refr-new
Session ID    = sess-new
```

The example shows the intended lifecycle. Your code explicitly deletes the old refresh token and creates a new session and token pair. The old access token will fail the Redis session check once the new session ID is saved.

**This is refresh token rotation:** each successful refresh consumes the old refresh token and issues a replacement.

---

## 7. Resend OTP Flow

```mermaid
flowchart TD
    A([Employee Requests OTP Resend]) --> B[resendMfaOtp(challengeId)]
    B --> C[Generate New Four-Digit OTP]
    C --> D[Retrieve Existing Challenge from Redis]
    D --> E{Challenge Exists?}
    E -- No --> F[Reject: MFA Challenge Expired]
    E -- Yes --> G[Replace OTP in Challenge Data]
    G --> H[Save Challenge with New 5-Minute TTL]
    H --> I[Trigger Email/SMS Delivery — TODO]
    I --> J([Return OTP Resent Response])

    style F fill:#ffcccc,stroke:#cc0000,color:#000
    style J fill:#ccffcc,stroke:#008000,color:#000
```

The resend operation does not create a new challenge ID. It updates the OTP associated with the existing challenge and resets the challenge's five-minute TTL.

The actual email/SMS delivery is not yet implemented in the supplied code.

---

## 8. Overall Component Responsibilities

| Component | Responsibility |
|---|---|
| Login Controller | Receives login and MFA requests and returns responses |
| `TokenService` | Coordinates password checks, MFA, token creation, session validation and refresh |
| `EmployeeAuthDbService` | Retrieves employee authentication records from the database |
| `EmployeeAuthEntity` | Holds employee authentication data, including employee ID, roles and MFA status |
| `JwtUtil` | Generates JWTs and extracts JWT claims |
| `JwtProperties` | Provides the configured refresh-token TTL and other JWT settings |
| `AES` | Decrypts the currently stored password |
| `CachedService` | Reads, writes and deletes Redis entries |
| `CacheKeys` | Builds Redis keys for sessions, refresh tokens and MFA challenges |
| Redis | Stores temporary MFA challenges, active session IDs and refresh-token associations |
| `OperationExecutor` | Wraps database and Redis operations in the application's operation-execution mechanism |
| `ApiResponseWrapper` | Wraps service responses and authentication messages |

---

## 9. Important Things to Remember

1. **Password validation happens first.** MFA is checked only after the password matches.
2. **MFA must succeed before tokens are generated.** A challenge ID alone does not establish an authenticated session.
3. **The access token is a JWT.** The refresh token is an opaque random value whose association is stored in Redis.
4. **Redis provides session-level control.** An access token can be rejected before its JWT expiry if its session is no longer active.
5. **Refresh tokens rotate.** A successful refresh removes the old refresh token and creates a new session and token pair.
6. **OTP challenges expire after five minutes.** Resending an OTP resets the TTL for the existing challenge.
7. **Logout must invalidate the session and refresh token.** The supplied `TokenService` does not include a logout method, so its implementation needs to be checked separately.
8. **Production hardening is needed.** Use password hashing, enforce JWT signature and expiry validation, protect refresh-token storage and transport, add OTP attempt limits and rate limiting, and implement the notification service.
9. **Consider concurrency and atomicity.** Session updates and refresh-token rotation should be designed to prevent concurrent refresh requests from issuing multiple valid token pairs.

## 10. One-Line Summary

Employee submits credentials → database lookup → password verification → optional MFA → session and token generation → Redis storage → protected API session validation → refresh-token rotation when needed.
