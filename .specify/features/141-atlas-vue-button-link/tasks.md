---
description: "Task list for atlas-vue actions: Button and Link"
---

# Tasks: atlas-vue actions: Button and Link

**Input**: Design documents from `.specify/features/141-atlas-vue-button-link/`

**Prerequisites**: plan.md, spec.md (symlink, read-only), research.md, data-model.md, contracts/AtlasButton.md, contracts/AtlasLink.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-141-1 to AC-141-5 require component tests, fake-timer tests and accessibility checks.

**Organization**: The spec has no numbered user stories. The stories below come from its Goals and Requirements, in this priority order:

| Story | Priority | Scope                                                                               | Spec                                                                                |
| ----- | -------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| US1   | P1       | Button with four intents, four sizes, a safe `type` and slots, in the family layout | R-141-1, R-141-3 (slots), R-141-4, AC-141-1, D-141-1                                |
| US2   | P2       | Button loading, disabled and busy blocking                                          | R-141-2, R-141-3 (spinner), R-141-7, AC-141-2, AC-141-3, AC-141-5 (button), D-141-2 |
| US3   | P3       | Link that can be current or disabled                                                | R-141-5, R-141-6, R-141-7, AC-141-4, AC-141-5 (link)                                |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Field citations such as `data-model.md` `AtlasButton.intent` point to the canonical prop, state or attribute rule. Contract IDs (B-n, L-n) point to `contracts/AtlasButton.md` and `contracts/AtlasLink.md`. Validation IDs (V-n) point to `quickstart.md`.

## Path Conventions

- `PKG` = `packages/libs/atlas-vue/` (the package root). Every path below is relative to the repository root unless it starts with `PKG/`.
- Cross-domain imports use `@atlas-vue/...` aliases, never `../` (package rule, `domain-imports` lint).
- Every public export gets JSDoc. Do not use `any`.
- Tests live in `PKG/src/tests/components/<Family>/` (research R-4), start with `// @vitest-environment jsdom`, and mount with Vue's `createApp` + `h` like the existing tests in `PKG/src/tests/components/`.
- **Execution (G-1)**: every install, build, test and check runs on GitHub-hosted Actions runners only. Do not use agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test tooling that every story's tests need

- [ ] T001 Add `jsdom` (latest `27.x`) and `axe-core` (latest stable) as exact-pinned `devDependencies` (no `^` or `~`) in `PKG/package.json`, and commit the regenerated `package-lock.json` at the repository root (research R-5, G-7). Generate the lockfile on a GitHub-hosted runner, or escalate if none is available. Do not touch `dependencies`: the runtime set stays Vue, cva, clsx and ts-pattern. Leave the Vitest default `environment: "node"` in `PKG/vitest.config.ts` unchanged.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Rename the Button family folder so every later task targets `src/components/Button/`

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T002 Move `PKG/src/components/Buttons/Button.vue` and `PKG/src/components/Buttons/index.ts` to `PKG/src/components/Button/` without changing their content, then delete the empty `PKG/src/components/Buttons/` folder (plan "Source Code").
- [ ] T003 Change `export * from "./Buttons";` to `export * from "./Button";` in `PKG/src/components/index.ts` (depends on T002).
- [ ] T004 [P] Change the import `@atlas-vue/components/Buttons` to `@atlas-vue/components/Button` in `PKG/src/builder/FormBuilder.ts`, `PKG/src/builder/FormStepsWrapper.ts`, `PKG/src/builder/formArray.ts` and `PKG/src/tests/builder/builder.types.test.ts` (depends on T002). Afterwards, a search for `components/Buttons` must find no match under `PKG/src/`.

**Checkpoint**: The package resolves `AtlasButton` from `src/components/Button/`. User story work can begin, and US3 can run in parallel with US1.

---

## Phase 3: User Story 1 - Button intents, sizes, type and slots (Priority: P1) 🎯 MVP

**Goal**: `AtlasButton` renders a native `button` with `type="button"` by default. It has four intents and four sizes, each with its class and `data-intent`/`data-size`, plus `icon` and `trailing` slots and no emits. It lives in the spec's family layout: `variants.ts`, `button.css` and an `index.ts` that exports the component, the variants and the props types.

