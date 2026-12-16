---
description: "Task list for the audited tenant settings writer"
---

# Tasks: audited tenant settings writer

**Input**: Design documents from `.specify/features/264-tenant-settings-writer/`. `spec.md` is a read-only symlink to the approved spec.

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`writer-api.md`, `registration.md`, `stored-documents.md`), quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-264-1 to AC-264-6 are all `dotnet test` writer tests in the service folder; AC-264-4 also needs a disposable Mongo replica set.

**User stories**: The spec has no user stories or priorities. The four stories below are derived from its Goals, Requirements (R-264-1…9) and Acceptance criteria. Registration (R-264-1, AC-264-1) is foundational because every story's fixture uses it.

- **P1 – US1**: only an authorised member changes their own tenant's settings (Goal 1; R-264-2, R-264-3, R-264-4; AC-264-2).
- **P1 – US2**: a valid flag override is committed with its audit record under optimistic concurrency (Goal 1; R-264-5, R-264-6, R-264-9, D-264-1; AC-264-3, AC-264-4).
- **P2 – US3**: an ambiguous commit is confirmed by audit id, never replayed (Goal 2; R-264-7, D-264-2; AC-264-5).
- **P2 – US4**: readers are told about a change, best effort (Goal 3; R-264-8; AC-264-6).

**Execution rule (G-1, repository instructions)**: Every build and test in this list runs on **GitHub-hosted Actions runners only**. Never use local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Open items carried from plan.md** (none blocks writing code):

- **O-1**: The host must exist at `apps/atlas-services/feature-flag-service/` before T001.
- **O-2**: Zero or several validators → `Denied`.
- **O-3**: No appearance validator delivered; `appearance` writes are `Denied` until a host registers one.
- **O-4**: Default invalidation hook is a no-op; no reader change here.
- **O-5**: Missing settings document or failed admission → `Unavailable`; never insert.
- **O-6**: Removing an absent override commits an audited no-op.
- **O-7**: The services CI job and its Mongo replica-set service container belong to the workflows owner. Blocks T034.
- **O-8**: The read-only host assertion (T009) lives in this feature's tests; the host owner may move it.
- **O-9**: The writer trusts the caller to have verified the actor token.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US4)
- `FFS/` means `apps/atlas-services/feature-flag-service/`. `SRC/` means `FFS/src/` and `TST/` means `FFS/tests/`. All paths are relative to the repository root.

## Path Conventions

Three source files added to the existing host project `SRC/`, and tests in the existing xUnit project `TST/`, as laid out in plan.md → Project Structure. The reference implementation is `apps/feature-flag-service/src/SettingsWriter.cs`, `SettingsWriterRegistration.cs`, `FlagOverrideValidator.cs` and `tests/SettingsWriterTests.cs`; port them with the changes in plan.md → Port map, never edit them in place. `SRC/Program.cs` is **not** changed.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the host and its dependencies.

