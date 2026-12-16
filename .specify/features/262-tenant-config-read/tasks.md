---
description: "Task list for the feature-flag-service tenant config read"
---

# Tasks: feature-flag-service tenant config read

**Input**: Design documents from `.specify/features/262-tenant-config-read/`. `spec.md` is a read-only symlink to the approved spec.

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`tenant-config-rpc.md`, `stored-documents.md`), quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-262-1 to AC-262-4 are all "config read tests" run by `dotnet test` in the service folder.

**User stories**: The spec has no user stories or priorities. The four stories below are derived from its Goals, Requirements (R-262-1…6) and Acceptance criteria.

- **P1 – US1**: a verified member reads their own tenant's appearance (Goal 1; R-262-1, R-262-4; AC-262-1, AC-262-3).
- **P1 – US2**: any malformed appearance or registry data fails closed (Goal 2; R-262-2, R-262-3; AC-262-2).
- **P2 – US3**: a published logo is returned only when its reference is consistent (Goals 2–3; R-262-5, D-262-2; AC-262-2).
- **P2 – US4**: logo bytes are fetched by content hash only (Goal 3; R-262-6; AC-262-4).

**Execution rule (G-1, repository instructions)**: Every build and test in this list runs on **GitHub-hosted Actions runners only**. Never use agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Open items carried from plan.md** (none blocks writing code):

- **O-1**: `Program.cs` wiring (T003) is outside Delivers; host owner to confirm.
- **O-2**: The host must exist at `apps/atlas-services/feature-flag-service/` before T001.
- **O-3**: Non-admitted tenant → `UNAVAILABLE`.
- **O-4**: `GetPublishedLogo` storage/integrity failure → `UNAVAILABLE`; no token.
- **O-5**: Stale logo row without an appearance logo is not read.
- **O-6**: Blank label → tenant id.
- **O-7**: The services CI job (workflows owner) runs the whole test project. Blocks T030.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US4)
- `FFS/` means `apps/atlas-services/feature-flag-service/`. `SRC/` means `FFS/src/` and `TST/` means `FFS/tests/`. All paths are relative to the repository root.

## Path Conventions

One gRPC service class added to the existing host project `SRC/`, and tests in the existing xUnit project `TST/`, as laid out in plan.md → Project Structure. The reference implementation is `apps/feature-flag-service/src/TenantConfigRead.cs`; port it with the changes in plan.md → Port map, never edit it in place.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the host and create the empty service class.

