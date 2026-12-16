---
description: "Task list for SPEC-147 atlas-vue anchored overlays: Popover and Tooltip"
---

# Tasks: atlas-vue anchored overlays: Popover and Tooltip

**Input**: Design documents from `.specify/features/147-atlas-vue-popover-tooltip/`

**Prerequisites**: plan.md, spec.md (read-only symlink to the approved spec), research.md, data-model.md, contracts/popover.md, contracts/tooltip.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-147-1 … AC-147-6) name component tests, shadow-root tests, fake-timer tests, browser tests and accessibility checks, so each story writes its tests first.

**Execution rule (constitution G-1, Atlas Execution and Merge Requirements)**: No task runs `npm`, Vitest, a build, lint or type check on local compute, a developer VM, the retired `atlas-sandbox` VM or the shared GKE cluster. Every "verify" step means "verify on the GitHub-hosted Actions run for the task branch". If hosted Actions is unavailable, queue or escalate. Nothing in this file authorizes a merge.

**Organization**: The spec has no numbered user stories. The stories below come from its two delivered families. Each one can be built, tested and shipped on its own:

- **US1 (P1) Popover**: R-147-1 (popover side), R-147-2, R-147-3, R-147-4; AC-147-1, AC-147-2, AC-147-5 (popover), AC-147-6 (popover)
- **US2 (P2) Tooltip**: R-147-1 (tooltip side), R-147-5, R-147-6, R-147-7; AC-147-3, AC-147-4, AC-147-5 (tooltip), AC-147-6 (tooltip)

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2)
- Paths are relative to the repository root. Package root: `packages/libs/atlas-vue/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the family folders and confirm the four implementation assumptions listed at the end of research.md before any code depends on them.

- [ ] T001 Create the empty family folders `packages/libs/atlas-vue/src/components/Popover/tests/` and `packages/libs/atlas-vue/src/components/Tooltip/tests/` per the plan.md Source Code layout. Do not add `variants.ts` or `messages.ts` (research R-11)
- [ ] T002 [P] Confirm research assumptions 1 and 2 by reading the public exports of `@atlas-vue/composables`: `useAnchoredLayer` accepts `side`/`align`/`flip` and exposes the resolved placement, and `useDismiss` supports an `inside` element list, an Escape-only mode (outside press off) and a layer stack. Also check whether it exports `Side`/`Align` types. Record each result, and any fallback used (for example, reading placement from the layer element), under "Assumptions to confirm" in `.specify/features/147-atlas-vue-popover-tooltip/research.md`
- [ ] T003 [P] Confirm research assumption 3: check that the atlas-vue Vitest config in `packages/libs/atlas-vue/` (the existing `vitest.config.*` / workspace file) defines a browser test project that `npm run test` runs and that picks up `src/components/**/tests/*.browser.test.ts`. If the project exists but does not match that glob, extend it. If adding it would need a new dependency or lockfile change, stop and escalate instead (G-7, plan "No new runtime or dev dependencies")
- [ ] T004 [P] Confirm research assumption 4 and the test conventions: find the accessibility-check helper and fake-timer pattern used by existing family tests under `packages/libs/atlas-vue/src/components/*/tests/`, and decide whether jsdom 27 supports `matches(':focus-visible')`. If it does not, note that tooltip tests stub `matches` (research R-3). Record the outcome in `.specify/features/147-atlas-vue-popover-tooltip/research.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: None beyond Phase 1. The plan adds no shared low-level code: both families consume the existing `@atlas-vue/composables`, `AtlasPrimitive` and the Busy family's `useDisabledControl`, and each family keeps its own `context.ts`. After Phase 1, US1 and US2 do not share any files except the root entry `packages/libs/atlas-vue/src/index.ts`. Each story adds its own export line there.

**Checkpoint**: Once T001–T004 are recorded, both stories can start in parallel.

---

## Phase 3: User Story 1 - Popover (Priority: P1) 🎯 MVP

**Goal**: A non-modal `role="dialog"` popover anchored to its trigger. It takes focus on open, including inside a shadow root, closes on Escape, outside press or focus leaving, and returns focus to the trigger after Escape or Close.

**Independent Test**: On the hosted CI run, `Popover/tests/popover.test.ts`, `popover.shadow.test.ts` and `popover.browser.test.ts` pass, covering quickstart scenarios 1–4, 9 (popover) and 10 (popover). No Tooltip code is needed.

### Tests for User Story 1 ⚠️

> Write these first. They must fail on the hosted CI run before T011–T017 land.

