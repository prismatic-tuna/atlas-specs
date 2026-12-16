# Implementation Plan: auth-service skeleton and identity model

**Branch**: `210-auth-service` (feature folder; branch not read, no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/210-auth-service.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Build AuthService's domain and storage as a .NET 10 ASP.NET Core host at
`apps/atlas-services/auth-service/`, with no network contract yet. The host
refuses to start outside Development (R-210-9), registers storage through
`AddAtlasPlatformData(configuration)` (Memory by default, Mongo optional),
checks a store-version marker, loads signing keys, optionally seeds one
development account, and serves `GET /healthz` on loopback.

The domain is split along the spec's file list:

- **Passwords**: Argon2id (m = 64 MiB, t = 3, p = 4), per-user salt,
  constant-time verification, and a bounded in-process lockout table.
- **Devices**: device identity by the RFC 7638 `jkt` of a public P-256 JWK,
  proof checks (signature, key match, freshness, replay), and device
  registration and revocation.
- **Refresh tokens**: families with a fixed seven-day absolute expiry, rotation
  by optimistic concurrency, and whole-family revocation when a rotated token
  is reused.
- **Signing keys**: RSA-3072 RS256 access tokens with a ten-minute lifetime, a
  single audience and `cnf.jkt`. Current and previous keys, with a JWKS that
  publishes both until the previous key's retirement time.
- **Memberships**: a fresh read for every request. More than 100 entries
  returns `ResourceExhausted`, and unavailable data fails the read.

Every domain operation returns a domain status (`AuthStatus`), not a gRPC
status, so the later network layer can map statuses without changing the
domain (research R-4). Tests run in-process on Memory, and on Mongo through a
disposable replica set, with zero skips (AC-210-2).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its **Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: C# on .NET 10 (`net10.0`), SDK 10.0.x. Nullable, warnings as errors and lock-file restore are inherited from `apps/atlas-services/Directory.Build.props` (R-210-1).

**Primary Dependencies**: ASP.NET Core (Web SDK; health checks only), `Atlas.Data` + `Atlas.Data.Abstractions` + `Atlas.Data.InMemory` + `Atlas.Data.MongoDb` (MongoDB.Driver 3.14 transitively), `Atlas.Auth.Contracts` (transitional `MembershipDoc`), Microsoft.IdentityModel.JsonWebTokens 8.23.x, Konscious.Security.Cryptography.Argon2 1.3.1 for Argon2id (research R-2). The Stack also lists Grpc.AspNetCore 2.76, which is **not referenced**: gRPC endpoints are out of scope (research R-1, open item O-1).

**Storage**: Platform-scope collections through `Atlas.Data`: `users`, `devices`, `device_proofs`, `refresh_families`, `auth_store_version`, plus the shared `memberships` document. Memory is the default. Mongo needs a replica set (unit of work uses transactions) and stays local-only (spec Risks).

**Testing**: xUnit 2.9.x, `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory<Program>`), `Microsoft.Extensions.TimeProvider.Testing` (`FakeTimeProvider`), and the provider attributes from `Atlas.Data.Contracts.Tests` (`ProviderFact`/`ProviderTheory`, `RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")`). Domain suites are written once and run against Memory and Mongo. The zero-skip guard `building-blocks/tools/assert-dotnet-no-skips.py` checks the TRX results.

**Target Platform**: Linux, .NET 10 runtime. Development environment only (R-210-9). The container image is out of scope. CI runs on GitHub-hosted `ubuntu-latest` with a single-node Mongo replica set.

**Project Type**: web-service (one ASP.NET Core host project + one xUnit test project)

**Performance Goals**: The spec sets no throughput target. One password hash costs 64 MiB, so concurrent hashing is capped at 2 to keep peak KDF memory near 128 MiB on a small node (research R-2). The test suite must fit the hosted job budget, so tests that hash use real parameters and are kept few (research R-11).

**Constraints**: Fail closed (G-3): any environment other than Development, an unknown data provider, an incompatible store version, invalid signing-key configuration or a short seed password stops startup with a clear reason and a non-zero exit. Statuses other than `Ok`/`NotFound` from storage are always `Unavailable` and never grant access. No secrets in Git (G-2): PEM files and `.env` are ignored, and the seed password comes only from `DevSeed__Password`. The service listens on loopback only.

**Scale/Scope**: 9 source files from the spec's Design list (8 `.cs` + `migrations.lock`), 1 test project with about 10 test classes, and 2 MSBuild project files with lock files. The service is also added to `Atlas.Services.slnx`.

