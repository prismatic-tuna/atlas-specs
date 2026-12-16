# Spec Delta

## MODIFIED Requirements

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