- [ ] T005 [P] [US1] Write `packages/libs/atlas-vue/src/components/Popover/tests/popover.test.ts` (jsdom) for AC-147-1 and contract behaviour from `contracts/popover.md`: trigger press opens the content with `role="dialog"` and focuses the first control (or the content itself when there is none); trigger `aria-haspopup="dialog"`, `aria-expanded`, and `aria-controls` only while mounted, including with `forceMount`; `disabled` blocks opening; Escape and `AtlasPopoverClose` close and focus the trigger; outside press and Tab past the last control close without moving focus; trigger press while open closes; slot `close()` closes without moving focus; `defaultOpen` is read once and `v-model:open` works both ways; `aria-labelledby` falls back to the trigger id unless `aria-label`/`aria-labelledby` is passed; `escapeKeyDown`, `pointerDownOutside` and `openAutoFocus` are cancellable; each part outside the root throws `AtlasPopover<Part> must be used within AtlasPopoverRoot`. Follow the transitions in `data-model.md` "Popover state transitions" (quickstart scenarios 1–3)
- [ ] T006 [US1] Add AC-147-6 accessibility checks for the open and closed states to `packages/libs/atlas-vue/src/components/Popover/tests/popover.test.ts`, using the helper found in T004 (quickstart scenario 10)
- [ ] T007 [P] [US1] Write `packages/libs/atlas-vue/src/components/Popover/tests/popover.shadow.test.ts` (jsdom) for AC-147-2: mount the popover inside an open shadow root, open it, and assert that `shadowRoot.activeElement` is the first focusable element. Then move focus to another element inside the same shadow root and assert that the popover closes through the `getRootNode().activeElement` fallback (research R-6, quickstart scenario 4)
- [ ] T008 [P] [US1] Write `packages/libs/atlas-vue/src/components/Popover/tests/popover.browser.test.ts` (Vitest browser project from T003) for AC-147-5: with the trigger near the bottom edge of the viewport and `side="bottom"`, the content's `data-side` resolves to `top` and its bounding box stays inside the viewport. The content is in the top layer (`:popover-open`) (quickstart scenario 9)

### Implementation for User Story 1

- [ ] T009 [US1] Create `packages/libs/atlas-vue/src/components/Popover/context.ts`. Define `PopoverRootContext` with `createContext` using every field from `data-model.md` PopoverRootContext: `PopoverRootContext.open`, `PopoverRootContext.contentId`, `PopoverRootContext.triggerId`, `PopoverRootContext.triggerEl`, `PopoverRootContext.contentEl`, `PopoverRootContext.isContentMounted` and `PopoverRootContext.setOpen`. Type `setOpen`'s `reason` as `data-model.md` `CloseReason`. Use the `Side` and `Align` types from `data-model.md` "Shared types", re-using the composables' types if T002 found them. The injector error text comes from `contracts/popover.md` "Errors". This file is internal and not exported (plan Structure Decision)
- [ ] T010 [US1] Implement `packages/libs/atlas-vue/src/components/Popover/PopoverRoot.vue` (`AtlasPopoverRoot`). It provides the context from T009 with `data-model.md` `PopoverRootContext.open` (through `useControllable`), `PopoverRootContext.contentId` and `PopoverRootContext.triggerId`. Its `PopoverRootContext.setOpen` moves focus to the trigger only for reasons `escape` and `close-button` (research R-7). It exposes the default slot `{ open, close }`, where `close()` uses reason `programmatic`. Props and emits follow `contracts/popover.md` AtlasPopoverRoot
- [ ] T011 [P] [US1] Implement `packages/libs/atlas-vue/src/components/Popover/PopoverTrigger.vue` (`AtlasPopoverTrigger`) through `AtlasPrimitive` as `<button type="button">`. It sets `data-model.md` `PopoverRootContext.triggerEl`; renders `id` = `PopoverRootContext.triggerId`, `aria-haspopup="dialog"`, `aria-expanded`, `data-state`, and `aria-controls` only while `PopoverRootContext.isContentMounted`; toggles with reason `trigger`; and uses `useDisabledControl({ disabled, ignoreBusy: false })` so that `disabled` blocks opening (R-147-2, research R-10, `data-model.md` "Derived DOM state")
- [ ] T012 [P] [US1] Implement `packages/libs/atlas-vue/src/components/Popover/PopoverContent.vue` (`AtlasPopoverContent`) with the props `side` (default `bottom`) and `align` (default `center`), using `data-model.md` Shared types `Side` and `Align` with a development prop `validator`, plus `forceMount`. It does the following:
  - mounts through `usePresence`, setting `data-model.md` `PopoverRootContext.isContentMounted` to `isPresent || forceMount` and `PopoverRootContext.contentEl`;
  - anchors through `useAnchoredLayer({ anchor, layer, side, align, flip: true })` and writes the resolved `data-side`/`data-align` plus `data-state` (`data-model.md` Shared types `DataState`: `open`/`closed`);
  - renders `role="dialog"`, `id` = `PopoverRootContext.contentId`, `tabindex="-1"` and class `atlas-popover`, with `aria-labelledby` = trigger id only when `$attrs` has neither `aria-label` nor `aria-labelledby` (research R-12);
  - on open, after `nextTick`, focuses the first focusable descendant that is enabled, not inert and visible, else itself, unless `openAutoFocus` was prevented (research R-6);
  - wires `useDismiss({ inside: [triggerEl, contentEl] })` for Escape (`escape`) and outside press (`outside`), emitting the cancellable `escapeKeyDown`/`pointerDownOutside` first (research R-7, R-13);
  - closes with `focus-out` when `focusout` on the trigger or content moves focus outside both, checking `relatedTarget` with a microtask fallback to `getRootNode().activeElement` (research R-6)
