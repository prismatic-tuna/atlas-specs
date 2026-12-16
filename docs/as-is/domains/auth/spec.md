# DOM-AUTH · Identity and sessions

Snapshot `a5450f3765ec9b7ad77e46a852a12a47a42aa769`. VERIFIED denotes static implementation evidence. Test references indicate relevant scenarios, without execution or a claim of full branch coverage.

Browser requests terminate at the gateway. The gateway holds refresh credentials and calls AuthService. A successful login RPC precedes gateway session establishment, so failure of the later membership read can require compensating removal. Registration is scoped to the RPC boundary.

## FEAT-AUTH-001 · Register an account

```text
ID: REQ-AUTH-001
Title: Register an account
Status: VERIFIED
Confidence: HIGH

Description:
  Registration alone confers no tenant access.

Business Purpose: Create an identity independent of tenant enrollment.
Actors: Registration RPC caller and AuthService
Preconditions: Account repository and password hashing capacity available.
Trigger: Register with email, password and display name.
Main Success Flow: Trim email and name, validate, acquire throttle slot, hash the password with a random salt, insert account and return user.
Alternative Flows: Leading and trailing whitespace in email or name is discarded.
Failure Flows: InvalidArgument for failed validation, ResourceExhausted for contention, AlreadyExists for duplicates, Unavailable for other insert failures.
Postconditions: A new user exists without an automatic session or membership grant.
Business Rules: BR-AUTH-001 applies as stated in Description.
Validation Rules: Email must round-trip through MailAddress and be at most 254 characters. Password length is 12–1024 and trimmed name length is 1–100.
Permissions: No caller role check in Register. Network admission is separate.
State Changes: Absent account → persisted account.
Side Effects: Generates user ID and salted digest, releases throttle slot in finally.
Dependencies: User store, Passwords and shared authentication throttle.

Acceptance Criteria:
  Given a unique valid registration
  When Register succeeds
  Then the response contains the user and registration grants no membership.

Evidence:
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: Register
    Lines: 24-56
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: IsEmail
    Lines: 334-335
  - File: apps/auth-service/src/auth-service/Passwords.cs
    Symbol: Passwords.Hash
    Lines: 11-20

Test: apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:796 RegistrationDoesNotGrantMembership

Related Requirements:
  - REQ-AUTH-002

Open Questions:
  - Which external client, if any, is intended to expose enrollment?
```

## FEAT-AUTH-002 · Establish a device-bound session

```text
ID: REQ-AUTH-002
Title: Establish a device-bound session
Status: VERIFIED
Confidence: HIGH

Description:
  Return only a default tenant from the admitted set or an empty selection.

Business Purpose: Sign in an account holder without exposing refresh credentials in browser response data.
Actors: Account holder, gateway and AuthService
Preconditions: Account exists, browser has a device key and gateway encryption material is available.
Trigger: POST /api/auth/login with protected credentials.
Main Success Flow: Check CSRF and proof, open envelope, validate credentials and device, issue refresh credential, create session, load admitted memberships and set cookie.
Alternative Flows: If the default tenant is absent from the fresh list, select its first entry or return an empty default.
Failure Flows: Malformed envelopes fail before Login. Invalid credentials or device fail authentication. Throttling can reject attempts. Establishment failure attempts cleanup.
Postconditions: Browser receives user, admitted memberships and default tenant. Gateway retains refresh material.
Business Rules: BR-AUTH-002 applies as stated in Description.
Validation Rules: Verify origin-bound POST proof, login schema, email, password upper bound and device proof. Verify user ID and future refresh expiry before session creation.
Permissions: Valid account and device required. No existing tenant role required by Login.
State Changes: Unauthenticated → authenticated, with replacement of an earlier session when present.
Side Effects: Updates failure counters or device state, creates refresh family and sets session cookie.
Dependencies: Proof verifier, keyring, Auth RPC, session store, membership reader and revocations.

Acceptance Criteria:
  Given a valid protected sign-in
  When session creation and membership lookup succeed
  Then the response sets a cookie and returns account data without refresh material.

Evidence:
  - File: apps/api-gateway/src/auth/routes.ts
    Symbol: registerLogin
    Lines: 165-246
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: Login
    Lines: 58-113
  - File: apps/api-gateway/src/auth/memberships.ts
    Symbol: establishSession
    Lines: 36-96

Test: apps/api-gateway/src/tests/auth.test.ts:377 account response and logout, 635 proof forwarding, 776 malformed ciphertext

Related Requirements:
  - REQ-AUTH-001
  - REQ-ACCESS-001
  - REQ-AUTH-004

Open Questions:
  - Auth throttles on the RPC peer IP. How many users share that address behind production gateways?
```