- [ ] T001 Confirm that `SRC/` contains the host (`Program.cs` with `VerifiedTenant`, `AccessTokens.cs` with `Identity`, `FlagEngine.cs` with `PlatformFlags`, `FlagEngine.Validate` and `FlagEngine.Value`) and that `SRC/Atlas.FeatureFlagService.csproj` references `Atlas.Data`, `Atlas.TenantSettings.Contracts` and `Atlas.Auth.Contracts`, and `TST/Atlas.FeatureFlagService.Tests.csproj` references `Atlas.Data.InMemory` and `Atlas.Data.MongoDb` (directly or transitively) and has `InternalsVisibleTo`. Add no package references (G-7). If the host is not at this path, stop and report O-1.
- [ ] T002 Create `SRC/SettingsWriter.cs` with the types from contracts/writer-api.md → Types: `SettingsWriteStatus`, `SettingsWrite`, `SettingsWriteResult`, `SettingsEdit`, `ISettingsValidator`, `ISettingsInvalidation`, an internal sealed `NoSettingsInvalidation` returning `Task.CompletedTask`, and `SettingsWriter` with the constants `FlagsPermission`/`AppearancePermission` and a primary constructor taking `VerifiedTenant`, `TenantAdmission`, `IRepository<MembershipDoc>`, `IEnumerable<ISettingsValidator>`, `IServiceProvider`, `TimeProvider`, `ILogger<SettingsWriter>` and `ISettingsInvalidation` (non-nullable). `WriteAsync` returns `new(SettingsWriteStatus.Unavailable)` until the stories land. Field shapes per data-model.md `SettingsWrite.TenantSelector`, `SettingsWrite.Namespace`, `SettingsWrite.Path`, `SettingsWrite.Value`, `SettingsWrite.Reason`, `SettingsWrite.ExpectedVersion`, `SettingsEdit.Replacement`, `SettingsEdit.OldValue`, `SettingsEdit.NewValue`, `SettingsWriteResult.Status` and `SettingsWriteResult.AuditId`.
- [ ] T003 [P] Create `SRC/FlagOverrideValidator.cs`: `internal sealed class FlagOverrideValidator(IRepository<PlatformFlags> platform) : ISettingsValidator` with `Namespace => TenantSettingsDocument.FlagsId`; `ApplyAsync` returns `(SettingsWriteStatus.Unavailable, null)` until US2. Depends on T002.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Registration with its guard (R-264-1) and the shared test fixture. Every story's tests build on them.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 Create `SRC/SettingsWriterRegistration.cs` with `AddAuditedSettingsWriter(this IServiceCollection, IConfiguration)` per contracts/registration.md and research R-2: first read data-model.md `WriterConfiguration.ATLAS_DATA:RunTenantWork` with `GetValue<bool?>($"{DataSettings.Section}:RunTenantWork")` and throw `InvalidOperationException("An audited settings writer requires tenant lifecycle work to be disabled.")` unless it is `false`, before adding anything; then add the registrations in contracts/registration.md → Registrations on success, in that order, including `TryAddSingleton<ISettingsInvalidation, NoSettingsInvalidation>()`. data-model.md `WriterConfiguration.ATLAS_DATA:TenantActivationPlan` is validated by `AddTenantSettingsStorage`, unchanged. Depends on T002, T003.
- [ ] T005 Create `TST/SettingsWriterFixture.cs` (port from the reference test, research R-11): `SettingsWriterFixture.CreateAsync(bool mongo)` builds a generic host (`EnvironmentName = "Test"`, `RunTenantWork = false`, the shared activation plan, and for Mongo the provider, a per-run platform database name, tenant prefix and `ATLAS_TEST_MONGODB_URI`, throwing `InvalidOperationException` naming the variable when it is missing); registers a fake `TimeProvider` (before `AddAuditedSettingsWriter`, so its `TryAdd` keeps it), a recording `Notifications : ISettingsInvalidation` (modes: record, throw, hang until cancelled, hang ignoring the token), a test-only `TestAppearanceValidator`, a scoped `Fault` and a transient `FaultBatch : IUnitOfWork` decorating the provider's unit of work with modes `None`, `DuplicateAudit`, `LoseAcknowledgment` (commit, cancel the request token, return `Unavailable`), `FailWithoutCommit` (return `Unavailable` without committing) and `ThrowAfterCommit` (commit, then throw `OperationCanceledException`); and a recording `IRepository<SettingsAuditEvent>` and `IRepository<TenantSettingsDocument>` decorator that count reads. Seeds the activation authority, memberships (`flag-editor`, `appearance-editor`, `beta-editor`, `no-permission`), the platform snapshot with `editable` (boolean, editable), `locked` (boolean, not editable) and `variant` (variants `a`,`b`, editable), provisions `alpha` and `beta`, and inserts `flags` and `appearance` documents. Helpers: `WriteAsync(identity, write, FaultMode mode = None)` (new scope and request token per call), `ReadDocumentAsync(tenant, id)`, `ReadAuditAsync(tenant, id)`, `AuditCountAsync(tenant)`. `DisposeAsync` drops Mongo databases. Depends on T004.

**Checkpoint**: The fixture builds and seeds on Memory; every write returns the `Unavailable` stub.

---