**Independent Test**: Run `Button.test.ts` and `Button.a11y.test.ts` (default state) on hosted CI. Every intent × size combination renders the matching classes and `data-*` (V-1). `as="a"` and `asChild` render no `type` (B-2). Then import `AtlasButton`, `ButtonVariants`, `BaseButtonProps`, `ButtonIntent` and `ButtonSize` from the package root (V-8).

### Tests for User Story 1 ⚠️

> **NOTE: Write these tests FIRST and make sure they FAIL before implementation**

- [ ] T005 [P] [US1] Create `PKG/src/tests/components/Button/Button.test.ts` (jsdom). Cover:
  - B-1: for every intent in `data-model.md` `AtlasButton.intent` × every size in `data-model.md` `AtlasButton.size`, the root has `atlas-button atlas-button--{intent} atlas-button--{size}`, `data-intent` and `data-size`. With no props, also check the B-1 defaults and `type="button"`, citing `data-model.md` `AtlasButton.as` and `AtlasButton.type`.
  - `type="submit"` is applied to a native `button`.
  - B-2: `as="a"` and `asChild` around an `<a>` render no `type` attribute (`data-model.md` `AtlasButton.asChild`; data-model Validation rules).
  - B-10: an `#icon` slot sets `data-icon`, and a `#trailing` slot sets `data-trailing`.
  - R-141-4: the component declares no emits, and an `onClick` listener passed through `h` is called once when the rendered `button` is clicked.
- [ ] T006 [P] [US1] Create `PKG/src/tests/components/Button/Button.a11y.test.ts` (jsdom). Mount a default `AtlasButton` with a text label, run `axe-core` on its container, and assert there are no violations (AC-141-5, default state; V-5). Only disable rules that jsdom cannot evaluate (for example `color-contrast`), and add a comment naming each disabled rule.

### Implementation for User Story 1

- [ ] T007 [US1] In `PKG/src/types/button.ts`, remove the `cva` import, `ButtonVariants` and `ButtonVariantProps`. Add exported literal unions `ButtonIntent` and `ButtonSize`, each with JSDoc, whose members are those of `data-model.md` `AtlasButton.intent` and `AtlasButton.size` (research R-2). Type `BaseButtonProps.intent` as `ButtonIntent` and `BaseButtonProps.size` as `ButtonSize`. Keep `type`, `disabled`, `loading`, `showDelay` and `minDuration` as they are. The file must contain no runtime code.
- [ ] T008 [US1] Create `PKG/src/components/Button/variants.ts`. Export `ButtonVariants` with JSDoc, using the `cva("atlas-button", …)` definition moved unchanged from the old `PKG/src/types/button.ts`, including `defaultVariants` (`data-model.md` `AtlasButton.intent`, `AtlasButton.size`). Check the variant maps against `ButtonIntent` and `ButtonSize` from `@atlas-vue/types` with `satisfies`, so a missing or extra key fails typecheck (depends on T007).
- [ ] T009 [US1] In `PKG/src/types/index.ts`, remove `export { ButtonVariants } from "./button";` and add `ButtonIntent` and `ButtonSize` to the `export type { BaseButtonProps } from "./button";` line, so the root barrel has no duplicate `ButtonVariants` (research R-2; depends on T007).
- [ ] T010 [US1] Update `PKG/src/components/Button/Button.vue` (depends on T008):
  - Import `ButtonVariants` from the family's `./variants`, not from `@atlas-vue/types`.
  - Make the `withDefaults` defaults match `data-model.md` `AtlasButton.as`, `AtlasButton.intent`, `AtlasButton.size` and `AtlasButton.type`.
  - Add `data-intent` and `data-size` on the root, as the `data-model.md` AtlasButton Root attributes table requires (research R-6).
  - Keep `type` written only when the rendered root is a native `button`, including under `asChild` (`data-model.md` `AtlasButton.asChild`, `AtlasButton.type`).
  - Keep `data-icon`/`data-trailing` set from slot presence, and keep no emits.
