# Implementation Plan: feature-flag-service flag model and evaluation

**Branch**: `260-flag-evaluation` (feature folder; branch not read, no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/260-flag-evaluation.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the pure flag decision logic of the feature-flag-service in two
files under `apps/atlas-services/feature-flag-service/src/`:

- **`FlagEngine.cs`**: the stored types (`PlatformFlags`, `FlagDefinition`,
  `FlagRule`, `FlagRollout`, `VariantWeight`), whole-snapshot validation, the
  15-second `FlagSnapshotCache`, the precedence evaluator, `BucketV1` and the
  cache revision.
- **`FlagDefaults.cs`**: code-registered safe defaults and the unavailable
  result.

One platform document `feature_flags/snapshot` holds every definition, so
revision and rules change atomically (D-260-1). Evaluation reads the cached,
validated snapshot, the tenant's admitted registry row (for
`commercialPlan`), and the tenant's `tenant_settings/flags` overrides on every
call. Precedence is kill switch → unrecognised plan → tenant override → plan
rule → global default. Anything missing or malformed returns only the
registered public defaults with no revision (G-3). The engine returns domain
types; authentication, membership, admission and the gRPC mapping belong to
the RPC host (research R-1).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its **Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: C# on .NET 10 (`net10.0`), SDK 10.0.x. Nullable and warnings as errors are inherited from `apps/atlas-services/Directory.Build.props`.

**Primary Dependencies**: ASP.NET Core shared framework (`ILogger<T>`), `Atlas.Data.Abstractions` (`IRepository<T>`, `Versioned<T>`, `TenantRegistration`), `Atlas.TenantSettings.Contracts` (`TenantSettingsDocument`), BCL `System.Security.Cryptography` (SHA-256) and `System.Text.Json`. The Stack also lists Grpc.AspNetCore 2.76 and MongoDB.Driver 3.14, which are **not referenced** directly: transport is out of scope and storage goes through `Atlas.Data` (research R-1, open item O-1).

**Storage**: Read only. Platform `feature_flags/snapshot` (owned here), the admitted `tenants` row (supplied by the caller), tenant `tenant_settings/flags`. No writes, indexes or migrations.

**Testing**: xUnit 2.9.x, `Microsoft.NET.Test.Sdk`, `Microsoft.Extensions.TimeProvider.Testing` (`FakeTimeProvider`), a scripted fake `IRepository<T>`, and `Atlas.Data.InMemory` for one strict-read test. No Mongo-gated tests, so no skips (research R-13).

**Target Platform**: Linux, .NET 10. CI on GitHub-hosted `ubuntu-latest`.

**Project Type**: library code inside a web-service project (one source project + one xUnit project)

**Performance Goals**: "Cheap": at most one platform read per process per 15 s, one settings read per evaluation, and at most 256 SHA-256 computations (one per rollout flag) per evaluation. No throughput target is set by the spec.

**Constraints**: Fail closed (G-3): every failed, absent or malformed input gives `Unavailable` with only registered defaults and no revision; an expired snapshot is never extended. Deterministic: `BucketV1` is fully specified and pinned by vectors (D-260-3). Logs carry reason codes only, never plan names, overrides or flag values.

**Scale/Scope**: 2 source files from the spec's Design list, ≤ 256 definitions per snapshot, about 6 test classes, and (only if absent) 2 project files, 1 service solution file and 2 `Atlas.Services.slnx` entries (research R-2).