- [ ] T013 [P] [US1] Implement `packages/libs/atlas-vue/src/components/Popover/PopoverClose.vue` (`AtlasPopoverClose`) through `AtlasPrimitive` as `<button type="button">`, using `useDisabledControl` with `ignoreBusy` defaulting to `true`. Pressing it calls `data-model.md` `PopoverRootContext.setOpen` with reason `close-button` (R-147-4, `contracts/popover.md` AtlasPopoverClose)
- [ ] T014 [P] [US1] Write `packages/libs/atlas-vue/src/components/Popover/popover.css` as `@layer components { .atlas-popover { … } }`, styled only through `data-state`, `data-side` and `data-align` selectors. Use no `z-index` and no positioning that would fight the top layer or anchor positioning (D-147-3, research R-8, R-11)
- [ ] T015 [US1] Create `packages/libs/atlas-vue/src/components/Popover/index.ts`. It exports `AtlasPopoverRoot`, `AtlasPopoverTrigger`, `AtlasPopoverContent` and `AtlasPopoverClose`, imports `popover.css` the way the other families do, and exports the types `AtlasPopoverRootProps`, `AtlasPopoverTriggerProps`, `AtlasPopoverContentProps` and `AtlasPopoverCloseProps` (`contracts/popover.md` "Exported types"). It does not export `context.ts` (depends on T010–T014)
- [ ] T016 [US1] Add the Popover family export to the root entry `packages/libs/atlas-vue/src/index.ts`, following the existing family export style (depends on T015)
- [ ] T017 [US1] Push the task branch and confirm on the GitHub-hosted Actions run that T005–T008 pass, along with the package's `domain-imports` lint and type checks. Do not run them locally. If hosted Actions is unavailable, queue or escalate

**Checkpoint**: Popover is fully usable and shippable on its own (MVP).

---

## Phase 4: User Story 2 - Tooltip (Priority: P2)

**Goal**: A non-interactive `role="tooltip"` description. It opens after a provider-controlled delay on hover and at once on keyboard focus, never on touch. It has a shared skip-delay window, a 150 ms grace period, and `aria-describedby` only while open.

**Independent Test**: On the hosted CI run, `Tooltip/tests/tooltip.test.ts` and `tooltip.browser.test.ts` pass, covering quickstart scenarios 5–8, 9 (tooltip) and 10 (tooltip). No Popover code is needed.

### Tests for User Story 2 ⚠️

> Write these first. They must fail on the hosted CI run before T022–T029 land.

- [ ] T018 [P] [US2] Write the AC-147-3 cases in `packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.test.ts` (jsdom, fake timers):
  - a mouse `pointerenter` leaves the tooltip closed at 699 ms and open at 700 ms;
  - a root `delayDuration` overrides the provider's;
  - after one tooltip closes, another hovered within 300 ms opens at once, and after 300 ms the delay applies again;
  - keyboard focus (`:focus-visible`, stubbed if T004 says so) opens at once;
  - a touch `pointerenter` never opens it, and touch `pointerdown` followed by focus does not open it;
  - a `disabled` root never opens and closes if it becomes disabled while open.

  These follow `data-model.md` "Tooltip state transitions" (quickstart scenarios 5–7)

