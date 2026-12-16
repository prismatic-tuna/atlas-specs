---
description: "Task list for the feature-flag-service evaluation RPC"
---

# Tasks: feature-flag-service evaluation RPC

**Input**: Design documents from `.specify/features/261-flag-evaluation-rpc/`. `spec.md` is a read-only symlink to the approved spec.

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`rpc.md`, `access-token.md`, `configuration.md`), quickstart.md

**Tests**: Included. The spec's Delivers lists "trust-boundary tests", and AC-261-1…6 are test-run checks (AC-261-6: Memory and Mongo, zero skips).

**User stories**: The spec has no user stories or priorities. The five stories below are derived from its Goals, Requirements (R-261-1…10) and Acceptance criteria.

- **P1**: US1 verified caller (Goal 1), US2 signed identity only, US3 live membership and admission (Goal 2). Together they are the trust boundary; US1 is the MVP.
- **P2**: US4 results (Goal 3, R-261-7/8), US5 safe startup and operations (R-261-9/10).

**Execution rule (G-1, repository instructions)**: Every restore, build and test in this list runs on **GitHub-hosted Actions runners only**. Never use agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Open items carried from plan.md** (none blocks writing code):

- **O-1**: Mesh rules for gateway → flags and flags → `GetJwks` do not exist yet; blocks routing traffic, not this work.
- **O-2**: `/healthz` is HTTP/2-only on port 8080.
- **O-3**: The Mongo role is a deployment grant; documented in T036.
- **O-4**: Roles compared as ordinal sets.
- **O-5**: Lock files come from a hosted run. Blocks T038.
- **O-6**: Unreadable registry reports `TENANT_NOT_ADMITTED`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US5)
- `FFS/` means `apps/atlas-services/feature-flag-service/`, `SRC/` means `FFS/src/` and `TST/` means `FFS/tests/`. All paths are relative to the repository root.

## Path Conventions

The existing service project `SRC/Atlas.FeatureFlagService.csproj` (with `FlagEngine.cs`, `FlagDefaults.cs`) and test project `TST/Atlas.FeatureFlagService.Tests.csproj` are extended, laid out as in plan.md → Project Structure. Protos are consumed from `apps/atlas-services/proto/` and never edited.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project references and code generation (research R-1, G-7).

- [ ] T001 Confirm that `SRC/Atlas.FeatureFlagService.csproj`, `SRC/FlagEngine.cs` (`FlagEngine.EvaluateAsync`, `FlagEngine.GetRevisionAsync`, `FlagSnapshotCache`) and `TST/Atlas.FeatureFlagService.Tests.csproj` exist as the spec's Assumes states. If any is missing, stop and report; do not create the engine here.
- [ ] T002 Edit `SRC/Atlas.FeatureFlagService.csproj`:
  - Exact-pinned `PackageReference`s: `Grpc.AspNetCore` 2.76.0 and `Microsoft.IdentityModel.JsonWebTokens` 8.23.x.
  - `<Protobuf Include="../../proto/atlas/featureflag/v1/featureflag.proto" GrpcServices="Server" />` and `<Protobuf Include="../../proto/atlas/auth/v1/auth.proto" GrpcServices="Client" />` (research R-1).
  - `ProjectReference`s to `../../building-blocks/Atlas.Auth.Contracts` and `../../building-blocks/Atlas.TenantSettings.Contracts` if not already present.
  - `InternalsVisibleTo Atlas.FeatureFlagService.Tests` if not already present.
