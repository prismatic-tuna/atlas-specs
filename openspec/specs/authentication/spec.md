# Authentication Specification

## Purpose

Own identity, credential verification and session lifecycle decisions.

## Normative rules

### Identity model and authentication lifecycle

**Scope** — `apps/atlas-services/auth-service/` (`src/`, `tests/`)

**Prerequisites** — `Atlas.Data` and its providers in `apps/atlas-services/building-blocks/`

- **R-210-1** The service MUST target .NET 10 with nullable enabled and warnings as errors, and register storage through `AddAtlasPlatformData(configuration)` (platform entities only).
- **R-210-2** Passwords MUST be hashed with Argon2id (m = 64 MiB, t = 3, p = 4) and a per-user salt; verification MUST be constant-time.
- **R-210-3** Failed credentials MUST lock the account or source IP for five minutes after five failures, with a bounded counter table (10,000 entries, evicting the oldest).
- **R-210-4** A device MUST be identified by the thumbprint (`jkt`) of its public P-256 JWK; device proofs MUST be checked for signature, key match, freshness and replay.
- **R-210-5** Refresh tokens MUST belong to a family with a seven-day absolute expiry that rotation does not extend. Reusing a rotated token MUST revoke the whole family.
- **R-210-6** Access tokens MUST be JWTs signed with RSA-3072 (RS256), valid ten minutes, carrying exactly one audience (`auth-service` or `atlas-feature-flag-service`) and `cnf.jkt` for the bound device.
- **R-210-7** Signing keys MUST support current and previous keys; the JWKS publishes both until the previous key's retirement time (at most ten minutes after startup). Private keys MUST NOT be committed.
- **R-210-8** Memberships MUST be read fresh per request; a list larger than 100 MUST fail with resource exhausted, never truncate. Unavailable data MUST fail the whole read.
- **R-210-9** Outside Development the service MUST refuse startup unless production mode verifies mutual TLS and identity-based authorization before activation.
- **R-210-10** A development seed MAY create `demo@example.test` only when `DevSeed__Password` (at least 12 characters) is set; it MUST NOT run in other environments.

## Requirements

### Requirement: Identity model and authentication lifecycle

AuthService MUST protect credentials, sessions and signing keys. Outside development it MUST refuse unverified traffic and enable production only after successful mesh verification.

The local rules R-210-1 through R-210-10 apply.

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

#### Scenario: Verified production startup

- **WHEN** the configured production mode has verified strict mTLS, gateway identity and allowed RPC paths and all other prerequisites pass
- **THEN** startup proceeds and calls outside the verified identity and method set remain denied.