- [ ] T019 [US2] Add the AC-147-4 cases to `packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.test.ts` (fake timers):
  - after `pointerleave`, the tooltip stays open within 150 ms and stays open if the pointer enters the content;
  - it closes 150 ms after leaving the content;
  - it does not close at 150 ms while the trigger has `:focus-visible`;
  - a `pointerleave` before the delay cancels the pending open;
  - blur, Escape and trigger `pointerdown` close it, and hover does not reopen it after a press until the pointer leaves and comes back (quickstart scenario 8, research R-4, R-5)
- [ ] T020 [US2] Add R-147-7 and AC-147-6 cases to `packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.test.ts`:
  - content has `role="tooltip"`, `id` = contentId, and `data-state` of `delayed-open`/`instant-open`/`closed`;
  - the trigger has `aria-describedby` only while open, including with `forceMount`;
  - a development warning is logged when content has a focusable descendant;
  - `AtlasTooltipRoot` without a provider throws `AtlasTooltipRoot must be used within AtlasTooltipProvider`, and parts outside a root throw;
  - accessibility checks pass for open and closed states, using the T004 helper (quickstart scenario 10)
- [ ] T021 [P] [US2] Write `packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.browser.test.ts` (Vitest browser project from T003) for AC-147-5: with the trigger near the top edge of the viewport and `side="top"`, the content's `data-side` resolves to `bottom` and its bounding box stays inside the viewport, in the top layer (quickstart scenario 9)

### Implementation for User Story 2

- [ ] T022 [US2] Create `packages/libs/atlas-vue/src/components/Tooltip/context.ts`, which is internal and not exported. It defines two contexts with `createContext`, each with fail-closed injector errors from `contracts/tooltip.md` (research R-1, G-3):
  - `TooltipProviderContext`, with `data-model.md` `TooltipProviderContext.delayDuration`, `TooltipProviderContext.skipDelayDuration`, `TooltipProviderContext.isOpenDelayed`, `TooltipProviderContext.onTooltipOpen` and `TooltipProviderContext.onTooltipClose`;
  - `TooltipRootContext`, with `data-model.md` `TooltipRootContext.open`, `TooltipRootContext.contentId`, `TooltipRootContext.delayDuration`, `TooltipRootContext.disabled`, `TooltipRootContext.triggerEl`, `TooltipRootContext.contentEl`, `TooltipRootContext.openReason` and the open/close actions the trigger and content need.

  It uses the `Side`/`Align`/`DataState` types from `data-model.md` "Shared types", re-using the composables' types if T002 found them

- [ ] T023 [US2] Implement `packages/libs/atlas-vue/src/components/Tooltip/TooltipProvider.vue` (`AtlasTooltipProvider`). It renders only its default slot and provides `data-model.md` `TooltipProviderContext.delayDuration` and `TooltipProviderContext.skipDelayDuration` from props, plus `TooltipProviderContext.isOpenDelayed` with a `skipTimer`: `TooltipProviderContext.onTooltipOpen` clears the timer and sets the flag to false, and `TooltipProviderContext.onTooltipClose` starts it so the flag goes back to true. It clears the timer on unmount (research R-2, R-147-5)
- [ ] T024 [US2] Implement `packages/libs/atlas-vue/src/components/Tooltip/TooltipRoot.vue` (`AtlasTooltipRoot`). It injects the provider, which throws when missing, and provides the root context. It does the following:
  - `data-model.md` `TooltipRootContext.open` comes from `useControllable` with `defaultOpen` read once; `TooltipRootContext.contentId` and `TooltipRootContext.delayDuration` follow their data-model rules;
  - it owns `TooltipRootContext.openTimer` and `TooltipRootContext.graceTimer` (grace fixed at 150 ms), `TooltipRootContext.touchInteraction`, `TooltipRootContext.suppressUntilLeave` and `TooltipRootContext.openReason`;
  - it implements the transitions in `data-model.md` "Tooltip state transitions", using a 0 ms delay while `TooltipProviderContext.isOpenDelayed` is false and calling `onTooltipOpen`/`onTooltipClose` on every move into or out of `open`;
  - `TooltipRootContext.disabled` closes the tooltip and blocks opening;
  - it clears its timers on unmount.

  Props and emits follow `contracts/tooltip.md` AtlasTooltipRoot (research R-2–R-5, R-147-5, R-147-6)