- [ ] T003 Edit `TST/Atlas.FeatureFlagService.Tests.csproj`: exact-pinned `Microsoft.AspNetCore.TestHost` 10.0.x, `Grpc.Net.Client` (version matched to Grpc.AspNetCore 2.76.0) and `Microsoft.Extensions.TimeProvider.Testing` 10.0.x; `ProjectReference` to `../../building-blocks/Atlas.Data.Contracts.Tests/Atlas.Data.Contracts.Tests.csproj` for `ProviderFact`/`RequiresProviderEnvironment` (research R-12). Depends on T002.
- [ ] T004 Regenerate `SRC/packages.lock.json` and `TST/packages.lock.json` on a GitHub-hosted Actions run and commit them. Never on agent compute (G-1, G-7, O-5). Depends on T002 and T003.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The host, the call pipeline skeleton and the shared test fixtures. Every story builds on these.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T005 Create `SRC/Program.cs` per research R-2: `public static class Program` with `Main` and `internal static WebApplication CreateApp(WebApplicationBuilder builder)`.
  - `AddGrpc()`; `AddTenantSettingsReader(builder.Configuration, typeof(MembershipDoc))` (research R-10); scoped `VerifiedTenant` registered as `ITenantContext`; `TryAddSingleton(TimeProvider.System)`; the engine registrations the existing engine needs (`FlagDefaults.BuiltIn`, `FlagSnapshotCache`, scoped `FlagEngine`).
  - `AddGrpcClient<AuthService.AuthServiceClient>` with the address from `data-model.md` → `AuthServiceOptions.Address`, validated at startup (contracts/configuration.md → Startup refusals step 4); no proxy, no redirects.
  - `MapGrpcService<FlagEvaluation>()`.
  - Do **not** add a Development-only guard (research R-9) and do not register `TenantConfigRead` or writer services.
- [ ] T006 In `SRC/Program.cs`, add `VerifiedTenant : ITenantContext` per `data-model.md` → `VerifiedTenant.TenantId` (bind once with `Interlocked.CompareExchange`; a different second value fails). Depends on T005.
- [ ] T007 Create `SRC/FlagEvaluation.cs`: `FlagEvaluation : FeatureFlagService.FeatureFlagServiceBase` with `Evaluate`, `GetRevision` and a private `AuthorizeAsync` that runs the steps of contracts/rpc.md → Check order in sequence and returns the first failure status. Steps 4–7 start as `TODO` stubs returning `UNSPECIFIED` so each story fills in its step. Unexpected exceptions become `RpcException(StatusCode.Internal, "Flag evaluation failed.")` with no detail (research R-3). Depends on T005.
- [ ] T008 Create `SRC/AccessTokens.cs` with `internal sealed record Identity(string TenantId, string UserId, string[] Roles)` per `data-model.md` → `Identity.TenantId`, `Identity.UserId`, `Identity.Roles`, and an `AccessTokens` class whose `VerifyAsync(ServerCallContext)` returns `(EvaluationStatus, Identity?)`; body filled by US1.
- [ ] T009 [P] Create `TST/Fixtures/TestTokens.cs`: runtime RSA-3072 key pairs with `kid`s, a JWKS builder (with per-key overrides for `kty`, `use`, `alg`, `kid`), and a token builder whose every header and claim (`alg`, `kid`, `iss`, `aud` as string or array, `iat`, `nbf`, `exp`, `sub`, `tenantId`, `roles`) can be set, removed or signed with a different key. No committed key material (G-2).
- [ ] T010 [P] Create `TST/Fixtures/FakeAuthService.cs`: a subclass of `AuthService.AuthServiceClient` overriding `GetJwksAsync` that returns a configured JWKS, throws a configured `RpcException`, records each call's `CallOptions.Deadline` and counts calls.
- [ ] T011 Create `TST/Fixtures/FlagHost.cs`: builds `Program.CreateApp` with `UseTestServer()`, environment `Test`, the shared plan id in `ATLAS_DATA__TenantActivationPlan`, `FeatureFlags__AuthServiceAddress=http://127.0.0.1:1`, the `FakeAuthService` replacing the client, and Memory or Mongo (`ATLAS_TEST_MONGO_URL`, database `flags_test_<guid>`, dropped on dispose; never fall back to another variable). Seeds the activation authority, one tenant registration, one membership document and a valid `feature_flags/snapshot`. Exposes a gRPC client over `server.CreateHandler()`, metadata helpers and repository spies (membership read count, admission call count). Depends on T005, T009 and T010.

**Checkpoint**: The host starts in tests and every call returns a status. US1–US5 can proceed; US2 and US3 need US1's `Identity` to be produced for their positive paths.

---

