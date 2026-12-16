# Implementation Plan: audited tenant settings writer

**Branch**: `264-tenant-settings-writer` (feature folder; no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/264-tenant-settings-writer.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver an opt-in, in-process library in the feature-flag-service that lets a
trusted writable host change a tenant's settings through one audited path:

- **`SettingsWriterRegistration.cs`** — `AddAuditedSettingsWriter` refuses to
  register unless `ATLAS_DATA__RunTenantWork` is explicitly `false`, then adds
  writable `Atlas.Data` storage with the shared tenant settings policy, the
  flag override validator, a default no-op invalidation hook and the writer.
- **`SettingsWriter.cs`** — `WriteAsync(actor, write, ct)` checks namespace
  permission and live membership, validates input, routes to exactly one
  validator, admits the tenant, then commits the replacement and its audit
  record in one transaction conditioned on `expectedVersion`. An ambiguous
  commit gets one bounded confirmation read by audit id, even after
  cancellation; a confirmed commit triggers a best-effort, 2-second
  invalidation notice.
- **`FlagOverrideValidator.cs`** — reads and validates the platform flag
  snapshot, allows only `tenantEditable` flags, type-checks the value and
  treats a missing value as removal.

The existing files under `apps/feature-flag-service/` are the reference
implementation. The port adds three changes: exception-thrown ambiguous
commits are confirmed (R-264-7), the invalidation hook is always present and
hard-bounded (R-264-8), and the tests are split by acceptance criterion with
a read-only-host assertion (research R-8, R-9, R-11).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its **Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: C# on .NET 10 (`net10.0`), nullable enabled, warnings as errors (inherited from the service project).

**Primary Dependencies**: ASP.NET Core (DI, logging, configuration); `Atlas.Data` / `Atlas.Data.Abstractions` (`IRepository<T>`, `IUnitOfWork`, `TenantAdmission`, `DataStatus`); `Atlas.TenantSettings.Contracts` (`TenantSettingsDocument`, `SettingsAuditEvent`, `SettingsAuditCommit`, `TenantSettingsPolicy.AddTenantSettingsStorage`); `Atlas.Auth.Contracts` (`MembershipDoc`); the host's `Identity`, `VerifiedTenant`, `PlatformFlags` and `FlagEngine.Validate`/`FlagEngine.Value`. MongoDB.Driver 3.14 comes through `Atlas.Data.MongoDb`. Grpc.AspNetCore 2.76 is present in the host but unused by this feature (no endpoint). **No new package references.**

**Storage**: MongoDB (or Memory in Test). Reads `memberships`, `feature_flags/snapshot`, registry (admission); versioned replace of `tenant_settings/<namespace>` plus insert into `tenant_settings_audit` in one transaction; one read of `tenant_settings_audit/<id>` for confirmation. See [contracts/stored-documents.md](contracts/stored-documents.md).

**Testing**: xUnit 2.9 in the service's existing test project. Generic-host fixture with `AddAuditedSettingsWriter`, a faulting `IUnitOfWork` decorator and a recording invalidation hook. Memory for all cases; Mongo replica set (`ATLAS_TEST_MONGODB_URI`) additionally for AC-264-4 and AC-264-5 (research R-11). Run with `dotnet test` in `apps/atlas-services/feature-flag-service/` on GitHub-hosted Actions only.

**Target Platform**: Linux, .NET 10, inside a trusted writable host that opts in. The read-only service host does not register it.

**Project Type**: library (in-process service inside an existing web-service project)

**Performance Goals**: None stated. Per write: one membership read, admission, one document read, one snapshot read, one transaction; on ambiguity one extra read (≤ 2 s); one notice (≤ 2 s).

**Constraints**: Fail closed (G-3): missing configuration refuses registration; every unreadable or malformed dependency → `Unavailable`; nothing tenant-scoped read before authorisation. Audit and change are atomic (D-264-1). No replay after ambiguity (D-264-2). No values, reasons or actor ids in logs.

**Scale/Scope**: 3 source files (~180 lines total), 4 test files (fixture, registration, validator, writer; ~45 cases).

No NEEDS CLARIFICATION remains (see [research.md](research.md)). Nine owner-facing open items are listed below; none blocks the plan.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design                     | Post-design                    | Notes                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------- | ------------------------------ | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency         | ⚠ Pass with dependency         | AC-264-1 to AC-264-6 run as `dotnet test` in the service folder on GitHub-hosted Actions; AC-264-4 needs a Mongo replica-set service container in that job, owned by the workflows owner (O-7). No local, VM or cluster runs.                                                                                                                                                                              |
| G-2 No secrets in Git      | Pass                           | Pass                           | No credentials added. `ATLAS_TEST_MONGODB_URI` is a CI container address. Logs carry no values or reasons (research R-12).                                                                                                                                                                                                                                                                                 |
| G-3 Fail closed            | Pass                           | Pass                           | Registration refuses on missing/unparseable `RunTenantWork`; membership, admission, document and snapshot failures → `Unavailable`; missing validator → `Denied`; unconfirmed commit → `Unavailable`, never "rolled back".                                                                                                                                                                                 |
| G-4 Additive cloud IAM     | N/A                            | N/A                            | No cloud resources. Database role needs are documented in [contracts/registration.md](contracts/registration.md).                                                                                                                                                                                                                                                                                          |
| G-5 Approval gates         | Pass                           | Pass                           | No deploy. No host opts in as part of this feature.                                                                                                                                                                                                                                                                                                                                                        |
| G-6 One owner per contract | ⚠ Pass with recorded exception | ⚠ Pass with recorded exception | The service owns the writer API ([contracts/writer-api.md](contracts/writer-api.md)) and `PlatformFlags`. `tenant_settings` and `tenant_settings_audit` shapes are owned by `Atlas.TenantSettings.Contracts` (transitional, shared with the appearance operator tool) and written only through its `SettingsAuditCommit`. `MembershipDoc` is read through `Atlas.Auth.Contracts`. See Complexity Tracking. |
| G-7 Reproducible builds    | Pass                           | Pass                           | No new packages, so no lock-file change.                                                                                                                                                                                                                                                                                                                                                                   |
| G-8 One spec, one concern  | Pass                           | Pass                           | Concern: the audited write path. No endpoint, no reader change, no host wiring; the read-only host assertion is a test only (O-8). Artifacts named concretely.                                                                                                                                                                                                                                             |
| Execution & merge          | Pass                           | Pass                           | Hosted runners only. No merge authority assumed.                                                                                                                                                                                                                                                                                                                                                           |

**Gate result**: PASS, with one CI-owner dependency and one inherited G-6 exception. No unjustified violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/264-tenant-settings-writer/
├── spec.md              # symlink → specs/264-tenant-settings-writer.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── writer-api.md          # C# types, outcome table, caller obligations, cancellation
│   ├── registration.md        # AddAuditedSettingsWriter guard and registrations
│   └── stored-documents.md    # collections read/written, batch shape, owners
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/feature-flag-service/
├── src/
│   ├── SettingsWriter.cs               # NEW: status/request/result records, ISettingsValidator,
│   │                                   #   ISettingsInvalidation, NoSettingsInvalidation, SettingsWriter
│   ├── SettingsWriterRegistration.cs   # NEW: AddAuditedSettingsWriter
│   └── FlagOverrideValidator.cs        # NEW: flags namespace validator
└── tests/
    ├── SettingsWriterFixture.cs        # NEW: host builder, seeds, FaultBatch, Notifications, test appearance validator
    ├── SettingsWriterRegistrationTests.cs  # NEW: AC-264-1, read-only host assertion
    ├── FlagOverrideValidatorTests.cs   # NEW: AC-264-3
    └── SettingsWriterTests.cs          # NEW: AC-264-2, AC-264-4, AC-264-5, AC-264-6
```

**Structure Decision**: Follow the spec's Design → Files: three source files
in `src/`, no change to `Program.cs` (the read-only host must not register the
writer). Tests go in the service's existing xUnit project, one file per
concern plus a shared fixture.

## Port map (source → target)

| Source (`apps/feature-flag-service/`)                                  | Target (`apps/atlas-services/feature-flag-service/`)              | Change                                                                                                                                          |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/SettingsWriterRegistration.cs`                                    | `src/SettingsWriterRegistration.cs`                               | Guard unchanged. **Add** `TryAddSingleton<ISettingsInvalidation, NoSettingsInvalidation>()` (research R-9).                                     |
| `src/SettingsWriter.cs` — authorisation, validation, admission, commit | `src/SettingsWriter.cs`                                           | Unchanged in behaviour (research R-3 to R-7).                                                                                                   |
| `src/SettingsWriter.cs` — ambiguous outcome                            | same                                                              | **Add**: treat `OperationCanceledException`, `TimeoutException`, `MongoException` thrown by the commit as ambiguous and confirm (research R-8). |
| `src/SettingsWriter.cs` — invalidation                                 | same                                                              | Hook non-nullable; **add** `.WaitAsync(2 s)` hard bound (research R-9).                                                                         |
| `src/FlagOverrideValidator.cs`                                         | `src/FlagOverrideValidator.cs`                                    | Unchanged (research R-6).                                                                                                                       |
| `tests/SettingsWriterTests.cs` (single theory)                         | `tests/SettingsWriter*.cs`, `tests/FlagOverrideValidatorTests.cs` | Split per AC; add thrown-cancellation, hanging-hook, read-only host and `Provider` trait cases (research R-11).                                 |

## Open items for the owner (non-blocking)

- **O-1 (layout)**: The spec delivers under
  `apps/atlas-services/feature-flag-service/`, but the repository holds the
  service at `apps/feature-flag-service/`. Implementation targets the spec
  path and waits for the host to exist there.
- **O-2 (validator count)**: R-264-4 requires exactly one validator but
  names no result. Zero or several → `Denied` (research R-4).
- **O-3 (appearance)**: No appearance validator is delivered, so
  `appearance` writes are `Denied` on a host until one is registered.
- **O-4 (invalidation default)**: The writer always calls the hook; the
  default is a no-op that a writable host replaces. No real hook or reader
  change is delivered here (research R-9).
- **O-5 (missing document / admission)**: A missing `tenant_settings`
  document or a failed admission → `Unavailable`; the writer never inserts.
- **O-6 (absent override removal)**: Removing an override that does not exist
  commits an audited no-op and bumps the version (research R-6).
- **O-7 (CI job)**: The Mongo replica-set service container and the services
  `dotnet test` job belong to the workflows owner.
- **O-8 (read-only host test)**: The spec's Risks row places the "no write
  path" assertion in the read-only host's tests. This feature adds it to
  `SettingsWriterRegistrationTests.cs`; the host owner may move it.
- **O-9 (verified actor)**: The writer trusts its caller to have verified the
  actor token and re-checks live membership only. No writable host or caller
  is delivered here.

## Complexity Tracking

| Violation                                                                                                                                     | Why Needed                                                                                                                                  | Simpler Alternative Rejected Because                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| G-6: tenant settings and audit shapes owned by the shared transitional `Atlas.TenantSettings.Contracts` and written by more than one workload | The writer, the operator tool and the readers must agree on one stored shape, and the audit insert must share the replacement's transaction | Redefining the entities in the service would fork the stored contract; moving them is a building-blocks concern, not this feature's. |
| G-1 dependency on CI configuration owned elsewhere                                                                                            | AC-264-4 needs a Mongo replica set on hosted Actions                                                                                        | Adding workflow files here would break G-8 and the workflows owner's single ownership.                                               |
