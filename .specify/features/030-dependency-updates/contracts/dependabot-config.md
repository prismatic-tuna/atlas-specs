# Contract: `.github/dependabot.yml`

**Consumer**: the GitHub Dependabot service (schema `version: 2`).
**Owner**: this feature (G-6).

## Required shape

The block below shows the shape the delivered file must have. Paths come from
research R1 and need owner confirmation.

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups: { minor-and-patch: { update-types: [minor, patch] } }
    # ignore: only specific-version holds with a reason comment (vue 3.5.46, vite 8.4.0)
  - package-ecosystem: nuget
    directories:
      [
        /apps/auth-service,
        /apps/feature-flag-service,
        /packages/dotnet/*,
        /scripts/tenant-fence-bench,
      ]
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups: { minor-and-patch: { update-types: [minor, patch] } }
  - package-ecosystem: docker
    directories: [/infra/portal, /infra/dev-mesh, /infra/gke/images]
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups: { minor-and-patch: { update-types: [minor, patch] } }
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups: { minor-and-patch: { update-types: [minor, patch] } }
  - package-ecosystem: terraform
    directory: /infra/atlas-terraform/environments/gke
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups: { minor-and-patch: { update-types: [minor, patch] } }
```

## Invariants

1. Exactly one entry per ecosystem (R-030-3).
2. `interval: weekly` everywhere (R-030-2).
3. A `minor-and-patch` group in every entry and no other groups. Majors are therefore
   never grouped (R-030-2).
4. No `semver-major` ignore rules (R-030-2).
5. No `registries:` block and no reference to secrets (R-030-4).
6. Adding a manifest folder means adding its path here in the same PR (Design, Usage).
   The coverage check enforces this ([coverage-check.md](coverage-check.md)).