- [ ] T025 [P] [US2] Implement `packages/libs/atlas-vue/src/components/Tooltip/TooltipTrigger.vue` (`AtlasTooltipTrigger`) through `AtlasPrimitive`, as a `<button type="button">` by default with `asChild` support. It uses `useDisabledControl` with `ignoreBusy` defaulting to `true` and sets `data-model.md` `TooltipRootContext.triggerEl`. It routes events to the root:
  - `pointerenter`/`pointermove`, ignoring `pointerType === 'touch'`;
  - `pointerleave`;
  - `pointerdown`: touch sets `TooltipRootContext.touchInteraction`; any press closes the tooltip and sets `TooltipRootContext.suppressUntilLeave` without blocking the click;
  - `focus`, checking `matches(':focus-visible')` with a fallback to true if it throws;
  - `blur`.

  It renders `data-state` and sets `aria-describedby` = contentId only while `TooltipRootContext.open` (R-147-6, R-147-7, research R-3, R-5, R-9, D-147-2)

- [ ] T026 [P] [US2] Implement `packages/libs/atlas-vue/src/components/Tooltip/TooltipContent.vue` (`AtlasTooltipContent`) with the props `side` (default `top`) and `align` (default `center`), using `data-model.md` Shared types `Side` and `Align` with a development prop `validator`, plus `forceMount`. It does the following:
  - mounts through `usePresence` and sets `data-model.md` `TooltipRootContext.contentEl`;
  - anchors through `useAnchoredLayer({ …, flip: true })`, writing the resolved `data-side`/`data-align`;
  - sets `data-state` from `TooltipRootContext.openReason`, mapping hover to `delayed-open`, focus to `instant-open`, and closed to `closed` (`data-model.md` Shared types `DataState`);
  - renders `role="tooltip"`, `id` = contentId and class `atlas-tooltip`;
  - cancels and restarts the grace timer on its own `pointerenter`/`pointerleave` (research R-4);
  - registers Escape-only `useDismiss` with outside press off, so it closes first when stacked (research R-5, R-13);
  - in development, warns if it finds a focusable descendant (R-147-7)
- [ ] T027 [P] [US2] Write `packages/libs/atlas-vue/src/components/Tooltip/tooltip.css` as `@layer components { .atlas-tooltip { … } }`, styled only through `data-state`, `data-side` and `data-align` selectors. Use no `z-index` and set `pointer-events` so that the content can receive the grace-period `pointerenter` (D-147-3, research R-11)
- [ ] T028 [US2] Create `packages/libs/atlas-vue/src/components/Tooltip/index.ts`. It exports `AtlasTooltipProvider`, `AtlasTooltipRoot`, `AtlasTooltipTrigger` and `AtlasTooltipContent`, imports `tooltip.css` the way the other families do, and exports the types `AtlasTooltipProviderProps`, `AtlasTooltipRootProps`, `AtlasTooltipTriggerProps` and `AtlasTooltipContentProps` (`contracts/tooltip.md` "Exported types"). It does not export `context.ts` (depends on T023–T027)
- [ ] T029 [US2] Add the Tooltip family export to the root entry `packages/libs/atlas-vue/src/index.ts`, following the existing family export style. If US1 is in flight, coordinate edits to this file with T016
- [ ] T030 [US2] Push the task branch and confirm on the GitHub-hosted Actions run that T018–T021 pass, along with the `domain-imports` lint and type checks. Do not run them locally. If hosted Actions is unavailable, queue or escalate

**Checkpoint**: Tooltip is fully usable and shippable on its own. Popover still passes.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Behaviour that needs both families, docs from the spec's Risks, and the final hosted validation.

