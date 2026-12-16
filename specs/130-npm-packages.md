# SPEC-130: npm package model

| Field    | Value                                                                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                     |
| Phase    | Monorepo                                                                                                                                                  |
| Assumes  | The npm + Nx workspace at `apps/atlas-monorepo/` with `atlas-vue` and `@atlas/pure-utils`; a standalone npm project at `apps/atlas-services/api-gateway/` |
| Delivers | Nx project tags and module-boundary rules; versioning rules; the pure-utils tarball for the api-gateway                                                   |

## Context

The frontend shares code as npm packages (atlas-vue, pure-utils) consumed by
portals in the same workspace. The standalone api-gateway also needs one
pure-utils module but has its own lockfile outside the workspace. This spec
fixes who may depend on which npm package and how the gateway gets
pure-utils, before any app depends on a package.

## Goals

- Clear rules for which npm projects may import which.
- Packages that stay publishable even while consumed only in the workspace.
- One source for pure-utils code, consumed by the standalone gateway.

## Out of scope

- .NET shared code.
- A package registry (D-130-2).

## Requirements

| ID      | Requirement                                                                                                                                                                            |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-130-1 | Shared npm code MUST be technical (transport, formatting, UI) or a published contract. Business logic MUST live in exactly one app.                                                    |
| R-130-2 | Dependency direction MUST be apps → libs → utils. Reverse and sideways imports MUST fail lint through Nx module boundaries with tags `scope:app`, `scope:lib`, `scope:util`.           |
| R-130-3 | Workspace packages MUST depend on each other by exact workspace version and keep `publint` and `attw` green.                                                                           |
| R-130-4 | The api-gateway MUST consume `@atlas/pure-utils` as the tarball from `npm pack` of the same commit, installed as a `file:` dependency, never as a copied source file.                  |
| R-130-5 | The tarball MUST be produced by a script, `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh`, which writes it to `apps/atlas-services/api-gateway/vendor/` (ignored by Git). |

## Design

```
apps/atlas-monorepo/packages/utils/pure-utils   --npm pack-->   api-gateway/vendor/atlas-pure-utils-<v>.tgz
                                                                     ^ "file:vendor/..." in api-gateway/package.json
```

> **D-130-1** The gateway consumes pure-utils as a packed tarball. _Reason:_
> the gateway stays a standalone npm project with its own lockfile while the
> code has one source. Rejected: copying `branding.ts` (two sources drift); a
> registry publish (needs a registry and release process not yet justified).

> **D-130-2** No private package registry. _Reason:_ the workspace and the
> tarball cover every consumer; a registry would add a release process with
> no consumer that needs it. Consumers' imports would not change if one were
> added.

## Acceptance criteria

| ID       | Check                                                                                              | How it runs                                         |
| -------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| AC-130-1 | A deliberate reverse import (util → lib) fails lint                                                | Nx boundary negative test in `apps/atlas-monorepo/` |
| AC-130-2 | `publint` and `attw --profile esm-only` pass for every package                                     | `npm run lint:package` in `apps/atlas-monorepo/`    |
| AC-130-3 | The packed tarball installs in a clean project, and `import "@atlas/pure-utils/branding"` resolves | `pack-pure-utils.sh`, then an install test          |

## Risks

| Risk                                       | Mitigation                                                                         |
| ------------------------------------------ | ---------------------------------------------------------------------------------- |
| The gateway builds against a stale tarball | The script always packs from the checked-out commit; `vendor/` is never committed. |
