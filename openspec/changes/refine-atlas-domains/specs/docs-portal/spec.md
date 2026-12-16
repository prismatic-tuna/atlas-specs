# Spec Delta

## MODIFIED Requirements

### Requirement: Product story index

The documentation portal MUST provide stable, unique story anchors and traceable tickets.

The local rules R-170-1 through R-170-9 apply.

#### Scenario: AC-170-1 — The browser visits an unknown path

- **WHEN** the browser visits an unknown path
- **THEN** `/` and unknown paths redirect to `/docs`.

_Verification_ — `npm run test` in `apps/atlas-monorepo/docs-portal/`

#### Scenario: AC-170-2 — A story link resolves

- **WHEN** a story link resolves
- **THEN** Section ids are unique; every story has valid ticket ids and a source.

_Verification_ — content tests

#### Scenario: AC-170-3 — The page undergoes accessibility review

- **WHEN** the page undergoes accessibility review
- **THEN** The page passes an automated accessibility check.

_Verification_ — component tests with accessibility checks

#### Scenario: AC-170-4 — The docs portal is built

- **WHEN** the docs portal is built
- **THEN** The project type-checks and builds.

_Verification_ — `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/docs-portal/`

#### Scenario: Duplicate anchor

- **WHEN** two sections declare the same ID with different titles
- **THEN** content acceptance fails before ambiguous deep links are published.
