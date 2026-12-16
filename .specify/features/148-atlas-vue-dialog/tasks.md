---
description: "Task list for 148-atlas-vue-dialog"
---

# Tasks: atlas-vue Dialog

**Input**: Design documents from `.specify/features/148-atlas-vue-dialog/`
(`spec.md` is a read-only symlink to `specs/148-atlas-vue-dialog.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md,
contracts/dialog-components.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-148-1 to AC-148-5)
explicitly require component tests, browser tests and accessibility checks.

**Organization**: The spec has no prioritized user stories. The stories below
are derived from its Goals and acceptance criteria, in the order of the
acceptance criteria. This is a **gap plan**: the `Dialog` family already
exists, so tasks edit existing files unless they say "create".

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story this task belongs to (US1–US5)

## Path and citation conventions

- `PKG` = `packages/libs/atlas-vue` (repository-relative). `DLG` = `PKG/src/components/Dialog`. `TST` = `PKG/src/tests/components/Dialog`.
- Imports use `@atlas-vue/...` aliases, never `../` (`domain-imports` lint). Every public export gets JSDoc. No `any`.
- Field citations point to `data-model.md` as `Entity.field`. Props are cited as `Props.<Part>.<prop>`, and machine rows as `DialogState` row `<from> --<EVENT>--> <to>`.
- **Execution rule**: The implementer does not run builds, tests or checks locally, in a VM or against the shared GKE cluster. Every task's tests are verified by the `quality` job in `.github/workflows/ci.yml` on GitHub-hosted Actions (constitution G-1; root repository policy). If hosted Actions is unavailable, queue or escalate. Root repository policy and the constitution take precedence over repository policy, which says "CI is currently disabled".

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Shared test helpers and the family stylesheet move. No behaviour changes.

- [ ] T001 [P] Create the shared jsdom test helper `TST/dialogTestUtils.ts`. It is not collected as a test, because the Vitest include is `*.test.ts`. It exports, with JSDoc: (a) `stubDialogElement()`, which installs `HTMLDialogElement.prototype.showModal` and `close` as `vi.fn` stubs that set or clear `open` and dispatch a `close` event on close, plus a restore function; (b) `stubAnimations()`, which stubs `Element.prototype.getAnimations` so a test can return finite or infinite animations whose `finished` it resolves or rejects by hand; (c) `stubReducedMotion(reduce: boolean)`, which stubs `window.matchMedia`; (d) a `mountDialog(options)` helper that mounts Root, Trigger, Content and Close (as in the spec's Usage example), with controlled and uncontrolled `open` variants. A controlled parent that refuses requests simply ignores `update:open`. See research.md R11.
- [ ] T002 [P] Move the `.atlas-dialog-trigger`, `.atlas-dialog-close` and `.atlas-dialog-content` rules, including `::backdrop` and `data-side` rules, from `PKG/src/styles/atlas-vue.css` (around lines 674–762) into a new `DLG/dialog.css`. Wrap them in `@layer components` with `@reference "tailwindcss/theme.css";` at the top, and add `import "./dialog.css";` to `DLG/index.ts`. Delete the moved rules from `atlas-vue.css` and keep the selectors and declarations unchanged. See research.md R8 and the CSS contract in contracts/dialog-components.md.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The three-state machine and its wiring, which every story builds on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 [P] Add `export type DialogState = "closed" | "open" | "closing"` with JSDoc to `PKG/src/types/dialog.ts`, per `data-model.md` → `DialogState`. Add JSDoc to the existing `contentId` prop, per `data-model.md` → `Props.Root.contentId`. Export `DialogState` so it is reachable from the root `atlas-vue` entry the same way as `DialogContentProps`, and add the type re-export in `DLG/index.ts` as contracts/dialog-components.md "Exports" requires. Depends on T002, which also edits `DLG/index.ts`.
- [ ] T004 [P] Write pure machine tests in `TST/dialogMachine.test.ts` (quickstart scenario 6), using spy effects. Cover every row of `data-model.md` → `DialogState`: `closed --OPEN--> open`; `open --CLOSE--> closing`; `closing --SETTLED--> closed`; `closing --OPEN--> open`, with no second show effect; and `open --NATIVE_CLOSED--> closed`. Also check that a `SETTLED` carrying a stale token, from a closing that was cancelled by `OPEN`, is ignored, and that events not listed for a state do nothing. These tests must fail before T005.
- [ ] T005 Create `DLG/machine.ts` with JSDoc on every export. It exports a factory that builds the dialog machine with `createMachine` from `@atlas-vue/composables`, with initial state `closed`, the states of `data-model.md` → `DialogState`, and events `OPEN`, `CLOSE`, `SETTLED` (carrying a token) and `NATIVE_CLOSED`. Side effects are injected (show, begin closing, finish close, native-closed handling), so the module has no DOM access and T004 can drive it. The machine also owns the closing token: entering `closing` issues a new token, `OPEN` while `closing` invalidates it, and `SETTLED` is accepted only when its token matches. If `createMachine` has no guards or event payloads, do the token check inside the factory's `SETTLED` dispatch. Do not change `createMachine` itself. See research.md R1.
- [ ] T006 Rewire `DLG/DialogContent.vue` onto `DLG/machine.ts` and replace the inline two-state `createMachine` block. The content's `data-state` binding must come from the machine state, not from `ctx.open` (`data-model.md` → `DialogState`; contracts "Rendered DOM contract", Content row). `watch(ctx.open, …, { flush: "post" })` and `onMounted` send `OPEN` or `CLOSE`, and every write to `ctx.open` is only a request (`data-model.md` → `DialogRootContext.open`). The `open` entry keeps today's `showDialog` (`showModal()` only when the element is a `dialog` and not already open, then `topLayer.push`). The `closed` entry calls `topLayer.pop` and then `dialog.close()` if the element is open. For now the begin-closing effect sends `SETTLED` straight away (US2 adds the animation wait). Keep the existing `@cancel.prevent`, `pointerdown` and backdrop-click handlers, and the `syncClosed` focus code (US1 and US3 replace those).

**Checkpoint**: The machine drives `data-state` (`closed`, `open`, briefly `closing`); the existing `dialogSide.test.ts` still applies.

---

## Phase 3: User Story 1 - Modal opens and closes through the model (Priority: P1) 🎯 MVP

**Goal**: A native modal opened with `showModal()`. Escape, a backdrop press and Close all request close through `v-model:open`, and a controlled parent can refuse, even when the browser force-closes the element. Covers R-148-1, R-148-2, R-148-3 (the `showModal` part), R-148-5 and R-148-8.

**Independent Test**: Quickstart scenarios 1–3 in `TST/dialog.test.ts` pass in the hosted `quality` job (AC-148-1).

### Tests for User Story 1 ⚠️

> Write these first; they must fail where behaviour is missing (the forced-native-close refusal).

- [ ] T007 [US1] Create `TST/dialog.test.ts` (`// @vitest-environment jsdom`, using the T001 helpers) with a `describe("AC-148-1")` block:
  - Trigger click calls `showModal` once and sets content `data-state="open"`.
  - The trigger is a `button` with `type="button"`, `aria-haspopup="dialog"`, `aria-expanded` going from `"false"` to `"true"`, and `aria-controls` equal to the content `id`.
  - The content `id` is the generated one by default, and the `contentId` prop value when one is passed.
  - `defaultOpen: true` opens on mount, and changing it after mount has no effect.
  - Uncontrolled: a `cancel` event, and a backdrop click (pointerdown on the content, then a click with `detail: 1` outside its bounding rect), each end in `data-state="closed"` with `close` called.
  - Controlled with a refusing parent: `cancel`, a backdrop click and the Close button each emit `update:open` with `false`, while `data-state` stays `open` and `showModal` is not called again.
  - Forced native close with a refusing parent: calling the stubbed `close()` directly, which fires `close`, leads to `showModal` being called again after `nextTick` and `data-state="open"`.
  - Close renders `button type="button"`, closes the dialog, and still works inside a busy context because `ignoreBusy` defaults to `true`.

### Implementation for User Story 1

- [ ] T008 [US1] In `DLG/DialogContent.vue`, replace `syncClosed` with the `open --NATIVE_CLOSED--> closed` handling from `data-model.md` → `DialogState` and research.md R3. The native `close` handler ignores the event unless the machine is `open` and the element is no longer open. Otherwise it requests `ctx.open.value = false` (`data-model.md` → `DialogRootContext.open`). After `nextTick`, if the model is still `true` (refused), it calls `showModal()` again, calls `topLayer.push`, and leaves the machine in or returns it to `open`. If not refused, it sends `NATIVE_CLOSED` so the machine reaches `closed` without a second `close()` call. Keep the focus code that sits in `syncClosed` today working in this path until T015 replaces it.
- [ ] T009 [US1] Check `DLG/DialogRoot.vue`, `DLG/DialogTrigger.vue` and `DLG/DialogClose.vue` against T007, and change them only where a T007 case fails. The plan marks all three "keep". Rules to keep: `data-model.md` → `Props.Root.defaultOpen` (read once), `Props.Root.contentId`, `Props.Root.v-model:open`, `DialogRootContext.contentId` (also used for the trigger's `aria-controls`), and `Props.Close.ignoreBusy`. Keep importing `useDisabledControl` from `@atlas-vue/composables` (research.md R10).

**Checkpoint**: AC-148-1 is green; the MVP dialog is usable.

---

## Phase 4: User Story 2 - Closing state waits for exit animations (Priority: P2)

**Goal**: `data-state` goes through `closing`, and `close()` runs only after exit animations end, or at once under reduced motion (R-148-6).

**Independent Test**: Quickstart scenarios 4–5 in `TST/dialog.test.ts` pass (AC-148-2); scenario 6 in `TST/dialogMachine.test.ts` still passes.

### Tests for User Story 2 ⚠️

- [ ] T010 [US2] Add a `describe("AC-148-2")` block to `TST/dialog.test.ts`, using `stubAnimations` and `stubReducedMotion`:
  - With a pending finite animation, after a close request `data-state` is `"closing"`, `close` has not been called and the element is still open. Resolving `finished` then calls `close` and sets `data-state="closed"`.
  - A rejected (cancelled) `finished` still settles.
  - Infinite animations are ignored, so the dialog closes straight away.
  - Under reduced motion it closes at once even when a finite animation exists, with no `closing` visible after the tick.
  - Reopening while `closing` returns to `open` without a second `showModal`, and resolving the old animation afterwards does not close the dialog.

### Implementation for User Story 2

- [ ] T011 [US2] In `DLG/DialogContent.vue`, implement the begin-closing effect for `open --CLOSE--> closing` in `data-model.md` → `DialogState` (research.md R1 and R2). The effect works as follows:
  - If `window.matchMedia?.("(prefers-reduced-motion: reduce)").matches`, or the element is not a `dialog`, send `SETTLED` straight away with the current token.
  - Otherwise collect `element.getAnimations({ subtree: true })`, keep only finite ones (`effect?.getComputedTiming().endTime` is finite), and if none are left, send `SETTLED` straight away.
  - Otherwise wait on `Promise.allSettled(animations.map((a) => a.finished))`, then send `SETTLED` with the token captured at entry.
  - Guard `getAnimations` being undefined by treating it as no animations.
- [ ] T012 [P] [US2] In `DLG/dialog.css`, add exit motion for `.atlas-dialog-content[data-state="closing"]` and its `::backdrop` (for example opacity and scale for the centred modal), only inside `@media (prefers-reduced-motion: no-preference)` (contracts "CSS contract"). Use theme tokens through `@reference`, and do not add motion outside that media query.

**Checkpoint**: AC-148-2 is green; US1 tests still pass.

---

## Phase 5: User Story 3 - Focus returns to the trigger (Priority: P3)

**Goal**: On close, focus returns to the trigger when focus was inside the dialog or on `body`; otherwise it stays where the user moved it. This applies to every close path (R-148-7).

**Independent Test**: Quickstart scenario 7 passes in Chromium in the hosted `quality` job (AC-148-3).

### Setup for User Story 3 (gated)

- [ ] T013 [US3] **Gate: do this only after a reviewer approves research.md R5's new dev dependency. Without approval, skip it and use the fallback in T014.** In `PKG/vitest.config.ts`, add a second Vitest project that runs `src/tests/**/*.browser.test.ts` in Vitest browser mode with the Playwright Chromium provider, and exclude `*.browser.test.ts` from the existing node/jsdom project. Pin the Vitest 5 Playwright provider as an exact-version dev dependency in `PKG/package.json`, with the matching `package-lock.json` entry (G-7). Do not add runtime dependencies. If updating the lockfile would need a local `npm` run, which the execution rule above forbids, escalate to the coordinator instead of running it.

### Tests for User Story 3 ⚠️

- [ ] T014 [US3] Create `TST/dialogFocus.browser.test.ts` (Chromium; no `showModal` stubs). Close from inside the dialog in three ways: the Close button, Escape, and a model set to `false` while focus is on an input inside the dialog. In each case, after `closed`, `document.activeElement` must be the trigger, including when the dialog was opened through the model and not the trigger. When focus is on `body` at close, it also returns to the trigger. When focus has been moved to an element outside the dialog before the close completes, it must stay there. Build this case in a way Chromium can actually reach, for example a second modal stacked above whose button is focused while the first dialog closes. **Fallback if T013 is not approved**: write the same cases as `TST/dialogFocus.test.ts` in jsdom with T001's stubs and real `focus()` calls, add a Chromium story covering them in `@atlas/storybook-vue`, and state in the PR body that the owner must accept AC-148-3 not being met as written.

### Implementation for User Story 3

- [ ] T015 [US3] In `DLG/DialogContent.vue`, move focus return into the `closing --SETTLED--> closed` finish-close effect in `data-model.md` → `DialogState` (research.md R4). The steps are:
  - Before `dialog.close()`, record whether `document.activeElement` is null, `document.body`, or contained in the dialog.
  - Call `topLayer.pop` and `close()`.
  - Then call `focus()` on `resolveElement(ctx.triggerRef.value)` only if the recorded value was true (`data-model.md` → `DialogRootContext.triggerRef`).
  - Make the `NATIVE_CLOSED` path from T008 use the same helper, evaluated when the `close` event fires because the browser has already closed the element.
  - Remove the old copy of this logic that was in `syncClosed`.

**Checkpoint**: AC-148-3 is green (or the fallback is recorded); US1 and US2 still pass.

---

## Phase 6: User Story 4 - Misuse warns once in development (Priority: P4)

**Goal**: A content element that is not a `dialog`, and content without an accessible name, each warn once per page load in development. A non-`dialog` element never acts as a fake modal (R-148-3 warning, R-148-9; G-3).

**Independent Test**: Quickstart scenario 8 in `TST/dialog.test.ts` passes (AC-148-4).

### Tests for User Story 4 ⚠️

- [ ] T016 [US4] Add a `describe("AC-148-4")` block to `TST/dialog.test.ts`. Use `vi.resetModules()` and dynamic imports so the once-guards start fresh for each case, and spy on `console.warn`. Cases:
  - Mounting twice with content `as="div"` (and once with `asChild` wrapping a `div`) gives exactly one warning naming the non-`dialog` problem, and `showModal` is never called.
  - Mounting twice without `aria-label` or `aria-labelledby` gives exactly one naming warning.
  - A labelled `dialog` gives no warning.
  - No warning appears in production mode, using the same dev guard that `warnIfDeprecatedDialogSide` uses.

### Implementation for User Story 4

- [ ] T017 [P] [US4] In `PKG/src/utils/devWarnings.ts`, add `warnIfNotDialog(element)` and `warnIfUnnamedDialog(element)` with JSDoc, each guarded by a module-level flag so it warns once per page load, in the same pattern and with the same dev-only guard as `warnIfDeprecatedDialogSide` (`data-model.md` → "Validation / dev warnings" rows; research.md R9). Export both through `@atlas-vue/utils` in the same way as the existing warnings. Leave `warnIfUnnamed` unchanged, because other families use it.
- [ ] T018 [US4] In `DLG/DialogContent.vue`, in `onMounted`, call `warnIfNotDialog` on the rendered element and `warnIfUnnamedDialog` in place of the current `warnIfUnnamed(…, "AtlasDialogContent")`. When `as` or `asChild` renders a non-`dialog`, the content must still never call `showModal` or `topLayer.push` (`data-model.md` → `Props.Content.as` / `Props.Content.asChild`: "Content must still render a `dialog`").

**Checkpoint**: AC-148-4 is green.

---

## Phase 7: User Story 5 - Accessible dialog and logical-edge drawer (Priority: P5)

**Goal**: The open dialog and the open drawer (`side` set to `start` or `end`) pass the accessibility checks, and the drawer slides from the correct inline edge in both LTR and RTL (R-148-4, D-148-2).

**Independent Test**: Quickstart scenario 9 in `TST/dialog.test.ts` passes (AC-148-5); scenario 10 (`PKG/src/tests/components/dialogSide.test.ts`) still passes.

### Tests for User Story 5 ⚠️

- [ ] T019 [US5] Add a `describe("AC-148-5")` block to `TST/dialog.test.ts`. Run it for `side` unset, `side="start"` and `side="end"` (`data-model.md` → `Props.Content.side`), and apply the research.md R6 assertions to the open dialog:
  - The element is a `dialog` with `open` set by `showModal`.
  - It has an `aria-label`, or an `aria-labelledby` that resolves to an existing element with text.
  - The trigger has `aria-haspopup="dialog"`, `aria-expanded="true"` and `aria-controls` equal to the content `id`.
  - Close is a `button` with `type="button"`.
  - `data-side` is absent or logical (`start`/`end`).

### Implementation for User Story 5

- [ ] T020 [P] [US5] In `DLG/dialog.css`, add drawer slide-in and slide-out motion keyed on `[data-side="start"]` and `[data-side="end"]` combined with `[data-state="open"|"closing"]`, using logical positioning (`inset-inline-start`/`inset-inline-end`). Flip the `translate` direction under `:dir(rtl)`. Keep all motion inside `@media (prefers-reduced-motion: no-preference)`. The deprecated `left`/`right` values must keep their current physical-edge layout (`data-model.md` → `Props.Content.side`: deprecated aliases). Do not alter `warnIfDeprecatedDialogSide`.

**Checkpoint**: All five stories pass independently.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T021 [P] Update `docs/components/Dialog.md` (repository root). Document the `closed`/`open`/`closing` states and the `DialogState` export, the exit-animation wait and immediate close under reduced motion, close requests through `v-model:open` including how a refusal re-shows the dialog after a forced native close, the focus-return rule, the two once-only development warnings, and `side="start"|"end"` with the deprecated `left`/`right`.
- [ ] T022 [P] Audit every file changed by T001–T020: JSDoc on each public export (`exported-jsdoc`), no `any`, no `../` imports, no new runtime dependencies, and no `.atlas-dialog-*` rules left in `PKG/src/styles/atlas-vue.css`. Fix any findings in the affected files.
- [ ] T023 Validate on GitHub-hosted Actions only. Push the task branch and open or update the PR, then confirm that the `quality` job on the PR head passes quickstart scenarios 1–10. Confirm the builder and flags bundle-size tests (`PKG/src/tests/builder/bundleSize.test.ts`, `PKG/src/tests/flags/bundleSize.test.ts`) pass. If a cap is exceeded, report the exact bytes to the owner and never raise a cap. Record the head SHA and the results in the PR body. Wait for CodeRabbit's automatic review of the head and address every finding, without posting trigger commands. Do not merge without explicit owner authorization, and leave all review, spend and deployment gates untouched.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none. T001 and T002 run in parallel.
- **Foundational (Phase 2)**: after Setup, and it blocks every story. T003 needs T002 (`DLG/index.ts`). T004 must fail before T005. T005 comes before T006.
- **User stories (Phases 3–7)**: each needs only Phase 2. They are functionally independent but share two files, so tasks on those files run one at a time:
  - `DLG/DialogContent.vue`: T008 → T011 → T015 → T018 (take them in this order, or merge carefully).
  - `TST/dialog.test.ts`: T007 is created first, then T010, T016 and T019 each add a `describe` block.
  - `DLG/dialog.css`: T012 and T020 (one at a time).
- **US3**: T013 (gated) → T014 → T015. T015 builds on T008's native-close path.
- **Polish (Phase 8)**: after the stories you want to ship. T023 comes last.

### Within Each User Story

Tests come first and must fail before the implementation. Styles marked [P] can run alongside the story's `DialogContent.vue` work.

### Parallel Opportunities

- Phase 1: T001 ∥ T002.
- Phase 2: T003 ∥ T004.
- US2: T012 ∥ T011. US4: T017 ∥ T016/T018. US5: T020 ∥ T019.
- Across stories: T017 (devWarnings), T013 (vitest config) and T014 (browser test) touch files no other story edits, so they can run alongside any other story.
- Polish: T021 ∥ T022.

---

## Parallel Example: User Story 4

```bash
Task: "T016 Add AC-148-4 tests to TST/dialog.test.ts"
Task: "T017 Add warnIfNotDialog and warnIfUnnamedDialog to PKG/src/utils/devWarnings.ts"
# then
Task: "T018 Call both warnings from DLG/DialogContent.vue onMounted"
```

## Parallel Example: User Story 2

```bash
Task: "T011 Exit-animation wait and reduced-motion check in DLG/DialogContent.vue"
Task: "T012 Closing exit motion in DLG/dialog.css"
```

---

## Implementation Strategy

### MVP first (User Story 1 only)

1. Phase 1 → Phase 2 (machine in place, `data-state` from machine).
2. Phase 3 (US1): close requests through the model, including refusal after a forced native close.
3. **Stop and validate**: AC-148-1 green in the hosted `quality` job.

### Incremental delivery

US1 (model) → US2 (exit animations) → US3 (focus; needs the R5 decision) →
US4 (warnings) → US5 (accessibility and drawer motion) → Polish. Each adds its
own `describe` block and must leave the earlier blocks green. Get the R5
reviewer decision early, because it decides how US3 is tested.

### Open decisions carried from plan.md (not decided by these tasks)

- R5: new pinned dev dependency for Vitest browser mode (gates T013 and the T014 path).
- R6: explicit accessibility assertions instead of axe-core. Adding axe-core would be a separate reviewer-approved task.
- R7: tests live in `src/tests/components/Dialog/`, not the spec's `Dialog/tests/`.

## Notes

- [P] = different files, no dependency on incomplete tasks.
- Never edit `spec.md` (symlink to the approved spec).
- Commit after each task or logical group; merging needs explicit owner authorization.
