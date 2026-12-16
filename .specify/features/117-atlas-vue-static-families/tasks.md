---
description: "Task list for SPEC-117: atlas-vue static families (Icon, Skeleton, Avatar, Card)"
---

# Tasks: atlas-vue static families — Icon, Skeleton, Avatar, Card

**Input**: Design documents from `.specify/features/117-atlas-vue-static-families/` (`plan.md`, `spec.md` [read-only symlink], `research.md`, `data-model.md`, `contracts/components.md`, `quickstart.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md: all present.

**Tests**: Included. The spec's acceptance criteria (AC-117-1 to AC-117-4) require component, accessibility and style tests.

**Organization**: The spec defines requirements, not user stories. Each **family** is treated as one user story, because each can be built, tested and shipped on its own. Priorities are derived here, not taken from the spec:

| Story | Family   | Priority  | Why this order                                                                                                                                             |
| ----- | -------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US1   | Icon     | P1 🎯 MVP | The only family with behaviour (resolver, built-ins, warning). It carries the spec's goal of an icon plug-in point, and its rename touches other families. |
| US2   | Skeleton | P2        | Smallest change. Owns AC-117-4.                                                                                                                            |
| US3   | Avatar   | P3        | Needs `as`, root sizing and a variants move.                                                                                                               |
| US4   | Card     | P4        | Parts already support `as` and `asChild`. Only the CSS move and tests remain.                                                                              |

## Ground rules for every task

- **Where checks run**: Typecheck, lint, format, build and every test run **only on GitHub-hosted Actions** (constitution G-1, root repository policy, research R-11). Never run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Confirm the test fails" means seeing it fail on a hosted Actions run of the task branch.
- **Package root**: All source paths below are relative to `packages/libs/atlas-vue/` unless they start with `docs/` or name another workspace.
- **Imports**: Use `@atlas-vue/...` aliases, never `../` (`domain-imports` lint). Every public export needs JSDoc. No `any`. Use logical CSS properties.
- **Test location**: Tests go in `src/tests/components/<Family>/` and `src/tests/styles/`, not `src/components/<Family>/tests/` (deviation R-9, flagged in plan.md for the spec owner).
- **Test environment**: Mount, warning and a11y tests start with `// @vitest-environment jsdom`. Existing SSR tests stay on `node` (R-8).
- **Citation key**: References of the form `data-model.md` `Entity.field` point to these headings in [data-model.md](./data-model.md): `IconSize` → "IconSize"; `AtlasIconProps.*` → "AtlasIconProps"; `AtlasIconResolver` → "AtlasIconResolver (injected via `AtlasIconKey`)" and "Resolution rules"; `AtlasSkeleton.*` → "AtlasSkeleton props"; `AvatarSize` → "AvatarSize"; `AvatarProps.*` → "AvatarProps"; `AtlasCard<Part>.*` → "Card parts"; styling → "Styling tokens (R-117-7)".

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: US1 = Icon, US2 = Skeleton, US3 = Avatar, US4 = Card

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test dependencies that every story's a11y and mount tests need.

- [ ] T001 Add `jsdom` (27.x, the version already used in `packages/utils/pure-utils`) and `axe-core` as **pinned** (exact-version) devDependencies in `packages/libs/atlas-vue/package.json`, and commit the matching root `package-lock.json` change (G-7, research R-8). Skip a package if it is already a resolvable devDependency of `atlas-vue`. If updating the lockfile would mean running npm on disallowed compute, escalate rather than hand-edit the lockfile.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Gates and shared test coverage that must exist before any family's CSS or warning code moves.

**⚠️ CRITICAL**: No user-story work starts until this phase is done.

- [ ] T002 **Gate**: Confirm `warnOnce` is exported from `@atlas-vue/utils` (`packages/libs/atlas-vue/src/utils/index.ts`). If it is missing, **STOP and escalate** to the owner. Do not add it under this feature (research R-4, G-6, G-8). Record the result in the PR body.
- [ ] T003 Extend the existing `branding`, `logicalProperties` and `themeOrder` style tests in `packages/libs/atlas-vue/src/tests/styles/` so they also scan every `src/components/*/*.css` file (found by glob, so each family's CSS is covered as soon as it exists), not just `src/styles/atlas-vue.css` (research R-10, quickstart R-117-7 row).

**Checkpoint**: `warnOnce` is confirmed and style tests cover family CSS. Stories can start.

> **Shared-file note**: `src/styles/atlas-vue.css` (CSS move and `@import`) and `src/types/index.ts` (re-export removal) are edited by several stories. Make those edits one story at a time; they are never `[P]` across stories.

---

## Phase 3: User Story 1 — Icon with app-provided resolver (Priority: P1) 🎯 MVP

**Goal**: Rename `src/components/Icons/` to `src/components/Icon/`. Fix the resolver contract (no prop forwarding, `xl`, `image-off` fallback, exact `warnOnce` message). Move types, variants and CSS into the family. Keep the public export names.

**Independent Test**: On hosted Actions, `src/tests/components/Icon/` passes AC-117-1 and the Icon part of AC-117-3. Specifically: a resolved component renders with `atlas-icon`, `data-name`, `data-size` and `aria-hidden="true"`, and gets no `name` or `size` props. Without a resolver, all four built-ins render with no warning. `Settings` renders `image-off` and warns exactly once. No file under `src/` imports `@atlas-vue/components/Icons` or `src/types/icon`.

### Tests for User Story 1 ⚠️ (write first; confirm they fail on hosted Actions)

- [ ] T004 [US1] Move `src/tests/components/Icons/Icon.test.ts` to `packages/libs/atlas-vue/src/tests/components/Icon/Icon.test.ts`. Point its imports at `@atlas-vue/components/Icon`, and update its expectations: no forwarded `name`/`size` props, no `asChild`, and the `xl` size per `data-model.md` `IconSize` and `AtlasIconProps.size`.
- [ ] T005 [P] [US1] Write the resolver tests (jsdom) in `packages/libs/atlas-vue/src/tests/components/Icon/IconResolver.test.ts`, covering the "resolver present" rows of `data-model.md` `AtlasIconResolver` (Resolution rules). Check that the resolved component renders with `class="atlas-icon atlas-icon--<size>"`, `aria-hidden="true"`, `focusable="false"`, `data-name` and `data-size`, and that its received props contain neither `name` nor `size` (contracts/components.md, Icon guarantees). Check that a resolver returning `undefined` renders the same output as no resolver.
- [ ] T006 [P] [US1] Write the built-in and warning tests (jsdom) in `packages/libs/atlas-vue/src/tests/components/Icon/IconFallback.test.ts`, covering the "resolver absent" rows of `data-model.md` `AtlasIconResolver` (Resolution rules):
  - `Menu`, `X`, `ChevronDown` and `image-off` each render their own SVG with no warning.
  - `Settings` renders the `image-off` SVG, and after two renders `console.warn` has been called exactly once with `[AtlasIcon] no icon is registered for "Settings".`
  - With dev mode off, nothing warns.
  - Built-in names are case-sensitive (`menu` falls back to `image-off`).
- [ ] T007 [P] [US1] Write the a11y tests (jsdom + `axe-core`) in `packages/libs/atlas-vue/src/tests/components/Icon/IconA11y.test.ts`, expecting zero violations for a built-in icon, a resolved icon and an unknown-name icon. Also check that an icon-only `AtlasToastClose` (from `@atlas-vue/components/Toast`) gets its accessible name from the control, and that the icon adds no name (R-117-3, research "Accessibility notes"). Fixing `ToastClose` itself is out of scope.

### Implementation for User Story 1

- [ ] T008 [US1] Rename the folder `packages/libs/atlas-vue/src/components/Icons/` to `packages/libs/atlas-vue/src/components/Icon/` (keep `Icon.vue` and `index.ts`). Leave no alias folder behind (research R-1).
- [ ] T009 [US1] Create `packages/libs/atlas-vue/src/components/Icon/iconKey.ts` from `src/types/icon.ts`. It defines `IconSize` per `data-model.md` `IconSize` (this task adds `xl`); `AtlasIconProps` per `data-model.md` `AtlasIconProps.name` and `AtlasIconProps.size`; the new `AtlasIconResolver` type per `data-model.md` `AtlasIconResolver` (shape); and `AtlasIconKey: InjectionKey<AtlasIconResolver>`. Add JSDoc on every export. Delete `packages/libs/atlas-vue/src/types/icon.ts`.
- [ ] T010 [P] [US1] Create `packages/libs/atlas-vue/src/components/Icon/variants.ts`, exporting `iconVariants = cva("atlas-icon", …)` with a `size` variant mapped to `atlas-icon--{size}` classes for every value of `data-model.md` `IconSize`, with default `md` per `data-model.md` `AtlasIconProps.size` (research R-6). Add JSDoc.
- [ ] T011 [P] [US1] Create `packages/libs/atlas-vue/src/components/Icon/builtins.ts`. It holds a read-only map of small functional components built with `h()` (`<svg viewBox="0 0 24 24" stroke="currentColor" …>`) for the built-in names listed under `data-model.md` `AtlasIconResolver` (Resolution rules), plus a `resolveBuiltin(name)` helper that returns the matching component, or `image-off` with an `unknown: true` flag (research R-5). Port the glyphs from `DefaultIcon.vue`, then delete `packages/libs/atlas-vue/src/components/Icon/DefaultIcon.vue`.
- [ ] T012 [US1] Rewrite `packages/libs/atlas-vue/src/components/Icon/Icon.vue` (depends on T009–T011):
  - Props per `data-model.md` `AtlasIconProps.name` and `AtlasIconProps.size`. Remove `asChild` (research R-6).
  - `inject(AtlasIconKey, null)` and apply every row of `data-model.md` `AtlasIconResolver` (Resolution rules).
  - Render the chosen component with `iconVariants` classes, `aria-hidden="true"`, `focusable="false"`, `data-name` and `data-size`. Never forward `name` or `size` as props (research R-3).
  - When `resolveBuiltin` reports `unknown`, call `warnOnce` from `@atlas-vue/utils` keyed by name, dev only, with the exact text from the "Warning text" line under `data-model.md` `AtlasIconResolver`.
  - No DOM access at setup (SSR-safe).
- [ ] T013 [US1] Update `packages/libs/atlas-vue/src/components/Icon/index.ts` to export `AtlasIcon`, `AtlasIconKey`, `AtlasIconProps`, `AtlasIconResolver`, `IconSize` and `iconVariants`, each with JSDoc (contracts/components.md, root entry table).
- [ ] T014 [US1] In `packages/libs/atlas-vue/src/components/index.ts`, change `export * from "./Icons"` to `export * from "./Icon"`. In `packages/libs/atlas-vue/src/types/index.ts`, remove the `icon` re-export so names don't collide under `export *` (research R-2). `src/index.ts` must still export every name listed in contracts/components.md.
- [ ] T015 [P] [US1] Update every consumer import from `@atlas-vue/components/Icons` to `@atlas-vue/components/Icon` in `packages/libs/atlas-vue/src/components/Headers/*.vue` (5 files), `Navbar/Navbar.vue`, `Sidebar/Sidebar.vue` and `Toast/ToastClose.vue`. Import paths only: no other changes to those families (G-8). Remove any `name`/`size` assumptions only if a consumer relied on prop forwarding, and note it in the PR body.
- [ ] T016 [US1] Create `packages/libs/atlas-vue/src/components/Icon/icon.css` as `@layer components { .atlas-icon { … } }`. Move the icon rules verbatim from `src/styles/atlas-vue.css`, then add width and height of 4, 5, 6 and 8 spacing units for the values of `data-model.md` `IconSize`, using `calc(var(--spacing, 0.25rem) * n)` and inheriting `currentColor` (data-model "Styling tokens", research R-10). In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, delete the moved block and add `@import "../components/Icon/icon.css";` before the layer blocks.
- [ ] T017 [US1] Delete `warnIfUnknownIcon` from `packages/libs/atlas-vue/src/utils/` (and its export and any tests) **only if** no file under `src/` still uses it after T012. If it is still used, leave it and note why in the PR body (research R-4).

**Checkpoint**: Icon family complete and independently testable. This is the MVP.

---

## Phase 4: User Story 2 — Skeleton placeholder (Priority: P2)

**Goal**: Move the Skeleton CSS into the family. Add component, a11y and reduced-motion tests.

**Independent Test**: On hosted Actions, `src/tests/components/Skeleton/` and `src/tests/styles/skeletonReducedMotion.test.ts` pass AC-117-2, AC-117-3 (Skeleton) and AC-117-4.

### Tests for User Story 2 ⚠️

- [ ] T018 [P] [US2] Write the component tests (jsdom) in `packages/libs/atlas-vue/src/tests/components/Skeleton/Skeleton.test.ts`:
  - The default renders `<div class="atlas-skeleton" aria-hidden="true">` and keeps consumer classes (`h-4 w-32`).
  - `as="span"` renders a `<span>`, and `asChild` merges onto a child `<li>`, per `data-model.md` `AtlasSkeleton.as` and `AtlasSkeleton.asChild`.
- [ ] T019 [P] [US2] Write the a11y test (jsdom + `axe-core`) in `packages/libs/atlas-vue/src/tests/components/Skeleton/SkeletonA11y.test.ts`, expecting zero violations for the default, `as="span"` and `asChild` states.
- [ ] T020 [P] [US2] Write a static style test in `packages/libs/atlas-vue/src/tests/styles/skeletonReducedMotion.test.ts`. It reads `src/components/Skeleton/skeleton.css` and checks that `.atlas-skeleton` sits inside `@layer components`, has a pulse `animation`, and sets `animation: none` inside `@media (prefers-reduced-motion: reduce)` (AC-117-4).

### Implementation for User Story 2

- [ ] T021 [US2] Create `packages/libs/atlas-vue/src/components/Skeleton/skeleton.css` as `@layer components { .atlas-skeleton { … } }`. Move the skeleton rules, including the existing reduced-motion rule, verbatim from `src/styles/atlas-vue.css`, keeping the tokens listed for Skeleton in data-model.md "Styling tokens (R-117-7)". In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, delete the moved block and add `@import "../components/Skeleton/skeleton.css";` next to the Icon import (research R-10).
- [ ] T022 [US2] In `packages/libs/atlas-vue/src/components/Skeleton/Skeleton.vue`, check that props match `data-model.md` `AtlasSkeleton.as` and `AtlasSkeleton.asChild` (default `div`), that it renders through `AtlasPrimitive` with `class="atlas-skeleton"` and `aria-hidden="true"` (R-117-4), and that it has a component name. Fix only what differs.
- [ ] T023 [US2] Make sure `packages/libs/atlas-vue/src/components/Skeleton/index.ts` exports `AtlasSkeleton` and its props type with JSDoc.

**Checkpoint**: Skeleton family complete and independently testable.

---

## Phase 5: User Story 3 — Avatar (Priority: P3)

**Goal**: Add `as` and `asChild` support, a component name, and sizing on the root, so slot content gets the same round fixed box. Move the variants and CSS into the family.

**Independent Test**: On hosted Actions, `src/tests/components/Avatar/` passes AC-117-2 and AC-117-3 (Avatar). The existing SSR test still passes, and no file under `src/` imports `src/types/avatar`.

### Tests for User Story 3 ⚠️

- [ ] T024 [P] [US3] Extend the existing SSR test and add mount tests (jsdom) in `packages/libs/atlas-vue/src/tests/components/Avatar/Avatar.test.ts`:
  - The root has `class="atlas-avatar atlas-avatar--<size>"` and `data-size` for every value of `data-model.md` `AvatarSize`, defaulting to `8` per `data-model.md` `AvatarProps.size`.
  - The default `<img class="atlas-avatar-image">` gets `src` and `alt` per `data-model.md` `AvatarProps.src` and `AvatarProps.alt` (default `""`).
  - Slot content replaces the `<img>`.
  - `as="span"` and `asChild` (with an `<a>`) work per `data-model.md` `AvatarProps.as` and `AvatarProps.asChild`.
- [ ] T025 [P] [US3] Write the a11y tests (jsdom + `axe-core`) in `packages/libs/atlas-vue/src/tests/components/Avatar/AvatarA11y.test.ts`, expecting zero violations for `alt=""`, `alt="Ana Silva"` and slot content (`<span>AS</span>`).

### Implementation for User Story 3

- [ ] T026 [US3] Create `packages/libs/atlas-vue/src/components/Avatar/variants.ts` from `src/types/avatar.ts`. It exports `AvatarVariants` (cva mapping every `data-model.md` `AvatarSize` value to `atlas-avatar--<size>`, default `"8"`), `AvatarSize` and `AvatarVariantProps`, with JSDoc. Delete `packages/libs/atlas-vue/src/types/avatar.ts`, and remove its re-export from `packages/libs/atlas-vue/src/types/index.ts` (research R-2).
- [ ] T027 [US3] Update `packages/libs/atlas-vue/src/components/Avatar/Avatar.vue` (depends on T026):
  - `defineOptions({ name: "AtlasAvatar" })`.
  - Props per `data-model.md` `AvatarProps.src`, `AvatarProps.alt`, `AvatarProps.size`, `AvatarProps.as` and `AvatarProps.asChild`.
  - Render the root through `AtlasPrimitive` with the `AvatarVariants` class and `data-size`, so size applies to the root, not the `<img>`.
  - The default slot is `<img class="atlas-avatar-image" :src :alt>` (research R-7).
- [ ] T028 [US3] Create `packages/libs/atlas-vue/src/components/Avatar/avatar.css` as `@layer components { .atlas-avatar { … } }`. Move the avatar rules from `src/styles/atlas-vue.css`, replacing the `display:flex; gap` root with a round box (`border-radius: var(--atlas-radius-pill)`, `overflow: hidden`, a `--atlas-*` surface background). Add `atlas-avatar--<size>` width and height (`calc(var(--spacing, 0.25rem) * n)`) for each `data-model.md` `AvatarSize` value, and `.atlas-avatar-image` with `object-fit: cover` filling the box (research R-7, R-10). In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, delete the moved block and add `@import "../components/Avatar/avatar.css";`.
- [ ] T029 [US3] Update `packages/libs/atlas-vue/src/components/Avatar/index.ts` to export `AtlasAvatar`, `AvatarProps`, `AvatarSize`, `AvatarVariants` and `AvatarVariantProps`, each with JSDoc (contracts/components.md).

**Checkpoint**: Avatar family complete and independently testable.

---

## Phase 6: User Story 4 — Card (Priority: P4)

**Goal**: Move the Card CSS into the family and add tests for all four parts.

**Independent Test**: On hosted Actions, `src/tests/components/Card/` passes AC-117-2 and AC-117-3 (Card) for all four parts, including `as="footer"`.

### Tests for User Story 4 ⚠️

- [ ] T030 [P] [US4] Write the component tests (jsdom) in `packages/libs/atlas-vue/src/tests/components/Card/Card.test.ts`. For each part in `data-model.md` Card parts (`AtlasCardRoot.as`/`.asChild`, `AtlasCardHeader.as`/`.asChild`, `AtlasCardContent.as`/`.asChild`, `AtlasCardFooter.as`/`.asChild`), check:
  - It renders a default `div` with its class (`atlas-card`, `atlas-card-header`, `atlas-card-content`, `atlas-card-footer`).
  - `as="span"` renders a `<span>`, and `asChild` merges onto the child.
  - Each part renders on its own, outside Root.
- [ ] T031 [P] [US4] Write the a11y test (jsdom + `axe-core`) in `packages/libs/atlas-vue/src/tests/components/Card/CardA11y.test.ts`, expecting zero violations for the full composition from the spec's Usage block (Root > Header "Billing", Content, Footer `as="footer"`).

### Implementation for User Story 4

- [ ] T032 [US4] Create `packages/libs/atlas-vue/src/components/Card/card.css` as `@layer components { .atlas-card { … } .atlas-card-header { … } .atlas-card-content { … } .atlas-card-footer { … } }`. Move the card rules verbatim from `src/styles/atlas-vue.css`, using the Card tokens from data-model.md "Styling tokens (R-117-7)". Make sure Root has a border, `var(--radius-lg, 0.5rem)` and a surface background; Header has a bottom border; Footer has a top border; and each section has `calc(var(--spacing, 0.25rem) * 4)` padding (contracts/components.md, Card). In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, delete the moved block and add `@import "../components/Card/card.css";`.
- [ ] T033 [US4] Confirm that `packages/libs/atlas-vue/src/components/Card/CardRoot.vue`, `CardHeader.vue`, `CardContent.vue` and `CardFooter.vue` each declare `as` (default `div`) and `asChild` per `data-model.md` `AtlasCardRoot.as`, `AtlasCardHeader.as`, `AtlasCardContent.as` and `AtlasCardFooter.as`, render through `AtlasPrimitive`, and have a component name. Fix only what differs. Make sure `packages/libs/atlas-vue/src/components/Card/index.ts` exports all four parts and their props types with JSDoc.

**Checkpoint**: All four families complete and independently testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Docs, Storybook, final checks on hosted Actions, and the PR record.

- [ ] T034 [P] Rename `docs/components/Icons.md` to `docs/components/Icon.md`, and document resolver setup (`app.provide(AtlasIconKey, …)`), the four built-in names, the `xl` size, the dev warning, the removal of `asChild`, and the rule that icon-only controls must name themselves (R-117-3, research R-12). Fix any links to `Icons.md`.
- [ ] T035 [P] Update `docs/components/Skeleton.md`, `docs/components/Avatar.md` (`as`/`asChild`, root sizing, `alt` default per D-117-2) and `docs/components/Card.md` to match contracts/components.md (research R-12).
- [ ] T036 [P] In the `@atlas/storybook-vue` workspace, update every story that imports `@atlas-vue/components/Icons`, uses `AtlasIcon`'s `asChild`, or relies on the old Avatar sizing (research R-12). If none are found, note that in the PR body.
- [ ] T037 Search `packages/libs/atlas-vue/src/` and confirm no file imports `@atlas-vue/components/Icons`, `src/types/icon` or `src/types/avatar`, and that `src/styles/atlas-vue.css` no longer holds `.atlas-icon`, `.atlas-skeleton`, `.atlas-avatar` or `.atlas-card` rules except through the four `@import` lines (quickstart "Smoke test").
- [ ] T038 Run every command in `.specify/features/117-atlas-vue-static-families/quickstart.md` ("Check commands") on **GitHub-hosted Actions only**, including the build-output smoke checks and both bundle-size tests. If hosted Actions is unavailable, queue or escalate; never fall back to other compute. Record the tested head SHA, every result (including failures and missing prerequisites) and the exact bundle-size bytes. Never raise a size cap; if one is exceeded, take the numbers to the owner (research R-12).
- [ ] T039 Write the PR body for `117-atlas-vue-static-families`. Include the T002 `warnOnce` result, the T038 results, and the three deviations from plan.md "Deviations from the spec's Design" (test location R-9, the `warnOnce` precondition R-4, hosted-only validation versus the package repository policy "CI is currently disabled" note R-11), flagged for spec-owner review. Keep every existing review, spend, deployment and merge gate. This task gives no merge authority.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup. **T002 is a hard gate**: if `warnOnce` is missing, stop everything and escalate. T003 must land before any family CSS moves, so the move can't hide rules from the style tests.
- **US1 to US4 (Phases 3–6)**: Each depends only on Foundational. They don't depend on each other's behaviour.
- **Polish (Phase 7)**: T034–T036 can start once their own story is done. T037–T039 need all four stories.

### User Story Dependencies

- **US1 (Icon)**: Depends only on Foundational. It is the only story that changes other families (import paths, T015).
- **US2 (Skeleton)**, **US3 (Avatar)** and **US4 (Card)**: Each depends only on Foundational.
- **Shared-file ordering only (not behavioural)**: T016, T021, T028 and T032 all edit `src/styles/atlas-vue.css`, and T014 and T026 both edit `src/types/index.ts`. Run those edits one after another. Priority order (US1 → US2 → US3 → US4) avoids conflicts.

### Within Each User Story

- Write tests first and see them fail on hosted Actions before implementing.
- Types and variants (`iconKey.ts`, `variants.ts`) come before components (`Icon.vue`, `Avatar.vue`).
- Components come before the family `index.ts`, which comes before root and `types` barrel changes.
- Move CSS last in each story, then check it against the T003 style tests.

### Task-level dependencies (non-obvious)

- T008 → T009, T010, T011 (the folder must exist under its new name).
- T009 + T010 + T011 → T012 → T013 → T014 → T015.
- T012 → T017 (only remove `warnIfUnknownIcon` once `Icon.vue` no longer calls it).
- T026 → T027 → T029.

---

## Parallel Examples

### User Story 1 (Icon)

```text
# After T004, write the new Icon tests together:
Task: "T005 Resolver tests in src/tests/components/Icon/IconResolver.test.ts"
Task: "T006 Built-in/warning tests in src/tests/components/Icon/IconFallback.test.ts"
Task: "T007 a11y tests in src/tests/components/Icon/IconA11y.test.ts"

# After T008 and T009, build the leaf modules together:
Task: "T010 iconVariants in src/components/Icon/variants.ts"
Task: "T011 Built-ins in src/components/Icon/builtins.ts"

# After T014, consumer import updates (T015) can run alongside T016 (CSS).
```

### User Story 2 (Skeleton)

```text
Task: "T018 Component tests in src/tests/components/Skeleton/Skeleton.test.ts"
Task: "T019 a11y test in src/tests/components/Skeleton/SkeletonA11y.test.ts"
Task: "T020 Reduced-motion style test in src/tests/styles/skeletonReducedMotion.test.ts"
```

### User Story 3 (Avatar)

```text
Task: "T024 Component tests in src/tests/components/Avatar/Avatar.test.ts"
Task: "T025 a11y tests in src/tests/components/Avatar/AvatarA11y.test.ts"
```

### User Story 4 (Card)

```text
Task: "T030 Component tests in src/tests/components/Card/Card.test.ts"
Task: "T031 a11y test in src/tests/components/Card/CardA11y.test.ts"
```

### Across stories (after Foundational)

US2, US3 and US4 test tasks (T018–T020, T024–T025, T030–T031) can all run alongside US1, since they touch different files. Docs tasks T034 and T035 can run in parallel with each other.

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1: Setup (T001).
2. Phase 2: Foundational (T002 gate, T003).
3. Phase 3: Icon (T004–T017).
4. **STOP and VALIDATE** on hosted Actions: AC-117-1 and the Icon a11y checks pass, consumers build, and the bundle-size tests pass.

### Incremental Delivery

1. Setup + Foundational: dependencies pinned, `warnOnce` confirmed, style tests scan family CSS.
2. US1 Icon: resolver plug-in point working (MVP).
3. US2 Skeleton: AC-117-4.
4. US3 Avatar: `as` support and root sizing.
5. US4 Card: CSS move and tests.
6. Polish: docs, Storybook, full quickstart on hosted Actions, PR record.

Each story leaves the package building, with the root export names unchanged.

### Parallel Team Strategy

After Foundational, one worker per family is possible. Edits to the shared files `src/styles/atlas-vue.css` and `src/types/index.ts` must be serialized, so merge each story's branch in priority order, or have one worker do the `@import` and re-export edits.

---

## Notes

- `[P]` means a different file and no dependency on an unfinished task.
- `spec.md` is a read-only symlink to the approved spec. Never edit it. Raise spec deviations with the owner (plan.md "Deviations").
- No builds, tests or checks on local compute, the `atlas-sandbox` VM or the shared GKE cluster.
- Never raise a bundle-size cap. Never merge without explicit owner authorization and every gate passing.