## Phase 3: User Story 1 - Only callers with a valid flags token get past the door (Priority: P1) 🎯 MVP

**Goal**: The header, key-set and token checks with their exact statuses (R-261-1, R-261-2, R-261-3, D-261-1, AC-261-1, AC-261-4).

**Independent Test**: `AccessTokenTests` passes (quickstart Scenario 2).

### Tests for User Story 1 ⚠️

> Write these tests FIRST and make sure they FAIL before implementing.

- [ ] T012 [P] [US1] Write `TST/AccessTokenTests.cs` covering every row of quickstart Scenario 2:
  - header cases → `INVALID_TOKEN` with fake call count 0;
  - `auth-service` audience and two audiences → `WRONG_AUDIENCE`; forged signature + wrong audience → `INVALID_TOKEN`;
  - expired → `EXPIRED_TOKEN`; forged + expired → `INVALID_TOKEN`;
  - 601 s lifetime, future `iat`, missing `iat`, wrong `iss`, `HS256`, unknown `kid`, 129-char `sub`, empty `sub`, invalid `tenantId`, `roles` not an array, `roles` with `""` or `" "` → `INVALID_TOKEN`; 600 s lifetime and 128-char `sub` → accepted;
  - AuthService `Unavailable`, `DeadlineExceeded`, `Internal` → `TRANSPORT_UNAVAILABLE` and never `OK` (AC-261-4); captured deadline is at most 2 s after the call;
  - JWKS with only `use = enc`, only `alg = RS384`, only EC keys, missing `use`, unparseable JSON → `DEPENDENCY_UNAVAILABLE`;
  - a key rotated in the fake between two calls is used on the second call, and the call count is 2 (D-261-1).

  Run each case against both `Evaluate` and `GetRevision` (`[Theory]`).

### Implementation for User Story 1

- [ ] T013 [US1] In `SRC/AccessTokens.cs`, implement header parsing per contracts/access-token.md → Header, satisfying `data-model.md` → `AuthorizationHeader.Values`, `AuthorizationHeader.Scheme` and `AuthorizationHeader.Token`. Return `INVALID_TOKEN` before any AuthService call. Depends on T008.
- [ ] T014 [US1] In `SRC/AccessTokens.cs`, implement the per-call key fetch per research R-5: `GetJwksAsync` with `deadline = UtcNow + 2 s` and the call's cancellation token, no retry; filter per `data-model.md` → `SigningKey.Kty`, `SigningKey.Use`, `SigningKey.Alg`, `SigningKey.Kid`, `SigningKey.N`, `SigningKey.E`; `RpcException` → `TRANSPORT_UNAVAILABLE`; parse failure or empty set → `DEPENDENCY_UNAVAILABLE`. Depends on T013.
- [ ] T015 [US1] In `SRC/AccessTokens.cs`, implement validation per research R-4 and contracts/access-token.md → Token, enforcing `data-model.md` → `AccessTokenClaims.alg`, `AccessTokenClaims.kid`, `AccessTokenClaims.iss`, `AccessTokenClaims.aud`, `AccessTokenClaims.exp`, `AccessTokenClaims.nbf`, `AccessTokenClaims.iat`, `AccessTokenClaims.lifetime`, `AccessTokenClaims.sub`, `AccessTokenClaims.tenantId`, `AccessTokenClaims.roles`. Report `WRONG_AUDIENCE`/`EXPIRED_TOKEN` only after a signature-only pass succeeded with the same keys; everything else `INVALID_TOKEN`. Return the `Identity`. Depends on T014.
- [ ] T016 [US1] Wire step 1–3 in `SRC/FlagEvaluation.cs` `AuthorizeAsync` to `AccessTokens.VerifyAsync`, and register `AccessTokens` as a singleton in `SRC/Program.cs`. Depends on T007 and T015.

**Checkpoint**: Only correctly signed flags tokens reach step 4.

---

## Phase 4: User Story 2 - Tenant and user come only from the signed token (Priority: P1)

**Goal**: Caller-supplied selectors must match the signed identity, and caller roles are refused (R-261-4, AC-261-2).

**Independent Test**: `IdentityTests` passes (quickstart Scenario 3).

