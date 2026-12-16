---
description: "Task list for the atlas-vue Toast family (SPEC-150)"
---

# Tasks: atlas-vue Toast

**Input**: Design documents from `.specify/features/150-atlas-vue-toast/`

**Prerequisites**: plan.md, spec.md (symlink to the approved spec, read-only), research.md, data-model.md, contracts/toast.md, quickstart.md

**Tests**: Included. The spec's Acceptance criteria (AC-150-1 … AC-150-5) require component tests, fake-timer tests, a type test and accessibility checks.

**Organization**: The spec has no prioritized user stories. The stories below are derived from its Goals, Requirements and Acceptance criteria, ordered by dependency and value:

| Story                                    | Priority | Covers                                        |
| ---------------------------------------- | -------- | --------------------------------------------- |
| US1 Show, queue and dismiss toasts       | P1 (MVP) | R-150-1, R-150-2, R-150-3, R-150-4, AC-150-1  |
| US2 Timers that respect reading time     | P2       | R-150-5, AC-150-2                             |
| US3 Announce toasts without moving focus | P3       | R-150-6, D-150-1, D-150-3, AC-150-3           |
| US4 Accessible Action and Close          | P4       | R-150-7, R-150-8, D-150-2, AC-150-4, AC-150-5 |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1 … US4)
- `T/` below means `packages/libs/atlas-vue/src/components/Toast/`. Every other path is from the repository root.

## Rules for every task

- **No local runs.** Builds, tests, typechecks, lint and size checks run only on GitHub-hosted Actions (constitution G-1, root `AGENTS.md`, research R-14). Not on agent compute, a developer machine, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Confirm the test fails" means confirm it on a hosted CI run of the task branch.
- **Migration in place** (research R-0): reuse existing code that already meets a requirement (queue, `max` slicing, pause inputs, Escape, top-layer viewport, `ignoreBusy` defaults). Do not rewrite it.
- Shared code is imported only through `@atlas-vue/*` exports (`domain-imports` lint, G-6).
- Do not raise bundle-size caps. Do not merge without explicit owner authorisation and all gates (root `AGENTS.md`).

## Data-model citations

Field constraints live in [data-model.md](./data-model.md); tasks cite them as `data-model.md Entity.field` and do not repeat them. Entity names map to data-model.md headings as follows:

| Citation entity                                                     | data-model.md heading                                                                                               |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `ToastOptions`, `ToastActionOptions`, `ToastVariant`, `ToastRecord` | same name                                                                                                           |
| `ProviderState`                                                     | Provider state (`AtlasToastProvider`)                                                                               |
| `RootState`                                                         | Root state (`AtlasToastRoot`)                                                                                       |
| `ToastRootContext`                                                  | Toast root context (internal, `context.ts`)                                                                         |
| `Machine.visibility`, `Machine.timer`                               | State machine (`machine.ts`) → Region `visibility` / Region `timer` (timer context fields `remaining`, `startedAt`) |

Where research.md and data-model.md disagree, data-model.md wins. Known case: research R-4 lists a timer state `expired`; data-model.md `Machine.timer` has none (`EXPIRE` goes from `running` to `idle`). Build the data-model.md version.

---

## Phase 1: Setup (Preconditions and owner gates)

**Purpose**: Confirm the work can start. Nothing in this phase builds missing infrastructure (G-8).

