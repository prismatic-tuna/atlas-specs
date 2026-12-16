---
description: "Task list for SPEC-170 docs-portal product story index"
---

# Tasks: docs-portal product story index

**Input**: Design documents from `.specify/features/170-docs-portal/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/170-docs-portal.md`, read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included. The spec's acceptance criteria are test runs: AC-170-1 (route tests), AC-170-2 (content tests) and AC-170-3 (component tests with accessibility checks).

**Organization**: The spec has requirements, not prioritized user stories, so the stories below are derived from its requirements and acceptance criteria. Each story maps to one acceptance criterion or requirement group and can be tested on its own.

**Delivery path**: All source paths are under `apps/docs-portal/`, the existing `@atlas/docs-portal` workspace, not the spec's `apps/atlas-monorepo/docs-portal/` (plan.md "Structure Decision", research R1). This is a conformance pass on an existing app: keep what already meets the spec and change only what the tasks name.

**Execution rule**: Do not run builds, tests or type checks on local compute or the shared GKE cluster. Acceptance runs only in the `quality` job of `.github/workflows/ci.yml` on GitHub-hosted Actions (constitution G-1, quickstart.md). If hosted Actions is unavailable, queue the run or escalate.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US4)
- Field citations such as `data-model.md` `Story.source` point to the canonical rule. Do not copy those rules elsewhere; tasks only state what they add.

## Derived user stories

| Story | Priority | Who / what                                                                                                            | Spec coverage                       |
| ----- | -------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| US1   | P1       | As a reader, any URL I open takes me to the index at `/docs`, and section links scroll to the right place.            | R-170-2, AC-170-1                   |
| US2   | P1       | As an editor, I keep all content in one typed file, and tests reject invalid or unsupported content.                  | R-170-3, R-170-4, R-170-7, AC-170-2 |
| US3   | P2       | As a reader, including with assistive technology, I get a well-structured, accessible page that shows status as text. | R-170-5, R-170-6, R-170-8, AC-170-3 |
| US4   | P3       | As an editor, the README tells me how to refresh the index safely.                                                    | R-170-9, R-170-7                    |

AC-170-4 (type check and build) is cross-cutting and is checked in the final phase.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Add the one new dev dependency and confirm the workspace contract

- [ ] T001 Add `axe-core` to `devDependencies` in apps/docs-portal/package.json with an exact version (no `^` or `~`). Use the version already present as a transitive entry in the root package-lock.json (research R2). In the same file, confirm the package name is `@atlas/docs-portal`, the scripts `dev`, `build`, `preview`, `typecheck` and `test` exist, and `dependencies` lists only `vue` and `vue-router` (R-170-1). Fix any mismatch.
- [ ] T002 Regenerate the root package-lock.json so it records the exact-pinned `axe-core` devDependency of `@atlas/docs-portal`, and commit it with T001 (constitution G-7). Depends on T001.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Finish the typed content module so the content (US2) and page (US3) work can build on it

**⚠️ CRITICAL**: US2 and US3 both depend on this phase. US1 does not and can start right after Phase 1.

- [ ] T003 In apps/docs-portal/src/modules/docs/stories.ts, make the exports match contracts/content-schema.md exactly. Export the `Story` and `Section` types as R-170-3 defines them, with `status` typed as the literal union in `data-model.md` `Story.status`. Annotate `sections` as `Section[]` rather than using `as const` (research "Toolchain best practices"). Add the exported `Snapshot` type and a `snapshot` constant for `data-model.md` `Snapshot.date`, `Snapshot.issuesReviewed`, `Snapshot.issuesCited` and `Snapshot.issuesUncited`. Seed them from the values currently hard-coded in apps/docs-portal/src/modules/docs/DocsView.vue: date "5 December 2026" becomes `"2026-12-05"`; issues reviewed / cited / uncited are 231 / 161 / 70 (research R4). Do not edit DocsView.vue here; T013 switches it over.

**Checkpoint**: `stories.ts` exports `Story`, `Section`, `Snapshot`, `sections` and `snapshot`.

---

## Phase 3: User Story 1 - Reader reaches the index from any URL (Priority: P1) 🎯 MVP

**Goal**: `/docs` is the only content route, `/` and every unknown path redirect to it, and scrolling follows the contract in contracts/routes.md.

**Independent Test**: CI `docs-portal:test` runs apps/docs-portal/src/router.test.ts. `/`, `/missing` and `/a/b` resolve to `/docs`; a hash returns `{ el, top: 24 }`; no hash returns `{ top: 0 }` (quickstart scenario 1, AC-170-1).

### Tests for User Story 1