- [ ] T001 Confirm that `SRC/` contains the host (`Program.cs`, `AccessTokens.cs`, `VerifiedTenant`) and that `SRC/Atlas.FeatureFlagService.csproj` already compiles `proto/atlas/featureflag/v1/featureflag.proto` with `GrpcServices="Both"` and references `Atlas.Data`, `Atlas.TenantSettings.Contracts` and `Atlas.Auth.Contracts`. Add no package references (research R-8, G-7). If the host is not at this path, stop and report O-2.
- [ ] T002 Create `SRC/TenantConfigRead.cs`: `internal sealed class TenantConfigRead : TenantConfigService.TenantConfigServiceBase` in namespace `Atlas.FeatureFlagService`, with a primary constructor taking `AccessTokens`, `IRepository<MembershipDoc>`, `TenantAdmission`, `VerifiedTenant`, `IRepository<TenantRegistration>`, `IServiceProvider`, `IRepository<PublishedTenantLogo>` and `IRepository<PublishedLogoAsset>`, and a private `static RpcException Error(StatusCode)` that always uses the detail `Tenant config unavailable.` (contracts/tenant-config-rpc.md → Error detail). Both RPC overrides throw `Error(StatusCode.Unimplemented)` until their stories land.
- [ ] T003 In `SRC/Program.cs`, add `app.MapGrpcService<TenantConfigRead>()` and add `typeof(PublishedTenantLogo), typeof(PublishedLogoAsset)` to the existing `AddTenantSettingsReader(…, typeof(MembershipDoc), …)` call, if either is absent. Change nothing else in the file (research R-2, O-1). Depends on T002.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared test fixture. Every story's tests build on it.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 [P] In `TST/TenantConfigReadFixture.cs`, add `TestCallContext : ServerCallContext` exposing `RequestHeaders` and `CancellationToken`; all other members return defaults or throw `NotSupportedException` (research R-8).
- [ ] T005 [P] In `TST/TenantConfigReadFixture.cs`, add `JwksInvoker : CallInvoker` that answers `AuthService/GetJwks` from a settable mode: valid JWKS of a runtime-generated RSA-3072 key (`kid`, `use=sig`, `alg=RS256`), empty key set, malformed JSON, or throw `RpcException(Unavailable)`. Add `TokenFactory.Create(tenant, roles, audience = "atlas-feature-flag-service", issuer = "atlas-auth", expired = false, signingKey = null, sub = "fixture-user")` with a 10-minute lifetime. No committed key material (G-2).
- [ ] T006 [P] In `TST/TenantConfigReadFixture.cs`, add `RecordingRepository<T> : IRepository<T>` wrapping the real repository: counts `GetAsync` calls, can return an injected `DataStatus` (for example `Unavailable`) instead of reading, and can run an async hook before returning.
- [ ] T007 In `TST/TenantConfigReadFixture.cs`, add `ConfigReadFixture` (one per test, `IAsyncDisposable`):
  - Writer container: `AddTenantSettingsStorage(config, typeof(MembershipDoc), typeof(PublishedTenantLogo), typeof(PublishedLogoAsset))` on Memory with `ATLAS_DATA__TenantActivationPlan = TenantSettingsPolicy.Plan.GetId(TenantSettingsPolicy.Manifest)`; inserts the activation authority and provisions tenants `active` and `second`; inserts `suspended` (`TenantState.Suspended`) and `unprobed` (active, no completed probe) registry rows.
  - Reader container sharing the writer's `InMemoryStore`: `AddTenantSettingsReader(config, typeof(MembershipDoc), typeof(PublishedTenantLogo), typeof(PublishedLogoAsset))`, scoped `VerifiedTenant`/`ITenantContext`, `AccessTokens` over `JwksInvoker` (T005), the five `RecordingRepository<T>` replacements from research R-8 (T006), and scoped `TenantConfigRead`.
  - Helpers: `SeedMembership(params TenantMembership[])`, `SeedAppearance(tenant, TenantSettingsDocument)`, `SetLabel(tenant, string?)`, `PublishLogo(tenant, bytes, ext, alt, url = null)` (writes appearance logo, index row and asset row consistently unless overridden), `CallGetConfig(token)` and `CallGetPublishedLogo(id, token = null)` returning the response or the caught `RpcException`.
  - Depends on T004–T006 and T003.

**Checkpoint**: The fixture can seed data and call both RPCs (which still return `UNIMPLEMENTED`).

---

## Phase 3: User Story 1 – Verified member reads own appearance (Priority: P1) 🎯 MVP

**Goal**: `GetConfig` verifies the token, the live membership and admission, then returns the tenant's appearance and label.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~TenantConfigReadTests.Gate|FullyQualifiedName~TenantConfigReadTests.Success"` passes; every denial records zero appearance reads.

### Tests for User Story 1 ⚠️

> Write these first and confirm they fail against the T002 stub.

- [ ] T008 [P] [US1] In `TST/TenantConfigReadTests.cs`, add `Gate_TokenFailures` (theory): no header, two headers, non-Bearer scheme, bad signature, wrong issuer, wrong audience, expired → `UNAUTHENTICATED`; JWKS `RpcException` and empty JWKS → `UNAVAILABLE`. Assert zero membership and appearance reads (contracts/tenant-config-rpc.md → Gate order, step 1; AC-262-1).
- [ ] T009 [P] [US1] In `TST/TenantConfigReadTests.cs`, add `Gate_MembershipFailures` (theory): no document → `PERMISSION_DENIED`; entries for other tenants only, two entries for `active`, token roles `["admin"]` vs stored `["member"]`, token `["member","admin"]` vs stored `["member"]` → `PERMISSION_DENIED`; injected `Unavailable` and document with `null` entries → `UNAVAILABLE`. Token `["member","member"]` vs stored `["member"]` succeeds (set equality, research R-3). Assert zero appearance reads (AC-262-1; data-model.md `MembershipDoc.Id`, `MembershipDoc.Memberships`, `MembershipDoc.Memberships[].TenantId`, `MembershipDoc.Memberships[].Roles`).
- [ ] T010 [P] [US1] In `TST/TenantConfigReadTests.cs`, add `Gate_AdmissionFailures`: valid member of `suspended` and of `unprobed` → `UNAVAILABLE` with zero appearance reads (AC-262-1, O-3).
- [ ] T011 [P] [US1] In `TST/TenantConfigReadTests.cs`, add `Success_FullResponse` (with and without `timeZone`) asserting every field in contracts/tenant-config-rpc.md → Success response and no `logo_url`/`logo_alt`; and `Success_Label` (theory): label `"Orca Ltd"` → `"Orca Ltd"`; `null`, `""` and `"  "` → tenant id; an appearance extra field `label` never appears (AC-262-3, O-6).

