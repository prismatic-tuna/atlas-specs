---
description: "Task list for feature-flag-service flag model and evaluation"
---

# Tasks: feature-flag-service flag model and evaluation

**Input**: Design documents from `.specify/features/260-flag-evaluation/`. `spec.md` is a read-only symlink to the approved spec.

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`stored-documents.md`, `engine-api.md`, `bucket-v1.md`), quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-260-1 to AC-260-5 are all engine tests run with `dotnet test`.

**User stories**: The spec has no user stories or priorities. The five stories below are derived from its Goals, Requirements (R-260-1…12) and Acceptance criteria.

- **P1**: the validated atomic snapshot (Goal 1), the stable rollout bucket (Goal 3), then precedence evaluation (Goal 2), which needs both.
- **P2**: the 15-second snapshot cache, then the cache revision.

**Execution rule (G-1, repository instructions)**: Every restore, build and test in this list runs on **GitHub-hosted Actions runners only**. Never use agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Open items carried from plan.md** (none blocks writing code):

- **O-1**: No Grpc.AspNetCore, Protobuf or MongoDB.Driver reference; domain result types only.
- **O-2**: Project files are created only if the assumed service project is missing (T002–T004).
- **O-3**: Overrides for unknown or non-editable keys are ignored.
- **O-4**: Overrides are read and validated even when the plan is unrecognised.
- **O-5**: Lock files come from a hosted run. This blocks T037.
- **O-6**: Bucket vectors are frozen only after the independent check agrees (T016).
- **O-7**: Test fixtures add `"tenantEditable": false` to the spec's Usage `checkout` definition.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US5)
- `FFS/` means `apps/atlas-services/feature-flag-service/`, `SRC/` means `FFS/src/` and `TST/` means `FFS/tests/`. All paths are relative to the repository root.

## Path Conventions

The two delivered source files sit directly in `FFS/src/` (spec Design). Tests are one xUnit project in `FFS/tests/`. Building blocks are referenced by relative `ProjectReference` to `apps/atlas-services/building-blocks/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Make sure the assumed service project exists and can host the engine and its tests (research R-2, G-7).

- [ ] T001 Check whether `SRC/Atlas.FeatureFlagService.csproj` exists. If it does, skip T002 and only add the references T002 lists that are missing. Record which path was taken in the PR description.
- [ ] T002 If absent, create `SRC/Atlas.FeatureFlagService.csproj` as a `Microsoft.NET.Sdk` library (no `TargetFramework`, `Nullable` or `TreatWarningsAsErrors`; these are inherited) with `FrameworkReference Microsoft.AspNetCore.App`, `ProjectReference`s to `../../building-blocks/Atlas.Data.Abstractions/Atlas.Data.Abstractions.csproj` and `../../building-blocks/Atlas.TenantSettings.Contracts/Atlas.TenantSettings.Contracts.csproj`, and `InternalsVisibleTo Atlas.FeatureFlagService.Tests`. Do **not** add `Grpc.AspNetCore`, `Protobuf` items or `MongoDB.Driver` (research R-1, O-1).
- [ ] T003 Create `TST/Atlas.FeatureFlagService.Tests.csproj` with exact pins: `xunit` 2.9.x, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk`, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x; `ProjectReference`s to `../src/Atlas.FeatureFlagService.csproj` and `../../building-blocks/Atlas.Data.InMemory/Atlas.Data.InMemory.csproj`. Depends on T001/T002.
- [ ] T004 If absent, create `FFS/Atlas.FeatureFlagService.slnx` listing the src and tests projects, and add the same two entries to `apps/atlas-services/Atlas.Services.slnx` (entries only; change nothing else). Depends on T003.
- [ ] T005 Generate `SRC/packages.lock.json` and `TST/packages.lock.json` on a GitHub-hosted Actions run with lock-file restore enabled, then commit them. Never on agent compute (G-1, G-7, O-5). Depends on T003.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Result types, code-registered defaults and test fixtures used by every story.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T006 [P] In `SRC/FlagEngine.cs`, define the result and input types from contracts/engine-api.md → Result types: `FlagEvaluationStatus` (data-model.md → `FlagEvaluation.Status`), `FlagValue` (data-model.md → `FlagValue.Enabled`, `FlagValue.Variant`), `FlagEvaluation` (data-model.md → `FlagEvaluation.Flags`, `FlagEvaluation.Revision`, `FlagEvaluation.CacheRevision`), `FlagRevision` and `FlagSubject` (data-model.md → `FlagSubject.TenantId`, `FlagSubject.UserId`).
- [ ] T007 In `SRC/FlagDefaults.cs`, implement `FlagDefault` and `FlagDefaults` per contracts/engine-api.md → FlagDefaults.cs and research R-11: constructor validation of data-model.md → `FlagDefault.Key`, `FlagDefault.Enabled`, `FlagDefault.Variant` (throw `ArgumentException`), an ordinal map, empty `BuiltIn`, `Get(key)` (unregistered → disabled, no variant) and `Unavailable()`. Add a doc comment: flags are not authorisation decisions, and private flags must never be registered. Depends on T006.
- [ ] T008 [P] Create `TST/Fixtures/ScriptedRepository.cs`: an `IRepository<T>` fake whose `GetAsync` returns queued `DataResult<Versioned<T>>` values (or throws a queued exception, or waits on a gate so the test can advance the clock mid-read) and counts calls per id. Other members throw `NotSupportedException`.
- [ ] T009 [P] Create `TST/Fixtures/Snapshots.cs`: `Snapshots.Usage()` builds the spec's Usage snapshot with `"tenantEditable": false` added on `checkout` (O-7); helpers return mutated copies (`With(definition => …)`), raw JSON variants for strict-read cases, and `Registration(tenantId, plan JsonElement?, version)` / `FlagsSettings(overrides, version)` builders.
- [ ] T010 Write `TST/FlagDefaultsTests.cs` (R-260-10): unregistered key → disabled with no variant; duplicate key, blank key and variant-on-disabled registrations throw; `Unavailable()` has status `Unavailable`, exactly the registered defaults and `null` revisions; `BuiltIn` is empty. Depends on T007.

