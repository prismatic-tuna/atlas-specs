# Implementation Plan: Dependency updates

**Branch**: `030-dependency-updates` | **Date**: 2026-12-10 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/030-dependency-updates/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Rewrite the existing `.github/dependabot.yml` so that it:

- has one Dependabot entry for each ecosystem Atlas pins (npm, NuGet, Docker, GitHub
  Actions, Terraform), covering every manifest folder in the repository
- runs weekly, groups minor and patch updates, sends each major as its own PR, and caps
  each ecosystem at 5 open PRs
- uses no secrets and has no auto-merge

Add a small coverage check that runs on hosted CI to enforce AC-030-2.

> **Blocking item before implementation**: the folders in R-030-1 don't exist in this
> repository. This plan maps them to the real folders ([research R1](research.md)). The
> spec owner must confirm that mapping, or amend the spec, before `/speckit-implement`.

## Technical Context

**Language/Version**: Dependabot config schema `version: 2` (YAML); Node 24 (ES module) for the coverage check.

**Primary Dependencies**: GitHub Dependabot (D-030-1). Ecosystems: npm, NuGet, Docker, GitHub Actions, Terraform. The spec's Stack field omits Terraform, but R-030-1 requires it, so it is included. The `yaml` npm package is pinned at 2.9.1 for the check.

**Storage**: N/A

**Testing**: GitHub's Dependabot config check on the PR (AC-030-1); `scripts/check-dependabot-coverage.mjs` in `ci.yml` on GitHub-hosted runners (AC-030-2).

**Target Platform**: GitHub repository settings, the Dependabot service, and GitHub-hosted Actions runners.

**Project Type**: Repository configuration plus one CI check script.

**Performance Goals**: N/A. Throughput is bounded by policy: weekly runs, at most 5 open PRs per ecosystem.

**Constraints**:

- No secrets beyond the Dependabot defaults.
- Merges only through the normal review gate.
- No local or VM acceptance.
- Terraform bumps apply only via the gated `GKE deploy` workflow.

**Scale/Scope**: 5 ecosystems and 11 path entries, one of which is the `/packages/dotnet/*` glob. Details in [data-model.md](data-model.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status     | Evidence                                                                                                                                                                                    |
| ------------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS       | AC-030-1 runs in GitHub's PR check. AC-030-2 runs as a `ci.yml` step on hosted runners. Neither relies on a local machine, VM or cluster.                                                   |
| G-2 No secrets in Git          | PASS       | No `registries:` block and no Dependabot secrets (research R7).                                                                                                                             |
| G-3 Fail closed                | PASS       | The coverage check exits non-zero if the config is missing or invalid, a folder is uncovered, an entry is stale, or policy drifts ([coverage-check contract](contracts/coverage-check.md)). |
| G-4 Additive cloud IAM         | PASS (N/A) | No IAM changes. Provider bumps go through `terraform-validate.yml` and review.                                                                                                              |
| G-5 Approval gates             | PASS       | No auto-merge. `gke-deploy.yml` runs only on push to `main` or by dispatch, and is gated by the `gke-production` environment.                                                               |
| G-6 One owner per contract     | PASS       | This feature owns `.github/dependabot.yml` and its coverage check.                                                                                                                          |
| G-7 Reproducible builds        | PASS       | Dependabot updates lockfiles and `.terraform.lock.hcl` in the same PR, and keeps digest pins. The check's `yaml` dependency is pinned.                                                      |
| G-8 One spec, one concern      | PASS       | Plan stays within dependency updates. The pins Dependabot can't update are recorded as a gap, not fixed here (research R6).                                                                 |
| Execution & merge requirements | PASS       | Hosted runners only. Merging needs explicit owner authorisation.                                                                                                                            |

**Post-design re-check (after Phase 1)**: PASS on all rules. No violations, so
Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/030-dependency-updates/
├── spec.md              # symlink to specs/030-dependency-updates.md (approved; read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── dependabot-config.md
│   └── coverage-check.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
.github/
├── dependabot.yml                     # rewritten: one entry per ecosystem
└── workflows/
    └── ci.yml                         # + one step: node scripts/check-dependabot-coverage.mjs
scripts/
└── check-dependabot-coverage.mjs      # new: AC-030-2 coverage check
package.json, package-lock.json        # + yaml@2.9.1 as a direct devDependency (already in the lockfile tree)
```

**Structure Decision**: Repository configuration only. There is no app or library code.
The covered folders are listed in [data-model.md](data-model.md#current-resolved-mapping-research-r1).

## Changes to the existing `.github/dependabot.yml` (research R3)

| Current                                                                | Planned                                                              | Reason                                                     |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------- |
| npm `/` ignores all majors                                             | Remove the major ignore                                              | R-030-2                                                    |
| Second npm entry `/packages/libs/atlas-vue` (flag SDK majors, limit 2) | Delete it, along with the `flagsmith`/`unleash-proxy-client` ignores | Majors are now the default; R-030-3 (npm total would be 7) |
| `vue` 3.5.46 and `vite` 8.4.0 version holds                            | Keep, with their comments                                            | Known-bad releases; no conflict with the spec              |
| github-actions `monthly`, majors ignored, no limit or group            | `weekly`, no major ignore, limit 5, `minor-and-patch` group          | R-030-2, R-030-3                                           |
| No NuGet, Docker or Terraform entries                                  | Add them                                                             | R-030-1                                                    |

## Risks

| Risk                                                                                                | Mitigation                                                                                                                       |
| --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Spec paths don't match the repository                                                               | Owner confirms the R1 mapping before implementation. The coverage check reports `STALE` and `UNCOVERED`.                         |
| Planned majors (vite 8, TypeScript 7, Node 26 types) use up the npm limit and crowd out grouped PRs | Accepted under R-030-2. Reviewers close or defer majors. Repeated holds stay as specific-version `ignore` entries with a reason. |
| `directories` limit or grouping behaves differently than documented                                 | Quickstart Scenario 4 checks the first run. Fallback: one entry per folder with a split limit.                                   |
| `*.Dockerfile` or `.slnx` not detected                                                              | Quickstart Scenario 4. Fallback: list the project folders (research R5).                                                         |
| Pins outside Dependabot (Terraform CLI, .NET SDK, CI tool versions) never move                      | Recorded as a gap (research R6). Out of this spec's concern.                                                                     |
| Merging a Terraform provider bump is mistaken for applying it                                       | `infra/atlas-terraform/AGENTS.md`: apply only via the approval-gated `GKE deploy`.                                               |

## Complexity Tracking

No constitution violations.