- [ ] T001 Check the R-0 preconditions on the task branch (research R-0, quickstart "Prerequisites"), reading only: the `AtlasMessages` interface in `packages/libs/atlas-vue/src/locale/`; the per-family `<family>.css` / `variants.ts` / `messages.ts` convention in an existing family under `packages/libs/atlas-vue/src/components/`; the `domain-imports` lint rule; `jsdom` 27 and `axe-core` pinned in `packages/libs/atlas-vue/package.json` devDependencies; the shared accessibility test helper; `AtlasIcon` exported by the Icon family with `name="X"`; `createContext`, `useControllable`, `useTopLayer`, `createMachine`, `useMachine`, `useAnnouncer`, `useAtlasId`, `useDescribedByParts`, `useDisabledControl` exported from `@atlas-vue/composables`. If any is missing, STOP and escalate to the owner with the list; do not stub or build it here.
- [ ] T002 Get owner answers to the open items in research.md ("Items for owner confirmation") and record them in the PR description: (1) test location `T/tests/` (Design) vs `packages/libs/atlas-vue/src/tests/` (package guide `packages/libs/atlas-vue/AGENTS.md`); (2) whether `packages/libs/atlas-vue/src/types/index.ts` keeps re-exporting Toast types; (3) the package guide's "local checks are the gate" line vs G-1 (do not edit the package guide yourself); (4) runtime handling, if any, for values outside `data-model.md ToastOptions.duration` and `data-model.md ProviderState.max` (otherwise rely on the TypeScript types only). Tasks below assume `T/tests/`; if the owner picks `src/tests/`, use `packages/libs/atlas-vue/src/tests/components/Toast/` instead with the same file names.
- [ ] T003 Move the two existing tests from `packages/libs/atlas-vue/src/tests/components/Toast/` to `T/tests/ToastRoot.test.ts` and `T/tests/ToastViewport.test.ts` unchanged except for import paths; add `// @vitest-environment jsdom` to DOM tests (keep `renderToString` SSR tests); delete the old folder (depends on T002)

---

## Phase 2: Foundational (Blocking prerequisites)

**Purpose**: Family layout, types, machine and exports that every story uses. Behaviour stays as today until the story phases.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 [P] Create `T/messages.ts`: declare `toast.label` ("Notifications") and `toast.closeLabel` ("Close") on `AtlasMessages` and export their defaults, following the family rules; move the two keys out of the central `atlasMessageKeys` in `packages/libs/atlas-vue/src/locale/types.ts` only in the way the family rules prescribe (research R-11)
- [ ] T005 [P] Create `T/variants.ts`: `toastVariants = cva("atlas-toast", …)` with one `variant` option per value of `data-model.md ToastVariant` and the default from `data-model.md RootState.variant`; export `ToastVariantProps` (`VariantProps<typeof toastVariants>`) (research R-10)
- [ ] T006 [P] Create `T/toast.css`: move every `.atlas-toast-*` rule from `packages/libs/atlas-vue/src/styles/atlas-vue.css` into `@layer components { … }` using only `--atlas-*` tokens, keeping the CSS hooks listed in contracts/toast.md "CSS"; add enter keyframes on `[data-state="open"]` and exit keyframes on `[data-state="closing"]`, `[data-state="closed"] { display: none }` as a backstop to `hidden`, and turn animations off under `prefers-reduced-motion: reduce`; wire the file the way other families load their `<family>.css`; remove the moved rules from `atlas-vue.css` (research R-10)
- [ ] T007 [P] Write `T/tests/machine.test.ts` (no DOM, fake timers): every transition in `data-model.md Machine.visibility` and `data-model.md Machine.timer`, including guarded `OPEN` into `paused`, `PAUSE` reducing `remaining` by elapsed time, `RESUME` restarting with what is left, `EXPIRE` firing after `remaining`, and no timeout when `remaining` is not finite; confirm it fails on hosted CI before T008
- [ ] T008 Create `T/machine.ts`: an exported factory built with `createMachine` from `@atlas-vue/composables`, with the parallel regions `data-model.md Machine.visibility` (initial state from `data-model.md RootState.open`) and `data-model.md Machine.timer` (context `remaining`, `startedAt`; `running` entry sets `startedAt = Date.now()` and one `setTimeout` only when `remaining` is finite; `running` exit clears it). Move the logic out of the inline machine in `T/ToastRoot.vue`, adding the `closing` state; do not wire it into the root yet. Not exported from the family (depends on T007)
- [ ] T009 Create `T/useToast.ts` by moving `packages/libs/atlas-vue/src/composables/useToast.ts`: it owns the provider `createContext` pair and declares the types `ToastVariant` (`data-model.md ToastVariant`), `ToastOptions` (`data-model.md ToastOptions.title`, `ToastOptions.description`, `ToastOptions.variant`, `ToastOptions.duration`, `ToastOptions.action`), `ToastActionOptions` (`data-model.md ToastActionOptions.label`, `ToastActionOptions.altText`, `ToastActionOptions.onClick`) and `ToastRecord` (renamed from `ToastItem`; `data-model.md ToastRecord.id`, `ToastRecord.open`). `useToast()` uses the optional injector and throws `Error("useToast() must be called inside <AtlasToastProvider>")` when no provider exists (contracts/toast.md, research R-12); delete the old file
- [ ] T010 Move the props and context types from `packages/libs/atlas-vue/src/types/toast.ts` next to the parts (`ToastProviderProps`, `ToastViewportProps`, `ToastRootProps`, `ToastActionProps`, `ToastCloseProps`), following the pattern Popover and Tooltip use; then remove or reduce `src/types/toast.ts` and its re-export in `packages/libs/atlas-vue/src/types/index.ts` per the T002 answer (research R-1) (depends on T009)
- [ ] T011 Update exports to match contracts/toast.md "Exports": `T/index.ts` exports the seven parts, `useToast`, `toastVariants` and all listed types, and no longer exports `injectToastRootContext`; `packages/libs/atlas-vue/src/composables/index.ts` drops `useToast`, `injectToastContext`, `provideToastContext`; `packages/libs/atlas-vue/src/index.ts` re-exports `useToast` from the Toast family; fix every import of the removed paths under `packages/libs/atlas-vue/src/` (depends on T005, T009, T010)