- [ ] T011 [US1] Rewrite `PKG/src/components/Button/index.ts` to the export block in `contracts/AtlasButton.md`: `AtlasButton`, `ButtonVariants` from `./variants`, and the types `BaseButtonProps`, `ButtonIntent` and `ButtonSize` from `@atlas-vue/types`. Add JSDoc to each export (depends on T008, T009).
- [ ] T012 [P] [US1] Create `PKG/src/components/Button/button.css` with one `@layer components { … }` block. Move into it, unchanged, every `.atlas-button`, `.atlas-button--*`, `.atlas-button-spinner` and `.atlas-button-spinner-arc` rule from `PKG/src/styles/atlas-vue.css` (currently in the first `@layer components` block, around lines 144–310), including their state selectors (research R-3).
- [ ] T013 [US1] Edit `PKG/src/styles/atlas-vue.css` (depends on T012):
  - Delete the rules moved in T012.
  - Directly after the `@layer theme, base, components, utilities;` statement on line 1, add an `@import` of `button.css`.
  - Use the `@atlas-vue/components/Button/button.css` alias if the Vite/Tailwind pipeline resolves it. Otherwise use the relative path, which is a CSS import, not a TS import.
  - Leave the layer order unchanged.

**Checkpoint**: US1 is complete. Button renders, styles and exports correctly, and T005 and T006 pass on hosted CI.

---

## Phase 4: User Story 2 - Button loading, disabled and busy blocking (Priority: P2)

**Goal**: `loading` blocks activation at once as a soft disabled state while the button stays focusable. `data-loading` and the spinner appear only after `showDelay` and stay for at least `minDuration`, and the accessible name never changes. `disabled` (own or inherited from the form) and a blocking busy scope are read only through `useDisabledControl`, and `ignoreBusy` opts out of the busy scope.

**Independent Test**: Run the US2 cases in `Button.test.ts` with fake timers on hosted CI, following the V-2 timeline (blocked at t=0, `data-loading` absent at 149, present at 150 and 549, absent at 550). Check V-3 (busy scope, then `ignoreBusy`), V-6 (`asChild` + `loading`) and the axe checks for the loading and disabled states.

### Tests for User Story 2 ⚠️

> **NOTE: Write these tests FIRST and make sure they FAIL before implementation**

- [ ] T014 [US2] Add a `describe("loading, disabled and busy")` block to `PKG/src/tests/components/Button/Button.test.ts`, using `vi.useFakeTimers()` and restoring real timers after each test (depends on T005). Cover:
  - **B-3:** after `loading` becomes `true`, a click in the same tick does not reach the `onClick` listener. The root has `aria-busy="true"` and `aria-disabled="true"`, has no `disabled` attribute, and `focus()` makes it `document.activeElement` (`data-model.md` `AtlasButton.loading`, `AtlasButton.soft`; D-141-2).
  - **V-2 and B-4 to B-6:** the full timeline, with `data-loading` and the `aria-hidden="true"` spinner span (`data-model.md` `AtlasButton.showDelay`, `AtlasButton.minDuration`, `AtlasButton.spinner`; the default values themselves).
  - **Custom timing:** `showDelay`/`minDuration` override values are honoured.
  - **B-7:** in every phase, the accessible text (root text without `aria-hidden` subtrees) equals the label.
  - **B-8:** a `#loading` slot replaces the default arc inside the `aria-hidden` span.
  - **B-9 and V-6:** `asChild` around `<a>` with `loading` renders no spinner element, and the child gets `data-loading` after the delay.
  - **B-12:** `disabled` sets native `disabled` and `data-disabled`, and no click reaches the listener (`data-model.md` `AtlasButton.disabled`, `AtlasButton.hard`).
  - **Form inheritance:** with `disabled` left `undefined` under a parent that calls `provideForm` from `@atlas-vue/composables` with a disabled form, the button is hard-disabled. With `disabled: false`, it is not.
  - **B-11 and V-3:** inside `AtlasBusyScope` with `busy`, the button is blocked and has `data-busy`. With `ignoreBusy`, it is clickable (`data-model.md` `AtlasButton.ignoreBusy`).
- [ ] T015 [US2] Extend `PKG/src/tests/components/Button/Button.a11y.test.ts` to run `axe-core` on a button in the loading state (before and after `showDelay`, with fake timers) and in the disabled state, with no violations (AC-141-5; V-5; depends on T006).

### Implementation for User Story 2