### Implementation for User Story 1

- [ ] T012 [US1] In `SRC/TenantConfigRead.cs`, implement `GetConfig` steps 1–4 per research R-3: call `AccessTokens.VerifyAsync`; map `DependencyUnavailable`/`TransportUnavailable` → `UNAVAILABLE`, any other failure → `UNAUTHENTICATED`; read the membership per data-model.md `MembershipDoc.Id`, `MembershipDoc.Memberships`, `MembershipDoc.Memberships[].TenantId` and `MembershipDoc.Memberships[].Roles` (`Take(2)` on matches, ordinal set equality); set `VerifiedTenant.TenantId = Identity.TenantId` only after membership succeeds; call `TenantAdmission.AdmitAsync` and keep data-model.md `AdmittedTenant.RegistryVersion`. Resolve `IRepository<TenantSettingsDocument>` from the `IServiceProvider` only after admission. Depends on T007.
- [ ] T013 [US1] In `SRC/TenantConfigRead.cs`, implement the happy path of steps 5–6 and the projection: read `appearance`, read the registry row, and build `GetConfigResponse` per data-model.md → GetConfigResponse, with `label` from data-model.md `TenantRegistration.Label` (narrowing: null, empty or whitespace → tenant id) and `time_zone` from `TenantAppearance.TimeZone` only when not null. Depends on T012.

**Checkpoint**: T008–T011 pass. A member can read their tenant's appearance; nobody else reads anything.

---

## Phase 4: User Story 2 – Malformed appearance or registry fails closed (Priority: P1)

**Goal**: Every malformed or inconsistent appearance/registry case returns `UNAVAILABLE`, never a partial brand or `UNKNOWN`.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~TenantConfigReadTests.Unavailable_Appearance|FullyQualifiedName~TenantConfigReadTests.Unavailable_Registry"` passes.

### Tests for User Story 2 ⚠️

- [ ] T014 [P] [US2] In `TST/TenantConfigReadTests.cs`, add `Unavailable_Appearance` (theory, one row each): no appearance document; injected `Unavailable`; `SchemaVersion = 2`; `Overrides` non-null; `Appearance = null`; `Branding = null`; `Locale` null and `""`; `Currency` null and `""`; a branding entry with a `null` value; a branding entry with an empty key. Each → `UNAVAILABLE` (AC-262-2, R-262-2). Seed malformed shapes by writing the document through the writer container (construct records directly; bypass helpers that validate).
- [ ] T015 [P] [US2] In `TST/TenantConfigReadTests.cs`, add `Unavailable_Registry` (theory): injected `Unavailable` on the registry read; registry read returning `NotFound`; version race, produced by a hook on the appearance read that replaces the `active` registry row (bumping its version) before returning. Each → `UNAVAILABLE` (AC-262-2, R-262-3).

### Implementation for User Story 2

- [ ] T016 [US2] In `SRC/TenantConfigRead.cs`, add the appearance guards from research R-4 citing data-model.md `TenantSettingsDocument.SchemaVersion`, `TenantSettingsDocument.Overrides`, `TenantSettingsDocument.Appearance`, `TenantAppearance.Locale`, `TenantAppearance.Currency` and `TenantAppearance.Branding` (task addition: branding keys non-empty and values non-null, checked before any response field is set). `TenantSettingsDocument.AdditionalFields` and `TenantAppearance.AdditionalFields` stay ignored. Depends on T013.
- [ ] T017 [US2] In `SRC/TenantConfigRead.cs`, add the registry guards citing data-model.md `TenantRegistration.Id` and `TenantRegistration.version` against `AdmittedTenant.RegistryVersion`; any non-`Ok` read → `UNAVAILABLE`. Depends on T013.