**Checkpoint**: The projects build and `FlagDefaultsTests` passes on hosted CI.

---

## Phase 3: User Story 1 - Validated atomic snapshot (Priority: P1) 🎯 MVP

**Goal**: Read `feature_flags/snapshot` strictly, validate it as a whole, and return only registered defaults when it is absent, unreadable or invalid (R-260-1, R-260-2, R-260-3, R-260-12).

**Independent Test**: `SnapshotValidationTests` passes: every invalid case returns `Unavailable` with only defaults and no revisions; the Usage snapshot validates.

### Tests for User Story 1

- [ ] T011 [P] [US1] Write `TST/SnapshotValidationTests.cs` as a theory with one row per rule in data-model.md (`PlatformFlags`, `FlagDefinition`, `FlagRule`, `FlagRollout`, `VariantWeight`, `PlanKey`), each asserting the expected `SnapshotCheck` reason, plus: 256 definitions valid and 257 invalid; key of 128 and 129 code units; boolean with `variants`; rule with both or neither member; weights totalling 9 999 / 10 001 and summing past `int.MaxValue`; duplicate weight variant; `safeDefault` of the wrong type still valid (R-260-12). Add engine-level rows: absent document, non-`Ok` read, thrown exception and invalid snapshot each yield `FlagDefaults.Unavailable()` output (AC-260-1).
- [ ] T012 [US1] In the same file, add a strict-read test that inserts the Usage JSON into an `Atlas.Data.InMemory` platform repository and reads it back as `PlatformFlags`, then shows that an extra member and a missing `tenantEditable` make the read non-`Ok` (research R-3, O-7).

### Implementation for User Story 1

