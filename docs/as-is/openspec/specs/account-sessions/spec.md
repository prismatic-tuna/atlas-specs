# Account sessions and devices

## Purpose

Define how the Auth service and gateway establish identity, retain device binding and end sessions.

## Requirements

### Requirement: REQ-AUTH-001 Register an account

The registration RPC SHALL return the created user without granting tenant membership.

[Evidence](#req-auth-001)

#### Scenario: REQ-AUTH-001 Register an account

- **GIVEN** a unique valid registration
- **WHEN** Register succeeds
- **THEN** the response contains the user and registration grants no membership.

### Requirement: REQ-AUTH-002 Establish a device-bound session

After protected login, the gateway SHALL persist the session and resolve current membership summaries before returning a session cookie and account data. It SHALL keep refresh material out of the browser response and select only an admitted default tenant or an empty selection.

[Evidence](#req-auth-002)

#### Scenario: REQ-AUTH-002 Establish a device-bound session

- **GIVEN** a valid protected sign-in
- **WHEN** session creation and membership lookup succeed
- **THEN** the response sets a cookie and returns account data without refresh material.

### Requirement: REQ-AUTH-003 Restore or end a session

The gateway SHALL accept a valid bound, bodyless logout with CSRF protection without requiring tenant selection or a membership lookup. Successful removal SHALL invalidate the session and return HTTP 204.

[Evidence](#req-auth-003)

#### Scenario: REQ-AUTH-003 Restore or end a session

- **GIVEN** a valid active session
- **WHEN** a bound bodyless logout passes CSRF
- **THEN** the gateway returns 204 and the removed session no longer authenticates.

### Requirement: REQ-AUTH-004 Rotate a refresh credential

Auth SHALL return a rotated credential only after write, logout and version confirmation. Rotation SHALL preserve the refresh family expiry.

[Evidence](#req-auth-004)

#### Scenario: REQ-AUTH-004 Rotate a refresh credential

- **GIVEN** a claimed valid family
- **WHEN** the device stays active and all confirmations succeed
- **THEN** the credential changes and the family expiry is retained.

### Requirement: REQ-AUTH-005 ListDevices

ListDevices SHALL limit results to the authenticated member’s account and include revoked registrations with their status.

[Evidence](#req-auth-005)

#### Scenario: REQ-AUTH-005 ListDevices

- **GIVEN** an authorized user with a revoked registration
- **WHEN** ListDevices succeeds
- **THEN** the registration appears with revoked status.

### Requirement: REQ-AUTH-006 RevokeDevice

RevokeDevice SHALL scope revocation to the caller’s account. A revoked device SHALL remain listed as revoked and fail subsequent refresh.

[Evidence](#req-auth-006)

#### Scenario: REQ-AUTH-006 RevokeDevice

- **GIVEN** a member with an active device
- **WHEN** the member successfully revokes it
- **THEN** the device lists as revoked and subsequent refresh for that device fails.

### Requirement: REQ-AUTH-007 GetJwks

GetJwks SHALL return the public signing key set as JSON without private signing material.

[Evidence](#req-auth-007)

#### Scenario: REQ-AUTH-007 GetJwks

- **GIVEN** an issued token under the fixture signing key
- **WHEN** GetJwks returns the key set
- **THEN** the corresponding key ID is present without a private exponent.

### Requirement: REQ-AUTH-008 Auth service health

The Auth host SHALL map ASP.NET health checks at `/healthz` and return HTTP 200 for a healthy check.

[Evidence](#req-auth-008)

#### Scenario: REQ-AUTH-008 Auth service health

- **GIVEN** the healthy AuthService smoke-test host
- **WHEN** a client requests GET /healthz
- **THEN** the response is HTTP 200.

## Implementation evidence

### REQ-AUTH-001

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-001 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L24) · `Register` · lines 24-56
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L334) · `IsEmail` · lines 334-335
- [`apps/auth-service/src/auth-service/Passwords.cs`](../../../../../apps/auth-service/src/auth-service/Passwords.cs#L11) · `Passwords.Hash` · lines 11-20

### REQ-AUTH-002

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-002 · source snapshot `a5450f3`

- [`apps/api-gateway/src/auth/routes.ts`](../../../../../apps/api-gateway/src/auth/routes.ts#L165) · `registerLogin` · lines 165-246
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L58) · `Login` · lines 58-113
- [`apps/api-gateway/src/auth/memberships.ts`](../../../../../apps/api-gateway/src/auth/memberships.ts#L36) · `establishSession` · lines 36-96

### REQ-AUTH-003

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-003 · source snapshot `a5450f3`

- [`apps/api-gateway/src/auth/routes.ts`](../../../../../apps/api-gateway/src/auth/routes.ts#L114) · `boundSession` · lines 114-146
- [`apps/api-gateway/src/auth/routes.ts`](../../../../../apps/api-gateway/src/auth/routes.ts#L319) · `registerLogout and registerSessionStatus` · lines 319-387
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L209) · `Logout` · lines 209-217

### REQ-AUTH-004

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-004 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L114) · `Refresh` · lines 114-132
- [`apps/auth-service/src/auth-service/RefreshTokens.cs`](../../../../../apps/auth-service/src/auth-service/RefreshTokens.cs#L59) · `RotateAsync` · lines 59-111
- [`apps/auth-service/src/auth-service/RefreshTokens.cs`](../../../../../apps/auth-service/src/auth-service/RefreshTokens.cs#L226) · `RejectAsync and ClaimAsync` · lines 226-299
- [`apps/api-gateway/src/auth/tokens.ts`](../../../../../apps/api-gateway/src/auth/tokens.ts#L291) · `TokenHandler.refresh` · lines 291-354
- [`apps/auth-service/src/auth-service/RefreshRecoveryWorker.cs`](../../../../../apps/auth-service/src/auth-service/RefreshRecoveryWorker.cs#L62) · `RecoverAsync` · lines 62-85

### REQ-AUTH-005

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-005 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L279) · `ListDevices and identity helpers` · lines 279-323
- [`apps/auth-service/src/auth-service/Devices.cs`](../../../../../apps/auth-service/src/auth-service/Devices.cs#L99) · `ListAsync` · lines 99-108

### REQ-AUTH-006

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-006 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L294) · `RevokeDevice and identity helpers` · lines 294-323
- [`apps/auth-service/src/auth-service/Devices.cs`](../../../../../apps/auth-service/src/auth-service/Devices.cs#L110) · `RevokeAsync and AcceptedDeviceWrite` · lines 110-143

### REQ-AUTH-007

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-007 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L276) · `GetJwks` · lines 276-277
- [`apps/auth-service/src/auth-service/SigningKeys.cs`](../../../../../apps/auth-service/src/auth-service/SigningKeys.cs#L187) · `Jwks` · lines 187-190

### REQ-AUTH-008

[Supporting analysis](../../../domains/auth/spec.md) · BR-AUTH-008 · source snapshot `a5450f3`

- [`apps/auth-service/src/auth-service/Program.cs`](../../../../../apps/auth-service/src/auth-service/Program.cs#L17) · `AddHealthChecks` · lines 17
- [`apps/auth-service/src/auth-service/Program.cs`](../../../../../apps/auth-service/src/auth-service/Program.cs#L121) · `MapHealthChecks` · lines 121-123
