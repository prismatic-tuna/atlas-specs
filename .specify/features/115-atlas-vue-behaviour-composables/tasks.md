---
description: "Task list for SPEC-115 atlas-vue behaviour composables"
---

# Tasks: atlas-vue behaviour composables

**Input**: Design documents from `.specify/features/115-atlas-vue-behaviour-composables/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/composables-api.md, contracts/lint-boundary.md, quickstart.md

**Tests**: Required. The spec's acceptance criteria AC-115-1 … AC-115-6 call for unit tests per composable, fake-timer tests, type tests and a lint negative test. In each story, write or migrate the tests first and confirm they fail against the current code wherever the current code does not meet the contract.

**Organization**: The spec lists requirements (R-115-1 … R-115-15), not user stories. They are grouped below into eight independently testable stories. Priority follows how much later work depends on each group.

**Where checks run**: Every build, test, typecheck and lint step runs **only on GitHub-hosted Actions** (constitution G-1, repository `AGENTS.md`, [research.md § R-13](./research.md#r-13-where-acceptance-checks-run)). "Confirm it fails" or "passes" in any task below means "in the hosted CI run". If hosted Actions is unavailable, queue or escalate. Do not run checks on a developer machine, on agent compute or on the shared GKE cluster.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1 … US8)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`, `CMP` = `packages/libs/atlas-vue/src/composables`.

## Facts found in the code that the plan does not cover

The tasks below resolve these. Items marked **owner** are also listed in T045.