- [ ] T004 [US1] Extend apps/docs-portal/src/router.test.ts to cover every row of contracts/routes.md. `/docs` resolves to the docs route. `/`, `/missing` and `/a/b` resolve to `/docs`. Calling `router.options.scrollBehavior` directly gives `{ el: to.hash, top: 24 }` when `to.hash` is non-empty (try `#about` and a section id) and `{ top: 0 }` otherwise, even when a saved position is passed (research R6). Use a fresh `router.push(...)` plus `await router.isReady()` for each case.

### Implementation for User Story 1

- [ ] T005 [US1] Check apps/docs-portal/src/router.ts against contracts/routes.md: `createWebHistory()`, `/docs` → `DocsView`, `/` redirecting to `/docs`, catch-all `/:pathMatch(.*)*` redirecting to `/docs`, and a `scrollBehavior` that ignores saved positions. Change only what does not match, so T004 passes (research R6 says the router already conforms). Depends on T004.

**Checkpoint**: AC-170-1 is covered by tests. US1 can be delivered and reviewed on its own.

---

## Phase 4: User Story 2 - Editor keeps valid content in one typed file (Priority: P1)

**Goal**: `stories.ts` holds all content, including the snapshot. `stories.test.ts` enforces every value-level rule, and every `source` names an existing repository file.

**Independent Test**: CI `docs-portal:test` runs apps/docs-portal/src/modules/docs/stories.test.ts, and it passes with the fixed content. A source such as `"ATLAS-84 backlog"`, a directory, or a missing file makes it fail (quickstart scenario 2, AC-170-2).

### Tests for User Story 2

> Write these first. T006 is expected to fail against the current content until T008 is done.

- [ ] T006 [US2] Extend apps/docs-portal/src/modules/docs/stories.test.ts to enforce the rules for `data-model.md` `Section.id`, `Section.title`, `Section.introduction`, `Section.stories`, `Story.title`, `Story.summary`, `Story.tickets` and `Story.source`, following the data-model.md "Validation summary". For `Story.source`, split on `"; "`, resolve each path against the repository root (two levels up from `apps/docs-portal/`, found from `import.meta.url` with `node:url` and `node:path`), and assert with `node:fs` `statSync(...).isFile()` that each one exists and is a file (research R3). Test failure messages must name the section id and story title.
- [ ] T007 [US2] In the same file, apps/docs-portal/src/modules/docs/stories.test.ts, add the snapshot checks for `data-model.md` `Snapshot.date`, `Snapshot.issuesReviewed`, `Snapshot.issuesCited` and `Snapshot.issuesUncited`. The cited count is checked against the distinct ticket ids across all `sections`. For the date, check that the parsed date gives back the same `YYYY-MM-DD` string, so impossible dates like `2026-02-30` fail. Depends on T003 and T006.

### Implementation for User Story 2

- [ ] T008 [US2] Fix the content in apps/docs-portal/src/modules/docs/stories.ts so T006 passes. The main change is to `data-model.md` `Story.source`: swap ticket or backlog notes (such as `"ATLAS-84 backlog"`) and directory paths (such as `"docs/components/"`) for specific existing repository files. Move any ticket ids found in a source into `data-model.md` `Story.tickets`. The result must still satisfy `data-model.md` `Section.id`, `Section.title`, `Section.introduction`, `Section.stories`, `Story.title` and `Story.summary`. **Escalate, do not invent:** if a Proposed story has no existing repository document, do not write a new doc and do not delete the story. List each one in the PR description for the content owner to decide (add a public-safe doc or drop the story; see plan.md "Follow-ups for the spec owner"). T006 stays red for those stories until the owner decides. Depends on T006.
- [ ] T009 [US2] Review every story in apps/docs-portal/src/modules/docs/stories.ts for public safety (R-170-7, research R8). Each `data-model.md` `Story.summary` must contain no private conversations, operational details, credentials, internal hostnames or private plan links. Each story whose `data-model.md` `Story.status` is `Shipped` must have a `source` file that describes the shipped capability; an issue title alone is not enough. Rewrite non-compliant summaries. Change a story to `Proposed` only when the evidence is missing, and note each change in the PR description. Depends on T008.
- [ ] T010 [US2] After T008 and T009, recompute `snapshot` in apps/docs-portal/src/modules/docs/stories.ts so T007 passes. Set `data-model.md` `Snapshot.issuesCited` to the distinct ticket count and `Snapshot.issuesUncited` to match. Leave `Snapshot.issuesReviewed` and `Snapshot.date` unchanged unless an editor actually re-ran the review. Depends on T007 and T009.

**Checkpoint**: AC-170-2 is covered by tests. Apart from the escalated Proposed stories, the content passes.

---

## Phase 5: User Story 3 - Accessible, well-structured page (Priority: P2)

**Goal**: `/docs` meets every row of contracts/page-structure.md: the section number sits inside each `h2`, the snapshot and counts come from `stories.ts`, and axe-core finds no violations in jsdom.

