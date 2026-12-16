---
description: "Task list for the auth-service skeleton and identity model"
---

# Tasks: auth-service skeleton and identity model

**Input**: Design documents from `.specify/features/210-auth-service/`. `spec.md` is a read-only symlink to the approved spec.

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`configuration.md`, `stored-documents.md`, `access-token.md`, `domain-api.md`), quickstart.md

**Tests**: Included. The spec asks for them in AC-210-2, which requires domain tests on Memory and Mongo with zero skips, and AC-210-3, which requires a test for the Production refusal.

**User stories**: The spec has no user stories or priorities. The six stories below are derived from its Goals, Requirements (R-210-1…10) and Acceptance criteria.

- **P1**: the host that starts and refuses unsafe configuration (Goal 3). It comes first because every other story runs inside it. After it come the three identity-domain pieces that the other domain pieces build on (Goal 1).
- **P2**: access tokens and signing keys, then memberships.

Storage on Memory and Mongo (Goal 2) runs through every story via the shared fixtures in Phase 2.

**Execution rule (G-1, repository instructions)**: Every restore, build and test in this list runs on **GitHub-hosted Actions runners only**. Never use local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Open items carried from plan.md**: These do not block writing code.

- **O-1**: Grpc.AspNetCore is not referenced.
- **O-2**: Argon2id uses Konscious 1.3.1.
- **O-3**: No membership enrichment.
- **O-4**: Lock files come from a hosted run. This blocks T045.
- **O-5**: No expired-record sweeper.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US6)
- `AS/` means `apps/atlas-services/auth-service/`, `SRC/` means `AS/src/Atlas.AuthService/` and `TST/` means `AS/tests/Atlas.AuthService.Tests/`. All paths are relative to the repository root.

## Path Conventions

One ASP.NET Core host project and one xUnit project under `apps/atlas-services/auth-service/`, laid out as in plan.md → Project Structure. Building blocks are referenced by relative `ProjectReference` to `apps/atlas-services/building-blocks/` (never the other way).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Scaffold the projects and add them to the solution (R-210-1, G-2, G-7).

- [ ] T001 Create the directories `apps/atlas-services/auth-service/src/Atlas.AuthService/` and `apps/atlas-services/auth-service/tests/Atlas.AuthService.Tests/Fixtures/` as laid out in plan.md → Project Structure.
- [ ] T002 Create `SRC/Atlas.AuthService.csproj` (`Microsoft.NET.Sdk.Web`; no `TargetFramework`, `Nullable` or `TreatWarningsAsErrors`, which are inherited from `apps/atlas-services/Directory.Build.props`).
  - `ProjectReference`s to `../../../building-blocks/Atlas.Data/Atlas.Data.csproj`, `Atlas.Data.Abstractions`, `Atlas.Data.InMemory`, `Atlas.Data.MongoDb` and `Atlas.Auth.Contracts`.
  - Exact-pinned `PackageReference`s: `Microsoft.IdentityModel.JsonWebTokens` 8.23.x and `Konscious.Security.Cryptography.Argon2` 1.3.1 (research R-2, O-2).
  - `InternalsVisibleTo Atlas.AuthService.Tests`.
  - `migrations.lock` copied to the output directory.
  - Do **not** add `Grpc.AspNetCore` or `Protobuf` items (research R-1, O-1).