- [ ] T031 Add a stacked-overlay case to `packages/libs/atlas-vue/src/components/Popover/tests/popover.test.ts`: with a tooltip open inside an open popover, the first Escape closes only the tooltip and the second closes the popover, returning focus to the trigger (research R-13; needs US1 and US2)
- [ ] T032 [P] Document on `AtlasTooltipTrigger` in `packages/libs/atlas-vue/src/components/Tooltip/TooltipTrigger.vue` (JSDoc, and the package's existing component docs if T004 found a docs location) that the trigger needs its own accessible name (D-147-2), that a disabled native button must be wrapped in a focusable element (spec Risks), and that tooltips do not show on touch, so the information must be available another way (D-147-1)
- [ ] T033 [P] Review both families against `contracts/popover.md`, `contracts/tooltip.md` and `data-model.md` "Derived DOM state". Make sure no part imports composables or Busy internals other than through `@atlas-vue/composables`, `@atlas-vue/primitive` and the Busy family export (G-6, `domain-imports`), and that the lockfile in `packages/libs/atlas-vue/` is unchanged (G-7)
- [ ] T034 Run the full quickstart.md validation (scenarios 1–10) on the GitHub-hosted Actions run for the task branch via `npm run test` in `packages/libs/atlas-vue/`, together with lint and type checks. Record the run link in the PR. Do not run anything locally, and do not merge without explicit owner authorization and all review, spend and deployment gates passing

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 first; T002–T004 in parallel after it. Their results decide fallbacks used in T008, T012, T018–T021 and T024–T026.
- **Foundational (Phase 2)**: Empty; the gate is Phase 1 done.
- **US1 (Phase 3)** and **US2 (Phase 4)**: Both start after Phase 1 and do not depend on each other. The only shared file is `packages/libs/atlas-vue/src/index.ts` (T016, T029), so serialize edits to it.
- **Polish (Phase 5)**: T031 needs US1 and US2 both done. T032 needs T025. T033 and T034 come last.

### User Story Dependencies

- **US1 Popover (P1)**: Depends only on Setup.
- **US2 Tooltip (P2)**: Depends only on Setup. Its Escape handling relies on `useDismiss`'s layer stack, not on Popover code.

### Within Each User Story

- Tests first (T005–T008 / T018–T021), failing on hosted CI.
- `context.ts` → root component → parts in parallel ([P]) → `index.ts` → root entry export → hosted CI confirmation.
- US1 order: T009 → T010 → {T011, T012, T013, T014} → T015 → T016 → T017.
- US2 order: T022 → T023 → T024 → {T025, T026, T027} → T028 → T029 → T030.

### Parallel Opportunities

- Phase 1: T002, T003, T004.
- US1 tests: T005, T007, T008, which are separate files (T006 follows T005 in the same file).
- US1 parts: T011, T012, T013, T014.
- US2 tests: T018 and T021 (T019 and T020 follow T018 in the same file).
- US2 parts: T025, T026, T027.
- Across stories: all of US1 and US2 can run in parallel after Phase 1, except the root entry edits.
- Polish: T032, T033.

---

## Parallel Example: User Story 1

```text
# Tests together (separate files):
Task: "T005 popover.test.ts (AC-147-1) in packages/libs/atlas-vue/src/components/Popover/tests/popover.test.ts"
Task: "T007 popover.shadow.test.ts (AC-147-2) in packages/libs/atlas-vue/src/components/Popover/tests/popover.shadow.test.ts"
Task: "T008 popover.browser.test.ts (AC-147-5) in packages/libs/atlas-vue/src/components/Popover/tests/popover.browser.test.ts"

# Parts together, after T009 and T010:
Task: "T011 PopoverTrigger.vue"
Task: "T012 PopoverContent.vue"
Task: "T013 PopoverClose.vue"
Task: "T014 popover.css"
```

## Parallel Example: User Story 2

```text
# Tests together (separate files):
Task: "T018 tooltip.test.ts AC-147-3 cases in packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.test.ts"
Task: "T021 tooltip.browser.test.ts (AC-147-5) in packages/libs/atlas-vue/src/components/Tooltip/tests/tooltip.browser.test.ts"

# Parts together, after T022–T024:
Task: "T025 TooltipTrigger.vue"
Task: "T026 TooltipContent.vue"
Task: "T027 tooltip.css"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (T001–T004) and record the assumption results in research.md.
2. Complete Phase 3 (T005–T017).
3. **Stop and validate**: the US1 tests and lint/type checks are green on GitHub-hosted Actions.
4. Open a PR for review if wanted. Merging still needs explicit owner authorization and all gates.

### Incremental Delivery

1. Setup → Popover (MVP) → hosted CI green.
2. Tooltip → hosted CI green; Popover tests still green.
3. Polish (T031–T034) → full quickstart green on hosted CI.

### Parallel Team Strategy

After Phase 1, one worker takes US1 and another takes US2, sharing only `packages/libs/atlas-vue/src/index.ts`. Polish starts when both are done.

---

## Notes

- `spec.md` is a read-only symlink to the approved spec. Tasks never edit it.
- Constrained fields are cited as `data-model.md` `Entity.field`. Their rules are not repeated here.
- No new dependencies and no lockfile changes (G-7). If one seems needed, stop and escalate.
- No `variants.ts`, `messages.ts` or `AtlasMessages` keys (research R-11).