**Independent Test**: CI `docs-portal:test` runs apps/docs-portal/src/modules/docs/DocsView.test.ts. All structure rows hold and axe-core reports 0 violations (quickstart scenario 3, AC-170-3). Contrast and 360 px reflow are reviewed by hand (quickstart scenario 6).

### Tests for User Story 3

> Write these first. Row 7 (number inside `h2`) and row 5/11 (snapshot from `stories.ts`) are expected to fail until T013–T014.

- [ ] T011 [US3] Create apps/docs-portal/src/modules/docs/DocsView.test.ts. Mount with `createApp(App).use(router)` into a container appended to `document.body` (no `@vue/test-utils`). Run `await router.push("/docs")` and `await router.isReady()`, then wait for render. Assert rows 1–11 of contracts/page-structure.md, plus the rule that heading levels never skip. Take expected values from the imported `sections` and `snapshot`, so the test follows the content. Unmount and remove the container after each test.
- [ ] T012 [US3] In apps/docs-portal/src/modules/docs/DocsView.test.ts, add the accessibility test: run `axe.run(container, ...)` limited to tags `wcag2a`, `wcag2aa`, `wcag21aa` and `wcag22aa`, with the `color-contrast` rule disabled (research R2). Assert zero violations, and print each violation's id and target nodes on failure. Depends on T001 and T011.

### Implementation for User Story 3

- [ ] T013 [US3] In apps/docs-portal/src/modules/docs/DocsView.vue, import `snapshot` and remove the hard-coded date and counts. Render `data-model.md` `Snapshot.date` as visible text in en-GB long form (for example "5 December 2026"), formatted in UTC so the day cannot shift. Build the "About this index" sentences from `Snapshot.issuesReviewed`, `Snapshot.issuesCited`, `Snapshot.issuesUncited` and the story count `sections.flatMap(s => s.stories).length` (data-model.md "Snapshot"; contracts/page-structure.md row 11). Depends on T003 and T011.
- [ ] T014 [US3] In apps/docs-portal/src/modules/docs/DocsView.vue, render each section so every row of contracts/page-structure.md holds. Use `data-model.md` `Section.id` for the `<section id>` and the nav anchor. Make the `h2` read `<span class="section-number">NN</span> {title}`, with the number inside the heading (research R5) and the text from `data-model.md` `Section.title`. Show `data-model.md` `Section.introduction`. Render one `h3` per story from `data-model.md` `Story.title`, also used as the Vue `key`. Show `data-model.md` `Story.status` as visible text, and show every ticket and the `source` as text. Keep the skip link, the labelled `nav` (with `#overview` and `#about` links) and `<main id="content" tabindex="-1">`. If the skip link or `main` lives in apps/docs-portal/src/App.vue, check it there instead. Depends on T013 (same file).
- [ ] T015 [P] [US3] In apps/docs-portal/src/style.css, restyle `.section-number` for its new place inside the `h2`, keeping its current look. Confirm the skip link shows on focus, focus outlines are visible and not hidden by sticky elements, nav link targets are at least 24×24 px, and nothing scrolls horizontally at 360 px (contracts/page-structure.md "Accessibility criteria"). Can run in parallel with T013/T014 because it touches a different file.

**Checkpoint**: AC-170-3 is covered by tests, and the manual checks for R-170-8 are listed for the reviewer.

---

## Phase 6: User Story 4 - Editor refreshes the index from the README (Priority: P3)

**Goal**: The README is the editor's complete refresh and review procedure, and it points only at `stories.ts`.

**Independent Test**: A reviewer checks apps/docs-portal/README.md against R-170-9 and R-170-7. Every required step is there, and no step points at `DocsView.vue` for content.

### Implementation for User Story 4

- [ ] T016 [P] [US4] Update apps/docs-portal/README.md, keeping the existing curation wording. The refresh steps must say, in order: read every issue, including closed and child issues; check shipped status against repository evidence, because issue titles are not proof (`data-model.md` `Story.status`); group related capabilities into stories; write public-safe summaries (`data-model.md` `Story.summary`); set `data-model.md` `Story.source` to existing repository files; and update `snapshot` in `src/modules/docs/stories.ts` (`data-model.md` `Snapshot.date`, `Snapshot.issuesReviewed`, `Snapshot.issuesCited`, `Snapshot.issuesUncited`). Add the public-safety review checklist from research R8. Document the host requirement from contracts/routes.md: serve `index.html` for `/docs` and every other application path, and serve assets from `/assets/`. Remove any instruction to edit `DocsView.vue` for content.

**Checkpoint**: R-170-9 is met. All four stories are complete.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: AC-170-4, CI validation and handing over the review