## Phase 3: Foundational tests – Registration (AC-264-1)

- [ ] T006 [P] In `TST/SettingsWriterRegistrationTests.cs`, add `Registration_Refused` (theory): `RunTenantWork` missing, `"true"`, `"yes"` → `InvalidOperationException`, and the `IServiceCollection` count is unchanged after the throw (AC-264-1, R-264-1; data-model.md `WriterConfiguration.ATLAS_DATA:RunTenantWork`).
- [ ] T007 In `TST/SettingsWriterRegistrationTests.cs`, add `Registration_Accepted`: with `"false"` the host starts, `SettingsWriter` and exactly one `ISettingsValidator` (`FlagOverrideValidator`) resolve, `ISettingsInvalidation` resolves to the no-op by default and to a host-registered hook when one was added first, and no hosted service is a `BackgroundService`.
- [ ] T008 In `TST/SettingsWriterRegistrationTests.cs`, add `Registration_RejectedWithReadOnlyStorage`: calling `AddTenantSettingsReader` and then `AddAuditedSettingsWriter` on one collection throws (`Atlas.Data` writable/read-only conflict; research R-2).
- [ ] T009 In `TST/SettingsWriterRegistrationTests.cs`, add `ReadOnlyHost_HasNoWritePath`: build the read-only host with `Program.CreateApp` (Development environment, Memory provider, no listener started) and assert that `SettingsWriter`, `ISettingsValidator` and `IUnitOfWork` do not resolve (spec Risks; O-8).

**Checkpoint**: AC-264-1 passes.

---

## Phase 4: User Story 1 – Only authorised members write (Priority: P1) 🎯 MVP

**Goal**: Every write is checked against namespace permission and live membership before any tenant data is read; malformed input is `Invalid`; exactly one validator handles the namespace.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~SettingsWriterTests.Denied|FullyQualifiedName~SettingsWriterTests.Invalid|FullyQualifiedName~SettingsWriterTests.Routing"` passes; every denial records zero `tenant_settings` reads.

### Tests for User Story 1 ⚠️

> Write these first and confirm they fail against the T002 stub.

- [ ] T010 [US1] In `TST/SettingsWriterTests.cs`, add `Denied_Authorisation` (theory, Memory): namespace `Flags` (case) and `billing`; selector `beta` for an `alpha` actor; actor `no-permission`; `appearance-editor` writing `flags`; `flag-editor` writing `appearance`; roles `["admin","owner"]` vs stored `["admin"]`; membership with two `alpha` entries; no membership document; scope already bound to `beta`. Each → `Denied`, `AuditId` null, zero `tenant_settings` reads, zero audit records. Roles `["admin","admin"]` vs stored `["admin"]` passes authorisation (set equality). (AC-264-2, R-264-2, R-264-3; data-model.md `Identity.TenantId`, `Identity.UserId`, `Identity.Roles`, `SettingsWrite.TenantSelector`, `SettingsWrite.Namespace`, `MembershipDoc.Memberships`, `TenantMembership.Roles`, `TenantMembership.Permissions`.)
- [ ] T011 [US1] In `TST/SettingsWriterTests.cs`, add `Unavailable_Membership` (theory): membership read injected `Unavailable`; stored document with `null` entries; stored document whose `Id` differs. Each → `Unavailable` (data-model.md `MembershipDoc.Id`). Then, in the same test class, `Denied_AfterMembershipRemoved`: commit once, clear the actor's memberships, write again → `Denied` (live membership).
- [ ] T012 [US1] In `TST/SettingsWriterTests.cs`, add `Invalid_Input` (theory): path `""` and `"  "`; reason `""`, `"  "` and 513 chars; `ExpectedVersion` `0` and `-1` → `Invalid`, no audit. A 512-char reason is accepted (R-264-4; data-model.md `SettingsWrite.Path`, `SettingsWrite.Reason`, `SettingsWrite.ExpectedVersion`). An unauthorised actor with invalid input gets `Denied`, not `Invalid`.
- [ ] T013 [US1] In `TST/SettingsWriterTests.cs`, add `Routing_Validators`: a host without the test appearance validator returns `Denied` for an authorised `appearance` write (O-3); a host with two `flags` validators returns `Denied` (O-2); the test appearance validator receives the authorised `appearance` write.

