# Contract: Dependabot coverage check (AC-030-2)

**Command**: `node scripts/check-dependabot-coverage.mjs` (run from the repository root)
**Runs on**: a GitHub-hosted runner, as one step in `.github/workflows/ci.yml` on every
pull request (G-1). It is never a local acceptance gate.

## Input

- `.github/dependabot.yml`
- The repository tree, excluding `node_modules/`, `.terraform/` and `.git/`

## Output

- **Exit 0**: every manifest folder is covered and no entry is stale. Prints one summary
  line per ecosystem.
- **Exit 1**: prints one line per problem, in the form `<kind> <ecosystem> <path>`,
  where `<kind>` is one of:
  - `UNCOVERED`: a folder has a manifest but isn't listed for its ecosystem
  - `STALE`: a listed path or glob matches no manifest folder
  - `DUPLICATE`: an ecosystem has more than one entry, or a folder is listed twice
  - `POLICY`: an invariant from [dependabot-config.md](dependabot-config.md) is broken.
    That means any of: an interval other than weekly, a limit other than 5, a missing
    or wrong `minor-and-patch` group, a `semver-major` ignore, or a `registries` block.
- **Exit 2**: the config is missing, isn't valid YAML, or isn't `version: 2`. The check
  fails closed (G-3).

## Detection rules

| File                         | Ecosystem               |
| ---------------------------- | ----------------------- |
| `package-lock.json`          | npm                     |
| `*.sln`, `*.slnx`            | nuget                   |
| `Dockerfile`, `*.Dockerfile` | docker                  |
| `*.tf`                       | terraform               |
| `.github/workflows/*.yml`    | github-actions (at `/`) |

`*.csproj` files don't need coverage of their own folder. They only count as matches
for a listed NuGet path, so that the stale check accepts `/packages/dotnet/*`.