## FEAT-AUTH-003 · Restore or end a session

```text
ID: REQ-AUTH-003
Title: Restore or end a session
Status: VERIFIED
Confidence: HIGH

Description:
  Logout does not require tenant selection or successful membership retrieval.

Business Purpose: Let a returning user check session status and sign out.
Actors: Portal user and gateway
Preconditions: Gateway session store available. A known session requires a fresh matching proof.
Trigger: GET /api/auth/session or POST /api/auth/logout.
Main Success Flow: For restore, verify binding and return authenticated status, expiry, version and memberships. For logout, enforce CSRF, clear cookie, remove session and return 204.
Alternative Flows: Without a session, status returns false with null expiry and an otherwise valid empty logout can return 204.
Failure Flows: InvalidSession during logout binding clears the cookie and attempts candidate removal before rethrow. CSRF rejection occurs earlier. Membership lookup can fail on restore.
Postconditions: Successful logout removes the local session. Restore reports current status.
Business Rules: BR-AUTH-003 applies as stated in Description.
Validation Rules: Verify method and URL, device thumbprint, absent body and body hash, single-use proof and session continuity.
Permissions: Session holder for authenticated status. Logout also passes CSRF hook.
State Changes: Active → removed on successful logout. Anonymous status remains anonymous.
Side Effects: Consumes proof, clears browser cookie on logout and initiates revocation for a present session.
Dependencies: Session store, membership summaries, revocation handler and Auth Logout.

Acceptance Criteria:
  Given a valid active session
  When a bound bodyless logout passes CSRF
  Then the gateway returns 204 and the removed session no longer authenticates.

Evidence:
  - File: apps/api-gateway/src/auth/routes.ts
    Symbol: boundSession
    Lines: 114-146
  - File: apps/api-gateway/src/auth/routes.ts
    Symbol: registerLogout and registerSessionStatus
    Lines: 319-387
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: Logout
    Lines: 209-217

Test: apps/api-gateway/src/tests/auth.test.ts:377 logout, 495 membership outage, 702 binding, 729 CSRF

Related Requirements:
  - REQ-AUTH-002
  - REQ-AUTH-004

Open Questions:
  - What revocation delays are acceptable during upstream outages?
```

## FEAT-AUTH-004 · Rotate a refresh credential

