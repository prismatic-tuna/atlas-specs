# Spec Delta

## MODIFIED Requirements

### Requirement: Frontend toolchain

Frontend tasks MUST use the pinned workspace toolchain and strict shared compiler settings.

The local rules R-105-1 through R-105-6 apply.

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

#### Scenario: Weakened project settings

- **WHEN** a project disables inherited strict typing
- **THEN** workspace review rejects the override even if the project builds.

### Requirement: npm package model

Workspace dependencies MUST flow from apps through libraries to utilities and use exact internal versions. The rule applies to workspace packages. An internal component family is not a separate workspace package.

The local rules R-130-1 through R-130-5 apply.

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

#### Scenario: Peer shortcut

- **WHEN** a utility imports another utility through a relative source path
- **THEN** the workspace boundary rule rejects the sideways dependency.
