# Research: Dependency updates (030)

**Inputs**: `spec.md` (Stack field and Design section), `.specify/memory/constitution.md`,
the repository tree, the existing `.github/dependabot.yml`, and `.github/workflows/*.yml`.

**Method note**: This was planned without network access, git, builds or tests. Findings
about the repository come from reading files. Findings about Dependabot behaviour are
based on GitHub's documented `dependabot.yml` v2 schema as known at planning time. Each
one marked **verify on first run** must be confirmed by the AC-030-1 check on the
implementing pull request (see `quickstart.md`).

---

## R1. Spec folders vs. the repository (blocking item; owner confirmation required)

R-030-1 names folders that **do not exist** in this repository:

| Spec folder (R-030-1)                  | Exists? | What the repository actually has                                                                                                                                                                                      |
| -------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| npm `apps/atlas-monorepo/`             | No      | One npm lockfile at `/package-lock.json`. Workspaces `apps/*` and `packages/*/*` share it.                                                                                                                            |
| npm `apps/atlas-services/api-gateway/` | No      | `apps/api-gateway/` is a workspace under the root lockfile. It has no lockfile of its own.                                                                                                                            |
| NuGet `apps/atlas-services/`           | No      | `apps/auth-service/Atlas.AuthService.sln`, `apps/feature-flag-service/Atlas.FeatureFlagService.slnx`, eight projects under `packages/dotnet/*/` (no solution), `scripts/tenant-fence-bench/tenant-fence-bench.csproj` |
| Docker "each Dockerfile folder"        | n/a     | `infra/portal/Dockerfile`, `infra/dev-mesh/{Auth,Gateway}.Dockerfile`, `infra/gke/images/{api-gateway,auth-service}.Dockerfile`                                                                                       |
| GitHub Actions `/`                     | Yes     | `.github/workflows/{ci,gke-deploy,terraform-validate}.yml`                                                                                                                                                            |
| Terraform `infra/gcp/terraform/`       | No      | `infra/atlas-terraform/environments/gke/` (with `.terraform.lock.hcl`)                                                                                                                                                |

- **Decision**: Keep R-030-1's intent ("each ecosystem at its own folder") and AC-030-2's
  test ("every folder with a manifest is listed"), and apply both to the folders that
  actually exist. Covered folders:
  - npm `/`
  - NuGet `/apps/auth-service`, `/apps/feature-flag-service`, `/packages/dotnet/*`,
    `/scripts/tenant-fence-bench`
  - Docker `/infra/portal`, `/infra/dev-mesh`, `/infra/gke/images`
  - GitHub Actions `/`
  - Terraform `/infra/atlas-terraform/environments/gke`
- **Rationale**: Dependabot fails on a `directory` that doesn't exist, so the literal spec
  paths would break AC-030-1. AC-030-2 is defined by what is in the repository, so it
  can only pass against the real tree.
- **Alternatives considered**: (a) Use the spec paths literally. Rejected because it
  fails AC-030-1. (b) Move code to match the spec. Rejected as out of scope: the spec
  delivers only `.github/dependabot.yml`. (c) Stop planning until the spec is fixed.
  Not chosen, because the mapping is unambiguous for every ecosystem.
- **Owner action**: `spec.md` is approved and must not be edited here. The spec owner
  should confirm this mapping, or amend R-030-1 through the normal spec process, **before
  `/speckit-implement`**.

## R2. One entry per ecosystem, with multiple folders (R-030-3 vs. Design)

- **Conflict**: The Design's file comment says "one entry per ecosystem and folder".
  R-030-3 says "limited per ecosystem (5)". `open-pull-requests-limit` applies to each
  `updates` entry, so three Docker entries with a limit of 5 each could open 15 PRs.
- **Decision**: Use exactly one `updates` entry per ecosystem. Ecosystems with several
  folders use the `directories:` list (globs allowed, e.g. `/packages/dotnet/*`), with
  `open-pull-requests-limit: 5`.
- **Rationale**: Where the Design layout and a MUST requirement disagree, the
  requirement wins. Under Dependabot's documented `directories` behaviour, grouped
  updates still open one PR per folder, which keeps R-030-2's "per ecosystem and
  folder" grouping. **Verify on first run**: that the limit counts across the whole entry
  and that group PRs are split per folder.
- **Alternatives considered**: One entry per folder with the limit split between them
  (e.g. 2+2+1). Rejected: fragile, and it starves busy folders. One entry per folder at
  5 each. Rejected: breaks R-030-3.

## R3. Major versions (R-030-2) vs. the existing config

- **Finding**: The current `.github/dependabot.yml` ignores `version-update:semver-major`
  for every npm and GitHub Actions dependency. It works around that with a second npm
  entry (`/packages/libs/atlas-vue`, limit 2) that allows majors for `flagsmith` and
  `unleash-proxy-client`.
- **Decision**: Remove the blanket major `ignore`. Majors then arrive as individual PRs,
  because the only group (`minor-and-patch`) excludes them. Delete the atlas-vue
  override entry and its `flagsmith`/`unleash-proxy-client` ignores, since their purpose
  is now the default. Keep the two **specific-version holds** (`vue` 3.5.46,
  `vite` 8.4.0) and their reason comments. They block known-bad releases and don't
  conflict with any requirement.
- **Rationale**: R-030-2 says majors MUST come as separate PRs, which an ignore rule
  prevents. Two npm entries would also push the npm total to 7, breaking R-030-3.