**Checkpoint**: Family layout matches the Design tree; the package still behaves as before, with `useToast` reached through the family.

---

## Phase 3: User Story 1 - Show, queue and dismiss toasts (Priority: P1) 🎯 MVP

**Goal**: `useToast().toast({...})` under a provider shows a toast in a labelled top-layer region, returns an id, queues beyond `max`, closes by itself after its duration, and `dismiss(id)` closes it through its exit animation.

**Independent Test**: Mount `AtlasToastProvider` + `AtlasToastViewport`, call `toast({ title: "Saved" })` and `dismiss(id)`, and run the AC-150-1 rows of quickstart.md; `T/tests/queue.test.ts`, `T/tests/ToastRoot.test.ts` and `T/tests/ToastViewport.test.ts` pass on hosted CI.

### Tests for User Story 1 ⚠️

> Write these first and confirm on hosted CI that they fail before implementing.

- [ ] T012 [P] [US1] Write `T/tests/queue.test.ts` (jsdom): every AC-150-1 row of quickstart.md — string id and one `li` with "Saved"; `dismiss(id)` gives `data-state="closing"` then removal; `max: 2` with three toasts shows two and the third appears after a dismiss; `dismiss` of an unknown id and of a queued id; `useToast()` without a provider throws the exact contract message; a toast closes after `duration` with fake timers
- [ ] T013 [P] [US1] Extend `T/tests/ToastRoot.test.ts`: `data-state` `open` → `closing` → `closed`, `hidden` when closed, `v-model:open` and `defaultOpen`, `data-variant` and `toastVariants` class, `tabindex="0"`, `aria-labelledby` / `aria-describedby` pointing at Title and Description; keep the SSR `defaultOpen` test
- [ ] T014 [P] [US1] Extend `T/tests/ToastViewport.test.ts`: region `role="region"` with `aria-label` "Notifications" (and a custom provider `label`), `ol` of `li` roots, scoped slot receives only visible `toasts`, `hidden` with nothing to show; keep the existing "hidden when empty" test

### Implementation for User Story 1

