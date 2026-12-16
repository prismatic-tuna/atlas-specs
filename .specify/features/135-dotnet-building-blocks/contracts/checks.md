# Contract: acceptance checks

All checks run on GitHub-hosted runners only (G-1). "How it runs" gives the
folder and the command. Which CI job runs them is not specified here.

## `building-blocks/check-reference-direction.sh` (AC-135-3, R-135-2)

| Item          | Contract                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Location      | `apps/atlas-services/building-blocks/check-reference-direction.sh`. The `check-*.sh` name lets the repository-wide check job discover it                                                                                                                                                                                                                                                                                               |
| Usage         | `check-reference-direction.sh [--self-test]`. It runs from any directory and finds the repository root with `git rev-parse --show-toplevel`                                                                                                                                                                                                                                                                                            |
| Dependencies  | Bash 5, coreutils, `realpath`. No .NET SDK and no network                                                                                                                                                                                                                                                                                                                                                                              |
| Checks        | 1. For every `*.csproj` under `building-blocks/`, every `ProjectReference Include` resolves (relative to the project) to a path inside `building-blocks/`. 2. There is no `Directory.Build.props`, `Directory.Build.targets` or `global.json` below `apps/atlas-services/` other than the root ones. 3. No project file under `apps/atlas-services/` sets `TargetFramework`, `TargetFrameworks`, `Nullable` or `TreatWarningsAsErrors` |
| Output        | One line per violation: `<csproj>: <reason>`, then a summary                                                                                                                                                                                                                                                                                                                                                                           |
| Exit codes    | `0` no violations. `1` violations found. `2` environment error, such as a missing folder or tool. Never `0` on an error (G-3)                                                                                                                                                                                                                                                                                                          |
| `--self-test` | Builds a throwaway tree in `mktemp -d` with one building block that references `../../some-service/Svc.csproj`, runs the check, and expects exit `1`. Then removes the reference and expects exit `0`. It exits `1` if either expectation fails                                                                                                                                                                                        |

The `AtlasVerifyReferenceDirection` MSBuild target
([build-settings.md](build-settings.md)) is the build-time half. Because of
it, `dotnet build` fails with `ATLAS002` on a bad reference.

## `building-blocks/check-contract-owners.sh` (R-135-5)

| Item       | Contract                                                                                                                                                                                                                                                                                                              |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Checks     | Every `building-blocks/*.Contracts/*.csproj` has exactly one `<AtlasContractOwner>`. The same folder has a `README.md` whose first non-heading line is `Owner: \`<owner>\``. The two values are equal. Expected pairs: `Atlas.Auth.Contracts`→`auth-service`, `Atlas.TenantSettings.Contracts`→`feature-flag-service` |
| Exit codes | `0`, `1` and `2`, as above                                                                                                                                                                                                                                                                                            |

## `building-blocks/assert-dotnet-no-skips.py` (AC-135-2, R-135-6)

This is the source script, ported unchanged.

| Item  | Contract                                                                                                                               |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Usage | `python3 assert-dotnet-no-skips.py <report.trx> [<report.trx> ...]`                                                                    |
| Pass  | For every report: `total > 0`, `passed == total` and `executed == total`. It prints `<file>: <n> passed, zero skips`                   |
| Fail  | Exits non-zero with `<file>: expected all tests to run and pass; …` or `<file>: no test counters`. With no arguments it exits non-zero |

## Test-run contract (AC-135-2)

| Item                           | Contract                                                                                                                                                                                     |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Input                          | `ATLAS_TEST_MONGO_URL` is the URI of a **disposable** MongoDB replica set (for example `mongodb://127.0.0.1:27018/?replicaSet=rs0`). The account may create and drop isolated test databases |
| Not read                       | `MONGODB_URI` is never used as a fallback by the tests                                                                                                                                       |
| Command                        | From `apps/atlas-services/`: `dotnet test Atlas.Services.slnx --logger "trx;LogFileName=building-blocks.trx" --results-directory <dir>`                                                      |
| Then                           | `python3 building-blocks/assert-dotnet-no-skips.py <dir>/building-blocks.trx`                                                                                                                |
| Without `ATLAS_TEST_MONGO_URL` | Mongo provider cases **fail** with `Set ATLAS_TEST_MONGO_URL to a disposable replica set.`                                                                                                   |
| Local Memory-only run          | `dotnet test Atlas.Services.slnx --filter Provider=Memory`. This run is not acceptance evidence                                                                                              |
| Git requirement                | `origin/main` must be fetched. On Actions the migration-lock anchor test fails without it                                                                                                    |
