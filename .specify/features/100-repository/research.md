# Research: Repository foundation (SPEC-100)

**Feature dir**: `.specify/features/100-repository` | **Spec**: [spec.md](spec.md) | **Date**: 2026-12-14

Technical context comes from the spec's Stack field (Nx 24, npm, Node 24,
.NET 10) and its Design section. No network research was done. Versions and
checksums that are not already pinned are left to implementation time, where
they must be read from the upstream release. None are made up here.

---

## R1. What the Stack field means for this spec

- **Decision**: This spec installs and configures none of Nx, npm, Node or .NET.
  The Stack field is used only to work out which build outputs `.gitignore`
  must cover (see R4).
- **Rationale**: The spec "owns no toolchain", lists npm/Nx/lint/format/hooks as
  out of scope, and D-100-1 bans toolchain config at the root.
- **Alternatives considered**: Bootstrapping a root `package.json` or `nx.json`.
  Rejected because it breaks R-100-1 and D-100-1.

## R2. Language for the acceptance checks (AC-100-1, -2, -4)

- **Decision**: Bash scripts that use only `git` and coreutils, run with
  `set -euo pipefail`, and are linted with `shellcheck`. `shellcheck` is already
  on GitHub's `ubuntu-24.04` runner image, so nothing new is installed.
- **Rationale**: Any Node or .NET script would bring a toolchain into a spec that
  owns none. `git check-ignore` is the tool AC-100-1 names.
- **Alternatives considered**: A Node script (needs Node and `package.json`,
  which breaks R1). A .NET tool (same problem). Python (an unpinned interpreter,
  so worse for G-7).

## R3. Where the check scripts and their runner live

- **Decision**: The scripts go in `.github/scripts/`. One workflow,
  `.github/workflows/repository-checks.yml`, runs AC-100-1 to AC-100-4 on
  `ubuntu-24.04` GitHub-hosted runners for `pull_request` and for `push` to the
  default branch.
- **Rationale**:
  - R-100-1 forbids a root `scripts/` or `tools/` folder. `.github/` is an
    allowed cross-cutting entry.
  - G-1 and the Atlas execution rules require checks to run on GitHub-hosted
    Actions.
  - R-100-6 and the Risks row ("nothing merges until checks run") assume the
    checks run in Actions as part of accepting this spec.
- **Scope interpretation, for the spec owner to confirm**: The spec lists "CI
  and deploy workflows" as out of scope. This plan reads that as the
  application build/test/deploy pipelines. The workflow above is only the
  acceptance harness for this spec's own ACs: it builds nothing, has no secrets
  and needs no deploy rights. If the owner rejects that reading, the scripts
  stay and the workflow moves to whichever spec owns CI. Until it exists there,
  this spec cannot be accepted under G-1.
- **Alternatives considered**: Scripts only, with no runner. Rejected because
  the ACs would have nowhere compliant to run. Running the checks on a developer
  machine or the shared cluster. Forbidden by G-1.

## R4. `.gitignore` patterns (R-100-3, AC-100-1)

- **Decision**: One root `.gitignore`, grouped by category. The exact patterns
  and probe paths are in [contracts/ignore-rules.md](contracts/ignore-rules.md).
  Points that are easy to get wrong:
  - `**/src/gen/` must keep its `**/` prefix. A pattern with a slash in the
    middle (`src/gen/`) is anchored to the root and would miss
    `apps/x/src/gen/`.
  - `.env` and `.env.*` contain no slash, so they match at any depth.
    `!.env.example` is the **only** negation allowed.
  - Terraform: ignore `*.tfstate`, `*.tfstate.*`, `.terraform/`, plan files,
    `*.tfvars`, `*.tfvars.json` and `*.tfvars.example`. The last one enforces
    "never committed as a values file". Do **not** ignore
    `.terraform.lock.hcl`, because G-7 requires lockfiles to be committed.
  - Build outputs from the Stack: `node_modules/`, `dist/`, `coverage/`,
    `.nx/cache/`, `.nx/workspace-data/` (Nx/npm/Node), and `bin/`, `obj/`
    (.NET).
  - Do **not** ignore lockfiles (`package-lock.json`, `packages.lock.json`),
    because of G-7.