- [ ] T013 [US1] In `SRC/FlagEngine.cs`, add the stored records per contracts/stored-documents.md and research R-3: `PlatformFlags` (`[Entity("feature_flags", Scope.Platform)]`, `SnapshotId = "snapshot"`) with data-model.md → `PlatformFlags.Id`, `PlatformFlags.SchemaVersion`, `PlatformFlags.Revision`, `PlatformFlags.Definitions`; `FlagDefinition` with data-model.md → `FlagDefinition.Key`, `FlagDefinition.Type`, `FlagDefinition.GlobalDefault`, `FlagDefinition.TenantEditable`, `FlagDefinition.ClientVisible`, `FlagDefinition.Plans`, `FlagDefinition.KillSwitch`, `FlagDefinition.Variants`, `FlagDefinition.SafeDefault`; `FlagRule` with data-model.md → `FlagRule.Value`, `FlagRule.Rollout`; `FlagRollout` with data-model.md → `FlagRollout.Version`, `FlagRollout.SubjectKind`, `FlagRollout.Weights`; `VariantWeight` with data-model.md → `VariantWeight.Variant`, `VariantWeight.Weight`. All with `[JsonUnmappedMemberHandling(Disallow)]` and explicit camelCase names. Depends on T006.
- [ ] T014 [US1] In `SRC/FlagEngine.cs`, implement `SnapshotCheck`, `IsPlanKey` (data-model.md → `PlanKey.Value`), `ValueFor` and `Validate` enforcing every rule of the entities cited in T013, with the interpretations in research R-4. `Validate` ignores `SafeDefault`. Depends on T013.
- [ ] T015 [US1] In `SRC/FlagEngine.cs`, add `FlagSnapshotCache.ReadAsync` in its uncached form (read `snapshot`, return it only if `Ok` and `Validate` is `Valid`, else `null`), and the `FlagEngine` constructor plus the unavailable path of `EvaluateAsync`: no snapshot, or an exception from the read other than caller cancellation → `defaults.Unavailable()`; log only the `SnapshotCheck` reason (research R-12). Depends on T007, T014.

**Checkpoint**: AC-260-1 passes.

---

## Phase 4: User Story 2 - Stable rollout bucket (Priority: P1)

**Goal**: A bucket any other implementation can reproduce (R-260-9, D-260-3).

**Independent Test**: `BucketV1Tests` passes, including the independent recomputation.

### Tests for User Story 2

- [ ] T016 [P] [US2] Write `TST/BucketV1Tests.cs`: the four vectors from contracts/bucket-v1.md; an independent implementation inside the test (manual `uint32` big-endian prefixes, `SHA256.HashData`, `BigInteger` floor division by 2^32) compared with `BucketV1` over those vectors and 1 000 generated inputs including empty strings and non-ASCII; result always in `[0, 10000)` (AC-260-3, O-6). If a carried vector disagrees with the independent implementation, stop and report; do not edit the vector.
- [ ] T017 [US2] In the same file, add interval-selection cases for weights `control` 9000 / `b` 1000: buckets 0, 8999 → `control`; 9000, 9999 → `b`; and a three-variant case where order in `FlagRollout.Weights` changes the winner.

### Implementation for User Story 2

- [ ] T018 [US2] In `SRC/FlagEngine.cs`, implement `BucketV1` exactly as contracts/bucket-v1.md → Algorithm, and a private `Resolve(definition, rule, subject)` that applies a valid `FlagRule.Value` via `ValueFor` or walks `FlagRollout.Weights` with half-open intervals, using the tenant id for `tenant` and data-model.md → `FlagSubject.UserId` for `user` (an empty id → unresolvable, research R-8). Depends on T014.

**Checkpoint**: AC-260-3 passes.

---

## Phase 5: User Story 3 - Precedence evaluation (Priority: P1)

**Goal**: Evaluate every client-visible flag for one tenant and user in the order kill switch → plan → override → plan rule → global (R-260-5 to R-260-8, R-260-10).

**Independent Test**: `FlagPrecedenceTests` passes the full matrix in quickstart.md Scenario 2.

### Tests for User Story 3

- [ ] T019 [P] [US3] Write `TST/FlagPrecedenceTests.cs` as a generated matrix: kill switch {on, off} × plan {recognised, valid-but-unrecognised, invalid pattern, non-string, missing} × override {none, valid, type-invalid, on a non-editable flag, on an unknown key} × plan rule {present, absent}, for one boolean and one variant flag, with registered defaults for the kill-switch rows. Assert each outcome against the data-model.md outcome table, research R-5 to R-7 and O-3/O-4 (AC-260-2).
- [ ] T020 [US3] In the same file, add: a non-client-visible flag is never returned even with an override; a plan named only by a private flag is still recognised; `Ok` results carry the snapshot revision; the settings document with the wrong id, schema version 2, `null` overrides or a non-`null` appearance → `Unavailable`; a non-`Ok` settings read → `Unavailable`; a registration whose id differs from the subject → `Unavailable`; logs contain no plan name or flag value.

### Implementation for User Story 3

