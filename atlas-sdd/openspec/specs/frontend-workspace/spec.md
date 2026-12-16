# Frontend Workspace Specification

## Purpose

Enforce the frontend dependency direction and reproducible npm packaging.

## Contract

### Rules 105

**Frontend toolchain** · [Acceptance](#requirement-105-frontend-toolchain)

**Scope** — `apps/atlas-monorepo/` workspace shell, `apps/atlas-monorepo/tools/eslint-rules/`, `.husky/pre-commit`

**Prerequisites** — An empty `apps/atlas-monorepo/` folder and a root `.husky/` folder

- **R-105-1** `apps/atlas-monorepo/` MUST be an npm workspace with Nx, with workspaces `packages/*/*` and `*` (apps), and MUST commit its `package-lock.json`.
- **R-105-2** Node 24 MUST be pinned in `engines` and `.nvmrc`.
- **R-105-3** The workspace MUST provide `lint`, `format:check`, `typecheck`, `build` and `test` scripts that run across all projects through Nx and succeed on an empty workspace.
- **R-105-4** TypeScript MUST use strict mode from one `tsconfig.base.json` that every project extends.
- **R-105-5** ESLint (flat config) and Prettier config MUST live in `apps/atlas-monorepo/`. Custom rules live in `apps/atlas-monorepo/tools/eslint-rules/` with their own tests.
- **R-105-6** Git hooks (Husky) MUST live at the repository root and run the frontend `lint-staged` only for staged files under `apps/atlas-monorepo/`.

### Rules 130

**npm package model** · [Acceptance](#requirement-130-package-model)

**Scope** — Nx project tags and module-boundary rules; versioning rules; the pure-utils tarball for the api-gateway

**Prerequisites** — The npm + Nx workspace at `apps/atlas-monorepo/` with `atlas-vue` and `@atlas/pure-utils`; a standalone npm project at `apps/atlas-services/api-gateway/`

- **R-130-1** Shared npm code MUST be technical (transport, formatting, UI) or a published contract. Business logic MUST live in exactly one app.
- **R-130-2** Dependency direction MUST be apps → libs → utils. Reverse and sideways imports MUST fail lint through Nx module boundaries with tags `scope:app`, `scope:lib`, `scope:util`.
- **R-130-3** Workspace packages MUST depend on each other by exact workspace version and keep `publint` and `attw` green.
- **R-130-4** The api-gateway MUST consume `@atlas/pure-utils` as the tarball from `npm pack` of the same commit, installed as a `file:` dependency, never as a copied source file.
- **R-130-5** The tarball MUST be produced by a script, `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh`, which writes it to `apps/atlas-services/api-gateway/vendor/` (ignored by Git).

## Requirements

### Requirement: 105 Frontend toolchain

Frontend tasks MUST use the pinned workspace toolchain and strict shared compiler settings.

Apply [the Frontend toolchain rules](#rules-105).

#### Scenario: AC-105-1 — Nx runs workspace tasks

- **WHEN** Nx runs workspace tasks
- **THEN** `lint`, `format:check`, `typecheck`, `build`, `test` all pass on the empty workspace.

_Verification_ — `npm ci && npm run lint format:check typecheck build test` in `apps/atlas-monorepo/`

#### Scenario: AC-105-2 — The custom lint rules run against fixtures

- **WHEN** the custom lint rules run against fixtures
- **THEN** The custom ESLint rules' tests pass.

_Verification_ — `npm run test:lint-rules` in `apps/atlas-monorepo/`

#### Scenario: AC-105-3 — A commit affects only services

- **WHEN** a commit affects only services
- **THEN** A commit touching only `apps/atlas-services/` does not run `lint-staged`.

_Verification_ — hook test script

#### Scenario: EX-105-1 — Weakened project settings

- **WHEN** a project disables inherited strict typing
- **THEN** workspace review rejects the override even if the project builds.

### Requirement: 130 Package model

Workspace dependencies MUST flow from apps through libraries to utilities and use exact internal versions. The rule applies to workspace packages. An internal component family is not a separate workspace package.

Apply [the npm package model rules](#rules-130).

#### Scenario: AC-130-1 — A utility imports a higher layer

- **WHEN** a utility imports a higher layer
- **THEN** A deliberate reverse import (util → lib) fails lint.

_Verification_ — Nx boundary negative test in `apps/atlas-monorepo/`

#### Scenario: AC-130-2 — Package exports are analyzed

- **WHEN** package exports are analyzed
- **THEN** `publint` and `attw --profile esm-only` pass for every package.

_Verification_ — `npm run lint:package` in `apps/atlas-monorepo/`

#### Scenario: AC-130-3 — A clean consumer installs the tarball

- **WHEN** a clean consumer installs the tarball
- **THEN** The packed tarball installs in a clean project, and `import "@atlas/pure-utils/branding"` resolves.

_Verification_ — `pack-pure-utils.sh`, then an install test

#### Scenario: EX-130-1 — Peer shortcut

- **WHEN** a utility imports another utility through a relative source path
- **THEN** the workspace boundary rule rejects the sideways dependency.