- [ ] T015 [P] [US1] Update `T/context.ts` (internal root context via `createContext`) to provide `data-model.md ToastRootContext.titleId`, `ToastRootContext.descriptionId`, `ToastRootContext.setPartMounted`, `ToastRootContext.close`; keep it unexported from `T/index.ts`
- [ ] T016 [US1] Update `T/ToastProvider.vue`: props `data-model.md ProviderState.duration`, `ProviderState.max`, `ProviderState.label` (default via `useLocale().t("toast.label")`); `data-model.md ProviderState.queue` holds `ToastRecord`s; `toast()` copies the options into a new record with `data-model.md ToastRecord.id` and `ToastRecord.open` and returns the id; `dismiss(id)` follows research R-3 (queued: remove now; visible and open: set `open` false; unknown or closing: no-op); remove a record when its root reports `closed`; expose visible (`queue.slice(0, max)`) records through the provider context; render no element (contracts/toast.md)
- [ ] T017 [US1] Update `T/ToastRoot.vue`: run `T/machine.ts` with `useMachine`; props `data-model.md RootState.variant`, `RootState.open` (`useControllable` with `defaultOpen`), `RootState.duration`; send `OPEN` on open and `CLOSE` when the model or `ToastRootContext.close()` closes it; on `closing`, wait for `Promise.allSettled(el.getAnimations().map(a => a.finished))` or the next tick when `getAnimations` is missing or empty, then send `EXITED` and emit `update:open(false)` (research R-3); bind `data-state` (visibility region), `data-timer`, `data-variant`, `class` from `toastVariants`, `tabindex="0"`, `hidden` when closed, ids from `data-model.md RootState.titleId` / `RootState.descriptionId` via `useDescribedByParts("toast")`; default `as` is `"li"`. For now treat the timer as never paused (US2 adds pausing) (depends on T015)
- [ ] T018 [P] [US1] Update `T/ToastTitle.vue` and `T/ToastDescription.vue`: default `as` `"div"`, set ids from `ToastRootContext.titleId` / `ToastRootContext.descriptionId`, register presence with `ToastRootContext.setPartMounted` on mount and unmount (depends on T015)
- [ ] T019 [US1] Update `T/ToastViewport.vue`: fold the default rendering from `T/ToastViewportItem.vue` into the default scoped slot (one `AtlasToastRoot` `li` per visible record with Title, Description, an `AtlasToastAction` when `ToastOptions.action` is set, passing `altText ?? label` per `data-model.md ToastActionOptions.altText`, and `AtlasToastClose`), inside an `ol.atlas-toast-list`; the region has `role="region"`, `aria-label` = provider label, `popover="manual"` + `showPopover()` where supported, Teleport to `useTopLayer().host`, and `hidden` with nothing to show (research R-9); scoped slot `{ toasts }` carries visible records only; delete `T/ToastViewportItem.vue` (depends on T016, T017, T018)

**Checkpoint**: AC-150-1 passes on hosted CI; US1 is a usable MVP.

---

## Phase 4: User Story 2 - Timers that respect reading time (Priority: P2)

**Goal**: Each toast's timer pauses while the viewport is hovered or holds focus, and while the window is blurred, and resumes with the remaining time.

**Independent Test**: Run the AC-150-2 rows of quickstart.md with fake timers; `T/tests/timers.test.ts` passes on hosted CI.

### Tests for User Story 2 ⚠️

- [ ] T020 [P] [US2] Write `T/tests/timers.test.ts` (jsdom, `vi.useFakeTimers()`): every AC-150-2 row of quickstart.md — closes after 1000 ms; `pointerenter`/`pointerleave` pause and resume with 599 ms / 1 ms precision; same with `focusin`/`focusout` (including `focusout` to an element still inside the viewport, which must not resume) and with `window` `blur`/`focus`; `duration: Infinity` still open after 1 h; a queued toast gets its full duration only once it becomes visible; a toast that becomes visible while paused starts paused

### Implementation for User Story 2

- [ ] T021 [US2] Update `T/ToastProvider.vue`: track `data-model.md ProviderState.windowFocused` with `window` `blur`/`focus` listeners added in `onMounted` and removed in `onBeforeUnmount` (no `window`/`document` access during setup); hold `data-model.md ProviderState.regionPaused`; expose both through the provider context (research R-5)
- [ ] T022 [US2] Update `T/ToastViewport.vue`: set `ProviderState.regionPaused` from hover (`pointerenter`/`pointerleave`) or focus within (`focusin`; `focusout` checks `relatedTarget`) (research R-5) (depends on T021)
- [ ] T023 [US2] Update `T/ToastRoot.vue`: derive `paused = regionPaused || !windowFocused` and send `PAUSE` / `RESUME` per `data-model.md Machine.timer`; on `OPEN`, seed `remaining` from `data-model.md RootState.duration`, which resolves root prop → record `ToastOptions.duration` → `ProviderState.duration` (research R-5) (depends on T021)

**Checkpoint**: AC-150-1 and AC-150-2 pass on hosted CI.

---

## Phase 5: User Story 3 - Announce toasts without moving focus (Priority: P3)

**Goal**: Danger toasts are announced through an assertive region the viewport owns; other variants through the shared polite announcer. Focus never moves for an announcement.