- [ ] T017 Check apps/docs-portal/src/modules/docs/DocsView.vue and apps/docs-portal/src/modules/docs/stories.ts for leftover hard-coded content (dates, counts, story text outside `stories.ts`) and for type assertions that hide content type errors. Keep `axe-core` imports only in apps/docs-portal/src/modules/docs/DocsView.test.ts so it never reaches the runtime bundle (R-170-1).
- [ ] T018 Open the PR and let the `quality` job in .github/workflows/ci.yml validate quickstart scenarios 1–5 on GitHub-hosted Actions. Look for the `docs-portal:test`, `docs-portal:typecheck` and `docs-portal:build` lines (AC-170-1 to AC-170-4; .specify/features/170-docs-portal/quickstart.md). Do not run them locally. If hosted Actions is unavailable, queue the run or escalate.
- [ ] T019 In the PR description, give reviewers: the quickstart scenario 6 (visual accessibility) and scenario 7 (public safety) checklists from .specify/features/170-docs-portal/quickstart.md; the `vite build` output size from the CI log (research R7); the Proposed stories escalated in T008; and the spec-owner follow-ups from .specify/features/170-docs-portal/plan.md (change the Delivers path to `apps/docs-portal/`, decide on Proposed stories without documents, consider a browser-based accessibility AC). State that passing CI does not authorise a merge or a deploy (constitution G-5, Atlas Execution and Merge Requirements).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 depends on T001.
- **Foundational (Phase 2)**: T003 depends only on the repository state and blocks US2 and US3.
- **US1 (Phase 3)**: Needs only Phase 1, not T003. Can run alongside Phase 2.
- **US2 (Phase 4)**: Depends on T003.
- **US3 (Phase 5)**: Depends on T003 (snapshot export) and T001 (axe-core).
- **US4 (Phase 6)**: Depends on T003, because the README points at the `snapshot` export. Otherwise independent.
- **Polish (Phase 7)**: Depends on every story you plan to ship.

### User Story Dependencies

- **US1 (P1)**: Independent.
- **US2 (P1)**: Independent of US1, US3 and US4.
- **US3 (P2)**: Independent of US2. Its tests take expected values from whatever `stories.ts` holds, and it only imports `stories.ts`, which US2 edits.
- **US4 (P3)**: Independent. It documents the rules US2 enforces.

### Within Each Story

- US1: T004 → T005
- US2: T006 → T007; T006 → T008 → T009 → T010 (and T007 → T010)
- US3: T011 → T012; T011 → T013 → T014; T015 in parallel
- Write each test task first and confirm it fails for the expected reason in CI before implementing.

### Same-file serialisation

- `stories.ts`: T003 → T008 → T009 → T010
- `stories.test.ts`: T006 → T007
- `DocsView.test.ts`: T011 → T012
- `DocsView.vue`: T013 → T014 → T017

---

## Parallel Opportunities

- After T001: T004 (US1), T003 (Foundational) and T015 (US3 styles) touch different files.
- After T003: US2 (T006…), US3 (T011…) and US4 (T016) can run at the same time.
- T015 and T016 are marked [P].

### Parallel Example: after Phase 2

```bash
Task: "T004 [US1] Extend apps/docs-portal/src/router.test.ts"
Task: "T006 [US2] Extend apps/docs-portal/src/modules/docs/stories.test.ts"
Task: "T011 [US3] Create apps/docs-portal/src/modules/docs/DocsView.test.ts"
Task: "T015 [US3] Restyle .section-number in apps/docs-portal/src/style.css"
Task: "T016 [US4] Update apps/docs-portal/README.md"
```

### Parallel Example: User Story 3

```bash
# Tests first, then the view, with styles alongside:
Task: "T011 [US3] Structure tests in DocsView.test.ts"
Task: "T015 [US3] Heading and focus styles in style.css"
# then
Task: "T013 [US3] Snapshot from stories.ts in DocsView.vue"
```

---

## Implementation Strategy

### MVP First (US1, then US2)

1. Phase 1 (T001–T002) → Phase 3 US1 (T004–T005): routing is under test (AC-170-1).
2. Phase 2 (T003) → Phase 4 US2 (T006–T010): content is valid and typed (AC-170-2).
3. **Stop and validate** in CI. Escalated Proposed stories will keep T006 red until the content owner decides.

### Incremental Delivery

1. Setup + US1 → CI green on router tests
2. - Foundational + US2 → content tests green, apart from escalated stories
3. - US3 → axe and structure tests green; manual scenario 6 review
4. - US4 → README review
5. Polish → full CI green (AC-170-4) and the reviewer hand-off

### Notes

- Do not edit `spec.md`. The spec mismatches (the Delivers path, Proposed stories without documents) go to the spec owner through the PR description (T019).
- Merging needs explicit owner authorisation and all review gates. These tasks grant no merge or deploy authority.
