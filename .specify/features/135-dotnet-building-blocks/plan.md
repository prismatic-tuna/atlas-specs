# Implementation Plan: .NET building blocks (SPEC-135)

**Branch**: `135-dotnet-building-blocks` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/135-dotnet-building-blocks/spec.md`
(symlink to `specs/135-dotnet-building-blocks.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

This plan ports the eight shared .NET projects from `atlas-monorepo`
(`packages/dotnet/`) into `apps/atlas-services/building-blocks/` of the new
`atlas-workspace` repository. Behaviour does not change:

- the Memory and Mongo providers stay behind `Atlas.Data.Abstractions`
- tenant access still requires admission and fails closed
- the two contract projects keep their V1 types

Three root files are added:

- `Directory.Build.props` sets `net10.0`, nullable and warnings as errors for
  every project. Guard targets stop overrides and wrong-direction references.
- `global.json` pins one exact SDK with `rollForward: disable`.
- `Atlas.Services.slnx` lists the projects.

Acceptance is shown by:

- `dotnet build` and `dotnet test` of the solution against a disposable Mongo
  replica set
- a zero-skip TRX check
- two `check-*.sh` scripts that find themselves by name

The Mongo test gate now fails closed: a missing database is a failure, not a
skip. The test variable becomes `ATLAS_TEST_MONGO_URL`, as AC-135-2 names it.

## Technical Context