No NEEDS CLARIFICATION remains (see [research.md](research.md)). Seven owner-facing open items are listed below. None blocks the plan.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design                     | Post-design                    | Notes                                                                                                                                                                                                                                                                                                                         |
| -------------------------- | ------------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency         | ⚠ Pass with dependency         | AC-260-1 to AC-260-5 run as `dotnet test` in `apps/atlas-services/feature-flag-service/` on GitHub-hosted Actions ([quickstart.md](quickstart.md)). The services job belongs to the workflows owner. Nothing runs on local compute, a VM or the cluster.                                                                      |
| G-2 No secrets in Git      | Pass                           | Pass                           | No credentials, keys or connection strings. Tests use in-process fakes only.                                                                                                                                                                                                                                                  |
| G-3 Fail closed            | Pass                           | Pass                           | Whole-snapshot rejection, unrecognised plan → disabled, invalid override → unavailable, no stale cache, unregistered default → disabled, exceptions → unavailable (research R-4, R-6, R-7, R-9, R-12).                                                                                                                        |
| G-4 Additive cloud IAM     | N/A                            | N/A                            | No cloud resources.                                                                                                                                                                                                                                                                                                           |
| G-5 Approval gates         | Pass                           | Pass                           | No deploy and no image.                                                                                                                                                                                                                                                                                                       |
| G-6 One owner per contract | ⚠ Pass with recorded exception | ⚠ Pass with recorded exception | This service owns `feature_flags` and the BucketV1 algorithm ([contracts/](contracts/)). `tenant_settings` is read through the transitional `Atlas.TenantSettings.Contracts`, and `tenants.commercialPlan` through `Atlas.Data`'s `TenantRegistration`. Both are existing published contracts; no new shared types are added. |
| G-7 Reproducible builds    | ⚠ Pass with dependency         | ⚠ Pass with dependency         | Exact package pins and committed `packages.lock.json`, generated on a hosted run (O-5).                                                                                                                                                                                                                                       |
| G-8 One spec, one concern  | Pass                           | Pass                           | Concern: flag decision logic only. Names concrete artifacts, no other spec.                                                                                                                                                                                                                                                   |
| Execution & merge          | Pass                           | Pass                           | No merge authority assumed.                                                                                                                                                                                                                                                                                                   |

**Gate result**: PASS. Two CI-owner dependencies and one inherited G-6 exception; no unjustified violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/260-flag-evaluation/
├── spec.md              # symlink → specs/260-flag-evaluation.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1 (canonical field rules)
├── quickstart.md        # Phase 1
├── contracts/
│   ├── stored-documents.md  # collections, ownership, snapshot shape, operator replace
│   ├── engine-api.md        # internal C# surface for the RPC host and settings writer
│   └── bucket-v1.md         # rollout hash, variant selection, reference vectors
└── tasks.md             # Phase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
apps/atlas-services/
├── Atlas.Services.slnx                           # + 2 entries, only if absent
└── feature-flag-service/
    ├── Atlas.FeatureFlagService.slnx             # only if absent
    ├── src/
    │   ├── Atlas.FeatureFlagService.csproj       # only if absent (library SDK; research R-2)
    │   ├── packages.lock.json
    │   ├── FlagEngine.cs        # document types, Validate, FlagSnapshotCache, EvaluateAsync, BucketV1, CacheRevision
    │   └── FlagDefaults.cs      # FlagDefault, FlagDefaults (BuiltIn, Get, Unavailable)
    └── tests/
        ├── Atlas.FeatureFlagService.Tests.csproj
        ├── packages.lock.json
        ├── Fixtures/ScriptedRepository.cs        # queued DataResult fake with read counter
        ├── Fixtures/Snapshots.cs                 # Usage snapshot builder and mutators
        ├── SnapshotValidationTests.cs            # AC-260-1, R-260-1..3, R-260-12
        ├── FlagPrecedenceTests.cs                # AC-260-2, R-260-5..8
        ├── BucketV1Tests.cs                      # AC-260-3, R-260-9
        ├── FlagSnapshotCacheTests.cs             # AC-260-4, R-260-4
        ├── CacheRevisionTests.cs                 # AC-260-5, R-260-11
        └── FlagDefaultsTests.cs                  # R-260-10