**Independent Test**: Run the AC-150-3 rows of quickstart.md; `T/tests/announce.test.ts` passes on hosted CI.

### Tests for User Story 3 ⚠️

- [ ] T024 [P] [US3] Write `T/tests/announce.test.ts` (jsdom, fake timers): every AC-150-3 row of quickstart.md — danger text in the assertive region with the polite announcer unchanged; success and neutral go to the polite announcer with the assertive region empty; `document.activeElement` unchanged for every variant; title and description joined with `". "`; two danger toasts in one tick give one message; region cleared after 1000 ms; a toast with neither title nor description is shown but not announced; no `li` has `role="status"` or `aria-live`

### Implementation for User Story 3

- [ ] T025 [US3] Update `T/ToastProvider.vue`: create the shared polite announcer (`data-model.md ProviderState` "polite announcer", `useAnnouncer`) once; add an internal `announce(variant, text)` on the provider context that routes `danger` to `data-model.md ProviderState.assertiveText` and other `data-model.md ToastVariant` values to the polite announcer; for `assertiveText`, clear, write on the next tick, clear after 1000 ms, and join same-tick danger messages (research R-6)
- [ ] T026 [US3] Update `T/ToastViewport.vue`: render one visually hidden `role="alert"` `aria-live="assertive"` `aria-atomic="true"` element showing `ProviderState.assertiveText` inside the top-layer host; remove the viewport's own polite region (D-150-3) (depends on T025)
- [ ] T027 [US3] Update `T/ToastRoot.vue`: when the visibility region enters `open` (initially and on `OPEN` from `closing` or `closed`) while the toast is visible, read the rendered title and description text, join with `". "`, and call `announce` with `RootState.variant`; skip when the text is empty; no live-region role on the root and no `focus()` call anywhere in the announce path (research R-6) (depends on T025)

**Checkpoint**: AC-150-1 … AC-150-3 pass on hosted CI.

---

## Phase 6: User Story 4 - Accessible Action and Close (Priority: P4)

**Goal**: An action always has another route (`altText`, enforced by types); Action and Close stay usable inside busy regions; Close is a labelled X button; Escape on a focused toast dismisses it; every variant passes accessibility checks.

**Independent Test**: Run the AC-150-4, AC-150-5, R-150-7 and R-150-8 rows of quickstart.md; `T/tests/action.types.test.ts` passes `npm run typecheck -w atlas-vue`, and `T/tests/a11y.test.ts` and the new `T/tests/ToastRoot.test.ts` cases pass on hosted CI.

### Tests for User Story 4 ⚠️

- [ ] T028 [P] [US4] Write `T/tests/action.types.test.ts`: `<AtlasToastAction>` (or its props object) without `altText` under `// @ts-expect-error`, plus a valid case with `altText`; make sure the tsconfig used by `npm run typecheck` in `packages/libs/atlas-vue/` includes this file (AC-150-4, research R-7)
- [ ] T029 [P] [US4] Write `T/tests/a11y.test.ts` (jsdom): run the shared accessibility helper on each `data-model.md ToastVariant` value, with and without an action, in the open state (AC-150-5)
- [ ] T030 [P] [US4] Write `T/tests/ToastActionClose.test.ts` (jsdom): Escape on a focused root and on its Action/Close closes the toast; Close has accessible name "Close" (and a custom `label`) and renders the X icon `aria-hidden`; Action has `aria-label` = `altText`, runs `onClick` before closing, and warns in development when `altText` does not start with the visible label; Action and Close stay enabled inside a busy region; when a focused toast closes, focus moves to the next toast or to the viewport, never `body` (R-150-7, R-150-8, research R-8)

### Implementation for User Story 4