### Implementation for User Story 1

- [ ] T014 [US1] In `SRC/SettingsWriter.cs`, implement `WriteAsync` authorisation per research R-3 → table steps 1–5: permission map from data-model.md `SettingsWrite.Namespace`; selector check against data-model.md `Identity.TenantId` per `SettingsWrite.TenantSelector`; `VerifiedTenant.TenantId` unbound or equal; membership read keyed by `Identity.UserId` with the rules of data-model.md `MembershipDoc.Id`, `MembershipDoc.Memberships`, `TenantMembership.Roles` (ordinal set equality with `Identity.Roles`) and `TenantMembership.Permissions` (`Take(2)` on matches). Depends on T005.
- [ ] T015 [US1] In `SRC/SettingsWriter.cs`, add input validation per data-model.md `SettingsWrite.Path`, `SettingsWrite.Reason` and `SettingsWrite.ExpectedVersion` (task narrowing: whitespace-only counts as empty; length in UTF-16 code units), then validator selection (`Take(2)`, exactly one, else `Denied`). Then bind (`TryBind`, failure → `Denied`), admit (non-`Ok` or other tenant → `Unavailable`), resolve `IRepository<TenantSettingsDocument>` from the scope and read the namespace document per data-model.md `TenantSettingsDocument.Id` and `TenantSettingsDocument.SchemaVersion` (non-`Ok` → `Unavailable`, O-5). Call the validator and return its status when it returns no edit. Depends on T014.

**Checkpoint**: T010–T013 pass. Nobody without live permission reaches tenant data.

---

## Phase 5: User Story 2 – Valid override committed with audit (Priority: P1)

**Goal**: The flag validator admits only editable flags and type-valid values; the replacement and its audit record commit atomically on the expected version.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~FlagOverrideValidatorTests|FullyQualifiedName~SettingsWriterTests.Commit"` passes on Memory, and `--filter "Provider=Mongo"` passes the Mongo `Commit_StaleVersion` case.

### Tests for User Story 2 ⚠️

- [ ] T016 [P] [US2] In `TST/FlagOverrideValidatorTests.cs`, add `Validator_Denied` (theory): path `locked`; unknown path `missing`; path `Editable` (case). Each → `Denied`, no edit (AC-264-3, R-264-5; data-model.md `FlagDefinition.Key`, `FlagDefinition.TenantEditable`).
- [ ] T017 [US2] In `TST/FlagOverrideValidatorTests.cs`, add `Validator_Invalid` (theory): `editable` with `"yes"`, `1`, `null` JSON literal; `variant` with `"c"`, `""`, `true`. Each → `Invalid` (AC-264-3; data-model.md `FlagDefinition.Type`, `FlagDefinition.Variants`).
- [ ] T018 [US2] In `TST/FlagOverrideValidatorTests.cs`, add `Validator_Unavailable` (theory): snapshot missing; read injected `Unavailable`; `SchemaVersion = 2`; empty `Revision`; duplicate definition keys (fails `FlagEngine.Validate`); document with `Overrides = null`; document with `Appearance` set. Each → `Unavailable` (data-model.md `PlatformFlags.Id`, `PlatformFlags.SchemaVersion`, `PlatformFlags.Revision`, `PlatformFlags.Definitions`, `TenantSettingsDocument.Overrides`, `TenantSettingsDocument.Appearance`).
- [ ] T019 [US2] In `TST/FlagOverrideValidatorTests.cs`, add `Validator_Edits`: set `editable` to `true` (old `null`, new `true`); change it to `false` (old `true`); set `variant` to `"b"`; remove an existing override with a missing value (old value returned, key gone); remove an absent override (old `null`, new `null`, edit returned, O-6); unrelated overrides and `AdditionalFields` are preserved; a snapshot changed after a previous write is honoured immediately (no cache) (data-model.md `SettingsEdit.Replacement`, `SettingsEdit.OldValue`, `SettingsEdit.NewValue`).
- [ ] T020 [US2] In `TST/SettingsWriterTests.cs`, add `Commit_Success` (theory over Memory and Mongo): an authorised write returns `Committed` with a 32-hex `AuditId`; the document version increased and holds the override; exactly one audit record with that id and every field of data-model.md `SettingsAuditEvent.Id`, `SettingsAuditEvent.TenantId`, `SettingsAuditEvent.ActorId`, `SettingsAuditEvent.Namespace`, `SettingsAuditEvent.Path`, `SettingsAuditEvent.OldValue`, `SettingsAuditEvent.NewValue`, `SettingsAuditEvent.Reason`, `SettingsAuditEvent.OccurredAt` (from a fake `TimeProvider`) and `SettingsAuditEvent.Outcome`; `beta` is untouched (R-264-6).
- [ ] T021 [US2] In `TST/SettingsWriterTests.cs`, add `Commit_StaleVersion` (theory over Memory and Mongo, Mongo row `[Trait("Provider","Mongo")]`): `ExpectedVersion` one below and one above the stored version → `Conflict`, `AuditId` null, document unchanged, zero new audit records. Add a race row: a hook on the document read replaces the document before the commit, so the in-transaction condition fails → `Conflict`, no audit record (AC-264-4; data-model.md `TenantSettingsDocument.version`).
- [ ] T022 [US2] In `TST/SettingsWriterTests.cs`, add `Commit_DefiniteFailure`: `FaultMode.DuplicateAudit` → `Unavailable` with an `AuditId`, no audit record, document unchanged, zero confirmation reads (research R-8); and `Commit_ValidatorChangesIdentity`: a test validator returning a replacement with another `SchemaVersion` → `Unavailable`, no commit.

