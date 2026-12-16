# Docs Portal Specification

## Purpose

Make product stories navigable by stable and accessible links.

## Contract

### Rules 170

**Product story index** · [Acceptance](#requirement-170-product-story-index)

**Scope** — `apps/atlas-monorepo/docs-portal/`: `package.json`, `project.json`, `vite.config.ts`, `index.html`, `src/main.ts`, `src/App.vue`, `src/router.ts`, `src/style.css`, `src/modules/docs/` (`DocsView.vue`, `stories.ts`) and tests, `README.md`

**Prerequisites** — A Vue 3 + Vite workspace with Vue Router, Vitest and jsdom; a web host that serves `index.html` for application routes

- **R-170-1** The project MUST be the npm workspace `@atlas/docs-portal` with scripts `dev`, `build`, `preview`, `typecheck` and `test`, depending only on Vue and Vue Router at runtime.
- **R-170-2** Routes MUST be `/docs` (the story index), with `/` and every unknown path redirecting to `/docs`. Hash links MUST scroll to their section with a 24 px offset; other navigations MUST scroll to the top.
- **R-170-3** Content MUST live in `src/modules/docs/stories.ts` as typed `Section { id, title, introduction, stories }` and `Story { title, summary, tickets, status: "Shipped" | "Proposed", source }`.
- **R-170-4** Section ids MUST be unique and usable as anchors; every story MUST have at least one ticket id matching `ATLAS-<number>` and a non-empty `source` naming a repository document.
- **R-170-5** The page MUST have a skip link to the main content, a labelled section navigation, one `h1`, a numbered `h2` per section, an `h3` per story, a snapshot date, and an "About this index" section stating how the content was curated and what it leaves out.
- **R-170-6** Status MUST be shown as text (Shipped or Proposed), not by colour alone.
- **R-170-7** Content MUST be public-safe: no private conversations, operational details, credentials or internal hostnames. Issue titles alone MUST NOT count as proof that something shipped.
- **R-170-8** The page MUST meet WCAG 2.2 AA and work from 360 px wide.
- **R-170-9** `README.md` MUST describe how to update the index: read every issue including closed and child issues, check shipped status against repository evidence, group related capabilities, write public-safe summaries, and update the snapshot date.
- **REQ-DOCS-001** The running documentation router SHALL redirect unmatched paths to `/docs`. The documentation view SHALL expose a skip link and section anchors.

## Requirements

### Requirement: 170 Product story index

The documentation portal MUST provide stable, unique story anchors and traceable tickets.

Apply [the Product story index rules](#rules-170).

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

#### Scenario: EX-170-1 — Duplicate anchor

- **WHEN** two sections declare the same ID with different titles
- **THEN** content acceptance fails before ambiguous deep links are published.

#### Scenario: REQ-DOCS-001 — Browse the product history

- **GIVEN** a running docs router
- **WHEN** a reader opens /missing
- **THEN** the matched path becomes /docs.