- [ ] T031 [P] [US4] Update `T/ToastAction.vue`: `ToastActionProps.altText: string` is required (the props type narrows `data-model.md ToastActionOptions.altText`, which stays optional for `toast()`); render `aria-label` = `altText`; default `as` `"button"`; click runs listeners and then `ToastRootContext.close()`; `ignoreBusy` defaults to `true` through `useDisabledControl`; in development warn once through the existing dev-warning utility when `altText` does not start with the visible text (research R-7)
- [ ] T032 [P] [US4] Update `T/ToastClose.vue`: default `as` `"button"` with `type="button"`; `aria-label` = `label` prop or `useLocale().t("toast.closeLabel")`; default slot `<AtlasIcon name="X" aria-hidden="true" />`; `ignoreBusy` defaults to `true`; click calls `ToastRootContext.close()` (research R-8)
- [ ] T033 [US4] Update `T/ToastRoot.vue` and `T/ToastViewport.vue`: handle `keydown.escape` on the root (prevent default, stop propagation, send `CLOSE`) so Escape from Action/Close bubbles and dismisses; when the closing toast holds focus, move focus to the next visible toast or to the viewport region (research R-8)

**Checkpoint**: All acceptance criteria AC-150-1 … AC-150-5 pass on hosted CI.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T034 [P] Update `docs/components/Toast.md`: API from contracts/toast.md, queue and timing rules, the `altText` rule, and the Risks mitigation (blocking errors belong in inline messages or a dialog) (research R-15)
- [ ] T035 [P] Search `packages/` (including the Storybook Vue package) for `injectToastContext`, `provideToastContext`, `ToastItem`, `ToastViewportItem`, `@atlas-vue/composables` imports of `useToast`, and `src/types/toast` imports; update the Toast story and any other consumer to the family exports
- [ ] T036 Push the task branch and run every check in quickstart.md "Checks" on GitHub-hosted Actions only; if a size test exceeds its cap, report the exact bytes to the owner and do not change the cap; record results and the head SHA in the PR; if hosted Actions is unavailable, queue or escalate (G-1)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 first; STOP if any precondition is missing. T002 before any test file is written. T003 after T002.
- **Foundational (Phase 2)**: After Setup. Blocks all stories.
- **US1 (Phase 3)**: After Foundational. Every later story builds on its provider, root and viewport.
- **US2, US3, US4 (Phases 4–6)**: Each after US1. They are independently testable, but all edit `T/ToastRoot.vue`, and US2/US3 also edit `T/ToastProvider.vue` and `T/ToastViewport.vue`, so their implementation tasks run one story at a time (P2 → P3 → P4). Their test-writing tasks (T020, T024, T028, T029, T030) can be written in parallel once US1 is done.
- **Polish (Phase 7)**: After the stories you ship. T036 last.

### Within each story

- Tests first, failing on hosted CI, then implementation.
- `T/context.ts` before parts; provider and root before viewport.

## Parallel Opportunities

- Phase 2: T004, T005, T006, T007 together; then T008 and T009 together.
- US1: T012, T013, T014, T015 together; then T018 alongside T016/T017.
- US4: T028, T029, T030 together; then T031 and T032 together.
- Phase 7: T034 and T035 together.

### Parallel Example: User Story 1

```text
Task: "Write T/tests/queue.test.ts (AC-150-1)"
Task: "Extend T/tests/ToastRoot.test.ts (data-state, v-model:open, ids)"
Task: "Extend T/tests/ToastViewport.test.ts (region, ol/li, slot)"
Task: "Update T/context.ts (ToastRootContext fields)"
```

### Parallel Example: User Story 4

```text
Task: "Write T/tests/action.types.test.ts (AC-150-4)"
Task: "Write T/tests/a11y.test.ts (AC-150-5)"
Task: "Write T/tests/ToastActionClose.test.ts (R-150-7, R-150-8)"
# then
Task: "Update T/ToastAction.vue"
Task: "Update T/ToastClose.vue"
```

---

## Implementation Strategy

### MVP first (US1)

1. Phase 1: check preconditions and get owner answers; stop if anything is missing.
2. Phase 2: layout, types, machine, exports.
3. Phase 3: US1.
4. **Stop and validate** AC-150-1 on hosted CI.

### Incremental delivery

US1 → US2 (AC-150-2) → US3 (AC-150-3) → US4 (AC-150-4, AC-150-5) → Polish. Validate each checkpoint on hosted CI before the next. The spec is delivered only when all five acceptance criteria pass; merging needs explicit owner authorisation and all gates.

## Notes

- `spec.md` is a symlink to the approved spec; never edit it.
- [P] tasks touch different files and do not depend on incomplete tasks.
- Workers spawned for these tasks get the pinned commit SHA and `agents/worker.md` per root `AGENTS.md`.
