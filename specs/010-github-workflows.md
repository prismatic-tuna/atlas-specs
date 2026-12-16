# SPEC-010: GitHub workflows

| Field    | Value                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                      |
| Phase    | Cross-cutting                                                                                              |
| Assumes  | A GitHub repository with Actions enabled                                                                   |
| Delivers | `.github/workflows/ci.yml`, `.github/workflows/terraform-validate.yml`, `.github/workflows/gke-deploy.yml` |

## Context

This spec defines every GitHub Actions workflow in the repository: which
jobs run, on which events, with which permissions, and how the deploy is
gated. Jobs find their work by convention (a project's standard scripts and
any `check-*.sh` script), so adding a project or a check never needs a new
workflow or a new branch-protection rule.

Workflows are added as the folders they check appear: `ci.yml` first,
`terraform-validate.yml` once `infra/gcp/terraform/` exists, and
`gke-deploy.yml` once `infra/gcp/gke/` holds the deploy and verify scripts.

## Goals

- One required status check that covers every area of the repository.
- Workflows that run only on GitHub-hosted runners, with least privilege.
- An approval-gated deploy that applies exactly the plan the owner approved.

## Out of scope

- What each project's scripts and checks verify.
- What goes into a container image; this spec only runs the build.
- Cloud identities and Terraform resources.
- Dependency update automation.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                          |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-010-1  | Every job MUST run on a GitHub-hosted runner. Self-hosted runners, developer machines, VMs and the shared cluster MUST NOT run checks.                                                                                                               |
| R-010-2  | Every workflow MUST set top-level `permissions: {}` and grant each job only the permissions it uses.                                                                                                                                                 |
| R-010-3  | Third-party actions MUST be pinned to a full commit SHA, with the version in a comment. Tools downloaded by a step MUST be pinned by version and checksum.                                                                                           |
| R-010-4  | Workflows MUST NOT print secrets, tokens, plans with values, kubeconfigs or IAM member lists. Untrusted event text (titles, branch names, comments) MUST reach scripts through environment variables, never by expression interpolation into `run:`. |
| R-010-5  | `ci.yml` MUST run on pull requests and on pushes to `main`, with one job per area. Each job MUST run only when its paths change and otherwise succeed without work.                                                                                  |
| R-010-6  | A job named `ci-pass` MUST depend on every CI job and be the single required status check. It MUST fail when any job failed or was cancelled, and treat a skipped job as success only when that job's path filter reported no change.                |
| R-010-7  | Workflows triggered by `pull_request_target` or `workflow_run` MUST NOT exist. Forked pull requests MUST get no secrets and no cloud identity.                                                                                                       |
| R-010-8  | `ci.yml` MUST cancel superseded runs on the same pull request. `gke-deploy.yml` MUST never cancel an in-progress run and MUST allow only one run at a time.                                                                                          |
| R-010-9  | `gke-deploy.yml` MUST be started manually from `main` only. Its plan job MUST run in environment `gke-plan` and its apply job in environment `gke-production`, which requires an owner's review and allows branch `main` only.                       |
| R-010-10 | The plan job MUST publish only resource addresses and actions, plus a hash of the change set (addresses, actions, before and after values). The apply job MUST re-plan and proceed only when the new hash matches the approved one.                  |
| R-010-11 | After apply, the deploy MUST build each image from its Dockerfile, deploy it by the digest the build returned, run `infra/gcp/gke/verify.sh`, and fail the run if any step fails.                                                                    |
| R-010-12 | Both environments MUST exist, limited to `main`, with the required reviewer on `gke-production`, before any cloud identity is bound to them. The bootstrap MUST check this and stop otherwise.                                                       |

## Design

### CI areas

| Job               | Runs when these paths change                                                                                             | Runs                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `repo`            | any                                                                                                                      | `actionlint`, `zizmor`, the pin check, and every `check-*.sh` script tracked in Git                                                          |
| `frontend`        | `apps/atlas-monorepo/**`                                                                                                 | `npm ci`, then `lint`, `format:check`, `typecheck`, `build`, `test` in `apps/atlas-monorepo/`                                                |
| `services-dotnet` | `apps/atlas-services/**` except `api-gateway/`                                                                           | `dotnet build` and `dotnet test` of `apps/atlas-services/Atlas.Services.slnx`, with a Mongo replica set                                      |
| `services-node`   | `apps/atlas-services/api-gateway/**`, `apps/atlas-monorepo/packages/utils/pure-utils/**`, `apps/atlas-services/proto/**` | `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh`, then `npm ci` and `npm test` in `apps/atlas-services/api-gateway/`, with Redis |
| `proto`           | `apps/atlas-services/proto/**`                                                                                           | `buf lint`, `buf breaking` against `main`, `buf generate`                                                                                    |
| `images`          | any `Dockerfile` or any file in an image build context                                                                   | `docker buildx build` of every Dockerfile (no push), then each image's checks                                                                |
| `ci-pass`         | always                                                                                                                   | – (gate)                                                                                                                                     |

Service containers (Redis, a Mongo replica set) are declared on the job that
needs them. A new project area adds a row here in the same pull request.

### Deploy

```mermaid
flowchart LR
  D[workflow_dispatch on main] --> P[plan, env gke-plan, read-only identity]
  P --> R{owner approves gke-production}
  R --> A[re-plan, compare hash, apply]
  A --> M[install or upgrade mesh]
  M --> B[build and push images]
  B --> K[deploy by digest]
  K --> V[verify]
```

> **D-010-1** One CI workflow with path-filtered jobs. _Reason:_ one place to
> see a pull request's status; areas don't pay for each other's runs.
> Rejected: one workflow per area (no single required check).

> **D-010-2** A single required check, `ci-pass`. _Reason:_ branch protection
> needn't change as areas are added.

> **D-010-3** Re-plan and compare a hash instead of applying a saved plan
> file. _Reason:_ a saved plan holds sensitive values and would have to be
> stored as an artifact; the hash proves the applied change is the approved
> one without storing it.

> **D-010-4** Recovery from a failed deploy is a runbook, not an automatic
> rollback: redeploy the last good commit through the same approval gate.
> _Reason:_ a rollback is itself a change and must pass the same plan and
> review. Rejected: an automatic rollback step in `gke-deploy.yml`.

## Acceptance criteria

| ID       | Check                                                                                                              | How it runs                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| AC-010-1 | `actionlint` and `zizmor` pass on every workflow                                                                   | `repo` job                                                                      |
| AC-010-2 | A check confirms every `uses:` is pinned to a 40-character SHA and every workflow sets `permissions: {}`           | `repo` job                                                                      |
| AC-010-3 | A pull request that only touches `docs/` runs no build job and `ci-pass` is green                                  | a docs-only pull request                                                        |
| AC-010-4 | A failing test in any one area turns `ci-pass` red                                                                 | a pull request with a deliberately failing test, then reverted                  |
| AC-010-5 | The plan job's log and summary show only addresses and actions; apply refuses when the plan changed after approval | owner-approved `gke-deploy.yml` run with a change pushed between plan and apply |
| AC-010-6 | Running the deploy twice with no change applies nothing and verification still passes                              | second owner-approved run                                                       |

## Risks

| Risk                                         | Mitigation                                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| GitHub Actions is disabled on the repository | Enabling Actions is a precondition of the first merge; nothing merges until `ci-pass` has run. |
| A path filter skips a job that should run    | R-010-6: a skip counts as success only when the filter reported no change.                     |
| A compromised action                         | R-010-3 SHA pinning; updates arrive only as reviewed pull requests.                            |