- [ ] T016 [US2] In `PKG/src/components/Button/Button.vue`, declare `showDelay: 150` and `minDuration: 400` in `withDefaults`, and pass both to `useDelayedFlag` instead of relying on its fallbacks (`data-model.md` `AtlasButton.showDelay`, `AtlasButton.minDuration`, `AtlasButton.spinner`; research R-6). Declare `loading: false` and `ignoreBusy: false`, and keep `disabled` defaulting to `undefined` so it inherits the form state (`data-model.md` `AtlasButton.loading`, `AtlasButton.ignoreBusy`, `AtlasButton.disabled`; G-3). Do not compute `hard` or `soft` in the component. Read them only from `useDisabledControl`, imported from `@atlas-vue/composables` (`data-model.md` `AtlasButton.hard`, `AtlasButton.soft`; R-141-7; research R-1). Make sure the root attributes match the `data-model.md` AtlasButton Root attributes rows for `disabled`, `aria-disabled`, `aria-busy`, `data-disabled`, `data-busy` and `data-loading`. Keep the spinner inside an `aria-hidden="true"` span, and render none under `asChild` (`data-model.md` `AtlasButton.asChild`). Depends on T010.
- [ ] T017 [US2] Add component-level JSDoc to `AtlasButton` in `PKG/src/components/Button/index.ts`, and update the `loading` JSDoc in `PKG/src/types/button.ts`. State that the button does not announce work and that `AtlasBusyScope` should be used for announcements (spec Risks; contract Non-goals). Depends on T011.

**Checkpoint**: US1 and US2 both work. AC-141-1, AC-141-2, AC-141-3 and the button half of AC-141-5 pass on hosted CI.

---

## Phase 5: User Story 3 - Link that can be current or disabled (Priority: P3)

**Goal**: `AtlasLink` renders an anchor and emits `select(MouseEvent)` on an enabled click. `active` sets `aria-current="page"`. A disabled link has no `href`, has `aria-disabled="true"` and `tabindex="-1"`, and blocks the click. Disabled and busy state come only from `useDisabledControl`, and `link.css` lives in the family folder.

**Independent Test**: Run `Link.test.ts` and `Link.a11y.test.ts` on hosted CI. V-4: a disabled link with `href="/x"` has no `href`, has `aria-disabled="true"` and `tabindex="-1"`, emits no `select`, and the click is `defaultPrevented`. V-5: default, active and disabled links have no axe violations. This story does not depend on US1 or US2.

### Tests for User Story 3 ⚠️

> **NOTE: Write these tests FIRST and make sure they FAIL before implementation**

- [ ] T018 [P] [US3] Create `PKG/src/tests/components/Link/Link.test.ts` (jsdom). Cover:
  - **L-1:** `<a href="/docs" class="atlas-link">` (`data-model.md` `AtlasLink.as`, `AtlasLink.href`).
  - **L-2:** an enabled click emits `select` once with the `MouseEvent`, and `defaultPrevented` is `false`.
  - **L-3:** `active` sets `aria-current="page"` and `data-active` (`data-model.md` `AtlasLink.active`).
  - **L-4 and L-5 (V-4):** `disabled` with `href` sets `role="link"`, `aria-disabled="true"`, `tabindex="-1"` and `data-disabled`, renders no `href`, emits no `select`, and the click is `defaultPrevented` (`data-model.md` `AtlasLink.disabled`).
  - **L-6:** `asChild` around a plain `<a href>` child with `disabled` merges `href` removal and `tabindex="-1"` onto the child and prevents the click in the capture phase (`data-model.md` `AtlasLink.asChild`).
  - **L-7:** inside `AtlasBusyScope` with `busy`, the click is blocked and the link has `data-busy`. With `ignoreBusy`, it emits `select` (`data-model.md` `AtlasLink.ignoreBusy`).
  - **Form inheritance:** with `disabled` left `undefined` under a disabled `provideForm` parent, the link is disabled.
- [ ] T019 [P] [US3] Create `PKG/src/tests/components/Link/Link.a11y.test.ts` (jsdom). Run `axe-core` on the default, active and disabled link states, with no violations (AC-141-5; V-5). Disable only rules jsdom cannot evaluate, and add a comment naming each one.

### Implementation for User Story 3

- [ ] T020 [US3] In `PKG/src/components/Link/Link.vue`, set `tabindex="-1"` on the root (merged onto the child under `asChild`) while disabled (`data-model.md` `AtlasLink.disabled`, `AtlasLink.asChild`; research R-6). Keep the rest of the behaviour as the `data-model.md` AtlasLink Root attributes table specifies, citing `data-model.md` `AtlasLink.as`, `AtlasLink.href`, `AtlasLink.active` and `AtlasLink.ignoreBusy`:
  - `href` is removed while disabled.
  - `role="link"` is set only when `disabled && href`.
  - `aria-current="page"` and `data-active` are set from `active`.
  - `data-busy` is set from the busy scope unless `ignoreBusy`.
  - `defineEmits<{ select: [event: MouseEvent] }>()` emits only on an enabled click.

  Read disabled and busy state only through `useDisabledControl` from `@atlas-vue/composables`, and do not compute it in the component (R-141-7).