### Tests for User Story 2 ⚠️

- [ ] T017 [P] [US2] Write `TST/IdentityTests.cs` (both RPCs): other-tenant `tenant_id`; other `x-tenant-id`; other `x-user-id`; two `x-tenant-id` values; two `x-user-id` values; `x-roles` equal to the token roles; empty `x-roles` → `IDENTITY_MISMATCH`, and the membership read count stays 0. Matching `tenant_id`, matching headers and no headers proceed past step 4.

### Implementation for User Story 2

- [ ] T018 [US2] Implement step 4 in `SRC/FlagEvaluation.cs` per contracts/rpc.md → Required metadata and `data-model.md` → `CallerSelectors.RequestTenantId`, `CallerSelectors.HeaderTenantId`, `CallerSelectors.HeaderUserId`, `CallerSelectors.HeaderRoles` (ordinal comparison; at most one value per header). Depends on T016.

**Checkpoint**: No request value can widen the signed identity.

---

## Phase 5: User Story 3 - Current membership and admission are checked on every call (Priority: P1)

**Goal**: Live membership with exact roles, then admission, before any tenant data (R-261-5, R-261-6, D-261-2, AC-261-3).

**Independent Test**: `MembershipAdmissionTests` passes on Memory and Mongo (quickstart Scenario 4).

### Tests for User Story 3 ⚠️

- [ ] T019 [P] [US3] Write `TST/MembershipAdmissionTests.cs` as an abstract suite with `Memory` (`[Fact]`) and `Mongo` (`[ProviderFact]` + `[RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")]`) subclasses, covering every row of quickstart Scenario 4 with a still-valid token minted before the stored change. Also: roles in a different order still pass (O-4); a `null` entry in `Memberships` → `DEPENDENCY_UNAVAILABLE`; on every denied or unavailable membership the admission spy is never called and no tenant-scoped repository is resolved; a registry row whose version differs from the admission's → `TENANT_NOT_ADMITTED`.

### Implementation for User Story 3

- [ ] T020 [US3] Implement step 5 in `SRC/FlagEvaluation.cs` per research R-6, enforcing `data-model.md` → `MembershipDoc.Id`, `MembershipDoc.Memberships`, `MembershipDoc.Memberships[].TenantId`, `MembershipDoc.Memberships[].Roles` with one uncached `GetAsync(Identity.UserId)` per call. Depends on T018.
- [ ] T021 [US3] Implement step 6 in `SRC/FlagEvaluation.cs` per research R-7: bind `VerifiedTenant` (`data-model.md` → `VerifiedTenant.TenantId`) only after T020's check passes, call `TenantAdmission.AdmitDetailedAsync`, then read the registry row and check `data-model.md` → `TenantRegistration.Id` and `TenantRegistration.version`. Every failure → `TENANT_NOT_ADMITTED`; log the not-admitted vs registry-unavailable distinction without identifiers (O-6). Depends on T020.

**Checkpoint**: A removed or changed membership denies a still-valid token; tenant data is unreachable before membership passes.

---

## Phase 6: User Story 4 - Evaluate and GetRevision return clear, minimal results (Priority: P2)

**Goal**: `OK` with client-visible values and both revisions, `EVALUATION_UNAVAILABLE` with defaults only, and `GetRevision` with only the cache revision (R-261-7, R-261-8).

**Independent Test**: `EvaluationResultTests` passes on Memory and Mongo (quickstart Scenario 5).

### Tests for User Story 4 ⚠️

- [ ] T022 [P] [US4] Write `TST/EvaluationResultTests.cs` as an abstract Memory/Mongo suite:
  - valid snapshot with one client-visible and one private flag → `OK`, only the visible key, non-empty `revision` and `cache_revision`;
  - missing snapshot, invalid snapshot, invalid tenant `flags` override → `EVALUATION_UNAVAILABLE`, flags equal to `FlagDefaults.BuiltIn` public defaults, empty `revision` and `cache_revision`;
  - `GetRevision` → `OK` with `cache_revision` equal to `Evaluate`'s and no other data; it changes after the tenant `flags` settings document is replaced;
  - every failure status from US1–US3 returns empty flags and revisions (sampled: `INVALID_TOKEN`, `MEMBERSHIP_DENIED`, `TENANT_NOT_ADMITTED`).