No NEEDS CLARIFICATION remains (see [research.md](research.md)). Five owner-facing open items are listed below. None of them blocks the plan.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design                     | Post-design                    | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------- | ------------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency         | ⚠ Pass with dependency         | AC-210-1 to AC-210-3 are designed for GitHub-hosted Actions: `dotnet build`, `dotnet test` with `ATLAS_TEST_MONGO_URL` pointing at a Mongo service container, then the zero-skip guard. The `services-dotnet` job belongs to the workflows owner. This feature supplies the commands ([quickstart.md](quickstart.md)) and adds its projects to `Atlas.Services.slnx` so the existing job picks them up. Acceptance waits for that job and never falls back to local compute, a VM or a cluster. |
| G-2 No secrets in Git      | Pass                           | Pass                           | Signing keys are generated in memory by default or read from PEM paths outside the repo (`*.pem`, `.keys/` ignored). `DevSeed__Password` comes from the environment only and is never logged. Tests generate keys and passwords at runtime. `.env.example` lists names with empty values ([contracts/configuration.md](contracts/configuration.md)).                                                                                                                                            |
| G-3 Fail closed            | Pass                           | Pass                           | Non-Development refuses start (R-210-9). An unset provider defaults to Memory only in Development, which is `Atlas.Data` behaviour. Storage failures map to `Unavailable`. Membership overflow fails rather than truncating (R-210-8). Token validation needs exactly one expected audience, RS256 and a known `kid`. Reuse of a rotated token revokes the whole family.                                                                                                                        |
| G-4 Additive cloud IAM     | N/A                            | N/A                            | No cloud resources.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| G-5 Approval gates         | Pass                           | Pass                           | No deploy and no image. Nothing bypasses the approval-gated deploy.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| G-6 One owner per contract | ⚠ Pass with recorded exception | ⚠ Pass with recorded exception | AuthService owns `users`, `devices`, `device_proofs`, `refresh_families`, `auth_store_version`, the access-token format and the JWKS ([contracts/](contracts/)). `memberships` is read through the transitional `Atlas.Auth.Contracts.MembershipDoc` from building blocks. That exception is already recorded where the contract lives. This feature adds no new types there (research R-6).                                                                                                    |
| G-7 Reproducible builds    | ⚠ Pass with dependency         | ⚠ Pass with dependency         | Package versions are pinned exactly, and `packages.lock.json` is committed for both projects and restored in locked mode. The SDK pin comes from the CI job's `setup-dotnet` (workflows owner). The lock files must be generated on a hosted run (open item O-4).                                                                                                                                                                                                                               |
| G-8 One spec, one concern  | Pass                           | Pass                           | Concern: AuthService domain and storage. This plan names concrete artifacts (`Atlas.Data`, `Atlas.Auth.Contracts`, `Atlas.Services.slnx`) and no other spec.                                                                                                                                                                                                                                                                                                                                    |
| Execution & merge          | Pass                           | Pass                           | Builds and tests run only on hosted runners. No merge authority is assumed.                                                                                                                                                                                                                                                                                                                                                                                                                     |

**Gate result**: PASS. There are two dependencies on the CI owner and one recorded G-6 exception that this feature inherits. There are no unjustified violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/210-auth-service/
├── spec.md              # symlink → specs/210-auth-service.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── configuration.md     # environment variables, startup refusals, test variables
│   ├── stored-documents.md  # collections owned/read, shapes, indexes, store-version marker
│   ├── access-token.md      # JWT claims, validation rules, JWKS shape, rotation window
│   └── domain-api.md        # internal C# surface and AuthStatus results for the later network layer
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/
├── Atlas.Services.slnx                         # + auth-service src and tests projects (entries only)
└── auth-service/
    ├── .gitignore                              # bin/, obj/, *.pem, .keys/, .env
    ├── .env.example                            # variable names only, empty values
    ├── README.md                               # run, configure, rotate keys, test (no secrets)
    ├── src/Atlas.AuthService/
    │   ├── Atlas.AuthService.csproj            # Web SDK; ProjectReferences to building blocks; pinned packages
    │   ├── packages.lock.json
    │   ├── Program.cs           # env guard first; AddAtlasPlatformData; DI; store-version check; keys; dev seed; /healthz
    │   ├── Passwords.cs         # PasswordHash, Passwords (Argon2id), HashLimiter, LoginThrottle, CredentialCheck
    │   ├── Devices.cs           # DeviceKey (jkt), DeviceProofs (verify), DeviceStore (register/replay/revoke)
    │   ├── RefreshTokens.cs     # RefreshSession, RefreshFamilyDoc, RefreshTokenStore (issue/rotate/revoke)
    │   ├── SigningKeys.cs       # IKeyProvider, DevelopmentKeyProvider, AccessTokens (issue/validate/JWKS)
    │   ├── Memberships.cs       # MembershipReader (fresh read, limit 100, fail whole read)
    │   ├── Stores.cs            # Account entity, UserStore, AuthStatus/AuthResult<T>, status mapping
    │   ├── AuthFence.cs         # AuthStoreVersion marker, startup check, fenced unit-of-work writes
    │   └── migrations.lock      # empty: platform-only host, no tenant migrations
    └── tests/Atlas.AuthService.Tests/
        ├── Atlas.AuthService.Tests.csproj
        ├── packages.lock.json
        ├── Fixtures/StoreFixture.cs            # Memory + Mongo repository factories, FakeTimeProvider
        ├── Fixtures/TestKeys.cs                # runtime RSA/P-256 key generation, proof builder
        ├── StartupTests.cs                     # AC-210-3, R-210-1, R-210-9, R-210-10, health, migrations.lock
        ├── PasswordTests.cs                    # R-210-2
        ├── LockoutTests.cs                     # R-210-3
        ├── DeviceProofTests.cs                 # R-210-4 (pure verification)
        ├── DeviceStoreTests.cs                 # R-210-4 replay + revocation, Memory/Mongo
        ├── RefreshTokenTests.cs                # R-210-5, Memory/Mongo
        ├── AccessTokenTests.cs                 # R-210-6
        ├── SigningKeyTests.cs                  # R-210-7 rotation and JWKS
        └── MembershipTests.cs                  # R-210-8, Memory/Mongo