- **Rationale**: Matches R-100-3 category by category. Nothing has to be
  configured per project for the root rules to work from the first commit.
- **Alternatives considered**: A `.gitignore` in each project folder. Rejected
  because the first commit has no projects, and secrets must be blocked
  everywhere. Projects may still add their own nested `.gitignore` later.
  GitHub's template `.gitignore` files. Rejected because they are large and
  some contain `!` rules, which R-100-3 forbids.

## R5. Detecting forbidden `!` rules

- **Decision**: The ignore check fails if any line in `.gitignore`, after
  leading whitespace is trimmed, starts with `!` and is not exactly
  `!.env.example`.
- **Rationale**: This enforces R-100-3's "no `!` rule MAY re-include any of
  these" with a simple test that never gives a false pass.

## R6. Keeping empty top-level folders in Git

- **Decision**: Git does not track empty folders.
  - `docs/`, `infra/gcp/`, `apps/atlas-monorepo/` and `apps/atlas-services/`
    each get a short `README.md` saying what the folder is for.
  - `.husky/` gets `.gitkeep`, so that no file there looks like a hook.
  - `.github/` already holds the workflow and scripts from R3.
  - `specs/` holds the spec files and index.
- **Rationale**: A README states the folder's purpose, which matches the style
  R-100-4 uses for `agents/README.md`.
- **Gotcha avoided**: Do **not** add `.github/README.md`. GitHub shows it on the
  repository home page instead of the root `README.md`, which would undermine
  R-100-5.
- **Alternatives considered**: `.gitkeep` everywhere. Rejected because it says
  nothing about the folder.

## R7. Secret scanning (AC-100-3)

- **Decision**: Use the `gitleaks` CLI.
  - Download one exact release version in the workflow.
  - Check it against the SHA-256 from that release's checksums file. Record the
    version and hash in the workflow when implementing.
  - Run it over the full history: `actions/checkout` with `fetch-depth: 0`.
  - Always pass `--redact` so no secret appears in Actions logs (G-2).
  - Use the default ruleset. No root `.gitleaks.toml`, which R-100-1 would not
    allow.
  - Use `gitleaks detect` as the AC says. Newer v8 releases deprecate it in
    favour of `gitleaks git` but still support it. Use whichever the pinned
    version documents.
- **Rationale**: G-7 requires pinned tools. `gitleaks-action` needs a paid
  license key for repositories owned by an organization, and the token
  handling and secrets that come with it are more than this check needs.
- **Alternatives considered**: `gitleaks-action` (license and secret handling).
  GitHub secret scanning alone (not a check that runs in this repository, and
  depends on the plan).

## R8. Pinning GitHub Actions

- **Decision**:
  - Pin the runner label to `ubuntu-24.04`, not `ubuntu-latest`.
  - Pin `actions/checkout` to a full commit SHA, with the version tag as a
    comment.
  - Set `permissions: contents: read`, and use no secrets.
- **Rationale**: G-7 (pinned versions) and least privilege.

## R9. Link resolution in `AGENTS.md` (AC-100-4)

- **Decision**: The layout check reads both kinds of Markdown link from the root
  `AGENTS.md`:
  - inline links: `[text](target)`
  - reference definitions: `[id]: target`

  It skips targets that have a URL scheme (`http:`, `https:`, `mailto:`) and
  targets that are only `#anchor`. It removes any `#fragment` and resolves the
  rest relative to the root. Every target must exist, and every file in
  `agents/` other than `README.md` must be one of those targets.

- **Rationale**: These are the only two link forms agent tools and GitHub
  render. Anything simpler would let broken links through.

## R10. Repository identity versus this working tree

- **Decision**: The planned artifacts are for the new private repository
  `atlas-workspace` (D-100-3).
- **Not the template**: The current working tree (`atlas-monorepo`, with its
  `.specify/`, `.claude/` and `infra/atlas-terraform/`) is not the target
  layout. Several of those root entries are outside the R-100-1 allowlist and
  must not be copied across.
- **Owner actions**: Creating the repository and enabling Actions (R-100-6) are
  done by the owner and are outward-facing. Agents only prepare them.
- **Dependency**: `README.md` (R-100-5) links to `specs/README.md`, so the
  spec index must be copied into `specs/` in the same change.
