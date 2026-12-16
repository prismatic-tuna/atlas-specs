# SPEC-105: Frontend toolchain

| Field    | Value                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                  |
| Phase    | Monorepo                                                                                               |
| Assumes  | An empty `apps/atlas-monorepo/` folder and a root `.husky/` folder                                     |
| Delivers | `apps/atlas-monorepo/` workspace shell, `apps/atlas-monorepo/tools/eslint-rules/`, `.husky/pre-commit` |

## Context

The frontend is an npm workspace driven by Nx. This spec creates that
workspace, empty, with its TypeScript, lint, format and Git-hook tooling, so
packages can be added to a workspace that already builds and checks green.

## Goals

- A frontend workspace at `apps/atlas-monorepo/` that lints, type-checks,
  builds and tests green while empty.
- One lint and format configuration for every frontend project.

## Out of scope

- Packages and apps in the workspace.
- Package boundaries and versioning between workspace projects.
- The api-gateway's own Node toolchain.

## Requirements

| ID      | Requirement                                                                                                                                                           |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-105-1 | `apps/atlas-monorepo/` MUST be an npm workspace with Nx, with workspaces `packages/*/*` and `*` (apps), and MUST commit its `package-lock.json`.                      |
| R-105-2 | Node 24 MUST be pinned in `engines` and `.nvmrc`.                                                                                                                     |
| R-105-3 | The workspace MUST provide `lint`, `format:check`, `typecheck`, `build` and `test` scripts that run across all projects through Nx and succeed on an empty workspace. |
| R-105-4 | TypeScript MUST use strict mode from one `tsconfig.base.json` that every project extends.                                                                             |
| R-105-5 | ESLint (flat config) and Prettier config MUST live in `apps/atlas-monorepo/`. Custom rules live in `apps/atlas-monorepo/tools/eslint-rules/` with their own tests.    |
| R-105-6 | Git hooks (Husky) MUST live at the repository root and run the frontend `lint-staged` only for staged files under `apps/atlas-monorepo/`.                             |

## Design

```
apps/atlas-monorepo/
├── package.json  package-lock.json  nx.json  .nvmrc
├── tsconfig.base.json
├── eslint.config.js  .prettierrc.json  .prettierignore
├── tools/eslint-rules/
├── .env.example
└── packages/{libs,utils}/   # empty until packages are added
```

> **D-105-1** Nx over plain npm scripts. _Reason:_ affected-only runs and
> module-boundary lint rules. Rejected: Turborepo (no
> boundary rules).

> **D-105-2** Node 24 is the pinned LTS version (R-105-2). _Reason:_ the
> current active LTS line, with the longest support window.

## Acceptance criteria

| ID       | Check                                                                                | How it runs                                                                          |
| -------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| AC-105-1 | `lint`, `format:check`, `typecheck`, `build`, `test` all pass on the empty workspace | `npm ci && npm run lint format:check typecheck build test` in `apps/atlas-monorepo/` |
| AC-105-2 | The custom ESLint rules' tests pass                                                  | `npm run test:lint-rules` in `apps/atlas-monorepo/`                                  |
| AC-105-3 | A commit touching only `apps/atlas-services/` does not run `lint-staged`             | hook test script                                                                     |

## Risks

| Risk               | Mitigation                              |
| ------------------ | --------------------------------------- |
| Hook slows commits | `lint-staged` checks staged files only. |
