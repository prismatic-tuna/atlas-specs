# Quickstart: validating dependency updates (030)

All checks run on GitHub-hosted Actions runners (G-1). Don't run them on local compute,
the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is
unavailable, queue or escalate.

## Prerequisites

- The owner has confirmed the folder mapping in [research.md](research.md#r1-spec-folders-vs-the-repository-blocking-item-owner-confirmation-required).
- Dependabot version updates are enabled for the repository. This is a repository
  setting, unchanged by this feature.

## Scenario 1: config validates (AC-030-1)

1. Open the implementing PR that changes `.github/dependabot.yml`.
2. **Expected**: GitHub's Dependabot config check on the PR passes, with no errors
   about schema, unknown keys or missing directories.

## Scenario 2: coverage is complete (AC-030-2)

1. On the same PR, the `ci.yml` step runs `node scripts/check-dependabot-coverage.mjs`.
2. **Expected**: exit 0 and one summary line for each of npm, nuget, docker,
   github-actions and terraform. Output format: [contracts/coverage-check.md](contracts/coverage-check.md).

## Scenario 3: coverage fails closed (negative)

1. In a throwaway PR, add a folder containing only a `Dockerfile` without listing it.
2. **Expected**: the CI step fails with `UNCOVERED docker /<folder>`.
3. List a path that doesn't exist. **Expected**: `STALE <ecosystem> <path>`.
4. Close the throwaway PR without merging.

## Scenario 4: first scheduled run (R-030-2, R-030-3, research "verify on first run")

After the PR merges, check in the repository's Dependabot view and PR list:

- Grouped `minor-and-patch` PRs are split per ecosystem **and** per folder.
- Each major version update is its own PR.
- No ecosystem has more than 5 open Dependabot PRs.
- `*.Dockerfile` files in `infra/dev-mesh` and `infra/gke/images` are detected, and the
  `.slnx` solution in `apps/feature-flag-service` is resolved. If either is missing,
  follow the fallback in research R5.

## Scenario 5: secrets and gates (R-030-4)

- The checks on a Dependabot PR show no access to repository or environment secrets.
- No Dependabot PR is merged without the normal review.
- A Terraform provider bump PR runs `terraform-validate.yml`. After merge, nothing is
  applied until the owner approves the `gke-production` deployment in `GKE deploy`.
