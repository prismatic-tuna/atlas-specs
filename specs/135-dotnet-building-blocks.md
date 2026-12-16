# SPEC-135: .NET building blocks

| Field    | Value                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                          |
| Phase    | Monorepo                                                                                                                       |
| Assumes  | An `apps/atlas-services/` folder                                                                                               |
| Delivers | `apps/atlas-services/Directory.Build.props`, `apps/atlas-services/Atlas.Services.slnx`, `apps/atlas-services/building-blocks/` |

## Context

The .NET services share a data layer and two contracts projects. This spec
ports them as building blocks inside `apps/atlas-services/`, with shared build
settings, so AuthService and FeatureFlagService start on a tested
foundation.

## Goals

- The data layer and contracts ported, building with warnings as errors.
- Contract tests passing on both providers with no skipped tests.

## Out of scope

- npm shared code.
- Moving the contracts types into their owning services and replacing shared
  database reads with gRPC calls. That is a behaviour change with its own
  design.

## Requirements

| ID      | Requirement                                                                                                                                                                       |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-135-1 | Shared .NET code MUST be technical (data access, transport) or a published contract. Business logic MUST live in exactly one service.                                             |
| R-135-2 | Services MUST reference building blocks by relative `ProjectReference`; building blocks MUST NOT reference services.                                                              |
| R-135-3 | `apps/atlas-services/Directory.Build.props` MUST set the target framework (.NET 10), nullable enabled and warnings as errors for every project.                                   |
| R-135-4 | `Atlas.Data` MUST keep its contract: Memory and Mongo providers behind `Atlas.Data.Abstractions`; tenant access only after admission; fail closed on a missing or invalid tenant. |
| R-135-5 | `Atlas.Auth.Contracts` and `Atlas.TenantSettings.Contracts` MUST be marked transitional in their README, with the follow-up that moves them to their owners.                      |
| R-135-6 | The contract test suites MUST run against a disposable Mongo replica set and MUST report zero skipped tests.                                                                      |

## Design

```
apps/atlas-services/
├── Directory.Build.props
├── Atlas.Services.slnx
└── building-blocks/
    ├── Atlas.Data.Abstractions/
    ├── Atlas.Data/
    ├── Atlas.Data.InMemory/
    ├── Atlas.Data.MongoDb/
    ├── Atlas.Data.Tests/
    ├── Atlas.Data.Contracts.Tests/
    ├── Atlas.Auth.Contracts/            # transitional
    └── Atlas.TenantSettings.Contracts/  # transitional
```

> **D-135-1** Contracts stay in building blocks for now. _Reason:_ moving
> them requires replacing direct cross-service database reads with gRPC,
> which is a behaviour change, not a move.

> **D-135-2** "Building blocks", not `libs/` or `packages/`. _Reason:_ in a
> microservice layout, shared code is a small set of technical blocks, not a
> general library tree.

## Acceptance criteria

| ID       | Check                                                                                  | How it runs                                                                 |
| -------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| AC-135-1 | The solution builds with warnings as errors                                            | `dotnet build Atlas.Services.slnx` in `apps/atlas-services/`                |
| AC-135-2 | `Atlas.Data` and contracts tests pass on Memory and on a Mongo replica set; zero skips | `dotnet test` + `assert-dotnet-no-skips.py` with `ATLAS_TEST_MONGO_URL` set |
| AC-135-3 | A building block that references a service fails the build                             | reference-direction check script                                            |

## Risks

| Risk                                   | Mitigation                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| Mongo contract tests are slow or flaky | Run only when building blocks or a service change; keep the zero-skip guard. |
| Contracts become permanent             | R-135-5 records the follow-up in each contracts README.                      |