```

**Structure Decision**: Use the spec's Design tree as given:
`src/Atlas.AuthService/` holds the eight listed `.cs` files and
`migrations.lock`, and `tests/Atlas.AuthService.Tests/` holds the tests. The
additions are a `.gitignore`, a `.env.example` and a `README.md` (G-2, usage),
plus two entries in `Atlas.Services.slnx` so that `dotnet build` in
`apps/atlas-services/` covers the service (AC-210-1).

## Port map (source → target)

The existing `apps/auth-service/` tree is a reference implementation. The spec alone defines what "done" means.

| Source (existing tree)                                                  | Target                         | Change                                                                                                                                                                                                           |
| ----------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/auth-service/Passwords.cs`                                         | `Passwords.cs`                 | Parameters change from m = 19 MiB, t = 2, p = 1 to **m = 64 MiB, t = 3, p = 4** (R-210-2). A hash concurrency limiter is added. Hashes keep their parameters, so verification still works for any stored hash.   |
| `src/auth-service/Devices.cs`                                           | `Devices.cs`                   | `RpcException` is replaced by `AuthStatus.Unavailable`. The `htm`/`htu` binding becomes caller-supplied (`ProofTarget`) instead of the hard-coded login path.                                                    |
| `src/auth-service/RefreshTokens.cs`                                     | `RefreshTokens.cs`             | The two-phase claim (`Processing`/`RevokePending`), logout intents and the recovery worker are **not ported**. They are replaced by optimistic-concurrency rotation and direct family revocation (research R-5). |
| `src/auth-service/SigningKeys.cs`                                       | `SigningKeys.cs`               | The short-lived membership-token variant is dropped (network contract). `Validate` takes the expected audience as a parameter.                                                                                   |
| `src/auth-service/Stores.cs`                                            | `Stores.cs` + `Memberships.cs` | `MembershipStore` becomes `MembershipReader` with the 100 limit. Registry/label/logo enrichment is dropped (open item O-3).                                                                                      |
| `src/auth-service/AuthFence.cs`, `AuthStoreVersion.cs`                  | `AuthFence.cs`                 | Merged into one file. The fence guards family revocation and rotation writes.                                                                                                                                    |
| `RefreshRecoveryWorker.cs`, `AuthExpiryWorker.cs`, `AuthServiceImpl.cs` | —                              | Not ported. The workers are not needed by the R-5 model, and gRPC is out of scope. Expired-document cleanup is open item O-5.                                                                                    |
| `../../proto/**`, `Grpc.AspNetCore`                                     | —                              | Out of scope                                                                                                                                                                                                     |

## Open items for the owner (non-blocking)

- **O-1 (Stack vs. scope)**: The Stack lists Grpc.AspNetCore 2.76, but gRPC
  endpoints are out of scope. This plan does not reference it (research R-1).
  Confirm.
- **O-2 (Argon2id library)**: The Stack says "Argon2id" without naming a
  package. This plan pins Konscious.Security.Cryptography.Argon2 1.3.1, the
  managed implementation already used by the existing service (research R-2).
  Confirm, or name another library.
- **O-3 (membership enrichment)**: R-210-8 covers limits and failure only. The
  existing service also filters by tenant admission and adds registry labels
  and logos. This plan returns the stored assignments unfiltered and leaves
  enrichment to the network-contract work (research R-7).
- **O-4 (lock files)**: The `packages.lock.json` files must be produced on a
  hosted run (G-1, G-7). The CI owner decides how: as an artifact, or by
  committing them back in a PR.
- **O-5 (expired records)**: Refresh families and proof-replay entries carry
  `ExpiresAt` and are treated as absent once expired. No background sweeper is
  delivered, so stored records grow until a cleanup design exists. This is
  acceptable while Mongo stays local-only (spec Risks).

## Complexity Tracking

| Violation                                                                      | Why Needed                                                                                                                              | Simpler Alternative Rejected Because                                                                                                   |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| G-6: `memberships` read through the shared transitional `Atlas.Auth.Contracts` | Other services read the same stored document today. Its shape must stay identical (`{Id, Memberships[{TenantId, Roles, Permissions}]}`) | Redefining the entity inside AuthService would fork the stored contract. Moving it is the building-blocks follow-up, not this feature. |
| G-1 / G-7 dependency on CI configuration owned elsewhere                       | ACs must run on hosted Actions with a Mongo service, and the SDK pin lives in the workflow                                              | Adding workflow files here would break G-8 (one concern) and the workflows owner's single ownership.                                   |