- **Alternatives considered**: Keep the major ignores and track majors as issues.
  Rejected because it violates R-030-2. **Consequence**: planned majors (vite 8,
  TypeScript 7, Node 26 types) will now open PRs, and up to 5 of them may compete with
  grouped PRs for the npm limit. This is recorded as a risk in `plan.md`.

## R4. Schedule

- **Decision**: `interval: weekly` for every entry. GitHub Actions moves from `monthly`
  to weekly.
- **Rationale**: R-030-2.

## R5. Ecosystem behaviour on Atlas pins

| Ecosystem      | Pin style in repo                                                                                  | Dependabot behaviour                                                                                                                                                                                                                |
| -------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| npm            | root `package-lock.json`, workspaces                                                               | Updates manifests and the root lockfile together in one PR.                                                                                                                                                                         |
| NuGet          | `.sln`, `.slnx`, standalone `.csproj`                                                              | Discovers projects from the solution or project files in each listed folder. **Verify on first run**: `.slnx` discovery for `apps/feature-flag-service`. If it isn't supported, the project folders under it are listed explicitly. |
| Docker         | `FROM` tags (e.g. `node:24-bookworm-slim`, `nginx:1.27-alpine`, `mcr.microsoft.com/dotnet/*:10.0`) | Updates tags, and also updates digests where `@sha256:` is present. **Verify on first run**: that files named `*.Dockerfile` (`infra/dev-mesh`, `infra/gke/images`) are detected.                                                   |
| GitHub Actions | Mix of commit SHAs with `# vX` comments (`terraform-validate.yml`) and tags (`ci.yml` `@v7`)       | Updates both forms. For SHA pins it rewrites the SHA and the version comment.                                                                                                                                                       |
| Terraform      | provider `= 6.50.0` plus `.terraform.lock.hcl`                                                     | Updates the provider constraint and the lock file. Doesn't update `required_version` (CLI).                                                                                                                                         |

## R6. Pins Dependabot cannot update (gap against Goal 1)

The Goal "every pinned dependency has an update source" isn't fully met by Dependabot:

- Terraform CLI `required_version = "= 1.13.5"` and the checksum-pinned tools in
  `infra/atlas-terraform/scripts/install-tooling.sh`
- the .NET SDK installed by `scripts/dotnet-install.sh`, and `dotnet-version: 10.0.x`
  and `node-version: 24` in `ci.yml`

- **Decision**: Record this as a known gap. The coverage check doesn't fail on it,
  because AC-030-2 covers only lockfile, solution, Dockerfile and `*.tf` folders.
- **Rationale**: The spec's Stack is Dependabot only, and D-030-1 rejects Renovate,
  which could handle custom regex managers. Closing the gap is a separate concern.
- **Alternatives considered**: A custom update workflow. Rejected: it isn't Dependabot
  and is out of this spec's scope.

## R7. Secrets and the merge gate (R-030-4, G-2, G-5)

- **Findings**:
  - Workflows triggered by Dependabot get only Dependabot secrets. None are needed or
    configured.
  - No workflow uses `pull_request_target`.
  - `ci.yml` reads no `secrets.*`.
  - `gke-deploy.yml` runs on `push` to `main` and `workflow_dispatch`, never on PRs. Its
    jobs need the `gke-plan` and `gke-production` environments, and `gke-production`
    requires owner approval.
  - No auto-merge workflow exists.
- **Decision**:
  - No `registries:` block, because all registries are public.
  - No auto-merge and no `pull_request_target` workflows.
  - No Dependabot secrets.
  - Dependabot PRs merge only through the normal review gate.
  - A merged Terraform provider bump changes live GCP only through the approval-gated
    `GKE deploy` workflow (`infra/atlas-terraform/AGENTS.md`).
- **Rationale**: R-030-4, G-2, G-5.

## R8. Where AC-030-2's coverage check lives and runs

- **Decision**: Add `scripts/check-dependabot-coverage.mjs`, a Node 24 ES module. It
  parses YAML with the `yaml` package, which is already in `package-lock.json` at 2.9.1
  as a transitive dependency. The implementation adds it as a direct root
  `devDependency` at that version so the import doesn't depend on another package
  pulling it in. One step in the existing `ci.yml` job, which already runs on hosted
  runners with Node 24, runs the script on every PR.
- **File patterns**: The check is a superset of AC-030-2's patterns, so the repository's
  real file names are covered:
  - `package-lock.json`
  - `*.sln` and `*.slnx`
  - `Dockerfile` and `*.Dockerfile`
  - `*.tf`
- **Excluded paths**: `node_modules/`, `.terraform/`, `.git/`.
- **Rationale**: G-1 requires hosted CI. The Out-of-scope clause ("how pull requests are
  checked") excludes redesigning PR checks, not adding the one check AC-030-2 requires.
- **Alternatives considered**:
  - A shell script with `grep`. Rejected: it can't parse YAML reliably, which breaks G-3.
  - Python with PyYAML. Rejected: PyYAML isn't a pinned dependency here.
  - A separate workflow file. Rejected: it adds a workflow when one CI step is enough.

## R9. Constraint from repo instructions

`AGENTS.md` and `infra/atlas-terraform/AGENTS.md` apply because Terraform is covered.
This feature changes no GCP configuration itself. It only makes Dependabot propose
provider bumps as PRs. Those PRs trigger `terraform-validate.yml`, which runs on hosted
runners without credentials. They are applied only through the gated deploy.

All Technical Context unknowns are resolved above. R1 still needs the owner to confirm
the folder mapping before implementation.