### Implementation for User Story 2

- [ ] T023 [P] [US2] In `SRC/FlagOverrideValidator.cs`, implement `ApplyAsync` per research R-6: snapshot checks per data-model.md `PlatformFlags.Id`, `PlatformFlags.SchemaVersion`, `PlatformFlags.Revision`, `PlatformFlags.Definitions` (plus `FlagEngine.Validate`); document shape per `TenantSettingsDocument.Overrides` and `TenantSettingsDocument.Appearance`; definition lookup per `FlagDefinition.Key` and `FlagDefinition.TenantEditable`; value check with `FlagEngine.Value` per `FlagDefinition.Type` and `FlagDefinition.Variants` when data-model.md `SettingsWrite.Value` is present; build `SettingsEdit` per `SettingsEdit.Replacement`, `SettingsEdit.OldValue`, `SettingsEdit.NewValue` with an ordinal dictionary. Read the snapshot through `IRepository<PlatformFlags>` on every call. Depends on T005.
- [ ] T024 [US2] In `SRC/SettingsWriter.cs`, implement the commit per research R-7: reject a replacement whose data-model.md `TenantSettingsDocument.Id` or `TenantSettingsDocument.SchemaVersion` differs (→ `Unavailable`); compare data-model.md `TenantSettingsDocument.version` with `SettingsWrite.ExpectedVersion` (→ `Conflict`); create the audit id per data-model.md `SettingsAuditEvent.Id`; call `new SettingsAuditCommit(admission, scope IUnitOfWork).ReplaceAsync(...)` with `SettingsAuditEvent.ActorId` = `Identity.UserId`, `SettingsAuditEvent.OccurredAt` = `TimeProvider.GetUtcNow()`; `ConcurrencyConflict` → `Conflict`; `Ok` → `Committed` with `SettingsWriteResult.AuditId`; any other status → `Unavailable` with the audit id (US3 refines the ambiguous statuses). Depends on T015, T023.

**Checkpoint**: US1 and US2 pass on Memory; `Commit_*` Mongo rows pass with a replica set.

---

## Phase 6: User Story 3 – Ambiguous commit confirmed by audit id (Priority: P2)

**Goal**: After an ambiguous commit the writer makes one bounded read for the audit id, even when the request was cancelled, and never reports a rollback.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~SettingsWriterTests.Ambiguous"` passes on Memory and Mongo.

