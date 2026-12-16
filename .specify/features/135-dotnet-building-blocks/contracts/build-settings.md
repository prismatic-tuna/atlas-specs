# Contract: shared build settings

These are the interfaces every project under `apps/atlas-services/` relies
on. Values are normative. The layout of each file is illustrative.

## `apps/atlas-services/global.json` (R-135-7)

```json
{
  "sdk": {
    "version": "<exact 10.0.1xx GA version, see research R2>",
    "rollForward": "disable",
    "allowPrerelease": false
  }
}
```

| Rule                                                                | Check                                                                                                     |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `version` is three-part and exact, with no wildcards                | Reviewer, and `dotnet --version` in `apps/atlas-services/` prints exactly this value on the hosted runner |
| `rollForward` is `"disable"`                                        | Reviewer                                                                                                  |
| No other `global.json` between a project and `apps/atlas-services/` | `check-reference-direction.sh` (nested build-settings files are rejected)                                 |

## `apps/atlas-services/Directory.Build.props` (R-135-3, R-135-2, G-7)

**Properties** (effective for every project):

| Property                      | Value                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------ |
| `TargetFramework`             | `net10.0`                                                                      |
| `Nullable`                    | `enable`                                                                       |
| `TreatWarningsAsErrors`       | `true`                                                                         |
| `ImplicitUsings`              | `enable`                                                                       |
| `RestorePackagesWithLockFile` | `true`                                                                         |
| `RestoreLockedMode`           | `true` when `'$(GITHUB_ACTIONS)' == 'true'`                                    |
| `AtlasServicesRoot`           | `$(MSBuildThisFileDirectory)`                                                  |
| `AtlasBuildingBlocksRoot`     | `$(AtlasServicesRoot)building-blocks/`                                         |
| `IsAtlasBuildingBlock`        | `true` when `$(MSBuildProjectDirectory)` is under `$(AtlasBuildingBlocksRoot)` |

**Guard targets** (defined in the props file and run before the build):

| Target                          | Hooks                                      | Fails with                                                                                                                    | When                                                                                                |
| ------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `AtlasVerifyBuildSettings`      | `BeforeTargets="CoreCompile"`              | `ATLAS001: <project> overrides <property>; shared build settings come from apps/atlas-services/Directory.Build.props.`        | the effective `TargetFramework`, `Nullable` or `TreatWarningsAsErrors` differs from the table       |
| `AtlasVerifyReferenceDirection` | `BeforeTargets="ResolveProjectReferences"` | `ATLAS002: building block <project> references <path> outside building-blocks/. Building blocks must not reference services.` | `IsAtlasBuildingBlock` and any `ProjectReference` full path is outside `$(AtlasBuildingBlocksRoot)` |

**Forbidden in project files**: setting `TargetFramework`,
`TargetFrameworks`, `Nullable` or `TreatWarningsAsErrors`, and importing
another `Directory.Build.props`.

## `apps/atlas-services/Atlas.Services.slnx`

| Rule                                                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------------------------------- |
| Contains exactly the eight building-block projects, inside solution folder `/building-blocks/`                                                |
| Every path is relative (`building-blocks/<Name>/<Name>.csproj`)                                                                               |
| `dotnet build Atlas.Services.slnx` and `dotnet test Atlas.Services.slnx` from `apps/atlas-services/` cover every project (AC-135-1, AC-135-2) |

## Package pins (exact versions, fixed by `packages.lock.json`)

| Project                      | Package                              | Version      |
| ---------------------------- | ------------------------------------ | ------------ |
| `Atlas.Data.MongoDb`         | `MongoDB.Driver`                     | `3.14.1`     |
| `Atlas.Data.Contracts.Tests` | `xunit`                              | `2.9.3`      |
| `Atlas.Data.Tests`           | `xunit`                              | `2.9.3`      |
| `Atlas.Data.Tests`           | `xunit.runner.visualstudio`          | `3.1.4`      |
| `Atlas.Data.Tests`           | `Microsoft.NET.Test.Sdk`             | `17.14.1`    |
| `Atlas.Data`                 | framework `Microsoft.AspNetCore.App` | from the SDK |

The building blocks do not use `Grpc.AspNetCore` or
`Microsoft.IdentityModel.JsonWebTokens` ([research R1](../research.md#r1-what-the-stack-field-means-for-this-spec)).
