# Data model: Dependency updates (030)

This feature has no runtime storage. Its "data" is the `.github/dependabot.yml`
document and the repository tree that the coverage check compares it against.

## Entity: UpdateEntry (one item of `updates:`)

| Field                                 | Type                                                          | Rule                                                                                                                                                               | Source                         |
| ------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| `package-ecosystem`                   | enum: `npm`, `nuget`, `docker`, `github-actions`, `terraform` | Exactly one entry per ecosystem                                                                                                                                    | R-030-1, R-030-3, research R2  |
| `directory` / `directories`           | path or list of paths/globs, each starting with `/`           | Every path resolves to at least one existing folder that holds a manifest for that ecosystem                                                                       | R-030-1, AC-030-2, research R1 |
| `schedule.interval`                   | string                                                        | MUST be `weekly`                                                                                                                                                   | R-030-2                        |
| `open-pull-requests-limit`            | integer                                                       | MUST be `5`                                                                                                                                                        | R-030-3                        |
| `groups.minor-and-patch.update-types` | list                                                          | MUST be exactly `[minor, patch]`                                                                                                                                   | R-030-2                        |
| `ignore`                              | list                                                          | MUST NOT contain `version-update:semver-major` (or `dependency-name: "*"` with any `update-types`). Only specific-version holds with a reason comment are allowed. | R-030-2, research R3           |
| `registries`                          | —                                                             | MUST be absent                                                                                                                                                     | R-030-4                        |

## Entity: ManifestFolder (derived from the repository tree)

| Field       | Rule                                                                                                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path`      | Folder containing a matching file, outside `node_modules/`, `.terraform/` and `.git/`                                                                            |
| `ecosystem` | `package-lock.json` → npm; `*.sln`/`*.slnx` → nuget; `Dockerfile`/`*.Dockerfile` → docker; `*.tf` → terraform; `.github/workflows/*.yml` → github-actions at `/` |

## Relationships

- Every **ManifestFolder** MUST be matched by the paths of exactly one **UpdateEntry** of
  the same ecosystem (AC-030-2).
- Every path or glob in an **UpdateEntry** MUST match at least one ManifestFolder of that
  ecosystem. This is a stale-entry check, so the check fails closed (G-3). NuGet
  project-only folders (`/packages/dotnet/*`, `/scripts/tenant-fence-bench`) are allowed
  to match on `*.csproj`.

## Current resolved mapping (research R1)

| Ecosystem      | Paths                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------- |
| npm            | `/`                                                                                                     |
| nuget          | `/apps/auth-service`, `/apps/feature-flag-service`, `/packages/dotnet/*`, `/scripts/tenant-fence-bench` |
| docker         | `/infra/portal`, `/infra/dev-mesh`, `/infra/gke/images`                                                 |
| github-actions | `/`                                                                                                     |
| terraform      | `/infra/atlas-terraform/environments/gke`                                                               |

## Lifecycle of a dependency update

`proposed` (Dependabot opens a PR) → `checked` (hosted CI, plus `terraform-validate.yml`
for Terraform folders) → `reviewed` (the normal review gate) → `merged`. Live
infrastructure or workloads change only after the approval-gated deploy (G-5). There is
no auto-merge transition.
