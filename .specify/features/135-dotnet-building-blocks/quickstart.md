# Quickstart: validating the .NET building blocks (SPEC-135)

This guide lists the scenarios that prove the port works. Every command runs
on a **GitHub-hosted Actions runner** (G-1), not on a developer machine, an
local machine, a VM or the shared cluster. The commands are given so a CI job
or reviewer can reproduce them. Details are in
[contracts/checks.md](contracts/checks.md) and
[contracts/build-settings.md](contracts/build-settings.md).

## Prerequisites (on the runner)

- Checkout of `atlas-workspace` with `origin/main` fetched (needed by the
  migration-lock anchor test).
- The .NET SDK installed from `apps/atlas-services/global.json`, for example
  `actions/setup-dotnet` with `global-json-file`.
- Python 3 (preinstalled on `ubuntu-24.04`).
- A disposable single-node MongoDB 8 replica set, initialized with
  `rs.initiate()`. Export its URI as `ATLAS_TEST_MONGO_URL`. Never use an
  application or shared database.

## Scenario 1: SDK pin is honoured (R-135-7)

```bash
cd apps/atlas-services
dotnet --version        # expected: exactly the version in global.json
```

## Scenario 2: Solution builds with warnings as errors (AC-135-1)

```bash
cd apps/atlas-services
dotnet build Atlas.Services.slnx
```

Expected: success, 0 warnings, 0 errors. Restore runs in locked mode on
Actions, so a stale `packages.lock.json` fails here.

## Scenario 3: Both providers pass with zero skips (AC-135-2)

```bash
cd apps/atlas-services
dotnet test Atlas.Services.slnx --logger "trx;LogFileName=building-blocks.trx" --results-directory "$RUNNER_TEMP/dotnet"
python3 building-blocks/assert-dotnet-no-skips.py "$RUNNER_TEMP/dotnet/building-blocks.trx"
```

Expected: `building-blocks.trx: <n> passed, zero skips`. The TRX includes
`Provider=Memory` and `Provider=Mongo` cases for every `RepositoryContract`
partial and for the tenant settings contract.

**Negative check**: run the same `dotnet test` with `ATLAS_TEST_MONGO_URL`
unset. Expected: the Mongo cases **fail** with "Set ATLAS_TEST_MONGO_URL to a
disposable replica set." They are not reported as skipped.

## Scenario 4: Reference direction is enforced (AC-135-3)

```bash
apps/atlas-services/building-blocks/check-reference-direction.sh              # expected: exit 0
apps/atlas-services/building-blocks/check-reference-direction.sh --self-test  # expected: exit 0
```

**Build-time negative check** (on a throwaway branch): add
`<ProjectReference Include="../../auth-service/x.csproj" />` to any building
block and run `dotnet build Atlas.Services.slnx`. Expected: the build fails
with `ATLAS002`. The script also exits `1`.

## Scenario 5: Shared settings cannot be overridden (R-135-3)

On a throwaway branch, add `<Nullable>disable</Nullable>` to any building
block, then build. Expected: the build fails with `ATLAS001`.
`check-reference-direction.sh` also exits `1`.

## Scenario 6: Contract owners are declared (R-135-5)

```bash
apps/atlas-services/building-blocks/check-contract-owners.sh   # expected: exit 0
```

Removing `<AtlasContractOwner>` or the README `Owner:` line from either
contract project makes it exit `1`.

## Scenario 7: Ported migration lock is unchanged

Reviewer check: `building-blocks/Atlas.Data.Tests/migrations.lock` is
byte-identical to the source file in `atlas-monorepo`
(`packages/dotnet/Atlas.Data.Tests/migrations.lock`).