**Checkpoint**: US1 and US2 tests pass together.

---

## Phase 5: User Story 3 – Logo reference is consistent or the read fails (Priority: P2)

**Goal**: `logo_url`/`logo_alt` appear only for a consistent published logo; any mismatch fails the whole read (D-262-2).

**Independent Test**: `dotnet test --filter "FullyQualifiedName~TenantConfigReadTests.Logo"` passes.

### Tests for User Story 3 ⚠️

- [ ] T018 [P] [US3] In `TST/TenantConfigReadTests.cs`, add `Logo_Returned` (theory over `png`, `webp`, `svg`, and alt of 1 and 160 characters): response carries `logo_url == "/api/tenant/assets/<id>"` and the exact alt. Add `Logo_AbsentSkipsIndex`: appearance without logo → no logo fields and zero `published_tenant_logos` reads (O-5).
- [ ] T019 [P] [US3] In `TST/TenantConfigReadTests.cs`, add `Logo_Unavailable` (theory): index row missing; injected `Unavailable`; index row `Id` for another tenant; `AssetId` with extension `gif`; `AssetId` with upper-case hex; `AssetId` of 63 hex chars; URL with a different prefix; URL naming a different valid asset; alt `""`; alt of 161 chars; alt containing `\n`; alt containing `\u0007`. Each → `UNAVAILABLE`, never a response without the logo (AC-262-2, R-262-5).

### Implementation for User Story 3

- [ ] T020 [US3] In `SRC/TenantConfigRead.cs`, when data-model.md `TenantAppearance.Logo` is present, read the index row and validate data-model.md `PublishedTenantLogo.Id`, `PublishedTenantLogo.AssetId`, `TenantLogo.Url` and `TenantLogo.Alt` (task addition vs the reference implementation: reject `Alt.Length == 0`). Use `PublishedLogoAsset.MediaType` and `PublishedLogoAsset.UrlPrefix`; do not read `published_logo_assets`. Set `LogoUrl` and `LogoAlt` together. When `Logo` is null, do not read the index. Depends on T016 and T017.

**Checkpoint**: US1–US3 tests pass.

---

## Phase 6: User Story 4 – Logo bytes by content hash (Priority: P2)

**Goal**: `GetPublishedLogo` serves published, intact bytes by asset id with no token and no tenant data.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~TenantConfigReadTests.PublishedLogo"` passes. Independent of US1–US3 (needs only Phase 2).

### Tests for User Story 4 ⚠️

- [ ] T021 [P] [US4] In `TST/TenantConfigReadTests.cs`, add `PublishedLogo_ReturnsBytes`: a published `png` and `svg` return the exact stored bytes with no `authorization` header and with an invalid one; `VerifiedTenant.TenantId` stays null and the membership repository records zero reads (R-262-6, AC-262-4).
- [ ] T022 [P] [US4] In `TST/TenantConfigReadTests.cs`, add `PublishedLogo_NotFound` (theory): `""`; `"../etc/passwd"`; upper-case hex; extension `gif`; 64 hex without extension; a well-formed id with no row; a row with `References = 0`. Each → `NOT_FOUND`; the malformed rows record zero asset reads (AC-262-4).
- [ ] T023 [P] [US4] In `TST/TenantConfigReadTests.cs`, add `PublishedLogo_Unavailable` (theory): injected `Unavailable`; a row whose bytes do not hash to its id; a row with empty content. Each → `UNAVAILABLE` (O-4).

### Implementation for User Story 4

- [ ] T024 [US4] In `SRC/TenantConfigRead.cs`, implement `GetPublishedLogo` per research R-7, citing data-model.md `PublishedLogoAsset.Id`, `PublishedLogoAsset.Content` and `PublishedLogoAsset.References`: `MediaType` check before any read; `NotFound` or `References == 0` → `NOT_FOUND`; other non-`Ok` or `IsValidFor(id)` false → `UNAVAILABLE`; otherwise `ByteString.CopyFrom(Content)`. Read no metadata and never touch `VerifiedTenant` or `IServiceProvider`. Depends on T007.