**Language/Version**: C# on .NET 10 (`net10.0`). The SDK is pinned to one
exact GA 10.0.1xx patch in `global.json`. The patch number is looked up from
the official release metadata at implementation time
([research R2](research.md#r2-exact-net-sdk-version-for-globaljson-was-needs-clarification)).
Check scripts use Bash 5 and Python 3.

**Primary Dependencies**:

- `MongoDB.Driver` 3.14.1
- the ASP.NET Core shared framework (`Atlas.Data`)
- for tests: `xunit` 2.9.3, `xunit.runner.visualstudio` 3.1.4 and
  `Microsoft.NET.Test.Sdk` 17.14.1

`Grpc.AspNetCore` 2.76 and `Microsoft.IdentityModel.JsonWebTokens` 8.23 are
repository pins that building blocks do not use
([R1](research.md#r1-what-the-stack-field-means-for-this-spec)).

**Storage**: MongoDB replica set (the Mongo provider), or in-process memory
(the Memory provider). Tests use a disposable replica set only.

**Testing**: xUnit provider contract suites (`Atlas.Data.Contracts.Tests`, run
by `Atlas.Data.Tests`) on both providers, with TRX and
`assert-dotnet-no-skips.py`. Static checks: `check-reference-direction.sh` and
`check-contract-owners.sh`. MSBuild guard targets give `ATLAS001` and
`ATLAS002`.

**Target Platform**: GitHub-hosted `ubuntu-24.04` Actions runners. The
libraries are consumed by Linux ASP.NET Core services.

**Project Type**: Set of shared libraries: data access, provider contract
tests and published contracts.

**Performance Goals**: None set by the spec. Ported behaviour is unchanged.
The Mongo suites should run only when `apps/atlas-services/**` changes (spec
risk mitigation). Path filtering is configured in CI, not here.

**Constraints**:

- warnings as errors
- exact SDK with no roll-forward
- lock files restored in locked mode on Actions
- no building block references a service
- hosted runners only (G-1)
- the Mongo tests never touch a non-disposable database
- no behaviour change beyond the test gate (R6) and the test variable name (R5)

**Scale/Scope**: 8 projects (4 data libraries, 2 contracts, 1 test library
(`Atlas.Data.Contracts.Tests`) and 1 test project), about 50 C# files. Added: 3 root files, 3 scripts, 1 new README, 8 lock files.

No NEEDS CLARIFICATION remains. The one unknown, the exact SDK patch, is
resolved by a fixed selection rule
([R2](research.md#r2-exact-net-sdk-version-for-globaljson-was-needs-clarification)).
Open items for other areas are listed at the end of this plan.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Status | How the plan complies                                                                                                                                                                                                       |
| -------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only               | PASS*  | Every AC command runs on hosted runners ([quickstart](quickstart.md)). Lock files are generated on a hosted runner, not on local compute. *The zero-skip script and SDK install still need CI wiring (O-1, O-2)             |
| G-2 No secrets in Git            | PASS   | `ATLAS_TEST_MONGO_URL` points at a disposable, credential-free loopback replica set in CI. No `.env` is added. The fallback to the application `MONGODB_URI` is removed                                                     |
| G-3 Fail closed                  | PASS   | The provider gate fails instead of skipping. Scripts exit 2 on environment errors. Guard targets fail the build. Admission behaviour (`DataStatus.Failed` default, `InvalidTenant`, `Unavailable`) is ported unchanged      |
| G-4 Additive cloud IAM           | N/A    | No cloud resources                                                                                                                                                                                                          |
| G-5 Approval gates               | PASS   | Nothing deploys. Libraries only                                                                                                                                                                                             |
| G-6 One owner per contract       | PASS   | `AtlasContractOwner` and the README `Owner:` line are checked by `check-contract-owners.sh` ([contract](contracts/contract-projects.md))                                                                                    |
| G-7 Reproducible builds          | PASS*  | Exact SDK, exact package versions, committed `packages.lock.json`, and locked-mode restore on Actions. *Lock-file bootstrap needs one hosted run (O-3)                                                                      |
| G-8 One spec, one concern        | PASS   | Only `apps/atlas-services/{Directory.Build.props,global.json,Atlas.Services.slnx,building-blocks/}` is delivered. Workflow and Dockerfile changes are left to their own areas and are named here as concrete artifacts only |
| Execution and merge requirements | PASS   | No local builds or tests. A green run does not authorise a merge                                                                                                                                                            |

**Post-design re-check (after Phase 1)**: No new violations. The design
adds three scripts and one README inside `building-blocks/`. These are
within the spec's Delivers. The asterisked items depend on wiring outside
this spec and are tracked as open items, not violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/135-dotnet-building-blocks/
├── spec.md                  # symlink to the approved spec (read-only)
├── plan.md                  # this file
├── research.md              # Phase 0
├── data-model.md            # Phase 1
├── quickstart.md            # Phase 1
├── contracts/
│   ├── build-settings.md    # global.json, Directory.Build.props, slnx, package pins
│   ├── checks.md            # check scripts, zero-skip script, test-run contract
│   └── contract-projects.md # owner markers, README sections, V1 surface
└── tasks.md                 # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

The target is the `atlas-workspace` repository. The source to port is
`packages/dotnet/` in `atlas-monorepo`.

```text
apps/atlas-services/
├── Directory.Build.props                 # R-135-3 settings, lock files, ATLAS001/ATLAS002 guards
├── global.json                           # exact SDK, rollForward: disable (R-135-7)
├── Atlas.Services.slnx                   # 8 projects in /building-blocks/
└── building-blocks/
    ├── check-reference-direction.sh      # AC-135-3 (+ nested settings, overrides)
    ├── check-contract-owners.sh          # R-135-5
    ├── assert-dotnet-no-skips.py         # AC-135-2, ported unchanged
    ├── Atlas.Data.Abstractions/          # *.cs, .csproj, packages.lock.json
    ├── Atlas.Data/                       # + README.md (data-layer guide, moved here)
    ├── Atlas.Data.InMemory/              # README links -> ../Atlas.Data/README.md
    ├── Atlas.Data.MongoDb/               # README links -> ../Atlas.Data/README.md
    ├── Atlas.Data.Tests/                 # migrations.lock (byte-identical), new anchor path
    ├── Atlas.Data.Contracts.Tests/       # fail-closed provider gate, Provider trait, README
    ├── Atlas.Auth.Contracts/             # + README.md (new), AtlasContractOwner=auth-service
    └── Atlas.TenantSettings.Contracts/   # README Owner line, AtlasContractOwner=feature-flag-service
```

**Structure Decision**:

- Use the spec's Design → Files tree as written.
- Each project keeps its source folder name and its reference graph
  ([data-model E2](data-model.md#e2-reference-graph)).
- The three scripts sit at the top of `building-blocks/`. The target root has
  no `scripts/` folder. A `check-*.sh` name is found by convention, with no
  workflow change.
- Nx `project.json` files and the local `.gitignore` are dropped
  ([R11](research.md#r11-files-that-are-not-ported-or-that-change-form)).

**Port changes** (the only differences from the source):

1. Delete `TargetFramework`, `Nullable`, `ImplicitUsings` and
   `TreatWarningsAsErrors` from each `.csproj`.
2. Add `AtlasContractOwner` and `Description` to both contract projects.
3. Change the test variable `ATLAS_TEST_MONGODB_URI` to
   `ATLAS_TEST_MONGO_URL` and drop the `MONGODB_URI` fallback in the tests
   (`MongoContract`, `TenantSettingsContract`).
4. Make `ProviderEnvironmentGate` emit failing cases instead of skipped ones,
   and add `[Trait("Provider", …)]`.
5. Change the `AssertAnchor` path to
   `apps/atlas-services/building-blocks/Atlas.Data.Tests/migrations.lock`.
6. Update README links and the `dotnet test` instructions.
7. Add `packages.lock.json` for each project.

## Complexity Tracking

No constitution violations to justify.

## Open items for the spec owner and other areas

These are outside this spec's Delivers. They are named here as concrete
artifacts so tasks and reviewers can follow them. Without them, AC evidence
on hosted CI is incomplete.

- **O-1 Zero-skip assertion in CI.** The `.NET` services job in
  `.github/workflows/ci.yml` must run `dotnet test` with a TRX logger, then
  `building-blocks/assert-dotnet-no-skips.py`. It must also fetch
  `origin/main`, which the migration-lock anchor needs. The fail-closed gate
  (R6) already prevents provider skips without this step, but AC-135-2 names
  the script.
- **O-2 SDK install from `global.json`.** With `rollForward: disable`, CI
  must install the SDK with `global-json-file: apps/atlas-services/global.json`
  instead of `10.0.x`. The SDK image tag in
  `apps/atlas-services/*/Dockerfile` must match the pinned version.
- **O-3 Lock-file bootstrap.** The first `packages.lock.json` set must come
  from a restore on a hosted runner, for example a non-locked restore whose
  lock files are uploaded as an artifact and committed. No local machine or
  cluster may generate them.
- **O-4 Spec wording.** AC-135-2 names `ATLAS_TEST_MONGO_URL`, while the
  source and its CI use `ATLAS_TEST_MONGODB_URI`. This plan follows the spec
  ([R5](research.md#r5-test-database-variable-atlas_test_mongo_url)). Services
  ported later must use the same name. If the owner prefers the old name, the
  spec needs a revision; this plan does not edit it.