- [ ] T021 [P] [US3] Update the JSDoc in `PKG/src/types/link.ts`. Document `ignoreBusy` on `LinkProps` as an additive opt-out from the surrounding busy scope that matches the Button opt-out (research R-6). Document `disabled` as inheriting the form state when `undefined`.
- [ ] T022 [US3] Rewrite `PKG/src/components/Link/index.ts` to the export block in `contracts/AtlasLink.md`: `AtlasLink` and `export type { LinkProps } from "@atlas-vue/types"`, each with JSDoc. The component JSDoc notes that L-6 only holds for router links that respect `event.defaultPrevented` (contract Non-goals). Depends on T020.
- [ ] T023 [P] [US3] Create `PKG/src/components/Link/link.css` with one `@layer components { … }` block. Move into it, unchanged, every `.atlas-link` rule (including state selectors) from `PKG/src/styles/atlas-vue.css`, currently around line 2198 (research R-3).
- [ ] T024 [US3] Edit `PKG/src/styles/atlas-vue.css`: delete the rules moved in T023, and add an `@import` of `link.css` next to the `button.css` import from T013, using the same path style. If US1 has not landed yet, put it directly after the `@layer` order statement on line 1. Depends on T023, and on T013 when US1 is done first, because they edit the same file.

**Checkpoint**: All three stories work on their own. AC-141-1 to AC-141-5 are covered.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Docs, consistency checks and hosted-CI validation across stories

- [ ] T025 [P] Update `docs/components/Button.md`:
  - Source paths become `PKG/src/components/Button/Button.vue`, `variants.ts` and `button.css`.
  - Document the `ButtonIntent` and `ButtonSize` types.
  - Document the explicit `showDelay` 150 ms and `minDuration` 400 ms defaults, `data-intent`/`data-size`, and the `type="button"` default (D-141-1).
  - Explain that a loading button stays focusable (D-141-2), that `asChild` renders no spinner, and that announcements belong to `AtlasBusyScope`, not the button (spec Risks).
- [ ] T026 [P] Update `docs/components/Link.md`:
  - Add the `link.css` source path.
  - Document `tabindex="-1"` and `href` removal while disabled, `aria-current="page"` for `active`, the `ignoreBusy` prop, and the `asChild` router-link caveat (L-6).
- [ ] T027 [P] In `eslint-rules/domain-imports.test.js`, change the virtual lint path `packages/libs/atlas-vue/src/components/Buttons/PolicyCheck.vue` to `.../components/Button/PolicyCheck.vue`. The path is only passed to `lintText`, so this is for consistency. Then confirm that no `components/Buttons` reference is left in the repository, outside `.specify/` and `specs/`.
- [ ] T028 Review every file touched in T002–T024 for the package rules:
  - JSDoc on every public export.
  - No `any`.
  - No `../` TS imports.
  - Runtime `dependencies` unchanged.
- [ ] T029 Run every command in `quickstart.md` on GitHub-hosted Actions only, on the final PR head, and check V-1 to V-8. For V-7, inspect the built stylesheet for the `.atlas-button` and `.atlas-link` rules inside `@layer components`. Include the builder and flags bundle-size tests. If a size test exceeds its cap, report the exact bytes to the owner and never raise a cap. Record every result and the tested head SHA in the PR body.
- [ ] T030 In the PR body, list the owner follow-ups that `spec.md` cannot carry (it must not be edited), from plan.md "Spec deviations and owner follow-ups":
  - R-1: `useDisabledControl` is exported from `@atlas-vue/composables`.
  - R-4: tests live in `src/tests/components/…`.
  - R-7: `PKG/AGENTS.md` "local checks are the gate" conflicts with G-1.

  Leave the merge to the existing review gates (CodeRabbit on the current head included). No merge authority is assumed.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T001 is needed before any jsdom or axe test can run.