- [ ] T003 Create `TST/Atlas.AuthService.Tests.csproj`.
  - Exact-pinned: `xunit` 2.9.x, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk`, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x and `Microsoft.Extensions.TimeProvider.Testing` 10.0.x.
  - `ProjectReference`s to `SRC/Atlas.AuthService.csproj` and `../../../building-blocks/Atlas.Data.Contracts.Tests/Atlas.Data.Contracts.Tests.csproj`, for `ProviderFact`, `ProviderTheory` and `RequiresProviderEnvironment` (research R-11).
  - Depends on T002.
- [ ] T004 Add both projects to `apps/atlas-services/Atlas.Services.slnx`. Add the two entries only and change nothing else (AC-210-1). Depends on T002 and T003.
- [ ] T005 [P] Create `AS/.gitignore` ignoring `bin/`, `obj/`, `*.pem`, `.keys/`, `.env` and `.env.*`, except `!.env.example` (G-2, R-210-7).
- [ ] T006 [P] Create `AS/.env.example` listing every variable in contracts/configuration.md with **empty** values. Add `ATLAS_TEST_MONGO_URL` as a commented test-only entry. Include no keys or passwords (G-2).
- [ ] T007 [P] Create an empty `SRC/migrations.lock` (platform-only host, no tenant migrations; research R-6).
- [ ] T008 Generate `SRC/packages.lock.json` and `TST/packages.lock.json` on a GitHub-hosted Actions run (`dotnet restore` with lock-file restore enabled), then commit them. Never generate them on local compute (G-1, G-7, O-4). Depends on T002 and T003.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Domain result types, the account entity, the store-version fence and the shared Memory/Mongo test fixtures. Every story builds on these.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T009 [P] In `SRC/Stores.cs`, define the result types and the status mapping.
  - `AuthStatus` with the values in `data-model.md` → `AuthStatus`.
  - `AuthResult` and `AuthResult<T>`, where a non-`Ok` result never carries a value.
  - `AuthStatusMap.From(DataStatus)` per research R-4: `Ok`→`Ok`, `NotFound`→`NotFound`, `DuplicateKey`/`ConcurrencyConflict`→`Conflict`, everything else→`Unavailable`.
- [ ] T010 [P] In `SRC/Stores.cs`, add the `Account` entity `[Entity("users", Scope.Platform)]` with `data-model.md` → `Account.Id`, `Account.Email`, `Account.EmailKey` (`[Unique]`), `Account.DisplayName` and `Account.Password`. Add the `PasswordHash` value record with `data-model.md` → `PasswordHash.Salt`, `PasswordHash.Digest`, `PasswordHash.MemoryKiB`, `PasswordHash.Iterations` and `PasswordHash.Parallelism`. Add `UserStore` with `FindByEmailAsync`, `FindByIdAsync` and `TryAddAsync` returning `AuthResult` per contracts/domain-api.md → Stores.cs. Lookup is by `EmailKey`.
- [ ] T011 [P] In `SRC/AuthFence.cs`, add the `AuthStoreVersion` entity `[Entity("auth_store_version", Scope.Platform)]` with `data-model.md` → `AuthStoreVersion.Id` and `AuthStoreVersion.Version`, and `CheckAsync`, which creates the marker if it is absent, accepts `DuplicateKey` followed by a re-read, and throws `InvalidOperationException("Auth store version is incompatible or unavailable.")` on mismatch or on an unavailable store. Add `AuthFence.ReplaceAsync<T>`, `DeleteAsync<T>` and `CommitAsync(Action<IUnitOfWork>)`, which stage the write plus a `Replace` of the marker at its read version in one `IUnitOfWork.CommitAsync`. If the marker cannot be read, the result is `Unavailable`. If the version differs, the result is `ConcurrencyConflict` (research R-8).
- [ ] T012 [P] Create `TST/Fixtures/StoreFixture.cs` with an abstract `ProviderMatrix` base that exposes `Repository<T>()`, `UnitOfWork()` and a `FakeTimeProvider`.
  - `MemoryProvider` builds `InMemoryStore`-backed repositories.
  - `MongoProvider` reads `ATLAS_TEST_MONGO_URL`, creates a fresh database `auth_test_<guid>`, runs `MongoDatabaseRegistry.InitializeAsync` for the service entities plus `MembershipDoc`, and drops the database on dispose.
  - Never fall back to `MONGODB_URI` (research R-11, G-3).
- [ ] T013 [P] Create `TST/Fixtures/TestKeys.cs` with these runtime-only generators:
  - an RSA-3072 PEM written to a temp file and deleted on dispose;
  - a public-only PEM;
  - an RSA-2048 PEM, for negative cases;
  - a P-256 key pair with its public JWK;
  - `BuildProof(key, jti, iat, htm, htu, overrides)`, which emits ES256 `dpop+jwt` compact JWS with an embedded `jwk`;
  - random passwords.

  It holds no committed key material (G-2).

- [ ] T014 Write `TST/FenceTests.cs` as an abstract suite with `Memory` (`[Fact]`) and `Mongo` (`[ProviderFact]` + `[RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")]`) subclasses. It covers:
  - `CheckAsync` creates the version-1 marker on an empty store;
  - `CheckAsync` is idempotent;
  - it throws when the marker holds `2`;
  - a fenced replace succeeds at the current marker;
  - a fenced replace returns `ConcurrencyConflict` and leaves the document unchanged when the marker changed between the read and the commit.

  Depends on T011 and T012.

**Checkpoint**: Foundation ready. US1–US6 can now proceed (US4 also needs US3's `DeviceStore`; see Dependencies).

---

## Phase 3: User Story 1 - Host starts, reports health and fails closed (Priority: P1) 🎯 MVP

**Goal**: A Development-only ASP.NET Core host that registers storage through `AddAtlasPlatformData`, checks the store version, serves `/healthz` on loopback and refuses every other environment with a clear reason and a non-zero exit (R-210-1, R-210-9, AC-210-1, AC-210-3, G-3).

**Independent Test**: `StartupTests` passes in the hosted job (quickstart Scenarios 3 and 4, minus the seed cases).

### Tests for User Story 1 ⚠️

> Write these tests FIRST and make sure they FAIL before implementing.

- [ ] T015 [US1] Write `TST/StartupTests.cs`. Required cases:
  - **Process (AC-210-3)**: run `dotnet <output>/Atlas.AuthService.dll` as a child process with `ASPNETCORE_ENVIRONMENT=Production`, then unset, then `Staging`. Assert the exit code ≠ 0, that stderr contains `refuses to start in '<env>'`, and that stderr has no `  at` stack-trace lines.
  - **In-process**: `WebApplicationFactory<Program>` with `UseEnvironment("Production")` throws `InvalidOperationException` with the same reason. A spy `IRepository<AuthStoreVersion>` registered through `ConfigureTestServices` is never called.
  - **Development**: `GET /healthz` → 200 `Healthy`.
  - **Development**: the host resolves no `TenantMigrationPlan`, `ITenantIndexManifest`, `TenantRegistry`, `TenantAdmission` or `TenantProvisioningCoordinator`, no hosted service named `TenantWorkService`, and the copied `migrations.lock` is empty.
  - **Development**: `ATLAS_DATA__PROVIDER=Sql` fails startup.
  - **Development**: a stored marker of `2` fails startup.

### Implementation for User Story 1

- [ ] T016 [US1] Create `SRC/Program.cs` with `EnvironmentGuard.Check(IHostEnvironment)` as the **first** statement after `CreateBuilder`. Outside Development, the top-level path writes the one-line reason from contracts/configuration.md → Startup order step 1 to stderr and returns exit code 2, with no stack trace. The guard method itself throws `InvalidOperationException` with the same text so in-process tests can observe it (research R-9). Add `public partial class Program;`.
- [ ] T017 [US1] In `SRC/Program.cs`, add data registration and startup checks:
  - `builder.Services.AddAtlasPlatformData(builder.Configuration, typeof(MembershipDoc))` (R-210-1, research R-6).
  - Reject any provider other than `Memory`/`Mongo`.
  - On Mongo, `await MongoDatabaseRegistry.InitializeAsync([], …)` before anything else touches storage.
  - Then `AuthStoreVersion.CheckAsync` in a scope.
  - Register `TimeProvider.System` and scoped `UserStore`.

  Depends on T016.

- [ ] T018 [US1] In `SRC/Program.cs`, configure Kestrel to listen only on `127.0.0.1:5001` with `HttpProtocols.Http1`, add `AddHealthChecks()` with no dependency checks and `MapHealthChecks("/healthz")`, and end with `app.Run()` (research R-9). Depends on T017.

**Checkpoint**: US1 passes on Memory. The host is the MVP shell.

---

## Phase 4: User Story 2 - Credentials: Argon2id and lockout (Priority: P1)

**Goal**: Password hashing with Argon2id m = 64 MiB, t = 3, p = 4 and constant-time verification, plus a bounded lockout table and the development seed (R-210-2, R-210-3, R-210-10).

**Independent Test**: `PasswordTests`, `LockoutTests` and the seed cases in `StartupTests` pass (quickstart Scenario 2, Lockout row; Scenario 4).

### Tests for User Story 2 ⚠️

- [ ] T019 [P] [US2] Write `TST/PasswordTests.cs`. Cases:
  - `Hash` stores parameters per `data-model.md` → `PasswordHash.MemoryKiB`, `PasswordHash.Iterations` and `PasswordHash.Parallelism`, with a 16-byte salt and a 32-byte digest;
  - two hashes of the same password have different salts;
  - `VerifyAsync` is `Ok` for the right password and `Rejected` for a wrong, empty or 1 025-character one;
  - a `null` hash is verified against the dummy and returns `Rejected`;
  - a hash stored with other parameters still verifies using its own stored parameters;
  - `Passwords` calls `CryptographicOperations.FixedTimeEquals`. Assert this through a seam (an injected comparer delegate defaulting to `FixedTimeEquals`), not through timing;
  - more than 2 concurrent verifications queue, and a wait longer than 5 s returns `Unavailable`. Use a test hook on `HashLimiter` to hold slots.

  Keep the number of real hashes at 8 or fewer (research R-11).

- [ ] T020 [P] [US2] Write `TST/LockoutTests.cs` with `FakeTimeProvider`. Cases:
  - 4 failures are not locked; the 5th failure locks both the email and the IP;
  - the email lock is case-insensitive;
  - the lock lifts at +5 min, and is still held at +4:59;
  - a failure while locked restarts the window;
  - success clears the email counter and leaves the IP counter;
  - after 10 000 distinct keys, one more failure evicts the oldest-updated key and the table count stays at 10 000;
  - `CredentialCheck.CheckAsync` returns `Locked` **without** calling the hasher (spy), `Rejected` for an unknown email after a dummy verification, `Rejected` for a wrong password with the failure recorded, and `Ok` with the account for a correct password;
  - `UserStore` `Unavailable` → `Unavailable`, with no failure recorded.

### Implementation for User Story 2

- [ ] T021 [US2] Implement `Passwords` and `HashLimiter` in `SRC/Passwords.cs` per research R-2.
  - `Hash` produces values meeting `data-model.md` → `PasswordHash.Salt`, `PasswordHash.Digest`, `PasswordHash.MemoryKiB`, `PasswordHash.Iterations` and `PasswordHash.Parallelism`.
  - `VerifyAsync` derives with the stored parameters inside `HashLimiter` (`SemaphoreSlim(2)`, 5 s wait) and compares with `FixedTimeEquals`.
  - Password bytes are zeroed in `finally`.
  - The precomputed `Dummy` hash is created at construction.
  - `MaxLength = 1024`.
- [ ] T022 [US2] Implement `LoginThrottle` in `SRC/Passwords.cs` per `data-model.md` → LockoutCounter (key, `Failures`, `ExpiresAt`, order node), with its state transitions and table rules (capacity 10 000, evict the oldest-updated key). Use one lock and an injected `TimeProvider`. Depends on T021 (same file).
- [ ] T023 [US2] Implement `CredentialCheck.CheckAsync(email, password, sourceIp)` in `SRC/Passwords.cs` with the order from research R-3: lock check → `UserStore.FindByEmailAsync` → `VerifyAsync` (dummy if absent) → `Failure`/`Success`. It returns `AuthResult<Account>` and never reveals which step rejected. Depends on T022.
- [ ] T024 [US2] Register `Passwords` (singleton, eagerly resolved at startup so the dummy hash is built before listening), `LoginThrottle` (singleton) and `CredentialCheck` (scoped) in `SRC/Program.cs`. Depends on T018 and T023.
- [ ] T025 [US2] Add seed cases to `TST/StartupTests.cs`:
  - with `DevSeed__Password` set to a 16-character runtime value, `demo@example.test` exists and verifies, and its `MembershipDoc` has `atlas-demo` (admin) and `atlas-sandbox` (member);
  - a second host start on the same Memory store succeeds;
  - an 11-character value fails startup and the exception message does not contain the value;
  - with no variable, no account exists.

  Depends on T015.

- [ ] T026 [US2] Implement the development seed in `SRC/Program.cs` per research R-12.
  - It runs only when `IsDevelopment()` **and** `DevSeed:Password` is set; check the environment again inside the seed.
  - Accept a password length of 12–1 024 characters. Otherwise fail with `"DevSeed:Password must be between 12 and 1024 characters."`.
  - Insert `Account("atlas-dev-demo", "demo@example.test", "Atlas Demo", Passwords.Hash(...))` and the `MembershipDoc`.
  - Accept `DuplicateKey` only if a re-read is `Ok`. Fail startup on any other status.
  - Write no tenant-registry rows (R-210-10).

  Depends on T024 and T025.

**Checkpoint**: Credentials and the seed work on Memory.

---

## Phase 5: User Story 3 - Device binding and proofs (Priority: P1)

**Goal**: Identify devices by the RFC 7638 `jkt` of a public P-256 JWK, verify proofs (signature, key match, freshness, replay), and register and revoke devices (R-210-4, D-210-1).

**Independent Test**: `DeviceProofTests` and `DeviceStoreTests` (Memory and Mongo) pass (quickstart Scenario 2, Proof replay row).

### Tests for User Story 3 ⚠️

- [ ] T027 [P] [US3] Write `TST/DeviceProofTests.cs` (pure, `FakeTimeProvider`). Cases:
  - `jkt` equals the RFC 7638 thumbprint computed independently from canonical JSON;
  - a valid proof yields `VerifiedDevice` with `ExpiresAt = iat + 31 s`;
  - each of these is `Rejected`: `typ` ≠ `dpop+jwt`; `alg` ≠ `ES256` (including `none` and `HS256`); a `crit` or `b64` header; an embedded `jwk` different from the supplied JWK (key mismatch); a supplied JWK with `d`; a supplied JWK that is not P-256; a non-canonical or short coordinate; a tampered payload (bad signature); a 63-byte signature; `iat` at −31 s or +31 s; `htm`/`htu` not equal to the `ProofTarget`; `htu` with a query or fragment; an empty `jti` or one longer than 128 characters; a JWK over 1 024 or a proof over 4 096 characters; malformed base64 or JSON.
- [ ] T028 [P] [US3] Write `TST/DeviceStoreTests.cs` as an abstract suite with `Memory` and `Mongo` subclasses (as in T014). Cases:
  - first `AcceptAsync` registers the device;
  - the same `jti` again is `Rejected` (replay);
  - a new `jti` is accepted and updates `LastSeenAt`;
  - an expired replay entry is pruned and its `jti` is accepted after `ExpiresAt`;
  - `RevokeAsync` makes `IsActiveAsync` false and later `AcceptAsync` calls `Rejected`;
  - a revoked device never becomes active again;
  - `ListAsync` returns only that user's devices;
  - a concurrent replay-reservation conflict is `Rejected`;
  - a repository returning `Unavailable` gives `Unavailable` (use a failing repository decorator).

### Implementation for User Story 3

- [ ] T029 [US3] Implement `DeviceKey.TryParse` and `DeviceProofs.Verify(jwk, proof, ProofTarget)` in `SRC/Devices.cs`, enforcing `data-model.md` → `DeviceKey.Kty`, `DeviceKey.Crv`, `DeviceKey.X`, `DeviceKey.Y`, `DeviceKey.d` and `DeviceKey.Jkt`, and every row of `data-model.md` → DeviceProof (header `typ`, `alg`, `jwk`, signature, `jti`, `iat`, `htm`/`htu`, size limits). Catch only parse and crypto exception types and return `Rejected`.
- [ ] T030 [US3] Implement the `DeviceDoc` and `DeviceProofDoc` entities and `DeviceStore` in `SRC/Devices.cs`.
  - `DeviceDoc` has `data-model.md` → `DeviceDoc.Id`, `DeviceDoc.UserId` and `DeviceDoc.Registration.*`.
  - `DeviceProofDoc` has `data-model.md` → `DeviceProofDoc.Id`, `DeviceProofDoc.Entries[]` and `DeviceProofDoc.ExpiresAt` (`[DueIndex]`).
  - `DeviceStore` follows contracts/domain-api.md → Devices.cs: reserve the replay entry first with optimistic concurrency, then insert or replace the device, and map statuses through `AuthStatusMap`.

  Depends on T029 (same file).

- [ ] T031 [US3] Register `DeviceProofs` (singleton) and `DeviceStore` (scoped) in `SRC/Program.cs`. Depends on T018.

**Checkpoint**: Devices work on Memory and Mongo.

---

## Phase 6: User Story 4 - Refresh-token families (Priority: P1)

**Goal**: Refresh tokens belong to a family with a fixed seven-day absolute expiry. Rotation is one-use, and reusing a rotated token revokes the whole family (R-210-5, D-210-2).

**Independent Test**: `RefreshTokenTests` (Memory and Mongo) passes (quickstart Scenario 2, rows Family rotation, Reuse revocation and Absolute expiry).

### Tests for User Story 4 ⚠️

- [ ] T032 [US4] Write `TST/RefreshTokenTests.cs` as an abstract suite with `Memory` and `Mongo` subclasses and `FakeTimeProvider`. Cases:
  - `IssueAsync` returns a 43-character token, and the stored family has `ExpiresAt = issue + 7 d`;
  - `RotateAsync` returns a new token with the same family id; the old token is then `Rejected`, and that **revokes** the family, so the new token is also `Rejected` (reuse);
  - after rotations at day 1, 3 and 6.9, the token is `Rejected` at day 7 + 1 s (absolute expiry), and `ExpiresAt` never changed;
  - a rotate with a different `deviceJkt` is `Rejected`;
  - a rotate after the bound device is revoked is `Rejected` and marks `RevokedReason = DeviceRevoked`;
  - two concurrent rotations of the same token give one `Ok` and one `Conflict`, and the family stays `Active` (a conflict is not reuse);
  - `RevokeAsync` (logout) is idempotent, and unknown or malformed tokens return `Ok`;
  - `RevokeDeviceAsync` revokes every family bound to that device and no others;
  - wrong-length, non-canonical base64url and unknown tokens are `Rejected` without a repository read (spy);
  - a store-version marker change makes rotation `Unavailable` and leaves the family unchanged (fence);
  - the stored document contains only hashes, never the raw token.

### Implementation for User Story 4

- [ ] T033 [US4] Implement the `RefreshSession` record and the `RefreshFamilyDoc` entity `[Entity("refresh_families", Scope.Platform)]` in `SRC/RefreshTokens.cs`, with `data-model.md` → `RefreshFamilyDoc.Id`, `RefreshFamilyDoc.Session.UserId`, `RefreshFamilyDoc.Session.DeviceJkt`, `RefreshFamilyDoc.Session.IssuedAt`, `RefreshFamilyDoc.ExpiresAt` (`[DueIndex]`, set once), `RefreshFamilyDoc.ActiveHash`, `RefreshFamilyDoc.UsedHashes[]`, `RefreshFamilyDoc.State` and `RefreshFamilyDoc.RevokedReason`.
- [ ] T034 [US4] Implement `RefreshTokenStore` in `SRC/RefreshTokens.cs` per research R-5 and the RefreshFamilyDoc state transitions in data-model.md.
  - `IssueAsync`, `RotateAsync`, `ReadAsync`, `RevokeAsync` and `RevokeDeviceAsync` per contracts/domain-api.md → RefreshTokens.cs.
  - Compare hashes with `FixedTimeEquals`.
  - Rotation and revocation go through `AuthFence` (T011).
  - Reuse revocation retries on `ConcurrencyConflict` until the family is `Revoked` or gone.
  - Do not port the `Processing`/`RevokePending` claim, the logout intents or the recovery workers.

  Depends on T033.

- [ ] T035 [US4] Call `RefreshTokenStore.RevokeDeviceAsync` from `DeviceStore.RevokeAsync` in `SRC/Devices.cs`. A failure of either call returns `Unavailable`. Register `RefreshTokenStore` (scoped) in `SRC/Program.cs`. Depends on T030 and T034.

**Checkpoint**: Families work on Memory and Mongo.

---

## Phase 7: User Story 5 - Access tokens and signing keys (Priority: P2)

**Goal**: RS256 RSA-3072 access tokens valid for ten minutes, each with exactly one audience and `cnf.jkt`. Current and previous keys, with a JWKS that publishes both until retirement. No private key is ever committed (R-210-6, R-210-7, D-210-3).

**Independent Test**: `AccessTokenTests` and `SigningKeyTests` pass (quickstart Scenario 2, rows Access token and Key rotation and JWKS).

### Tests for User Story 5 ⚠️

- [ ] T036 [P] [US5] Write `TST/AccessTokenTests.cs` with `FakeTimeProvider`. Cases:
  - the issued token has exactly the claims in contracts/access-token.md, with `exp − iat = 600` and `aud` a single string;
  - an audience outside `auth-service`/`atlas-feature-flag-service` throws;
  - `ValidateAsync(token, "auth-service")` is `Ok` for an `auth-service` token and `Rejected` for an `atlas-feature-flag-service` token, and the reverse holds;
  - a token is `Rejected` when hand-built with two audiences, an `alg` of `none` or `HS256`, an unknown `kid`, the wrong `iss`, or a missing `cnf.jkt`, `sub` or `tenantId`;
  - a token is `Rejected` at `exp` exactly (zero skew) and `Ok` at `exp − 1 s`.
- [ ] T037 [P] [US5] Write `TST/SigningKeyTests.cs` using `TestKeys` and `FakeTimeProvider`. Cases:
  - with no configuration, a 3072-bit key is generated;
  - an RSA-2048 PEM fails;
  - a public-only current PEM fails;
  - `PreviousPemPath` without `PreviousUntil`, and the reverse, each fail;
  - `PreviousUntil` at startup + 10 min + 1 s fails, and at exactly + 10 min it succeeds;
  - before retirement the JWKS has 2 keys with distinct `kid`s and only the fields `kty`, `kid`, `use`, `alg`, `n` and `e` (no `d`, `p` or `q`); after retirement it has 1;
  - a token signed by the previous key validates before retirement and is `Rejected` after;
  - a past `PreviousUntil` drops the previous key;
  - the repository-wide `.gitignore` rules in `AS/.gitignore` cover `*.pem` and `.keys/`. Assert this by reading the file.

### Implementation for User Story 5

- [ ] T038 [US5] Implement `IKeyProvider` and `DevelopmentKeyProvider` in `SRC/SigningKeys.cs` per research R-10 and `data-model.md` → `SigningKey.Kid`, `SigningKey.Rsa`, `KeySet.Current`, `KeySet.Previous` and `KeySet.PreviousUntil`, including the JWKS rule. Signing is serialised with a lock. Configuration keys and refusals follow contracts/configuration.md.
- [ ] T039 [US5] Implement `AccessTokens.Issue`, `ValidateAsync` and `Jwks` in `SRC/SigningKeys.cs` per contracts/access-token.md. Validation uses `TryAllIssuerSigningKeys = false`, `ValidAlgorithms = [RS256]`, zero `ClockSkew`, and an audience validator requiring exactly `[expectedAudience]`. Depends on T038.
- [ ] T040 [US5] Register `IKeyProvider` (singleton, resolved eagerly at startup so a bad key configuration fails before listening) and `AccessTokens` in `SRC/Program.cs`. Depends on T018 and T039.

**Checkpoint**: Tokens and keys work.

---

## Phase 8: User Story 6 - Memberships (Priority: P2)

**Goal**: Memberships are read fresh on every request. A list larger than 100 fails with `ResourceExhausted` instead of being truncated, and unavailable data fails the whole read (R-210-8).

**Independent Test**: `MembershipTests` (Memory and Mongo) passes (quickstart Scenario 2, Membership limits row).

### Tests for User Story 6 ⚠️

- [ ] T041 [US6] Write `TST/MembershipTests.cs` as an abstract suite with `Memory` and `Mongo` subclasses. Cases:
  - no document → `Ok` with an empty list;
  - 100 entries → `Ok` with 100;
  - 101 entries → `ResourceExhausted` and no list;
  - a repository returning `Unavailable` (decorator) → `Unavailable`;
  - an entry with an empty `TenantId` → `Unavailable`;
  - after a replace adds an entry, the next `ListAsync` on the **same** `MembershipReader` instance sees it (no cache);
  - `FindAsync` returns the matching tenant or `NotFound`;
  - the serialised `MembershipDoc` equals the JSON literal in contracts/stored-documents.md.

### Implementation for User Story 6

- [ ] T042 [US6] Implement `MembershipReader` in `SRC/Memberships.cs` per research R-7 and `data-model.md` → `MembershipDoc.Id` and `MembershipDoc.Memberships[]`. Use `IRepository<MembershipDoc>.GetAsync` on every call with no field or static cache, map statuses through `AuthStatusMap`, and add `FindAsync`. Register it as scoped in `SRC/Program.cs`.

**Checkpoint**: All six stories pass on Memory and Mongo.

---

## Phase 9: Polish & Cross-Cutting Concerns

- [ ] T043 [P] Write `AS/README.md` covering:
  - the Development-only status (R-210-9);
  - the run command from the spec's Usage;
  - variables, by linking contracts/configuration.md content restated as a table (names only, no values);
  - signing-key rotation steps from contracts/access-token.md;
  - the Mongo-is-local-only warning (spec Risks);
  - the test command with `ATLAS_TEST_MONGO_URL` pointing at a disposable replica set.

  Include no secrets.

- [ ] T044 [P] Review every `SRC/*.cs` for G-2/G-3: no logging of passwords, tokens, proofs, PEM paths' contents or `DevSeed__Password`; every `DataStatus` outside `Ok`/`NotFound` maps to `Unavailable`; no `catch` swallows to a success. Record the review in the PR description, not in code.
- [ ] T045 Run quickstart.md Scenarios 1–4 on GitHub-hosted Actions, through the services CI job with the Mongo `rs0` service and `ATLAS_TEST_MONGO_URL` set: `dotnet restore --locked-mode`, `dotnet build Atlas.Services.slnx`, `dotnet test … --logger trx`, then `building-blocks/tools/assert-dotnet-no-skips.py`. Expect zero skips (AC-210-1, AC-210-2, AC-210-3). Depends on T008, all story phases and the workflows owner's job (O-4).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 → T002 → T003 → T004. T005–T007 can run in parallel after T001. T008 needs a hosted run.
- **Foundational (Phase 2)**: T009–T013 can run in parallel after Setup. T014 needs T011 and T012.
- **US1 (Phase 3)**: needs Phase 2. Every later story's `Program.cs` registration task depends on T018.
- **US2 (Phase 4)**: needs Phase 2 (T010 `Account`/`UserStore`). T025 and T026 need US1.
- **US3 (Phase 5)**: needs Phase 2.
- **US4 (Phase 6)**: needs Phase 2 (T011 fence). T035 needs US3 (T030).
- **US5 (Phase 7)**: needs Phase 2. It uses `RefreshSession` from T033 for `Issue`, so it starts after T033, or after a stub record if run in parallel.
- **US6 (Phase 8)**: needs Phase 2.
- **Polish (Phase 9)**: T043 and T044 after all stories. T045 last.

### Within Each User Story

- Tests are written first and must fail before implementation.
- Tasks that touch the same file run in order: `Passwords.cs` T021 → T022 → T023; `Devices.cs` T029 → T030 → T035; `SigningKeys.cs` T038 → T039; `Program.cs` T016 → T017 → T018 → (T024, T031, T035, T040, T042) → T026.

### Parallel Opportunities

- Setup: T005, T006 and T007.
- Foundational: T009, T010, T011, T012 and T013. `Stores.cs` is shared by T009 and T010, so coordinate them or do them in sequence.
- After Phase 2: US2, US3, US6 and the US5 tests can proceed at the same time. US4 can proceed up to T035.

---

## Parallel Example: User Story 3

```bash
Task: "Write DeviceProofTests in apps/atlas-services/auth-service/tests/Atlas.AuthService.Tests/DeviceProofTests.cs"
Task: "Write DeviceStoreTests in apps/atlas-services/auth-service/tests/Atlas.AuthService.Tests/DeviceStoreTests.cs"
```

## Parallel Example: Across stories (after Phase 2)

```bash
Task: "US2 T019 PasswordTests.cs"
Task: "US3 T027 DeviceProofTests.cs"
Task: "US5 T036 AccessTokenTests.cs"
Task: "US6 T041 MembershipTests.cs"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup. T008 needs a hosted run.
2. Phase 2 Foundational.
3. Phase 3 US1: the host refuses Production and serves `/healthz`.
4. **STOP and VALIDATE** on hosted Actions: `StartupTests` passes (AC-210-3).

### Incremental Delivery

1. US1: host and env guard (AC-210-1, AC-210-3).
2. US2: credentials, lockout and seed.
3. US3: devices and proofs.
4. US4: refresh families. AC-210-2's family, reuse and expiry rows pass.
5. US5: tokens and keys. AC-210-2's key-rotation and JWKS rows pass.
6. US6: memberships. AC-210-2 is complete.
7. Phase 9: README, review and the full hosted run (T045).

---

## Notes

- `[P]` tasks touch different files and do not depend on incomplete tasks.
- data-model.md holds the canonical field rules. Tasks cite `Entity.field` and state only additions: T019 caps the number of real hashes; T015 sets exit code 2 and requires no stack trace.
- Do not edit `spec.md`. It is a read-only symlink to the approved spec.
- Every execution step (restore, lock files, build, test) happens on GitHub-hosted Actions only.