```text
ID: REQ-AUTH-004
Title: Rotate a refresh credential
Status: VERIFIED
Confidence: HIGH

Description:
  A replacement is returned only after write, logout and version confirmation.

Business Purpose: Continue authorized access while retiring the previous refresh credential.
Actors: Gateway token handler and AuthService
Preconditions: Unexpired family, active device, current token and gateway session.
Trigger: Gateway token handler requests rotation through Refresh RPC.
Main Success Flow: Claim session refresh ownership, check lease budget, claim family, check hash, device, expiry and logout, persist replacement hash by version, confirm and save the returned credential.
Alternative Flows: A caller without ownership reuses current session state. Device lookup Unavailable attempts to return the family to active.
Failure Flows: Missing or conflicting family maps to Unauthenticated. Other failed rotation statuses map to Unavailable. Invalid or unsaved credentials invalidate the session.
Postconditions: Successful rotation uses the original session expiry and stores the previous hash in history.
Business Rules: BR-AUTH-004 applies as stated in Description.
Validation Rules: Check token digest and device status. Gateway requires nonempty credential and future expiry.
Permissions: Gateway owns the refresh claim. Auth checks the device associated with the family.
State Changes: Active → processing → active with replacement hash. Rejected claims can move to revoke-pending.
Side Effects: Writes family and gateway session. Failed persistence attempts replacement revocation. Recovery worker scans due records.
Dependencies: Versioned family repository, device store, session claim lease, logout records and recovery worker.

Acceptance Criteria:
  Given a claimed valid family
  When the device stays active and all confirmations succeed
  Then the credential changes and the family expiry is retained.

Evidence:
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: Refresh
    Lines: 114-132
  - File: apps/auth-service/src/auth-service/RefreshTokens.cs
    Symbol: RotateAsync
    Lines: 59-111
  - File: apps/auth-service/src/auth-service/RefreshTokens.cs
    Symbol: RejectAsync and ClaimAsync
    Lines: 226-299
  - File: apps/api-gateway/src/auth/tokens.ts
    Symbol: TokenHandler.refresh
    Lines: 291-354
  - File: apps/auth-service/src/auth-service/RefreshRecoveryWorker.cs
    Symbol: RecoverAsync
    Lines: 62-85

Test: apps/api-gateway/src/tests/auth.test.ts:920 concurrent rotation, 945 reuse. Service confirmation scenarios in apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:368

Related Requirements:
  - REQ-AUTH-002
  - REQ-AUTH-003

Open Questions:
  - What recovery latency is observed during a persistent store outage?
```


## FEAT-AUTH-005 · ListDevices

```text
ID: REQ-AUTH-005
Title: ListDevices
Status: VERIFIED
Confidence: HIGH

Description:
  List only the authenticated member’s device registrations across that account.

Business Purpose: Review device activity.
Actors: Account holder
Preconditions: Current membership in the token tenant.
Trigger: ListDevices RPC.
Main Success Flow: Read identity, check membership, fetch by user ID and map thumbprints, status and creation and last-seen timestamps.
Alternative Flows: No records yields an empty list. Revoked devices remain visible.
Failure Flows: Invalid identity yields Unauthenticated, absent membership PermissionDenied and repository failure a device availability error.
Postconditions: Caller receives account-scoped device summaries.
Business Rules: BR-AUTH-005 applies as stated in Description.
Validation Rules: One valid bearer header and matching membership.
Permissions: Authenticated member, no separate role check.
State Changes: None.
Side Effects: Reads membership and registration stores.
Dependencies: Access identity reader and device repository.

Acceptance Criteria:
  Given an authorized user with a revoked registration
  When ListDevices succeeds
  Then the registration appears with revoked status.

Evidence:
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: ListDevices and identity helpers
    Lines: 279-323
  - File: apps/auth-service/src/auth-service/Devices.cs
    Symbol: ListAsync
    Lines: 99-108

Test: apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:902-917

Related Requirements:
  - REQ-AUTH-002
  - REQ-AUTH-006

Open Questions:
  - Is account-wide visibility intended across all memberships?
```

## FEAT-AUTH-006 · RevokeDevice