- [ ] T021 [US3] In `SRC/FlagEngine.cs`, implement plan recognition from data-model.md → `TenantRegistration.Id` and `TenantRegistration.CommercialPlan` (string, `IsPlanKey`, named by some definition's `Plans`; research R-6). Depends on T014.
- [ ] T022 [US3] In `SRC/FlagEngine.cs`, implement the overrides read per research R-7: read `flags` on every evaluation; check data-model.md → `TenantSettingsDocument.Id`, `TenantSettingsDocument.SchemaVersion`, `TenantSettingsDocument.Overrides`, `TenantSettingsDocument.Appearance`; validate each override of an editable definition with `ValueFor`; ignore others; any failure → unavailable. Keep the settings storage version (or absent) for US5. Depends on T014.
- [ ] T023 [US3] In `SRC/FlagEngine.cs`, complete `EvaluateAsync` with the precedence in research R-5 over client-visible definitions in snapshot order, using `FlagDefaults.Get` for kill switches, T021, T022 and T018. Any unresolvable rule → `defaults.Unavailable()`. A successful result sets data-model.md → `FlagEvaluation.Status` `Ok` and `FlagEvaluation.Revision`; leave `CacheRevision` to T030. Depends on T015, T018, T021, T022.

**Checkpoint**: AC-260-2 passes; the engine is usable with an uncached read.

---

## Phase 6: User Story 4 - Snapshot cache (Priority: P2)

**Goal**: Cache only validated snapshots for at most 15 s and never extend an expired one (R-260-4).

**Independent Test**: `FlagSnapshotCacheTests` passes with `FakeTimeProvider`.

### Tests for User Story 4

- [ ] T024 [P] [US4] Write `TST/FlagSnapshotCacheTests.cs` (AC-260-4): hit at 14.999 s does no read; read at exactly 15 s; failed, `NotFound`, invalid and thrown reads after expiry return `null` and the next call reads again; an invalid snapshot is never cached; a read that takes ≥ 15 s (advance the clock while the gated read is pending) is not returned or cached; a cancelled read publishes nothing; a slower read cannot overwrite a newer entry.
- [ ] T025 [US4] In `TST/FlagPrecedenceTests.cs`, add the R-260-4 check: two evaluations within one window perform one snapshot read and two settings reads.

### Implementation for User Story 4

- [ ] T026 [US4] In `SRC/FlagEngine.cs`, extend `FlagSnapshotCache` per research R-9 with the `CachedSnapshot` state from data-model.md → `CachedSnapshot.Snapshot` and `CachedSnapshot.FetchedAt`: timestamp before the read, 15 s `MaxAge`, publish only validated results by `Interlocked.CompareExchange`, never serve an aged entry, nothing published on cancellation. Depends on T015.

**Checkpoint**: AC-260-4 passes.

---

## Phase 7: User Story 5 - Cache revision (Priority: P2)

**Goal**: Every successful evaluation returns a revision that changes when any of its four inputs changes (R-260-11).

**Independent Test**: `CacheRevisionTests` passes.

### Tests for User Story 5

- [ ] T027 [P] [US5] Write `TST/CacheRevisionTests.cs` (AC-260-5): changing only the snapshot revision, the snapshot storage version, the registry version, or the settings version (including absent → version 1) changes the value; identical inputs give an identical value; the format is 64 lowercase hex characters; an unrecognised-plan result still has a revision; `Unavailable` has none.
- [ ] T028 [US5] In the same file, assert `GetCacheRevisionAsync` returns the same value as `EvaluateAsync` for the same inputs and `Unavailable` with `null` in every unavailable case from T011 and T020.

### Implementation for User Story 5

- [ ] T029 [US5] In `SRC/FlagEngine.cs`, implement `CacheRevision(...)` per research R-10 (domain tag, length-prefixed fields, `-` for an absent settings document, invariant decimal versions, lowercase hex). Depends on T018 (shared length-prefix helper).
- [ ] T030 [US5] In `SRC/FlagEngine.cs`, set data-model.md → `FlagEvaluation.CacheRevision` in `EvaluateAsync`, and implement `GetCacheRevisionAsync` on the same read path (snapshot, registration check, settings read and validation) without per-flag rules. Depends on T023, T029.

**Checkpoint**: AC-260-1 to AC-260-5 pass.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T031 [P] Add XML doc comments to the public stored records in `SRC/FlagEngine.cs` pointing to the snapshot shape and the operator replace procedure (contracts/stored-documents.md), including that writes must use the observed storage version (spec Risks).
- [ ] T032 [P] Review `SRC/FlagEngine.cs` and `SRC/FlagDefaults.cs` for G-3: every `DataStatus` other than `Ok` (and settings `NotFound`) leads to unavailable; no `catch` returns a partial result; no log line contains a plan, override, flag value, user id or snapshot content. Record the review in the PR description.
- [ ] T033 [P] Confirm no file outside `FFS/src/`, `FFS/tests/`, `FFS/Atlas.FeatureFlagService.slnx` and the two `Atlas.Services.slnx` entries changed (G-8, Delivers).
- [ ] T034 Verify `TST/SnapshotValidationTests.cs` has a row for every constrained field of `PlatformFlags`, `FlagDefinition`, `FlagRule`, `FlagRollout`, `VariantWeight` and `PlanKey` in data-model.md; add any missing row.
- [ ] T035 Verify quickstart.md Scenario 2's table maps one-to-one to named tests; rename tests so each row is findable.
- [ ] T036 [P] Add a short section to `FFS/README.md` only if that file already exists, stating the 15 s cache, the precedence order and that flags are not authorisation decisions; otherwise leave it to the host feature.
- [ ] T037 Run quickstart.md Scenarios 1–2 on GitHub-hosted Actions through the services job: `dotnet restore --locked-mode`, `dotnet build`, `dotnet test --logger trx` in `FFS/`; expect zero failures and zero skips (AC-260-1 to AC-260-5). Depends on T005 and all story phases.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 → T002 → T003 → T004. T005 needs a hosted run.
- **Foundational (Phase 2)**: T006 first; T007 after T006; T008 and T009 in parallel with them; T010 after T007.
- **US1 (Phase 3)**: needs Phase 2. T013 → T014 → T015.
- **US2 (Phase 4)**: needs T014 (`ValueFor`, types). Tests can start after Phase 2.
- **US3 (Phase 5)**: needs US1 and US2.
- **US4 (Phase 6)**: needs T015; T025 needs US3.
- **US5 (Phase 7)**: needs US3 (T023) and T018.
- **Polish (Phase 8)**: after all stories; T037 last.

### Within Each User Story

- Tests are written first and must fail before implementation.
- All source tasks touch `SRC/FlagEngine.cs`, so they run in order: T006 → T013 → T014 → T015 → T018 → T021 → T022 → T023 → T026 → T029 → T030.

### Parallel Opportunities

- Foundational: T008, T009 with T006/T007; T010 after T007.
- Test files are independent: T011, T016, T019, T024 and T027 can be written in parallel once Phase 2 is done; the second task in each file (T012, T017, T020, T025, T028) follows its first.

---

## Parallel Example: User Story 3

```bash
Task: "Write precedence matrix in apps/atlas-services/feature-flag-service/tests/FlagPrecedenceTests.cs"
Task: "Write bucket vectors in apps/atlas-services/feature-flag-service/tests/BucketV1Tests.cs"
```

## Parallel Example: Across stories (after Phase 2)

```bash
Task: "US1 T011 SnapshotValidationTests.cs"
Task: "US2 T016 BucketV1Tests.cs"
Task: "US4 T024 FlagSnapshotCacheTests.cs"
Task: "US5 T027 CacheRevisionTests.cs"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup. T005 needs a hosted run.
2. Phase 2 Foundational.
3. Phase 3 US1: invalid snapshots return only defaults.
4. **STOP and VALIDATE** on hosted Actions: AC-260-1 passes.

### Incremental Delivery

1. US1: validated snapshot (AC-260-1).
2. US2: BucketV1 (AC-260-3).
3. US3: precedence (AC-260-2). The engine is usable by the RPC host from here, uncached.
4. US4: cache (AC-260-4).
5. US5: cache revision (AC-260-5).
6. Phase 8: review and the full hosted run (T037).

---

## Notes

- `[P]` tasks touch different files and do not depend on incomplete tasks.
- data-model.md holds the canonical field rules. Tasks cite `Entity.field` and state only additions: T011 adds the `long`-overflow case; T024 adds the mid-read clock advance.
- Do not edit `spec.md`. It is a read-only symlink to the approved spec.
- Every execution step (restore, lock files, build, test) happens on GitHub-hosted Actions only.
