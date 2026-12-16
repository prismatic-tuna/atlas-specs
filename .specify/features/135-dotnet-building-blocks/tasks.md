---
description: "Task list for SPEC-135 .NET building blocks"
---

# Tasks: .NET building blocks (SPEC-135)

**Input**: Design documents from `.specify/features/135-dotnet-building-blocks/`
(`spec.md` is a read-only symlink to `specs/135-dotnet-building-blocks.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (build-settings.md, checks.md, contract-projects.md), quickstart.md

**Tests**: The spec does not ask for TDD, so there is no "write failing tests first" step. The provider contract suites, the zero-skip check and the check scripts are deliverables themselves (R-135-6, AC-135-2, AC-135-3). They are listed as implementation tasks.

**Organization**: Tasks are grouped by user story. The spec has no user-story section. The stories below come from its Goals, Requirements and Acceptance criteria. Their priorities follow the order of the spec's Goals.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on unfinished tasks)
- **[Story]**: The user story the task belongs to (US1–US4)
- Each description gives the exact file path

## Path and execution conventions

- **Target repository**: `atlas-workspace`. Every path that starts with `apps/atlas-services/` is in that repository.
- **Source to port**: `packages/dotnet/<Project>/…` and `scripts/assert-dotnet-no-skips.py` in `atlas-monorepo`. The data-layer guide is `docs/data-layer.md` in `atlas-monorepo`.
- **"Port unchanged"** means a byte-identical copy of the source file to the same relative path under `apps/atlas-services/building-blocks/`.
- **No local builds, tests or restores** (G-1, AGENTS.md). Run every `dotnet`, check-script and lock-file step on a GitHub-hosted Actions runner. If hosted Actions is unavailable, queue or escalate. Never use agent compute, a VM or the shared GKE cluster.
- **Citations**: `data-model.md E<n>.<field>` refers to a field of an entity in [data-model.md](data-model.md). The entities are: E1 = Building-block project, E2 = Reference graph, E3 = Contract ownership, E4 = Build settings, E5 = Tenant access, E6 = Test run. The constraint is defined there; tasks state only what they add to it.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the target layout and pin the SDK

- [ ] T001 Create the folder `apps/atlas-services/building-blocks/` with one empty subfolder per project. The folder names come from `data-model.md E1.name`, and the layout from `data-model.md E1.path`. Do not port any Nx `project.json` or `packages/dotnet/.gitignore` ([research R11](research.md#r11-files-that-are-not-ported-or-that-change-form)).
- [ ] T002 [P] Create `apps/atlas-services/global.json` following [contracts/build-settings.md](contracts/build-settings.md) and `data-model.md E4.SDK`. Look up the newest GA 10.0.1xx patch in Microsoft's official .NET 10 release metadata on the day of implementation ([research R2](research.md#r2-exact-net-sdk-version-for-globaljson-was-needs-clarification)). Set `"allowPrerelease": false`. Record the version and its release date for the PR description (T044).
- [ ] T003 [P] Check that the root `.gitignore` of `atlas-workspace` ignores `bin/` and `obj/` (R11). It is outside this spec's Delivers, so do not edit it. If the entries are missing, stop and tell the spec owner.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Set up the shared build settings and the solution that every project relies on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 Create `apps/atlas-services/Directory.Build.props` with the properties from `data-model.md E4.TargetFramework`, `E4.Nullable`, `E4.TreatWarningsAsErrors`, `E4.ImplicitUsings`, `E4.RestorePackagesWithLockFile` and `E4.RestoreLockedMode`. Also add `AtlasServicesRoot`, `AtlasBuildingBlocksRoot` and `IsAtlasBuildingBlock`, as defined in [contracts/build-settings.md](contracts/build-settings.md). Leave space for the guard targets that US4 adds (T037, T038).
- [ ] T005 Create `apps/atlas-services/Atlas.Services.slnx` (XML solution format) with an empty `/building-blocks/` solution folder. Each story adds its projects to it with relative `building-blocks/<Name>/<Name>.csproj` paths ([research R12](research.md#r12-solution-file)).

**Checkpoint**: Foundation ready. User story work can start.

---

## Phase 3: User Story 1 – Data layer ported and building with warnings as errors (Priority: P1) 🎯 MVP

**Goal**: Port `Atlas.Data.Abstractions`, `Atlas.Data.InMemory`, `Atlas.Data.MongoDb` and `Atlas.Data` with their behaviour unchanged (R-135-4). They take all their build settings from `Directory.Build.props` (R-135-3).

**Independent Test**: On a hosted runner, run `dotnet build Atlas.Services.slnx` from `apps/atlas-services/`. It succeeds with 0 warnings and 0 errors (AC-135-1, [quickstart](quickstart.md) Scenario 2, for these four projects). A diff against `packages/dotnet/` shows that only the project files and READMEs changed.

### Implementation for User Story 1

- [ ] T006 [P] [US1] Port `Atlas.Data.Abstractions` into `apps/atlas-services/building-blocks/Atlas.Data.Abstractions/`. Port these files unchanged: `DataResult.cs`, `DueIndexAttribute.cs`, `EntityAttribute.cs`, `IRepository.cs`, `ITenantContext.cs`, `IUnitOfWork.cs`, `RepositoryFilter.cs`, `TenantAdmission.cs`, `TenantIndexManifest.cs` and `TenantRegistry.cs`. Their behaviour is frozen by `data-model.md E5.DataStatus`, `E5.TenantState` and `E5.Admission rule`. Copy `Atlas.Data.Abstractions.csproj` and remove `TargetFramework`, `Nullable`, `ImplicitUsings` and `TreatWarningsAsErrors` (`data-model.md E1.overrides`). Keep the `InternalsVisibleTo` entries listed in `data-model.md E2`.
- [ ] T007 [P] [US1] Port `Atlas.Data.InMemory` into `apps/atlas-services/building-blocks/Atlas.Data.InMemory/`. Port these files unchanged: `DataOperation.cs`, `EntityModel.cs`, `InMemoryRepository.cs`, `InMemoryStore.cs` and `InMemoryUnitOfWork.cs`. Copy `Atlas.Data.InMemory.csproj` with the same removals (`data-model.md E1.overrides`). Keep the `ProjectReference` to `../Atlas.Data.Abstractions/Atlas.Data.Abstractions.csproj` and the `InternalsVisibleTo` entries (`data-model.md E2`).
- [ ] T008 [P] [US1] Port `Atlas.Data.MongoDb` into `apps/atlas-services/building-blocks/Atlas.Data.MongoDb/`. Port these files unchanged: `MongoCommit.cs`, `MongoDatabaseRegistry.cs`, `MongoEntity.cs`, `MongoOperation.cs`, `MongoRepository.cs`, `MongoSettings.cs`, `MongoUnitOfWork.cs` and `MongoWrite.cs`. `MongoSettings.UriVariable` stays `"MONGODB_URI"` ([research R5](research.md#r5-test-database-variable-atlas_test_mongo_url)). Copy `Atlas.Data.MongoDb.csproj` with the same removals (`data-model.md E1.overrides`). Keep `MongoDB.Driver` at an exact version (`data-model.md E1.packageReferences`; the version is in [contracts/build-settings.md](contracts/build-settings.md) "Package pins"). Keep the `ProjectReference` and the `InternalsVisibleTo` entries (`data-model.md E2`).
- [ ] T009 [P] [US1] Port `Atlas.Data` into `apps/atlas-services/building-blocks/Atlas.Data/`. Port these files unchanged: `AtlasDataExtensions.cs`, `DataSettings.cs`, `TenantMigrationPlan.cs`, `TenantProvisioningCoordinator.cs`, `TenantProvisioningCoordinator.Adoption.cs`, `TenantProvisioningCoordinator.Inventory.cs` and `TenantWorkHealthCheck.cs`. `TenantState` transitions stay as they are (`data-model.md E5.TenantState`). Copy `Atlas.Data.csproj` with the same removals (`data-model.md E1.overrides`). Keep the three `ProjectReference`s, the `Microsoft.AspNetCore.App` `FrameworkReference` and `InternalsVisibleTo Atlas.Data.Tests` (`data-model.md E2`).
- [ ] T010 [P] [US1] Move the data-layer guide from `atlas-monorepo` `docs/data-layer.md` to `apps/atlas-services/building-blocks/Atlas.Data/README.md`. Rewrite any relative links in it so they resolve inside `apps/atlas-services/building-blocks/`. Rewrite any `packages/dotnet/` paths in it to `apps/atlas-services/building-blocks/` (R11).
- [ ] T011 [P] [US1] Port `Atlas.Data.InMemory/README.md` to `apps/atlas-services/building-blocks/Atlas.Data.InMemory/README.md`. Repoint the `../../../docs/data-layer.md` link to `../Atlas.Data/README.md` (R11). Change nothing else.
- [ ] T012 [P] [US1] Port `Atlas.Data.MongoDb/README.md` to `apps/atlas-services/building-blocks/Atlas.Data.MongoDb/README.md`. Repoint the `../../../docs/data-layer.md` link to `../Atlas.Data/README.md` (R11). Change nothing else.
- [ ] T013 [US1] Add the four data projects (Abstractions, InMemory, MongoDb, Data) to the `/building-blocks/` folder in `apps/atlas-services/Atlas.Services.slnx`. This depends on T005–T009.
- [ ] T014 [US1] Get `packages.lock.json` for the four data projects from a restore on a GitHub-hosted runner, and commit them next to each `.csproj`, for example `apps/atlas-services/building-blocks/Atlas.Data.MongoDb/packages.lock.json` (`data-model.md E1.lockFile`). For example, run a bootstrap restore with `-p:RestoreLockedMode=false` and upload the files as an artifact (plan O-3). Never generate them on agent compute.
- [ ] T015 [US1] Check R-135-4 by review: compare every `*.cs` file under `apps/atlas-services/building-blocks/Atlas.Data*/` (excluding the test projects) with `packages/dotnet/` and confirm they are byte-identical. `data-model.md E5.DataStatus`, `E5.TenantState` and `E5.Admission rule` require that nothing changes. Record the result for the PR description (T044).

**Checkpoint**: The data layer builds on a hosted runner with warnings as errors.

---

## Phase 4: User Story 2 – Published contracts with one named owner (Priority: P1)

**Goal**: Port `Atlas.Auth.Contracts` (owner `auth-service`) and `Atlas.TenantSettings.Contracts` (owner `feature-flag-service`) with their V1 surface unchanged. Name the owner in the project file and the README, and check it with a script (R-135-5, G-6).

**Independent Test**: On a hosted runner, `apps/atlas-services/building-blocks/check-contract-owners.sh` exits `0`. Removing either owner marker makes it exit `1` ([quickstart](quickstart.md) Scenario 6). `dotnet build Atlas.Services.slnx` still succeeds.

**Depends on**: US1 (`Atlas.Auth.Contracts` → `Atlas.Data.Abstractions`; `Atlas.TenantSettings.Contracts` → `Atlas.Data`, see `data-model.md E2`).

### Implementation for User Story 2

- [ ] T016 [P] [US2] Port `Atlas.Auth.Contracts` into `apps/atlas-services/building-blocks/Atlas.Auth.Contracts/`. Port `V1/MembershipDoc.cs` unchanged (`data-model.md E3.Published types (V1)`; the public surface is in [contracts/contract-projects.md](contracts/contract-projects.md)). Copy `Atlas.Auth.Contracts.csproj` with the removals from `data-model.md E1.overrides`. Add `<AtlasContractOwner>auth-service</AtlasContractOwner>` and the exact `<Description>` from contract-projects.md (`data-model.md E1.owner`, `E1.kind`, `E3.Owner`). Keep the `ProjectReference` to `../Atlas.Data.Abstractions/Atlas.Data.Abstractions.csproj`.
- [ ] T017 [P] [US2] Write the new `apps/atlas-services/building-blocks/Atlas.Auth.Contracts/README.md`. The first line after the title is `` Owner: `auth-service` `` (`data-model.md E3.Owner`). Then add the change rule, what the project publishes (`data-model.md E3.Published types (V1)`) and the follow-up, in the order given in [contracts/contract-projects.md](contracts/contract-projects.md) "README sections".
- [ ] T018 [P] [US2] Port `Atlas.TenantSettings.Contracts` into `apps/atlas-services/building-blocks/Atlas.TenantSettings.Contracts/`. Port `V1/PublishedLogo.cs`, `V1/SettingsAuditCommit.cs`, `V1/SettingsAuditEvent.cs`, `V1/TenantSettingsDocument.cs` and `V1/TenantSettingsPolicy.cs` (which contains `TenantSettingsRegistryReader`) unchanged (`data-model.md E3.Published types (V1)`). Copy `Atlas.TenantSettings.Contracts.csproj` with the removals from `data-model.md E1.overrides`. Add `<AtlasContractOwner>feature-flag-service</AtlasContractOwner>` and the exact `<Description>` from contract-projects.md (`data-model.md E1.owner`, `E1.kind`, `E3.Owner`). Keep the `ProjectReference` to `../Atlas.Data/Atlas.Data.csproj`.
- [ ] T019 [P] [US2] Port `Atlas.TenantSettings.Contracts/README.md` to `apps/atlas-services/building-blocks/Atlas.TenantSettings.Contracts/README.md`. Insert `` Owner: `feature-flag-service` `` as the first line after the title (`data-model.md E3.Owner`). Add the change rule, the "what it publishes" section (`data-model.md E3.Published types (V1)`) and the follow-up section. Keep the existing usage text. Repoint any data-layer guide links to `../Atlas.Data/README.md`.
- [ ] T020 [US2] Write `apps/atlas-services/building-blocks/check-contract-owners.sh` (Bash 5) as specified in [contracts/checks.md](contracts/checks.md) "check-contract-owners.sh". Check every `building-blocks/*.Contracts/*.csproj` against its `README.md`, using the expected pairs in `data-model.md E3.Owner`. Use exit codes `0`, `1` and `2`; it must never exit `0` on an environment error (G-3). Find the repository root with `git rev-parse --show-toplevel`. Commit the file with mode `100755`.
- [ ] T021 [US2] Check R-135-1 by review of `apps/atlas-services/building-blocks/Atlas.TenantSettings.Contracts/V1/TenantSettingsPolicy.cs` (the watch item in [research R9](research.md#r9-r-135-1-audit-of-the-ported-code)). Confirm it holds only storage registration and policy verification, not flag evaluation or authorization logic. Record the finding for the PR description (T044). If you find business logic, do not move it in this port. Escalate to the spec owner instead.
- [ ] T022 [US2] Add the two contract projects to `/building-blocks/` in `apps/atlas-services/Atlas.Services.slnx`. This depends on T013.
- [ ] T023 [US2] Get `apps/atlas-services/building-blocks/Atlas.Auth.Contracts/packages.lock.json` and `apps/atlas-services/building-blocks/Atlas.TenantSettings.Contracts/packages.lock.json` from a hosted-runner restore, as in T014 (`data-model.md E1.lockFile`).

**Checkpoint**: The contracts build, and the owner check passes on a hosted runner.

---

## Phase 5: User Story 3 – Contract tests pass on both providers with zero skips (Priority: P2)

**Goal**: Port `Atlas.Data.Contracts.Tests` and `Atlas.Data.Tests` so that the Memory and Mongo suites run against a disposable replica set (`ATLAS_TEST_MONGO_URL`). A missing database fails the tests instead of skipping them. The zero-skip TRX check passes (R-135-6, AC-135-2).

**Independent Test**: On a hosted runner with a disposable replica set, `dotnet test Atlas.Services.slnx` followed by `assert-dotnet-no-skips.py` prints `<n> passed, zero skips`. With `ATLAS_TEST_MONGO_URL` unset, the Mongo cases fail with the required message ([quickstart](quickstart.md) Scenario 3 and its negative check).

**Depends on**: US1, and US2 for `Atlas.TenantSettings.Contracts`, which `Atlas.Data.Tests` references (`data-model.md E2`).

### Implementation for User Story 3

- [ ] T024 [P] [US3] Port `atlas-monorepo` `scripts/assert-dotnet-no-skips.py` unchanged to `apps/atlas-services/building-blocks/assert-dotnet-no-skips.py`. It must meet `data-model.md E6.Pass condition` and `E6.Report` ([contracts/checks.md](contracts/checks.md)).
- [ ] T025 [P] [US3] Port `Atlas.Data.Contracts.Tests` into `apps/atlas-services/building-blocks/Atlas.Data.Contracts.Tests/`. Port `InvalidUniqueDocuments.cs`, `RepositoryContract.cs`, `TenantIsolationContract.cs`, `TenantMigrationContract.cs` and `TenantProvisioningContract.cs` unchanged. They exercise `data-model.md E5.Admission rule`. Copy `Atlas.Data.Contracts.Tests.csproj` with the removals from `data-model.md E1.overrides`. Keep `xunit` at an exact version (`data-model.md E1.packageReferences`) and the two `ProjectReference`s (`data-model.md E2`). The project kind is `test-library` (`data-model.md E1.kind`).
- [ ] T026 [US3] Port `ProviderTestAttributes.cs` to `apps/atlas-services/building-blocks/Atlas.Data.Contracts.Tests/ProviderTestAttributes.cs` and make `ProviderEnvironmentGate` fail closed (`data-model.md E6.Missing ATLAS_TEST_MONGO_URL`). When the variable is missing, return a failing test case, for example xUnit v2 `ExecutionErrorTestCase`, instead of `XunitSkippedDataRowTestCase`. Its message is exactly `Set ATLAS_TEST_MONGO_URL to a disposable replica set.` Rename `Skip` to a name that matches the new behaviour. Keep `RequiresProviderEnvironmentAttribute`, `ProviderFactAttribute` and `ProviderTheoryAttribute` and their discoverers public as they are now ([research R6](research.md#r6-zero-skips-r-135-6-ac-135-2)). This depends on T025.
- [ ] T027 [P] [US3] Port `Atlas.Data.Contracts.Tests/README.md` to `apps/atlas-services/building-blocks/Atlas.Data.Contracts.Tests/README.md` and rewrite its run instructions. Use the `dotnet test Atlas.Services.slnx` command from `apps/atlas-services/` and the variable `ATLAS_TEST_MONGO_URL` (`data-model.md E6.Providers`). Remove the `MONGODB_URI` fallback. State that a missing variable fails the Mongo cases (`data-model.md E6.Missing ATLAS_TEST_MONGO_URL`). Add the Memory-only `--filter Provider=Memory` run and say it is not acceptance evidence. Add that services ported later must use the same variable name (R5).
- [ ] T028 [US3] Port `Atlas.Data.Tests` into `apps/atlas-services/building-blocks/Atlas.Data.Tests/`. Port `MigrationLock.cs` unchanged; its `AnchorFact` rule already meets `data-model.md E6.Migration lock anchor`. Also port `MongoSettingsTests.cs`, `ReadOnlyPlanRotationTests.cs`, `TenantAdmissionTests.cs` and `TenantControlPrivilegeTests.cs` unchanged. Copy `Atlas.Data.Tests.csproj` with the removals from `data-model.md E1.overrides`. Keep the `migrations.lock` copy item, the three `ProjectReference`s (`data-model.md E2`) and exact versions of `Microsoft.NET.Test.Sdk`, `xunit` and `xunit.runner.visualstudio` (`data-model.md E1.packageReferences`). The project kind is `test` (`data-model.md E1.kind`).
- [ ] T029 [P] [US3] Port `Atlas.Data.Tests/migrations.lock` byte-for-byte to `apps/atlas-services/building-blocks/Atlas.Data.Tests/migrations.lock`. Its hash chain must stay unchanged (R11, quickstart Scenario 7).
- [ ] T030 [P] [US3] Port `MongoContract.cs` to `apps/atlas-services/building-blocks/Atlas.Data.Tests/MongoContract.cs` with these changes:
  - Set `TestUriVariable = "ATLAS_TEST_MONGO_URL"`.
  - Remove `MongoSettings.UriVariable` from `[RequiresProviderEnvironment(...)]` so that `MONGODB_URI` is never a fallback (`data-model.md E6.Providers`).
  - Make sure the class reads its connection URI only from `TestUriVariable`.
  - Add `[Trait("Provider", "Mongo")]` to the class.

  Change nothing else. This depends on T028.

- [ ] T031 [P] [US3] Port `TenantSettingsContract.cs` to `apps/atlas-services/building-blocks/Atlas.Data.Tests/TenantSettingsContract.cs` with these changes:
  - Replace both `"ATLAS_TEST_MONGODB_URI"` literals with `MongoContract.TestUriVariable` (`data-model.md E6.Providers`).
  - Add `[Trait("Provider", "Memory")]` to `TenantSettingsMemoryContract` and `[Trait("Provider", "Mongo")]` to `TenantSettingsMongoContract`.

  Change nothing else. This depends on T028.

- [ ] T032 [P] [US3] Port `InMemoryContract.cs` to `apps/atlas-services/building-blocks/Atlas.Data.Tests/InMemoryContract.cs` and add `[Trait("Provider", "Memory")]` to the class. Change nothing else. This depends on T028.
- [ ] T033 [P] [US3] Port `RegistrationTests.cs` to `apps/atlas-services/building-blocks/Atlas.Data.Tests/RegistrationTests.cs`. Change the `MigrationLock.AssertAnchor` path to `apps/atlas-services/building-blocks/Atlas.Data.Tests/migrations.lock` and keep `legacyFixture: true` (R11). Change nothing else. This depends on T028.
- [ ] T034 [US3] Add `Atlas.Data.Contracts.Tests` and `Atlas.Data.Tests` to `/building-blocks/` in `apps/atlas-services/Atlas.Services.slnx`, so it lists exactly eight projects. This depends on T022.
- [ ] T035 [US3] Get `packages.lock.json` for `apps/atlas-services/building-blocks/Atlas.Data.Contracts.Tests/` and `apps/atlas-services/building-blocks/Atlas.Data.Tests/` from a hosted-runner restore, as in T014 (`data-model.md E1.lockFile`).
- [ ] T036 [US3] Search `apps/atlas-services/building-blocks/` for leftover `ATLAS_TEST_MONGODB_URI`, test-side uses of `MONGODB_URI`, and `Skip =`. The only `Skip =` allowed is the non-Actions branch of `MigrationLock.AnchorFactAttribute` (`data-model.md E6.Migration lock anchor`). Fix anything else in the file where it appears.

**Checkpoint**: On a hosted runner with a disposable replica set, both providers pass with zero skips.

---

## Phase 6: User Story 4 – Shared settings and reference direction are enforced (Priority: P3)

**Goal**: The build fails if a project overrides the shared settings (ATLAS001, R-135-3) or if a building block references a service (ATLAS002, R-135-2). A static check script enforces the same rules without the SDK (AC-135-3).

**Independent Test**: On a hosted runner, `check-reference-direction.sh` and `check-reference-direction.sh --self-test` both exit `0`. On a throwaway branch, a bad `ProjectReference` fails `dotnet build` with `ATLAS002`, and `<Nullable>disable</Nullable>` fails it with `ATLAS001` ([quickstart](quickstart.md) Scenarios 4 and 5).

**Depends on**: Phase 2 only. The self-test uses its own throwaway tree, so it does not need US1–US3. The live build checks need at least US1.

### Implementation for User Story 4

- [ ] T037 [US4] Add the `AtlasVerifyBuildSettings` target (`BeforeTargets="CoreCompile"`) to `apps/atlas-services/Directory.Build.props`. It emits error `ATLAS001` with the exact text from [contracts/build-settings.md](contracts/build-settings.md) when the effective value differs from `data-model.md E4.TargetFramework`, `E4.Nullable` or `E4.TreatWarningsAsErrors` (enforces `data-model.md E1.overrides`).
- [ ] T038 [US4] Add the `AtlasVerifyReferenceDirection` target (`BeforeTargets="ResolveProjectReferences"`) to `apps/atlas-services/Directory.Build.props`. When `IsAtlasBuildingBlock` is true, it emits error `ATLAS002` with the exact text from contracts/build-settings.md for every `ProjectReference` whose full path is outside `$(AtlasBuildingBlocksRoot)` (`data-model.md E2`, allowed direction). This depends on T037 because it edits the same file.
- [ ] T039 [P] [US4] Write `apps/atlas-services/building-blocks/check-reference-direction.sh` (Bash 5, coreutils, `realpath`; no .NET SDK, no network) as specified in [contracts/checks.md](contracts/checks.md). It runs three checks:
  - Every `ProjectReference Include` resolves inside `building-blocks/` (`data-model.md E2`).
  - There is no nested `Directory.Build.props`, `Directory.Build.targets` or `global.json` below `apps/atlas-services/`.
  - No project file sets `TargetFramework`, `TargetFrameworks`, `Nullable` or `TreatWarningsAsErrors` (`data-model.md E1.overrides`).

  Print one `<csproj>: <reason>` line per violation, then a summary. Exit `0`, `1` or `2`. Find the repository root with `git rev-parse --show-toplevel`. Commit the file with mode `100755`.

- [ ] T040 [US4] Add the `--self-test` mode to `apps/atlas-services/building-blocks/check-reference-direction.sh` as specified in contracts/checks.md. It builds a tree in `mktemp -d` where a building block references `../../some-service/Svc.csproj` and expects exit `1`. It then removes the reference and expects exit `0`. It cleans up with a `trap`. This depends on T039.

**Checkpoint**: All four stories work. The guards are verified by the hosted-run negative checks.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency, evidence and handoff

- [ ] T041 [P] Search `apps/atlas-services/` for stale `packages/dotnet` paths, `docs/data-layer.md` links and `project.json` files. Also check that each of the eight project folders has its `.csproj` and `packages.lock.json` (`data-model.md E1.path`, `E1.lockFile`). Fix any problem in the file where it appears.
- [ ] T042 [P] Confirm that no `.csproj` under `apps/atlas-services/building-blocks/` references `Grpc.AspNetCore` or `Microsoft.IdentityModel.JsonWebTokens` ([research R1](research.md#r1-what-the-stack-field-means-for-this-spec)). Confirm that every `PackageReference` uses an exact version (`data-model.md E1.packageReferences`).
- [ ] T043 Run every [quickstart.md](quickstart.md) scenario (1–7) on a GitHub-hosted Actions runner, including the negative checks for Scenarios 3–6 on a throwaway branch. Keep the run links as evidence. If hosted Actions is unavailable, queue or escalate. Do not fall back to local or cluster compute.
- [ ] T044 Write the PR description. It covers:
  - the pinned SDK version and its release date (T002)
  - the R-135-4 byte-identity result (T015)
  - the R-135-1 finding (T021)
  - confirmation that `migrations.lock` is byte-identical (T029)
  - the hosted-run evidence links (T043)
  - open items O-1 (zero-skip step and `origin/main` fetch in CI), O-2 (SDK install from `global.json` and Dockerfile SDK tag), O-3 (lock-file bootstrap) and O-4 (variable name). These go to their owning areas and are not changed here.

  State that a green run does not authorize a merge. End with the required attribution.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. Start immediately.
- **Foundational (Phase 2)**: Depends on Setup. Blocks all user stories.
- **US1 (Phase 3)**: Depends on Foundational.
- **US2 (Phase 4)**: Depends on US1, because the contract projects reference data projects (E2).
- **US3 (Phase 5)**: Depends on US1 and US2, because `Atlas.Data.Tests` references `Atlas.TenantSettings.Contracts`.
- **US4 (Phase 6)**: Depends on Foundational only. It can run alongside US1–US3. Its live-build negative checks need US1.
- **Polish (Phase 7)**: Depends on all four stories.

### Story completion order

```text
Setup → Foundational → US1 (MVP) → US2 → US3
                    └→ US4 (parallel track) ─────┘→ Polish
```

### Within each story

- Project files and sources first, then READMEs, then the `.slnx` entry, then lock files from a hosted run.
- Tasks that edit the same file run in sequence: `Atlas.Services.slnx` T005 → T013 → T022 → T034; `Directory.Build.props` T004 → T037 → T038; `check-reference-direction.sh` T039 → T040; `ProviderTestAttributes.cs` T025 → T026.

### Parallel Opportunities

- Setup: T002 and T003.
- US1: T006–T012 (seven different folders and files).
- US2: T016–T019.
- US3: T024, T025 and T027 together. After T028, T029–T033 together.
- US4: T039 can run alongside T037/T038, since they are different files.
- Polish: T041 and T042.
- US4 as a whole can run alongside US1–US3.

---

## Parallel Example: User Story 1

```bash
Task: "T006 Port Atlas.Data.Abstractions into apps/atlas-services/building-blocks/Atlas.Data.Abstractions/"
Task: "T007 Port Atlas.Data.InMemory into apps/atlas-services/building-blocks/Atlas.Data.InMemory/"
Task: "T008 Port Atlas.Data.MongoDb into apps/atlas-services/building-blocks/Atlas.Data.MongoDb/"
Task: "T009 Port Atlas.Data into apps/atlas-services/building-blocks/Atlas.Data/"
Task: "T010 Move the data-layer guide to apps/atlas-services/building-blocks/Atlas.Data/README.md"
```

## Parallel Example: User Story 2

```bash
Task: "T016 Port Atlas.Auth.Contracts with AtlasContractOwner=auth-service"
Task: "T017 Write Atlas.Auth.Contracts/README.md"
Task: "T018 Port Atlas.TenantSettings.Contracts with AtlasContractOwner=feature-flag-service"
Task: "T019 Port Atlas.TenantSettings.Contracts/README.md with the Owner line"
```

## Parallel Example: User Story 3

```bash
# After T028 (Atlas.Data.Tests project file):
Task: "T029 Port migrations.lock byte-for-byte"
Task: "T030 MongoContract.cs: ATLAS_TEST_MONGO_URL, no MONGODB_URI fallback, Provider=Mongo"
Task: "T031 TenantSettingsContract.cs: variable rename and Provider traits"
Task: "T032 InMemoryContract.cs: Provider=Memory"
Task: "T033 RegistrationTests.cs: new anchor path"
```

## Parallel Example: User Story 4

```bash
Task: "T037 AtlasVerifyBuildSettings (ATLAS001) in Directory.Build.props"
Task: "T039 check-reference-direction.sh"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) and Phase 2 (Foundational).
2. Complete Phase 3 (US1): the data layer builds with warnings as errors.
3. **STOP and VALIDATE** on a hosted runner: quickstart Scenarios 1 and 2.

### Incremental Delivery

1. Setup + Foundational → the SDK is pinned and the shared settings are in place.
2. US1 → the data layer builds (MVP).
3. US2 → the contracts and owner check are in place (completes spec Goal 1).
4. US3 → both providers pass with zero skips (completes spec Goal 2 and AC-135-2).
5. US4 → the guards are in place (AC-135-3). It can land earlier, because it is a parallel track.
6. Polish → all hosted-run evidence and the PR handoff.

### Parallel Team Strategy

After Foundational, worker A takes US1 → US2 → US3 in sequence, because of the reference graph. Worker B takes US4. Following AGENTS.md, each worker brief pins the task branch to a commit SHA and passes `agents/worker.md`.

---

## Notes

- [P] tasks touch different files and depend on no unfinished task.
- "Port unchanged" files must be byte-identical. A reviewer diffs them against `packages/dotnet/`.
- Every build, test, restore and check runs on hosted Actions only. A green run is not merge authorization.
- Do not edit `spec.md`. Raise spec wording questions (O-4) with the spec owner.
