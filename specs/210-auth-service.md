# SPEC-210: auth-service skeleton and identity model

| Field    | Value                                                                    |
| -------- | ------------------------------------------------------------------------ |
| Status   | Draft                                                                    |
| Phase    | Services                                                                 |
| Assumes  | `Atlas.Data` and its providers in `apps/atlas-services/building-blocks/` |
| Delivers | `apps/atlas-services/auth-service/` (`src/`, `tests/`)                   |

## Context

AuthService owns identity: users, passwords, devices, memberships, refresh
token families and token signing. It is internal only; the browser never
reaches it. This spec builds the service's domain and storage with in-process
tests; its network contract is out of scope.

## Goals

- The identity domain: accounts, device binding, refresh-token families,
  memberships, signing keys.
- Storage through `Atlas.Data` with Memory and Mongo providers.
- A service that starts, reports health and refuses unsafe configuration.

## Out of scope

- gRPC endpoints and proto contracts.
- The container image.
- Public registration and account recovery (not yet specified).
- Production readiness behind mutual TLS; until it exists the service runs
  in Development only (R-210-9).

## Requirements

| ID       | Requirement                                                                                                                                                                                    |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-210-1  | The service MUST target .NET 10 with nullable enabled and warnings as errors, and register storage through `AddAtlasPlatformData(configuration)` (platform entities only).                     |
| R-210-2  | Passwords MUST be hashed with Argon2id (m = 64 MiB, t = 3, p = 4) and a per-user salt; verification MUST be constant-time.                                                                     |
| R-210-3  | Failed credentials MUST lock the account or source IP for five minutes after five failures, with a bounded counter table (10,000 entries, evicting the oldest).                                |
| R-210-4  | A device MUST be identified by the thumbprint (`jkt`) of its public P-256 JWK; device proofs MUST be checked for signature, key match, freshness and replay.                                   |
| R-210-5  | Refresh tokens MUST belong to a family with a seven-day absolute expiry that rotation does not extend. Reusing a rotated token MUST revoke the whole family.                                   |
| R-210-6  | Access tokens MUST be JWTs signed with RSA-3072 (RS256), valid ten minutes, carrying exactly one audience (`auth-service` or `atlas-feature-flag-service`) and `cnf.jkt` for the bound device. |
| R-210-7  | Signing keys MUST support current and previous keys; the JWKS publishes both until the previous key's retirement time (at most ten minutes after startup). Private keys MUST NOT be committed. |
| R-210-8  | Memberships MUST be read fresh per request; a list larger than 100 MUST fail with resource exhausted, never truncate. Unavailable data MUST fail the whole read.                               |
| R-210-9  | Outside Development the service MUST refuse to start until a production mode exists that runs only behind mutual TLS with identity-based authorisation.                                        |
| R-210-10 | A development seed MAY create `demo@example.test` only when `DevSeed__Password` (at least 12 characters) is set; it MUST NOT run in other environments.                                        |

## Design

```
auth-service/
├── src/Atlas.AuthService/
│   ├── Program.cs           # config, data registration, health, env guard
│   ├── Passwords.cs  Devices.cs  RefreshTokens.cs  SigningKeys.cs
│   ├── Memberships.cs  Stores.cs  AuthFence.cs
│   └── migrations.lock
└── tests/Atlas.AuthService.Tests/
```

> **D-210-1** Device-bound tokens (DPoP-style `cnf.jkt`). _Reason:_ a stolen
> refresh or access token is useless without the device's non-extractable key.

> **D-210-2** Refresh-token families with reuse detection. _Reason:_ detects
> token theft and limits a leaked token to one use.

> **D-210-3** Single-audience tokens. _Reason:_ a token minted for the flag
> service can't call account RPCs, and vice versa.

> **D-210-4** Passwords use Argon2id with m = 64 MiB, t = 3, p = 4 (RFC 9106,
> second recommended option). _Reason:_ memory-hard, the current standard
> recommendation, and these parameters fit a small node.

## Acceptance criteria

| ID       | Check                                                                                                                                                                  | How it runs                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| AC-210-1 | Build with warnings as errors                                                                                                                                          | `dotnet build` in `apps/atlas-services/` |
| AC-210-2 | Domain tests pass on Memory and Mongo: lockout, proof replay, family rotation and reuse revocation, absolute expiry, key rotation and JWKS contents, membership limits | `dotnet test`, zero skips                |
| AC-210-3 | Starting with `ASPNETCORE_ENVIRONMENT=Production` exits non-zero with a clear reason                                                                                   | test                                     |

## Risks

| Risk                                                  | Mitigation                                                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Mongo persistence not ready for multi-node production | Keep Mongo local-only until a replica-set failover test passes; Memory remains the default. |
