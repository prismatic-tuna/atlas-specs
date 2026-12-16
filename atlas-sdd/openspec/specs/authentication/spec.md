# Authentication Specification

## Purpose

Own identity, credential verification and session lifecycle decisions.

## Contract

### Rules 210

**Identity model and authentication lifecycle** · [Acceptance](#requirement-210-identity-model-and-authentication-lifecycle)

**Scope** — `apps/atlas-services/auth-service/` (`src/`, `tests/`)

**Prerequisites** — `Atlas.Data` and its providers in `apps/atlas-services/building-blocks/`

- **R-210-1** The service MUST target .NET 10 with nullable enabled and warnings as errors, and register storage through `AddAtlasPlatformData(configuration)` (platform entities only).
- **R-210-2** Passwords MUST be hashed with Argon2id (m = 64 MiB, t = 3, p = 4) and a per-user salt; verification MUST be constant-time.
- **R-210-3** Failed credentials MUST lock the account or source IP for five minutes after five failures, with a bounded counter table (10,000 entries, evicting the oldest).
- **R-210-4** A device MUST be identified by the thumbprint (`jkt`) of its public P-256 JWK; device proofs MUST be checked for signature, key match, freshness and replay.
- **R-210-5** Refresh tokens MUST belong to a family with a seven-day absolute expiry that rotation does not extend. Reusing a rotated token MUST revoke the whole family.
- **R-210-6** Tenant-scoped access tokens MUST be JWTs signed with RSA-3072 (RS256), valid ten minutes, carrying exactly one audience (`auth-service` or `atlas-feature-flag-service`) and `cnf.jkt` for the bound device.
- **R-210-7** Signing keys MUST support current and previous keys; the JWKS publishes both until the previous key's retirement time (at most ten minutes after startup). Private keys MUST NOT be committed.
- **R-210-8** Memberships MUST be read fresh per request; a list larger than 100 MUST fail with resource exhausted, never truncate. Unavailable data MUST fail the whole read.
- **R-210-9** Outside Development the service MUST refuse startup unless production mode verifies mutual TLS and identity-based authorization before activation.
- **R-210-10** A development seed MAY create `demo@example.test` only when `DevSeed__Password` (at least 12 characters) is set; it MUST NOT run in other environments.
- **R-210-11** The Auth host MUST retain its Development-only startup guard until the production mode has independent transport, method-policy and workload identity evidence. Registration is Development-only and grants no tenant. No self-service portal registration is implied.
- **REQ-AUTH-001** The registration RPC SHALL return the created user without granting tenant membership.
- **REQ-AUTH-004** Auth SHALL return a rotated credential only after write, logout and version confirmation. Rotation SHALL preserve the refresh family expiry.
- **REQ-AUTH-005** ListDevices SHALL limit results to the authenticated member’s account and include revoked registrations with their status.
- **REQ-AUTH-006** RevokeDevice SHALL scope revocation to the caller’s account. A revoked device SHALL remain listed as revoked and fail subsequent refresh.
- **REQ-AUTH-007** GetJwks SHALL return the public signing key set as JSON without private signing material.
- **REQ-AUTH-008** The Auth host SHALL map ASP.NET health checks at `/healthz` and return HTTP 200 for a healthy check.

## Requirements

### Requirement: 210 Identity model and authentication lifecycle

AuthService MUST protect credentials, sessions and signing keys. Outside development it MUST refuse unverified traffic and enable production only after successful mesh verification.

Apply [the Identity model and authentication lifecycle rules](#rules-210).

#### Scenario: AC-210-1 — Services compile under strict settings

- **WHEN** services compile under strict settings
- **THEN** The services build succeeds with warnings treated as errors.

_Verification_ — `dotnet build` in `apps/atlas-services/`

#### Scenario: AC-210-2 — An identity operation runs on either provider

- **WHEN** an identity operation runs on either provider
- **THEN** Domain tests pass on Memory and Mongo: lockout, proof replay, family rotation and reuse revocation, absolute expiry, key rotation and JWKS contents, membership limits.

_Verification_ — `dotnet test`, zero skips

#### Scenario: AC-210-3 — Production startup lacks verified mesh protection

- **WHEN** production startup lacks verified mesh protection
- **THEN** AuthService exits with a nonzero status and explains why production startup was refused.

_Verification_ — test

#### Scenario: EX-210-1 — Verified production startup

- **WHEN** the approved production build has verified strict mTLS, gateway identity and allowed RPC paths and all other prerequisites pass
- **THEN** startup proceeds and calls outside the verified identity and method set remain denied.

#### Scenario: AC-210-4 — Reuse of a rotated refresh credential

- **GIVEN** two independent refresh families and a successfully rotated credential in the first
- **WHEN** the old credential is presented again
- **THEN** reject it, revoke the first family including its replacement credential and leave the other family usable.

#### Scenario: REQ-AUTH-001 — Register an account

- **GIVEN** a unique valid registration
- **WHEN** Register succeeds
- **THEN** the response contains the user and registration grants no membership.

#### Scenario: REQ-AUTH-004 — Rotate a refresh credential

- **GIVEN** a claimed valid family
- **WHEN** the device stays active and all confirmations succeed
- **THEN** the credential changes and the family expiry is retained.

#### Scenario: REQ-AUTH-005 — ListDevices

- **GIVEN** an authorized user with a revoked registration
- **WHEN** ListDevices succeeds
- **THEN** the registration appears with revoked status.

#### Scenario: REQ-AUTH-006 — RevokeDevice

- **GIVEN** a member with an active device
- **WHEN** the member successfully revokes it
- **THEN** the device lists as revoked and subsequent refresh for that device fails.

#### Scenario: REQ-AUTH-007 — GetJwks

- **GIVEN** an issued token under the fixture signing key
- **WHEN** GetJwks returns the key set
- **THEN** the corresponding key ID is present without a private exponent.

#### Scenario: REQ-AUTH-008 — Auth service health

- **GIVEN** the healthy AuthService smoke-test host
- **WHEN** a client requests GET /healthz
- **THEN** the response is HTTP 200.