### Tests for User Story 3 ⚠️

- [ ] T025 [US3] In `TST/SettingsWriterTests.cs`, add `Ambiguous_Confirmed` (theory over Memory and Mongo, Mongo rows `[Trait("Provider","Mongo")]`): `FaultMode.LoseAcknowledgment` and `FaultMode.ThrowAfterCommit` (request token cancelled in both) → `Committed` with the `AuditId` of the stored audit record; exactly one confirmation read; the invalidation hook called once (AC-264-5, R-264-7).
- [ ] T026 [US3] In `TST/SettingsWriterTests.cs`, add `Ambiguous_Unconfirmed` (theory over Memory and Mongo): `FaultMode.FailWithoutCommit` → `Unavailable` with a non-null `AuditId`, no audit record with that id, document unchanged, exactly one confirmation read, no notice; a second variant where the confirmation read itself is injected `Unavailable` after a real commit → `Unavailable` with the id, and the audit record exists (unconfirmed is not a rollback, D-264-2). Assert the writer made exactly one commit attempt (no replay).
- [ ] T027 [US3] In `TST/SettingsWriterTests.cs`, add `Ambiguous_ConfirmationBounded`: a confirmation read that hangs until cancelled returns `Unavailable` with the id within 3 s of wall-clock time.

### Implementation for User Story 3

- [ ] T028 [US3] In `SRC/SettingsWriter.cs`, implement research R-8: wrap the commit so that `Unavailable`/`Failed` statuses and thrown `OperationCanceledException`, `TimeoutException` and `MongoException` are ambiguous; for ambiguous outcomes call a private `ConfirmAsync(auditId)` that reads `IRepository<SettingsAuditEvent>` once with a new 2-second `CancellationTokenSource` not linked to the request token and returns true only for `Ok` with data-model.md `SettingsAuditEvent.Id` equal to the audit id (catch `OperationCanceledException` from its own deadline → false). Confirmed → committed path; else `Unavailable` with data-model.md `SettingsWriteResult.AuditId`. Cancellation before the commit attempt still propagates (contracts/writer-api.md → Cancellation). Depends on T024.

**Checkpoint**: US1–US3 pass.

---

## Phase 7: User Story 4 – Readers notified, best effort (Priority: P2)

**Goal**: After a confirmed commit the invalidation hook is called with a 2-second bound; a failed notice is logged and never fails the write.

**Independent Test**: `dotnet test --filter "FullyQualifiedName~SettingsWriterTests.Notice"` passes.

### Tests for User Story 4 ⚠️

- [ ] T029 [US4] In `TST/SettingsWriterTests.cs`, add `Notice_Sent`: a committed write records exactly one `(alpha, flags)` notice; `Denied`, `Invalid`, `Conflict` and unconfirmed `Unavailable` results record none.
- [ ] T030 [US4] In `TST/SettingsWriterTests.cs`, add `Notice_Failure` (theory): hook throws; hook hangs until its token is cancelled; hook hangs ignoring its token. Each → `Committed` with the `AuditId` within ≤ 3 s, the change and audit record stored, and exactly one warning logged that contains no override value, reason or actor id (AC-264-6, R-264-8, research R-12). Use a capturing `ILoggerProvider`.

### Implementation for User Story 4

- [ ] T031 [US4] In `SRC/SettingsWriter.cs`, after every confirmed commit call `invalidation.NotifyAsync(Identity.TenantId, SettingsWrite.Namespace, token)` with a 2-second `CancellationTokenSource` and `.WaitAsync(TimeSpan.FromSeconds(2))`; catch every exception except `OutOfMemoryException`/`StackOverflowException`, log the fixed warning `Settings invalidation failed; readers will expire cached results.` and return `Committed` (research R-9). Depends on T028.