1. Existing composable tests live in `PKG/src/tests/composables/` and use a hand-written DOM (`fakeDom.ts`) with `environment: "node"`. `jsdom` is not a dependency, but the spec Stack and plan.md Testing name jsdom 27 (**owner**: T002 adds a devDependency and changes the lockfile).
2. `eslint.config.js` currently stops any file in `CMP/tests/` from importing the code under test. `../` is banned, the folder's own entry `@atlas-vue/composables` is banned (`withOwnEntry`), and deep `@atlas-vue/composables/<file>` paths are banned (`atlasSourceImports`). T003 adds a tests-only override.
3. `CMP/usePosition.ts` and `CMP/useAnchoredLayer.ts` import `PopoverSide` and `PopoverAlign` from `@atlas-vue/types`. R-115-15 requires `Side` and `Align` to be defined in this folder (T004, T022, T023).
4. `restoreNativeChecked` and `restoreNativeValue` today take `(event, expected: () => …)`, but the contract takes `(input, checked | value)`. The callers are `PKG/src/components/Checkbox/Checkbox.vue`, `PKG/src/components/Switch/Switch.vue` and `PKG/src/components/Select/Select.vue` (T036, T037).
5. Some out-of-scope files will break the new boundary rule. `CMP/useBusy.ts` imports `@atlas-vue/locale`. `CMP/useHasText.ts` and `CMP/useDisabledControl.ts` import `@atlas-vue/primitive`, which is a component, so they break the rule if the owner classes `primitive` as one (**owner**). Report these; do not exempt or edit the files (T040).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Make `CMP/tests/` a working, linted test location (spec Design; [research.md § R-3](./research.md#r-3-test-location)).

- [ ] T001 Update `PKG/vitest.config.ts`. Set `test.include` to `["src/tests/**/*.test.ts", "src/composables/tests/**/*.test.ts"]`. Enable `test.typecheck` with `include: ["src/composables/tests/**/*.test-d.ts"]`, so the type tests for AC-115-5 run as part of `npm test -w atlas-vue`. The `@atlas-vue/composables` alias already exists in `PKG/tsconfig.json`; leave it unchanged.
- [ ] T002 [P] In `PKG/package.json`, add `jsdom` `^27` to `devDependencies` and update the root `package-lock.json` to match (G-7). This follows the spec Stack and plan.md Testing. Every new test file in `CMP/tests/` starts with the docblock `// @vitest-environment jsdom`, and the global `environment: "node"` stays. Get the owner's OK for the lockfile change first. If the owner declines, copy `PKG/src/tests/composables/fakeDom.ts` to `CMP/tests/fakeDom.ts` and use that instead.
- [ ] T003 [P] Edit `eslint.config.js`:
  - Define a constant `atlasComposablesBoundary` with the four forbidden categories from [contracts/lint-boundary.md](./contracts/lint-boundary.md): component, locale message, style and feature module. Each category gets one `regex` + `message` pattern.
  - Add a config block for `atlasSrc + "/composables/tests/**/*.{ts,vue}"` after the existing `composables/**` block (around line 366). Its `no-restricted-imports` keeps the `(^|/)\.\./` ban and the `atlasComposablesBoundary` patterns.
  - In that block, allow `@atlas-vue/composables` and `@atlas-vue/composables/<file>`, so tests reach internal helpers such as `computePosition` and `getNextIndex`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Apply the file layout from the spec Design and add shared types ([research.md § R-1](./research.md#r-1-existing-code-versus-the-design-layout)). Consumers import through the barrel, so their imports do not change.

**⚠️ CRITICAL**: No user-story work starts until T004–T007 are done.

- [ ] T004 [P] Create `CMP/types.ts` exporting `Side`, `Align`, `Orientation`, `Direction`, `PositionEngine` and `MaybeGetter<T>`, each with JSDoc. These are the types in `data-model.md` `Shared types`: `Side`, `Align`, `Orientation`, `Direction`, `PositionEngine` and `MaybeGetter`. Import only `vue` types (R-115-15).
- [ ] T005 [P] Rename `CMP/useMachine.ts` to `CMP/machine.ts` with no change to its content. Keep every exported name: `createMachine`, `useMachine`, `MachineAction`, `MachineConfig`, `MachineEvent`, `MachineNode`, `MachineTransition`, `StateValue` and `UseMachineOptions` ([research.md § R-12](./research.md#r-12-state-chart-runner-and-type-tests)).
- [ ] T006 [P] Merge `CMP/restoreNativeChecked.ts` and `CMP/restoreNativeValue.ts` into a new `CMP/restoreNative.ts`, then delete the two old files. The signatures stay as they are for now; US7 changes them.
- [ ] T007 Update `CMP/index.ts`, after T004–T006:
  - Change the import paths to `./machine` and `./restoreNative`.
  - Add `export type { Side, Align, Orientation, Direction, PositionEngine } from "./types"`.
  - Export `usePosition` (beside `setPositionEngine`) and `usePresence`.
  - Keep every name exported today, including the out-of-scope `useBusy`, `useForm`, `useField`, `useDisabledControl`, `useToast`, `useHasText` and `useDescribedByParts` ([research.md § R-2](./research.md#r-2-out-of-scope-composables-already-in-the-folder)).

**Checkpoint**: `npm run typecheck -w atlas-vue` and the existing `src/tests/composables` suite pass in hosted CI. Then the user stories can start.

---

## Phase 3: User Story 1 - Component foundations: context, ids, controllable state (Priority: P1) 🎯 MVP

**Goal**: Every component can share context, get SSR-stable ids and be used both controlled and uncontrolled (R-115-1, R-115-2, R-115-3).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/createContext.test.ts src/composables/tests/useAtlasId.test.ts src/composables/tests/useControllable.test.ts` passes. quickstart scenarios 1–3.

### Tests for User Story 1 ⚠️

- [ ] T008 [P] [US1] Create `CMP/tests/createContext.test.ts`:
  - Two `createContext` calls produce distinct keys (`data-model.md` `ContextTuple.key`).
  - `inject()` without a provider throws exactly `Use this part inside <AtlasTabsRoot>: context missing`.
  - `injectOptional()` returns `undefined` without a provider.
  - `provide(value)` returns `value`, and `inject()` reads it inside the provider.
- [ ] T009 [P] [US1] Create `CMP/tests/useAtlasId.test.ts`:
  - The id matches `/^atlas-tab-.+$/`.
  - Server render (`vue/server-renderer` `renderToString` of a `createSSRApp`) and client hydration of the same component produce the same id.
  - Calling outside `setup()` throws ([research.md § R-11](./research.md#r-11-ids)).
- [ ] T010 [P] [US1] Move `PKG/src/tests/composables/useControllable.test.ts` to `CMP/tests/useControllable.test.ts`, change its imports to `@atlas-vue/composables` (T003), and extend it:
  - Controlled and uncontrolled reads and writes (`data-model.md` `ControllableValue.isControlled`, `ControllableValue.local`, `ControllableValue.value`).
  - Every write emits, in both modes.
  - Switching from controlled to uncontrolled keeps the last controlled value.
  - Cover both `useControllable` and `useControllableProp`.

### Implementation for User Story 1

- [ ] T011 [P] [US1] Make `CMP/createContext.ts` match contracts/composables-api.md § R-115-1:
  - Return a `readonly [inject, provide, injectOptional]` tuple.
  - Use one `Symbol(providerName)` key per call (`data-model.md` `ContextTuple.key`).
  - Use the exact error message from R-115-1.
  - Add JSDoc.
- [ ] T012 [P] [US1] Make `CMP/useAtlasId.ts` return `` `atlas-${part}-${useId()}` `` and throw a descriptive `Error` when `useId()` returns `undefined`, i.e. outside `setup()` (G-3, [research.md § R-11](./research.md#r-11-ids)). Add JSDoc.
- [ ] T013 [P] [US1] Make `CMP/useControllable.ts` match contracts/composables-api.md § R-115-3. Both functions return a `WritableComputedRef<T>` that implements `data-model.md` `ControllableValue.isControlled`, `ControllableValue.local` and `ControllableValue.value`, including the controlled-to-uncontrolled rule. Add JSDoc.

**Checkpoint**: US1 tests pass in hosted CI. This is the MVP.

---

## Phase 4: User Story 2 - Layered overlays: presence, top layer, dismissal (Priority: P2)

**Goal**: Popups mount and unmount around exit animations, share one page-wide layer stack, and only the top layer closes on `Escape`, an outside press or outside focus (R-115-6, R-115-7, R-115-8; AC-115-2; D-115-3).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/usePresence.test.ts src/composables/tests/useTopLayer.test.ts src/composables/tests/useDismiss.test.ts` passes. quickstart scenarios 6–8.

### Tests for User Story 2 ⚠️

- [ ] T014 [P] [US2] Move `PKG/src/tests/composables/usePresence.test.ts` to `CMP/tests/usePresence.test.ts` (jsdom, T002) and cover every row of the `data-model.md` `PresenceState` transition table:
  - With no animation, content unmounts at once.
  - With `getComputedStyle` stubbed to return an `animationName`, content unmounts only on `animationend` or `animationcancel` from the content itself. Events that bubble from a child are ignored.
  - Reopening during the exit cancels the unmount.
- [ ] T015 [P] [US2] Move `PKG/src/tests/composables/useTopLayer.test.ts` to `CMP/tests/useTopLayer.test.ts` and cover:
  - Register and unregister, including removal from the middle of the stack.
  - `isTop`.
  - `host`, falling back to `document.body` (`data-model.md` `TopLayerStack.host`, `TopLayerStack.Layer.id` and `TopLayerStack.Layer.element`).
  - `resetTopLayer()` in `afterEach`.
  - Unregistering on scope dispose.
- [ ] T016 [P] [US2] Move `PKG/src/tests/composables/useDismiss.test.ts` to `CMP/tests/useDismiss.test.ts` and cover:
  - **AC-115-2**: with two layers open, one `Escape` calls only the top layer's `dismiss`; a second `Escape` closes the other.
  - An `Escape` with `defaultPrevented` already set is ignored.
  - `pointerdown` inside the trigger or the content does not dismiss; outside does.
  - `focusin` outside dismisses only when `focusOutside` is set (`data-model.md` `DismissOptions.focusOutside`).
  - No listeners while closed; listeners removed on dispose.

### Implementation for User Story 2

- [ ] T017 [P] [US2] Make `CMP/usePresence.ts` match contracts/composables-api.md § R-115-6:
  - Accept `open` as `MaybeRefOrGetter<boolean>`.
  - Return `{ isPresent }` as a readonly ref.
  - Implement the `data-model.md` `PresenceState` transitions as described in [research.md § R-5](./research.md#r-5-presence-and-exit-animations).
  - Add JSDoc.
- [ ] T018 [P] [US2] Make `CMP/useTopLayer.ts` match contracts/composables-api.md § R-115-7 and [research.md § R-6](./research.md#r-6-top-layer-stack):
  - Keep a module-level `shallowReactive` stack.
  - Implement `register(element)`, `unregister()`, `isTop` and `host` (`data-model.md` `TopLayerStack.host`).
  - Unregister automatically in `onScopeDispose`.
  - `resetTopLayer()` empties the stack.
  - Add JSDoc.
- [ ] T019 [US2] Make `CMP/useDismiss.ts` match contracts/composables-api.md § R-115-8 and [research.md § R-7](./research.md#r-7-dismissal-semantics). Depends on T018.
  - Accept `open` as `MaybeRefOrGetter<boolean>` and take `{ dismiss, focusOutside }` (`data-model.md` `DismissOptions.dismiss`, `DismissOptions.focusOutside`).
  - **Escape**: listen to `keydown` on `document`, bubble phase. Ignore it when `defaultPrevented` is set or the layer is not on top. On dismissal, call `preventDefault()`.
  - **Outside press**: listen to `pointerdown`, capture phase, and test the target with `composedPath()`.
  - **Focus outside**: listen to `focusin` only when `focusOutside` is set.
  - Install listeners only while open.
  - Add JSDoc.

**Checkpoint**: US2 tests pass in hosted CI, including AC-115-2.

---

## Phase 5: User Story 3 - Anchored positioning (Priority: P3)

**Goal**: Floating content sits next to its anchor, flips when there is no room, honours right-to-left text, and exposes styling attributes. The CSS engine is used first, with a JS fallback (R-115-9, R-115-10; AC-115-3; D-115-1).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/usePosition.test.ts src/composables/tests/useAnchoredLayer.test.ts` passes. quickstart scenarios 9–10. `useAnchoredLayer` depends on `usePresence` (T017).

### Tests for User Story 3 ⚠️

- [ ] T020 [P] [US3] Move `PKG/src/tests/composables/usePosition.test.ts` to `CMP/tests/usePosition.test.ts`. Keep the `computePosition` cases and add `usePosition` cases. Run every case under both engines (`setPositionEngine("css")` and `setPositionEngine("js")`, `data-model.md` `Shared types` `PositionEngine`) in both `ltr` and `rtl` (AC-115-3):
  - `bottom` flips to `top` when the stubbed viewport is too small (`data-model.md` `PositionResult.side`).
  - `start` and `end` mirror in `rtl` on `top` and `bottom` (`data-model.md` `Shared types` `Align`).
  - The JS engine writes `--atlas-position-x` and `--atlas-position-y` in px.
  - The CSS engine writes `anchor-name`, `position-anchor`, `position-area` and `position-try-fallbacks`.
  - `setPositionEngine()` with no argument restores detection, both with and without a stubbed `CSS.supports`.
  - Reset the engine in `afterEach`.
- [ ] T021 [P] [US3] Move `PKG/src/tests/composables/useAnchoredLayer.test.ts` to `CMP/tests/useAnchoredLayer.test.ts`. Assert that `attrs` (`data-model.md` `AnchoredLayer.attrs`) has `data-state` following `open` rather than `isPresent` during an exit animation, `data-side` showing the flipped side, and `data-align` showing the resolved align.

### Implementation for User Story 3

- [ ] T022 [US3] Make `CMP/usePosition.ts` match contracts/composables-api.md § R-115-9 and [research.md § R-4](./research.md#r-4-position-engine-detection-and-the-javascript-fallback):
  - Replace the `@atlas-vue/types` import with `Side`, `Align`, `Direction` and `PositionEngine` from `./types` (R-115-15).
  - Accept `PositionOptions`, defaulting to `side` `"bottom"` and `align` `"center"` (`data-model.md` `PositionRequest.side`, `PositionRequest.align`).
  - Return `{ side, align, engine, update }` (`data-model.md` `PositionResult.side`, `PositionResult.engine`).
  - Detect the engine once per page with `CSS.supports`; `setPositionEngine(engine?: PositionEngine)` overrides it.
  - The JS engine listens for resize, scroll (capture, passive) and `ResizeObserver` only while open, and releases everything on dispose.
  - Add JSDoc.
- [ ] T023 [US3] Make `CMP/useAnchoredLayer.ts` match contracts/composables-api.md § R-115-10. Depends on T017 and T022.
  - Replace the `@atlas-vue/types` import with `./types`.
  - Combine `usePresence` and `usePosition`.
  - Return `{ isPresent, side, align, attrs }` (`data-model.md` `AnchoredLayer.attrs`).
  - Add JSDoc.

**Checkpoint**: US3 tests pass in hosted CI on both engines and in both directions (AC-115-3).

---

## Phase 6: User Story 4 - Keyboard navigation in collections (Priority: P4)

**Goal**: Items register in document order, and arrow, `Home` and `End` keys move focus while skipping disabled items (R-115-4, R-115-5).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/useCollection.test.ts src/composables/tests/useRovingFocus.test.ts` passes. quickstart scenarios 4–5.

### Tests for User Story 4 ⚠️

- [ ] T024 [P] [US4] Move `PKG/src/tests/composables/useCollection.test.ts` to `CMP/tests/useCollection.test.ts` (jsdom) and cover:
  - Registering items out of DOM order still gives `items()` in document order.
  - `items({ enabled: true })` leaves out disabled items (`data-model.md` `CollectionItem.disabled`).
  - The function returned by `register` unregisters the item.
  - Ids stay unique (`data-model.md` `CollectionItem.id`).
- [ ] T025 [P] [US4] Move `PKG/src/tests/composables/useRovingFocus.test.ts` to `CMP/tests/useRovingFocus.test.ts`. Keep the `getFocusIntent` and `getNextIndex` cases, and add `useRovingFocus` tests over a real collection in jsdom:
  - Each orientation: `horizontal`, `vertical` and `both` (`data-model.md` `RovingFocusState.orientation`).
  - In `rtl`, `ArrowLeft` and `ArrowRight` swap (`data-model.md` `RovingFocusState.dir`).
  - `Home` and `End` move to the first and last enabled items.
  - With `loop`, focus wraps; without it, focus stops (`data-model.md` `RovingFocusState.loop`).
  - Disabled items are skipped.
  - `getTabIndex` returns `0` only for `activeId` (`data-model.md` `RovingFocusState.activeId`).

### Implementation for User Story 4

- [ ] T026 [P] [US4] Make `CMP/useCollection.ts` match contracts/composables-api.md § R-115-4:
  - Implement the `Collection` interface.
  - `register` returns an unregister function.
  - `items({ enabled })` sorts by `compareDocumentPosition` (`data-model.md` `CollectionItem.id`, `CollectionItem.element`, `CollectionItem.disabled`).
  - Add JSDoc.
- [ ] T027 [US4] Make `CMP/useRovingFocus.ts` match contracts/composables-api.md § R-115-5 and [research.md § R-8](./research.md#r-8-roving-focus). Depends on T026.
  - Take `RovingFocusOptions`, using `Orientation` and `Direction` from `./types`.
  - When no `dir` is given, resolve it from `getComputedStyle(el).direction` (`data-model.md` `Shared types` `Direction`).
  - Return `{ activeId, onKeydown, getTabIndex, focus }`.
  - Add JSDoc.

**Checkpoint**: US4 tests pass in hosted CI.

---

## Phase 7: User Story 5 - Delayed feedback and screen-reader announcements (Priority: P5)

**Goal**: Spinners do not flicker, and changes are announced through one polite live region (R-115-11, R-115-12; AC-115-4).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/useDelayedFlag.test.ts src/composables/tests/useAnnouncer.test.ts` passes. quickstart scenarios 11–12. `useAnnouncer` depends on `useTopLayer` (T018).

### Tests for User Story 5 ⚠️

- [ ] T028 [P] [US5] Move `PKG/src/tests/composables/useDelayedFlag.test.ts` to `CMP/tests/useDelayedFlag.test.ts`, using `vi.useFakeTimers()`, and cover:
  - Every row of the `data-model.md` `DelayedFlag` transition table.
  - The defaults (`data-model.md` `DelayedFlag.delay`, `DelayedFlag.minDuration`).
  - **AC-115-4**: a source that is true for 100 ms never shows the flag. A source that is true for 200 ms shows it at 150 ms and keeps it until 550 ms.
  - Disposing the scope clears pending timers.
- [ ] T029 [P] [US5] Move `PKG/src/tests/composables/useAnnouncer.test.ts` to `CMP/tests/useAnnouncer.test.ts` and cover:
  - Several callers share exactly one region, with `role="status"`, `aria-live="polite"` and `aria-atomic="true"` (`data-model.md` `Announcer`).
  - The region sits in the top-layer `host` and moves when the host changes.
  - `announce("Saved")` twice clears the region and then writes the text on the next frame each time (stub `requestAnimationFrame`).
  - Call `resetTopLayer()` in `afterEach`.

### Implementation for User Story 5

- [ ] T030 [P] [US5] Make `CMP/useDelayedFlag.ts` match contracts/composables-api.md § R-115-11 and [research.md § R-9](./research.md#r-9-delayed-flag-timing):
  - Accept `source` as `MaybeRefOrGetter<boolean>`, with defaults `delay` 150 and `minDuration` 400 (`data-model.md` `DelayedFlag.delay`, `DelayedFlag.minDuration`).
  - Return a readonly ref.
  - Keep the internal helper `createDelayedFlag`.
  - Add JSDoc.
- [ ] T031 [US5] Make `CMP/useAnnouncer.ts` match contracts/composables-api.md § R-115-12 and [research.md § R-10](./research.md#r-10-announcer). Depends on T018.
  - Create one region per page, lazily, inside `useTopLayer().host`, and move it when the host changes (`data-model.md` `Announcer`).
  - `announce(text)` clears the region, then writes the text on the next frame.
  - Keep any parameters it accepts today, as optional parameters, so the out-of-scope `CMP/useBusy.ts` compiles without being edited.
  - Add JSDoc.

**Checkpoint**: US5 tests pass in hosted CI (AC-115-4).

---

## Phase 8: User Story 6 - Typed state-chart runner (Priority: P6)

**Goal**: Components drive their states from a small, typed, built-in state chart (R-115-13; AC-115-5; D-115-2).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/machine.test.ts` passes, and the typecheck run of `src/composables/tests/machine.test-d.ts` passes. quickstart scenario 13.

### Tests for User Story 6 ⚠️

- [ ] T032 [P] [US6] Move `PKG/src/tests/composables/useMachine.test.ts` to `CMP/tests/machine.test.ts` and cover the `data-model.md` `Machine` rules:
  - Nested and parallel transitions, with `StateValue` shapes as in `data-model.md` `Machine.StateValue`.
  - Guarded transitions, both when the guard passes and when it fails.
  - The deepest matching node wins.
  - Action context updates merge in order.
  - Hook order: exit hooks from the inside out, then actions, then entry hooks from the outside in, then `onTransition`.
  - An unknown event leaves the state unchanged and does not call `onTransition`.
  - `matches()`.
  - Cleanup on dispose.
- [ ] T033 [P] [US6] Move `PKG/src/tests/composables/useMachine.types.test.ts` to `CMP/tests/machine.test-d.ts` and convert it to type tests (`expectTypeOf` from `vitest`):
  - The event union is inferred from the config's `on` keys (`data-model.md` `Machine.Config`).
  - `// @ts-expect-error` on `send({ type: "nope" })` (AC-115-5).
  - `state.value.context` is typed as `Ctx`.

### Implementation for User Story 6

- [ ] T034 [US6] Make `CMP/machine.ts` match contracts/composables-api.md § R-115-13 and [research.md § R-12](./research.md#r-12-state-chart-runner-and-type-tests):
  - Implement every rule in `data-model.md` `Machine.Config` and `Machine.StateValue`.
  - Keep the runtime state `{ value, context }` in a `shallowRef`.
  - `useMachine(machine, { context?, onTransition? })` returns `{ state, send, matches }`.
  - `send` accepts only the inferred event union.
  - Keep the existing exported type names. Add no new dependency (D-115-2).
  - Add JSDoc.

**Checkpoint**: US6 runtime tests and type tests pass in hosted CI (AC-115-5).

---

## Phase 9: User Story 7 - Native-input restoration (Priority: P7)

**Goal**: A native checkbox, input, textarea or select shows the component's state again after the browser changed it on its own (R-115-14).

**Independent Test**: `npm test -w atlas-vue -- src/composables/tests/restoreNative.test.ts` passes, and the existing Checkbox, Switch and Select tests in `PKG/src/tests/components/` still pass. quickstart scenario 14.

### Tests for User Story 7 ⚠️

- [ ] T035 [P] [US7] Create `CMP/tests/restoreNative.test.ts` (jsdom) and cover:
  - `restoreNativeChecked` puts `checked` back after a native toggle.
  - `restoreNativeValue` puts `value` back on an `input`, a `textarea` and a `select`.
  - Nothing is written when the values already match (`data-model.md` `RestoreNative`).
  - A `null` or `undefined` input is a no-op.

### Implementation for User Story 7

- [ ] T036 [US7] Change `CMP/restoreNative.ts` to the signatures in contracts/composables-api.md § R-115-14: `restoreNativeChecked(input, checked)` and `restoreNativeValue(input, value)`. Each writes only when the value differs (`data-model.md` `RestoreNative`). Drop the internal `nextTick`; callers now decide when to call. Add JSDoc.
- [ ] T037 [US7] Move the callers to the new signatures, after T036:
  - `PKG/src/components/Checkbox/Checkbox.vue` (lines ~62 and ~68)
  - `PKG/src/components/Switch/Switch.vue` (~37)
  - `PKG/src/components/Select/Select.vue` (~41)

  In each, wait for `nextTick()` in the event handler, then call with `event.target` as the element and the current state value. This keeps today's timing.

**Checkpoint**: US7 tests and the existing component tests pass in hosted CI.

---

## Phase 10: User Story 8 - Import boundary for the composables folder (Priority: P8)

**Goal**: No file under `CMP/` can import a component, a locale message, a style or a feature module (R-115-15; AC-115-6).

**Independent Test**: `npm run test:lint-rules` passes with the new cases. `npm run lint` shows no boundary error in the delivered files. quickstart scenario 15.

### Tests for User Story 8 ⚠️

- [ ] T038 [P] [US8] Create `eslint-rules/composables-boundary.test.js` in the style of `eslint-rules/domain-imports.test.js` (`node:test` + `ESLint#lintText`). It is picked up by the existing `node --test eslint-rules/*.test.js` command. Add one test per row of [contracts/lint-boundary.md § Negative test](./contracts/lint-boundary.md#negative-test-ac-115-6):
  - **Errors**: component, locale, style and feature imports.
  - **Valid**: `vue`, `./useTopLayer`, and the out-of-scope `src/components/X/X.vue` locale import.
  - Also: a component import from `CMP/tests/x.test.ts` is an error, because the scope includes tests. Its `@atlas-vue/composables` import is valid (T003).

### Implementation for User Story 8

- [ ] T039 [US8] In `eslint.config.js`, extend the existing `atlasSrc + "/composables/**/*.{vue,ts}"` block (around line 366) so that its `no-restricted-imports` adds the `atlasComposablesBoundary` patterns from T003 to `withOwnEntry("@atlas-vue/composables")`. Add no file exemptions ([contracts/lint-boundary.md § Exemptions](./contracts/lint-boundary.md#rule)). Check the alias list against the `paths` in `PKG/tsconfig.json`.
- [ ] T040 [US8] Run `npm run lint` in the hosted CI run. List every boundary error in files outside this feature's scope (expected: `CMP/useBusy.ts` for `@atlas-vue/locale`, plus `CMP/useHasText.ts` and `CMP/useDisabledControl.ts` if `@atlas-vue/primitive` counts as a component) in `.specify/features/115-atlas-vue-behaviour-composables/boundary-findings.md` and in the PR description. Hand the list to the owner and do not exempt or edit those files ([research.md § R-2](./research.md#r-2-out-of-scope-composables-already-in-the-folder)). Merge stays blocked until the owner decides.

**Checkpoint**: AC-115-6 passes. Any remaining lint errors are only in out-of-scope files and have been escalated.

---

## Phase 11: Polish & Cross-Cutting Concerns

- [ ] T041 [P] Check that every public export in `CMP/*.ts` that this feature delivers has JSDoc (`eslint-rules/exported-jsdoc.js`), uses no `any`, uses no `../` import, and imports nothing from `PKG/src/tests/`.
- [ ] T042 [P] Update `docs/state-management.md` to match the new state: the `machine.ts` file name, the new `restoreNativeChecked` and `restoreNativeValue` signatures, and the `usePosition`, `usePresence` and shared-type exports from `@atlas-vue/composables`. The package guide requires docs to change in the same PR as the API.
- [ ] T043 Check that `PKG/src/tests/composables/` now holds only `useBusy.test.ts`, `useDisabledControl.test.ts` and `fakeDom.ts`, which are out of scope. No file may still import `@atlas-vue/composables/useMachine`, `@atlas-vue/composables/restoreNativeChecked` or `@atlas-vue/composables/restoreNativeValue`. Use a repository search over `packages/` and `docs/`.
- [ ] T044 Run the whole [quickstart.md](./quickstart.md) workflow on GitHub-hosted Actions only (`.github/workflows/ci.yml`), including both bundle-size tests:
  - Record each result and the tested head SHA in the PR description.
  - If a size cap is exceeded, report the exact byte counts to the owner; never raise a cap.
  - If hosted Actions is unavailable, queue or escalate; never fall back to local, agent or cluster compute.
- [ ] T045 List these open items for the owner in the PR description:
  1. Hosted CI availability (plan.md Open item 1).
  2. The test folder `CMP/tests/` versus the package guide's `src/tests` (plan.md Open item 2), and the lint override from T003.
  3. Adding the `jsdom` devDependency (T002).
  4. Whether `@atlas-vue/primitive` counts as a component under R-115-15.
  5. The out-of-scope boundary findings from T040.

  Merge only with explicit owner authorisation and after every review, spend and deployment gate passes.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 and T003 can run in parallel with T001.
- **Foundational (Phase 2)**: Depends on Setup. T004, T005 and T006 run in parallel; T007 follows them. Blocks all stories.
- **User stories (Phases 3–10)**: Each depends on Foundational only, except for the cross-story dependencies below.
- **Polish (Phase 11)**: Depends on every story being done. T044 depends on T041–T043. T045 depends on T040 and T044.

### User Story Dependencies

| Story        | Depends on                              | Notes                                                                                                  |
| ------------ | --------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| US1 (P1) MVP | Foundational                            | None on other stories                                                                                  |
| US2 (P2)     | Foundational                            | None on other stories                                                                                  |
| US3 (P3)     | Foundational + T017 (US2 `usePresence`) | Only `useAnchoredLayer` (T023) needs US2; `usePosition` (T020, T022) is independent                    |
| US4 (P4)     | Foundational                            | None on other stories                                                                                  |
| US5 (P5)     | Foundational + T018 (US2 `useTopLayer`) | Only `useAnnouncer` (T029, T031) needs US2; `useDelayedFlag` is independent                            |
| US6 (P6)     | Foundational (T005)                     | None on other stories                                                                                  |
| US7 (P7)     | Foundational (T006)                     | Touches three component files (T037)                                                                   |
| US8 (P8)     | Setup (T003)                            | Its lint step (T040) is meaningful once US3 has removed the `@atlas-vue/types` imports, so run it last |

### Within Each User Story

- Tests first; confirm in hosted CI that they fail wherever the current code misses the contract.
- Shared types (T004) before any implementation that uses them.
- Implementation, then the story checkpoint.

---

## Parallel Examples

```text
# Setup
T002 jsdom devDependency           | T003 eslint tests override

# Foundational
T004 types.ts | T005 machine.ts rename | T006 restoreNative.ts merge   → then T007 index.ts

# US1 (all six touch different files)
T008 createContext.test.ts | T009 useAtlasId.test.ts | T010 useControllable.test.ts
T011 createContext.ts      | T012 useAtlasId.ts      | T013 useControllable.ts

# US2
T014 usePresence.test.ts | T015 useTopLayer.test.ts | T016 useDismiss.test.ts
T017 usePresence.ts      | T018 useTopLayer.ts       → then T019 useDismiss.ts

# US3
T020 usePosition.test.ts | T021 useAnchoredLayer.test.ts  → T022 usePosition.ts → T023 useAnchoredLayer.ts

# US4
T024 useCollection.test.ts | T025 useRovingFocus.test.ts | T026 useCollection.ts → T027 useRovingFocus.ts

# US5
T028 useDelayedFlag.test.ts | T029 useAnnouncer.test.ts | T030 useDelayedFlag.ts → T031 useAnnouncer.ts

# US6
T032 machine.test.ts | T033 machine.test-d.ts → T034 machine.ts

# Across stories, once Foundational is done
US1 | US2 | US4 | US6 | US7 | US8 tests (T038) can all proceed in parallel
```

---

## Implementation Strategy

### MVP first (User Story 1 only)

1. Phase 1: Setup (T001–T003).
2. Phase 2: Foundational (T004–T007). Checkpoint in hosted CI.
3. Phase 3: US1 (T008–T013).
4. **Stop and validate** US1 in hosted CI. Context, ids and controllable state are what every component builds on.

### Incremental delivery

1. Setup + Foundational → layout matches the spec Design; existing behaviour unchanged.
2. US1 → MVP.
3. US2 → overlays (AC-115-2).
4. US3 → positioning (AC-115-3).
5. US4 → keyboard navigation.
6. US5 → delayed flag and announcer (AC-115-4).
7. US6 → state charts (AC-115-5).
8. US7 → native-input restoration.
9. US8 → import boundary (AC-115-6), then Polish and full quickstart validation in hosted CI.

### Parallel team strategy

After Foundational, separate workers can take US1, US2, US4, US6, US7 and US8 at the same time. US3 and US5 start their `useAnchoredLayer` and `useAnnouncer` parts once T017 and T018 are done. Each worker follows the repository `AGENTS.md` handoff rules: a pinned commit SHA, `agents/worker.md`, and hosted CI only.

---

## Notes

- [P] tasks touch different files and depend on no incomplete task.
- Do not edit `spec.md`; it is a symlink to the approved spec.
- Out-of-scope composables (`useBusy`, `useForm`, `useField`, `useDisabledControl`, `useToast`, `useHasText`, `useDescribedByParts`) and their tests are not moved, changed or tested here.
- Never raise a bundle-size cap, and never add a lint exemption.