- **Foundational (Phase 2)**: T002 → T003 and T004 (T004 is [P] with T003). Blocks all stories.
- **US1 (Phase 3)**: Needs Phase 2.
- **US2 (Phase 4)**: Needs US1. It extends `Button.vue`, `Button.test.ts`, `Button.a11y.test.ts` and `Button/index.ts`.
- **US3 (Phase 5)**: Needs Phase 2 only, and can run in parallel with US1 and US2. Its one shared file is `PKG/src/styles/atlas-vue.css`, so T013 and T024 must not run at the same time.
- **Polish (Phase 6)**: Needs all stories. T029 needs everything else done, and T030 comes after T029.

### User Story Dependencies

- **US1 (P1)**: Starts after Phase 2. Depends on no other story.
- **US2 (P2)**: Starts after US1, because it uses the same component and test files.
- **US3 (P3)**: Starts after Phase 2. Depends on no other story.

```text
T001 ─┐
T002 ─┼─▶ T003, T004 ─┬─▶ US1 (T005–T013) ─▶ US2 (T014–T017) ─┐
      │               └─▶ US3 (T018–T024) ────────────────────┼─▶ Polish (T025–T030)
```

### Within Each User Story

- Write the tests first and confirm they fail (for already-met behaviour, confirm they exercise it) before implementing.
- Types (T007) → variants (T008) → barrel (T009) → component (T010) → family index (T011). Move the CSS (T012 → T013) in parallel with the TS chain.
- Finish a story before treating its checkpoint as passed.

### Parallel Opportunities

- Phase 2: T003 and T004.
- US1: T005 and T006 (tests). T012 (CSS) alongside T007–T011.
- US3: T018 and T019 (tests). T021 and T023 alongside T020.
- With the stories: US3 as a whole alongside US1 and then US2 (watch `atlas-vue.css`).
- Polish: T025, T026 and T027.

---

## Parallel Example: User Story 1

```bash
# Tests first, together:
Task: "Create PKG/src/tests/components/Button/Button.test.ts (B-1, B-2, B-10, R-141-4)"
Task: "Create PKG/src/tests/components/Button/Button.a11y.test.ts (default state)"

# Then the CSS move alongside the TS chain:
Task: "Create PKG/src/components/Button/button.css"          # T012
Task: "T007 → T008 → T009 → T010 → T011 (types, variants, barrel, Button.vue, index)"
```

## Parallel Example: User Story 2

```bash
# US2 tasks edit files from US1, so run them in order:
Task: "T014 Button.test.ts loading/disabled/busy block"  then  "T015 Button.a11y.test.ts states"
Task: "T016 Button.vue defaults and attributes"           then  "T017 JSDoc"
```

## Parallel Example: User Story 3

```bash
Task: "Create PKG/src/tests/components/Link/Link.test.ts (L-1 to L-7)"
Task: "Create PKG/src/tests/components/Link/Link.a11y.test.ts"
Task: "Update JSDoc in PKG/src/types/link.ts"                 # T021
Task: "Create PKG/src/components/Link/link.css"               # T023
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: T001 (pinned devDependencies and lockfile, on a hosted runner).
2. Phase 2: T002–T004 (folder rename and importers).
3. Phase 3: US1.
4. **Stop and validate** on hosted CI: V-1, V-8 and the default-state axe check.

### Incremental Delivery

1. Setup and Foundational give a renamed family with the same behaviour.
2. US1 adds the family layout and intent/size `data-*` (MVP).
3. US2 adds explicit loading defaults and tests for blocking, busy and disabled.
4. US3 adds `tabindex="-1"` on a disabled link, `link.css` and the Link tests.
5. Polish adds docs and the full quickstart run on hosted CI, and fills in the PR body.

All stories ship in one PR. Docs must change in the same PR as the behaviour (package rule).

### Parallel Team Strategy

After Phase 2, developer A takes US1 then US2 (Button), and developer B takes US3 (Link). They coordinate only on `PKG/src/styles/atlas-vue.css` (T013 and T024).

---

## Notes

- [P] tasks touch different files and have no incomplete dependencies.
- `spec.md` is a read-only symlink. Record deviations in the PR body (T030), never in the spec.
- Already-met behaviour (R-141-2/3/4/7 and most of R-141-5/6) changes only where research R-6 says so. Otherwise the tests prove it.
- No GCP changes, so `infra/atlas-terraform/AGENTS.md` does not apply.
