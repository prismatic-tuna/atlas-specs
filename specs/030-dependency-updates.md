# SPEC-030: Dependency updates

| Field    | Value                    |
| -------- | ------------------------ |
| Status   | Draft                    |
| Phase    | Cross-cutting            |
| Assumes  | A GitHub repository      |
| Delivers | `.github/dependabot.yml` |

## Context

This spec defines automated dependency updates. Atlas pins
everything (lockfiles, base image digests, action SHAs, provider versions), so
pinned versions must be moved forward on purpose. Dependabot proposes each
move as a pull request that passes the same checks as any other change.

## Goals

- Every pinned dependency has an update source.
- Updates arrive as small, reviewable pull requests.

## Out of scope

- How pull requests are checked.
- Choosing versions for new dependencies.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                  |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-030-1 | Dependabot MUST cover each ecosystem at its own folder: npm at `apps/atlas-monorepo/` and `apps/atlas-services/api-gateway/`; NuGet at `apps/atlas-services/`; Docker at each Dockerfile folder; GitHub Actions at `/`; Terraform at `infra/gcp/terraform/`. |
| R-030-2 | Updates MUST run weekly, grouped per ecosystem and folder for minor and patch versions; major versions MUST come as separate pull requests.                                                                                                                  |
| R-030-3 | Open Dependabot pull requests MUST be limited per ecosystem (5) so review keeps pace.                                                                                                                                                                        |
| R-030-4 | Dependabot pull requests MUST get no secrets beyond the Dependabot defaults, and MUST merge only through the normal review gate.                                                                                                                             |

## Design

A folder is added to `dependabot.yml` in the same pull request that creates
the folder's manifest, so coverage grows with the repository.

> **D-030-1** Dependabot, not Renovate. _Reason:_ built into GitHub, no app
> to install or host. Rejected: Renovate (more powerful grouping, not needed
> yet).

## Acceptance criteria

| ID       | Check                                                                                                 | How it runs                                          |
| -------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| AC-030-1 | The Dependabot config validates                                                                       | GitHub's Dependabot config check on the pull request |
| AC-030-2 | Every folder with a `package-lock.json`, `*.slnx`, `Dockerfile` or `*.tf` is listed for its ecosystem | coverage check script                                |

## Risks

| Risk         | Mitigation                              |
| ------------ | --------------------------------------- |
| Update noise | Grouping and limits (R-030-2, R-030-3). |