### Implementation for User Story 4

- [ ] T023 [US4] Implement step 7 for `Evaluate` in `SRC/FlagEvaluation.cs`: call `FlagEngine.EvaluateAsync(identity.TenantId, identity.UserId, registration, ct)` and return its response, then enforce `data-model.md` → `EvaluationOutcome` (`flags`/`revision`/`cache_revision` per status; never `UNSPECIFIED`). Failure statuses from steps 1–6 return a response with only `status` set. Depends on T021.
- [ ] T024 [US4] Implement step 7 for `GetRevision` in `SRC/FlagEvaluation.cs`: `FlagEngine.GetRevisionAsync(registration, ct)`, returning only `status` and `cache_revision` per `data-model.md` → `EvaluationOutcome`. Depends on T023.

**Checkpoint**: Both RPCs complete end to end.

---

## Phase 7: User Story 5 - The service starts only in a safe shape and leaks nothing (Priority: P2)

**Goal**: Plan check, read-only data access, port 8080 with `/healthz`, and clean logs (R-261-9, R-261-10, AC-261-5).

**Independent Test**: `StartupTests` and `LoggingTests` pass (quickstart Scenario 6).

### Tests for User Story 5 ⚠️

- [ ] T025 [P] [US5] Write `TST/StartupTests.cs`:
  - plan unset, plan ≠ shared policy plan → building/starting the app fails with the contracts/configuration.md messages, which contain no setting values (AC-261-5);
  - stored `tenant_activation_authority/current` plan ≠ configured, and authority unreadable → `StartAsync` fails;
  - `FeatureFlags__AuthServiceAddress` unset in `Production` and set to `ftp://x`, `http://host/path`, `http://user@host` → startup fails; unset in `Development` → default used;
  - the container resolves `TenantAdmission` but no `TenantProvisioningCoordinator`, no `ITenantIndexManifest` and no tenant-work hosted service; `DataRegistration` is read-only (R-261-9);
  - with real Kestrel (no `UseTestServer`), the app listens on port 8080 and `GET /healthz` over HTTP/2 (`RequestVersionExact`) returns `200 Healthy`; a `Kestrel:Endpoints` setting does not move the port (R-261-10).
- [ ] T026 [P] [US5] Write `TST/LoggingTests.cs`: with an in-memory `ILoggerProvider` at `Trace`, run one `OK` call, one `MEMBERSHIP_DENIED` call, one `TRANSPORT_UNAVAILABLE` call and one `EVALUATION_UNAVAILABLE` call; assert the captured text contains none of the token, its payload segment, the user id, tenant id, any role, any flag key or variant (R-261-10, research R-11).

### Implementation for User Story 5

- [ ] T027 [US5] In `SRC/Program.cs`, add the activation-plan guard per research R-10 and contracts/configuration.md → Startup refusals steps 1–2, before `Build()`; keep the shared `VerifyPolicy` for step 3. Depends on T005.
- [ ] T028 [US5] In `SRC/Program.cs`, configure Kestrel: clear configured endpoints, `ListenAnyIP(8080, o => o.Protocols = HttpProtocols.Http2)`; `AddHealthChecks()` with no checks and `MapHealthChecks("/healthz")` (research R-8). Depends on T027.
- [ ] T029 [US5] In `SRC/AccessTokens.cs` and `SRC/FlagEvaluation.cs`, replace any remaining log calls with `LoggerMessage`-generated methods carrying fixed `EventId`s and only the `EvaluationStatus`, at the levels in contracts/configuration.md → Logging. Depends on T016, T021 and T023.