**Checkpoint**: All four stories pass.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T032 [P] Review `SRC/SettingsWriter.cs`, `SRC/SettingsWriterRegistration.cs` and `SRC/FlagOverrideValidator.cs` against contracts/writer-api.md → Outcome table row by row; confirm no tenant-scoped resolution before authorisation, no write outside `SettingsAuditCommit`, no retry of the commit, and no logging of values, reasons or actor ids (G-2, G-3, D-264-1, D-264-2).
- [ ] T033 Cross-check the test names in `TST/SettingsWriterRegistrationTests.cs`, `TST/FlagOverrideValidatorTests.cs` and `TST/SettingsWriterTests.cs` against quickstart.md → Scenario 2 table; every row has at least one test, and every Mongo row carries `[Trait("Provider","Mongo")]`.
- [ ] T034 On a GitHub-hosted Actions run with the Mongo replica-set service container (O-7), execute quickstart.md Scenarios 1–3 in `FFS/` (`dotnet build`; Memory filter; `Provider=Mongo` filter); expect zero warnings, zero failures, zero skips.
- [ ] T035 On the services CI job, execute quickstart.md Scenario 4 (`dotnet test` in `FFS/`) and confirm the host's existing tests still pass and `SRC/Program.cs` is unchanged.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 → T002 → T003.
- **Foundational (Phase 2)**: T004 after T002–T003; T005 after T004. Blocks all stories.
- **Registration tests (Phase 3)**: after T005; T006–T009 share one file, write sequentially or merge.
- **US1 (Phase 4)**: after Phase 2.
- **US2 (Phase 5)**: validator tests T016–T019 and T023 need only Phase 2; T020–T022 and T024 need US1's T015.
- **US3 (Phase 6)**: after T024.
- **US4 (Phase 7)**: after T028 (confirmed commits from both paths must notify).
- **Polish (Phase 8)**: after all stories; T034–T035 also need O-7.

### User Story Dependencies

```text
Phase 1 → Phase 2 ─┬─ Phase 3 (AC-264-1)
                   ├─ US1 → US2 (writer part) → US3 → US4 ─→ Phase 8
                   └─ US2 (validator part) ─┘
```

### Within Each User Story

- Tests first, confirmed failing, then implementation.
- `[P]` is used only for tasks in different files. Tests in `TST/SettingsWriterTests.cs` are written sequentially.

## Parallel Example: Setup and Foundational

```bash
Task: "T003 FlagOverrideValidator stub in apps/atlas-services/feature-flag-service/src/FlagOverrideValidator.cs"
Task: "T005 fixture in apps/atlas-services/feature-flag-service/tests/SettingsWriterFixture.cs (after T004)"
```

## Parallel Example: After Phase 2

```bash
Task: "T006–T009 registration tests in tests/SettingsWriterRegistrationTests.cs"
Task: "T016–T019 validator tests in tests/FlagOverrideValidatorTests.cs, then T023 in src/FlagOverrideValidator.cs"
Task: "T010–T015 US1 in tests/SettingsWriterTests.cs and src/SettingsWriter.cs"
```

---

## Implementation Strategy

### MVP First (Registration + User Story 1)

1. Phase 1 Setup (T001 needs the host at the spec path, O-1).
2. Phase 2 Foundational and Phase 3 registration tests (AC-264-1).
3. Phase 4 US1: authorisation and input checks (AC-264-2).
4. **STOP and VALIDATE** on hosted Actions. The writer still commits nothing, which is safe.

### Incremental Delivery

1. Registration guard (AC-264-1).
2. US1: authorisation (AC-264-2).
3. US2: validator and transactional commit (AC-264-3, AC-264-4).
4. US3: ambiguous-commit confirmation (AC-264-5).
5. US4: best-effort notice (AC-264-6).
6. Phase 8: review and the full hosted run.

---

## Notes

- data-model.md holds the canonical field rules. Tasks cite `Entity.field` and state only additions: T015 (whitespace counts as empty; UTF-16 units), T019/O-6 (absent-override removal commits).
- Do not edit `spec.md`. It is a read-only symlink to the approved spec.
- Do not edit `apps/feature-flag-service/`; it is the reference implementation only.
- Do not change `SRC/Program.cs`; the read-only host must not register the writer.
- Every execution step (build, test) happens on GitHub-hosted Actions only.