**Checkpoint**: All four stories pass.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T025 [P] Review `SRC/TenantConfigRead.cs` against contracts/tenant-config-rpc.md → Gate order: no tenant-scoped resolution before admission, every `throw` uses `Error(...)` with the fixed detail, no `catch` that swallows exceptions, no write calls (G-3, research R-3/R-4).
- [ ] T026 [P] Review `TST/TenantConfigReadFixture.cs` and `TST/TenantConfigReadTests.cs` for G-2: keys generated at runtime, no secrets, no fixed ports, no environment variables required.
- [ ] T027 Confirm `TST/TenantConfigReadTests.cs` is not in the host's loopback test collection and runs in parallel safely (each test owns its `ConfigReadFixture`).
- [ ] T028 Cross-check the test names in `TST/TenantConfigReadTests.cs` against quickstart.md → Scenario 2 table; every row has at least one test.
- [ ] T029 On a GitHub-hosted Actions run, execute quickstart.md Scenarios 1 and 2 (`dotnet build`, then `dotnet test --filter "FullyQualifiedName~TenantConfigReadTests"` in `FFS/`); expect zero warnings, zero failures, zero skips.
- [ ] T030 On the services CI job (workflows owner, O-7), execute quickstart.md Scenario 3 (`dotnet test` in `FFS/`) and confirm the host's existing tests still pass with the `Program.cs` change from T003.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 → T002 → T003.
- **Foundational (Phase 2)**: T004–T006 in parallel after T003; T007 after them. Blocks all stories.
- **US1 (Phase 3)**: after Phase 2.
- **US2 (Phase 4)**: after US1's T013 (guards extend the happy path).
- **US3 (Phase 5)**: after US2's T016–T017.
- **US4 (Phase 6)**: after Phase 2 only; can run in parallel with US1–US3 (same source file, different method — coordinate edits).
- **Polish (Phase 7)**: after all stories; T030 also needs O-7.

### User Story Dependencies

```text
Phase 1 → Phase 2 ─┬─ US1 → US2 → US3 ─┬─ Phase 7
                   └─ US4 ─────────────┘
```

### Within Each User Story

- Tests first, confirmed failing, then implementation.
- All tests in a story touch `TST/TenantConfigReadTests.cs`; mark [P] means they are independent test methods and can be written in parallel if edits are merged.

## Parallel Example: Foundational

```bash
Task: "T004 TestCallContext in apps/atlas-services/feature-flag-service/tests/TenantConfigReadFixture.cs"
Task: "T005 JwksInvoker + TokenFactory in the same fixture file"
Task: "T006 RecordingRepository<T> in the same fixture file"
```

## Parallel Example: Across stories (after Phase 2)

```bash
Task: "US1 T008–T011 gate and success tests"
Task: "US4 T021–T023 published-logo tests"
Task: "US4 T024 GetPublishedLogo implementation"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup (T001 needs the host at the spec path, O-2).
2. Phase 2 Foundational.
3. Phase 3 US1: gated read returns appearance and label.
4. **STOP and VALIDATE** on hosted Actions: AC-262-1 and AC-262-3 tests pass.

### Incremental Delivery

1. US1: gates and projection (AC-262-1, AC-262-3).
2. US2: appearance and registry fail closed (AC-262-2, part 1).
3. US3: logo reference (AC-262-2, part 2).
4. US4: published-logo bytes (AC-262-4).
5. Phase 7: review and the full hosted run.

---

## Notes

- data-model.md holds the canonical field rules. Tasks cite `Entity.field` and state only additions: T013 (blank label → tenant id), T016 (branding key/value non-null/non-empty), T020 (`Alt` lower bound vs the reference implementation).
- Do not edit `spec.md`. It is a read-only symlink to the approved spec.
- Do not edit `apps/feature-flag-service/`; it is the reference implementation only.
- Every execution step (build, test) happens on GitHub-hosted Actions only.