```text
ID: REQ-AUTH-006
Title: RevokeDevice
Status: VERIFIED
Confidence: HIGH

Description:
  Mark the requested device revoked under the caller’s user ID.

Business Purpose: Prevent further use of a device for authentication.
Actors: Account holder
Preconditions: Valid membership and own device registration.
Trigger: RevokeDevice RPC with device thumbprint.
Main Success Flow: Validate identity and membership, read the composite device key, replace the registration by version and return an empty response.
Alternative Flows: Concurrency conflicts restart the read and replace loop.
Failure Flows: Invalid identity yields Unauthenticated. Missing membership or unavailable target yields PermissionDenied. Store faults can raise availability errors.
Postconditions: Registration remains visible as revoked.
Business Rules: BR-AUTH-006 applies as stated in Description.
Validation Rules: Check bearer and membership. Resolve the thumbprint under the authenticated user ID.
Permissions: Member may target own devices.
State Changes: Active → revoked.
Side Effects: Persists the flag used by later device checks. No direct gateway cookie removal here.
Dependencies: Device store, membership repository and identity reader.

Acceptance Criteria:
  Given a member with an active device
  When the member successfully revokes it
  Then the device lists as revoked and subsequent refresh for that device fails.

Evidence:
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: RevokeDevice and identity helpers
    Lines: 294-323
  - File: apps/auth-service/src/auth-service/Devices.cs
    Symbol: RevokeAsync and AcceptedDeviceWrite
    Lines: 110-143

Test: apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:913-922

Related Requirements:
  - REQ-AUTH-005
  - REQ-AUTH-004

Open Questions:
  - How quickly do cached credentials stop working after revocation?
```

## FEAT-AUTH-007 · GetJwks

```text
ID: REQ-AUTH-007
Title: GetJwks
Status: VERIFIED
Confidence: HIGH

Description:
  Expose the public signing key set as JSON in the RPC response.

Business Purpose: Support access token verification.
Actors: Token verifier
Preconditions: Signing key provider initialized.
Trigger: GetJwks RPC.
Main Success Flow: Enumerate public keys and serialize their public parameters into JwksJson.
Alternative Flows: Multiple keys are projected into the same keys array.
Failure Flows: The handler defines no custom failure mapping.
Postconditions: Caller receives a serialized key set.
Business Rules: BR-AUTH-007 applies as stated in Description.
Validation Rules: Projection selects kty, kid, use, alg, n and e only.
Permissions: No explicit identity check in this handler.
State Changes: None in the handler.
Side Effects: Reads public key material.
Dependencies: Signing key provider and JSON serializer.

Acceptance Criteria:
  Given an issued token under the fixture signing key
  When GetJwks returns the key set
  Then the corresponding key ID is present without a private exponent.

Evidence:
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: GetJwks
    Lines: 276-277
  - File: apps/auth-service/src/auth-service/SigningKeys.cs
    Symbol: Jwks
    Lines: 187-190

Test: apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:739-745

Related Requirements:
  - REQ-AUTH-002

Open Questions:
  - What key overlap window is used during deployment rotation?
```

## FEAT-AUTH-008 · Auth service health

```text
ID: REQ-AUTH-008
Title: Auth service health
Status: VERIFIED
Confidence: HIGH

Description:
  Expose ASP.NET health checks on the AuthService host at /healthz.

Business Purpose: Allow service probes to observe host health.
Actors: Monitoring client
Preconditions: AuthService has started.
Trigger: GET /healthz on AuthService.
Main Success Flow: Route the request through mapped ASP.NET health checks and return the framework result.
Alternative Flows: Other HTTP methods are uncharacterized.
Failure Flows: No custom failure response is mapped here. Startup failures can prevent serving the route.
Postconditions: Probe receives a health response when reachable.
Business Rules: BR-AUTH-008 applies as stated in Description.
Validation Rules: No custom input fields at this mapping.
Permissions: No explicit access check at the mapping.
State Changes: None declared at the mapping.
Side Effects: Invokes registered health checks.
Dependencies: ASP.NET health check infrastructure.

Acceptance Criteria:
  Given the healthy AuthService smoke-test host
  When a client requests GET /healthz
  Then the response is HTTP 200.

Evidence:
  - File: apps/auth-service/src/auth-service/Program.cs
    Symbol: AddHealthChecks
    Lines: 17
  - File: apps/auth-service/src/auth-service/Program.cs
    Symbol: MapHealthChecks
    Lines: 121-123

Test: apps/auth-service/tests/auth-service-tests/SmokeTests.cs:15-20

Related Requirements:
  - REQ-AUTH-002

Open Questions:
  - Which dependency outages affect readiness in deployed configurations?
```