```

**Structure Decision**: The spec places the two files directly in
`feature-flag-service/src/`, and the AC runs `dotnet test` in
`feature-flag-service/`, so tests sit in a sibling `tests/` folder and a
service-level `.slnx` ties them together. Project files are created only if
the assumed service project is missing.

## Port map (source → target)

The existing `apps/feature-flag-service/` tree is a reference implementation. The spec alone defines what "done" means.

| Source (existing tree)                                                                                                                    | Target             | Change                                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/FlagEngine.cs` types, `Validate`, `BucketV1`                                                                                         | `FlagEngine.cs`    | Kept, with explicit reason codes (`SnapshotCheck`), `long` weight sum, blank-key/variant rejection and `IsPlanKey` shared with recognition.                                                                                                     |
| `src/FlagEngine.cs` `FlagEngine`                                                                                                          | `FlagEngine.cs`    | Returns `FlagEvaluation` instead of proto `EvaluateResponse`. Reads overrides on every evaluation, including unrecognised plans (O-4). Validates every editable override, including kill-switched ones. Catches read exceptions as unavailable. |
| `src/FlagEngine.cs` cache revision (JSON of anonymous object, upper hex)                                                                  | `FlagEngine.cs`    | Length-prefixed encoding with a domain tag, lower hex (research R-10).                                                                                                                                                                          |
| `src/FlagEngine.cs` `FlagSnapshotCache`                                                                                                   | `FlagEngine.cs`    | Kept; behaviour matches R-260-4.                                                                                                                                                                                                                |
| `src/FlagDefaults.cs`                                                                                                                     | `FlagDefaults.cs`  | Proto types replaced by `FlagValue`/`FlagEvaluation`; registration validated.                                                                                                                                                                   |
| `src/FlagOverrideValidator.cs`, `FlagEvaluation.cs`, `AccessTokens.cs`, `Program.cs`, `TenantConfigRead.cs`, `SettingsWriter*.cs`, `ops/` | —                  | Out of scope (other concerns).                                                                                                                                                                                                                  |
| `tests/FlagEngineTests.cs` bucket vectors                                                                                                 | `BucketV1Tests.cs` | Carried, plus an independent check (O-6).                                                                                                                                                                                                       |

## Open items for the owner (non-blocking)

- **O-1 (Stack vs. scope)**: Grpc.AspNetCore and MongoDB.Driver are in the
  Stack but not referenced; the engine returns domain types (research R-1).
- **O-2 (project scaffolding)**: The spec assumes the service project; no
  spec delivers it. This plan creates a minimal library project, test project
  and solution entries only if absent (research R-2).
- **O-3 (override scope)**: Overrides for unknown or non-editable keys are
  ignored, not treated as invalid (research R-7).
- **O-4 (unrecognised plan still reads overrides)**: Literal R-260-4 /
  R-260-8. An invalid override therefore makes an unrecognised-plan tenant
  unavailable instead of disabled. The reference skips the read.
- **O-5 (lock files)**: `packages.lock.json` must come from a hosted run
  (G-1, G-7).
- **O-6 (bucket vectors)**: Carried from the reference suite; frozen only
  after the independent in-test implementation agrees.
- **O-7 (Usage example)**: The spec's Usage snapshot omits `tenantEditable`
  on `checkout`, which R-260-1 requires, so the example as printed is
  rejected. Fixtures add `"tenantEditable": false`. The spec owner should fix
  the example.

## Complexity Tracking

| Violation                                                                         | Why Needed                                                                                | Simpler Alternative Rejected Because                                                                          |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| G-6: `tenant_settings` read through transitional `Atlas.TenantSettings.Contracts` | The overrides live in a tenant document shared with the settings writer and config reader | A private copy of the type would fork a stored contract. Moving it is the recorded building-blocks follow-up. |
| G-1 / G-7 dependency on CI configuration owned elsewhere                          | ACs must run on hosted Actions                                                            | Adding workflow files here would break G-8 and the workflows owner's single ownership.                        |