**Checkpoint**: All five stories pass on Memory.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T030 [P] Add a test in `TST/EvaluationResultTests.cs` that a caller-cancelled call returns gRPC `CANCELLED` and an engine exception returns `INTERNAL` with the fixed message and no exception text (research R-3).
- [ ] T031 [P] Add a test in `TST/MembershipAdmissionTests.cs` that two concurrent calls for different users on the same host never share a `VerifiedTenant` (scoped per call).
- [ ] T032 Remove the obsolete Development-only refusal test, if present, from `TST/` and confirm no test depends on port 5002 (plan Port map).
- [ ] T033 Review `SRC/AccessTokens.cs`, `SRC/FlagEvaluation.cs` and `SRC/Program.cs` against G-2 and G-3: no token or identity in exception messages, every non-`Ok` data status maps to a non-`OK` evaluation status, no code path returns `OK` after a failed step.
- [ ] T034 [P] Verify by test or code search that `SRC/` contains no repository write call (`InsertAsync`, `ReplaceAsync`, `DeleteAsync`, `IUnitOfWork`) (R-261-9).
- [ ] T035 Confirm that `MembershipAdmissionTests` and `EvaluationResultTests` have matching `Memory` and `Mongo` test names, so the zero-skip guard detects a missing Mongo run (AC-261-6).
- [ ] T036 [P] Add an "Evaluation RPC" section to `FFS/README.md`: run command, settings (link contracts), the h2c-only `/healthz` (O-2), the required Mongo role table (O-3), the mesh prerequisites (O-1), the status table and "flags are not authorisation decisions". No secrets.
- [ ] T037 Walk through quickstart.md Scenarios 1–6 and fix any drift between tests and contracts/.
- [ ] T038 On the GitHub-hosted services job: `dotnet restore --locked-mode`, `dotnet test` with `ATLAS_TEST_MONGO_URL`, then `assert-dotnet-no-skips.py` (AC-261-1…6). Depends on T004 and all earlier tasks.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 first; T002 → T003 → T004 (T004 is hosted-only and blocks only T038).
- **Foundational (Phase 2)**: depends on T002/T003; blocks all stories.
- **US1 (Phase 3)**: depends on Phase 2.
- **US2 (Phase 4)**: T018 depends on T016 (needs `Identity`).
- **US3 (Phase 5)**: T020 depends on T018 (pipeline order).
- **US4 (Phase 6)**: T023 depends on T021.
- **US5 (Phase 7)**: T027/T028 depend only on T005 and can run beside US1–US4; T029 depends on US1, US3, US4.
- **Polish (Phase 8)**: after all stories; T038 last.

### User Story Dependencies

```text
Phase 2 ─▶ US1 ─▶ US2 ─▶ US3 ─▶ US4
   └──────▶ US5 (T027, T028) ─────┘ (T029 after US4)
```

The pipeline is sequential by design (contracts/rpc.md → Check order), so
US1–US4 implementation is serial in `FlagEvaluation.cs`. Their **tests** are
independent files and can be written in parallel.

### Parallel Opportunities

- T009 and T010 (fixtures).
- All test-writing tasks: T012, T017, T019, T022, T025, T026.
- T027/T028 (Program.cs) beside T013–T015 (AccessTokens.cs).
- T030, T031, T034, T036 in Polish.

## Parallel Example: tests first

```text
Task: "T012 [US1] AccessTokenTests in TST/AccessTokenTests.cs"
Task: "T017 [US2] IdentityTests in TST/IdentityTests.cs"
Task: "T019 [US3] MembershipAdmissionTests in TST/MembershipAdmissionTests.cs"
Task: "T022 [US4] EvaluationResultTests in TST/EvaluationResultTests.cs"
Task: "T025 [US5] StartupTests in TST/StartupTests.cs"
```

## Implementation Strategy

### MVP first (US1)

1. Phases 1–2.
2. US1: no unsigned, mis-addressed or expired token passes, and an AuthService outage is never `OK`.
3. Stop and validate `AccessTokenTests` on the hosted job.

### Incremental delivery

1. US2 → identity cannot be widened.
2. US3 → membership and admission close the ten-minute gap (D-261-2). The trust boundary is complete here.
3. US4 → results.
4. US5 → startup safety, port, health and logging.
5. Polish and the hosted zero-skip run (T038).

Traffic must not be routed to the service until O-1 (mesh rules) is resolved, whatever is merged.
