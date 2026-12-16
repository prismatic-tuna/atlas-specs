---
description: "Task list for SPEC-140 atlas-vue busy and disabled state"
---

# Tasks: atlas-vue busy and disabled state

**Input**: Design documents from `.specify/features/140-atlas-vue-busy-state/`

**Prerequisites**: plan.md, spec.md (read-only symlink to `specs/140-atlas-vue-busy-state.md`), research.md, data-model.md, contracts/busy-api.md, quickstart.md

**Tests**: Required. Acceptance criteria AC-140-1 … AC-140-6 are component tests, and the spec's Risks table requires a soft-blocked test for every control family. In each story, write or move the tests first, and confirm in CI that they fail wherever the current code does not meet the contract.

**Organization**: The spec lists requirements (R-140-1 … R-140-9), not user stories. They are grouped below into six stories that can each be tested on their own. A story's priority reflects how much later work depends on it.

**Where checks run**: Every install, build, test, typecheck, lint and size check runs **only on GitHub-hosted Actions** (constitution G-1, root `AGENTS.md`, [research.md § R11](./research.md#r11-where-checks-run)). In the tasks below, "confirm it fails" or "passes" means "in the hosted CI run". If hosted Actions is unavailable, queue or escalate. Do not run checks on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. `packages/libs/atlas-vue/AGENTS.md` says local checks are the gate; the higher-priority rules override it.

**Merge**: These tasks grant no merge or deploy authority. Merging needs explicit owner authorisation and every review, spend and deployment gate (G-5).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1 … US6)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`, `BUSY` = `packages/libs/atlas-vue/src/components/Busy`, `TBUSY` = `packages/libs/atlas-vue/src/tests/components/Busy`.

## Facts found in the code that the plan does not cover

These came from reading the code only. Items marked **owner** are added to the confirmation in T001.

1. **jsdom is not set up for atlas-vue (owner).** plan.md says the tests run on jsdom 27, but `PKG/vitest.config.ts` sets `environment: "node"`, and `jsdom` is not in `PKG/package.json`; it appears in the lockfile only for `apps/admin-portal` and `apps/docs-portal`. The existing Busy tests use SSR (`renderToString`), and other tests use a hand-written `fakeDom.ts`. AC-140-4 (focus, key events, `FormData`) and AC-140-6 (axe) need a real DOM. T002 adds `jsdom` as an exact-pinned devDependency next to `axe-core`. T005 enables it only for the new DOM test files, using a `// @vitest-environment jsdom` docblock, so that existing node tests are unchanged.
2. **Chunking.** `PKG/vite.config.ts` `manualChunks` puts `/src/composables/` into the shared `composables` chunk. Moving `useBusy.ts` and `useDisabledControl.ts` into `BUSY` takes them out of that chunk. T016 adds `/components/Busy/` to the same condition, so the shared code stays where it is today; the size tests in T066 confirm this.
3. **Close and cancel parts already default `ignoreBusy` to `true`** (`DialogClose`, `PopoverClose`, `ToastClose`, `ToastAction`). The Risks mitigation therefore needs a test only (T057), not new code.
4. **`useBusy` also appears in `docs/i18n.md`** (the `manualChunks` note at about line 549), not only in `docs/components/Busy.md` (T064).
5. **atlas-vue has no changelog** (`PKG/CHANGELOG.md` does not exist). Record the breaking renames in `docs/components/Busy.md` only (T063). Do not create a changelog.
6. **The field, checkbox-group and radio-group contexts pass `toRef(() => props.disabled)`**, so they give `undefined` when unset. The R3 risk, where an implicit `false` opts a control out of a form's disabled scope, does not happen today. T014 keeps it that way and T037 tests it.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Owner gates, dependencies, the lint boundary and the DOM test environment.

- [ ] T001 **Blocking gate.** Get the owner's explicit confirmation of: R1, the `eslint.config.js` allow-list change; R5, removing the throttle; R10, adding `axe-core`; and Fact 1, adding `jsdom`. Record the answers under "Open decisions" in `.specify/features/140-atlas-vue-busy-state/plan.md`. Stop if R1 is refused: every later task depends on it. If R5 or R10/Fact 1 is refused, drop T046 or T060–T062 respectively and record that the matching AC is not met.
- [ ] T002 Add `axe-core` and `jsdom` (27.x) as exact-pinned devDependencies (no `^` or `~`) in `PKG/package.json`. Commit the regenerated root `package-lock.json` (G-7, [research.md § R10](./research.md#r10-accessibility-checks-ac-140-6)). Generate the lockfile in a hosted Actions run or have the owner supply it; do not run `npm install` on agent compute. Runtime `dependencies` must not change.
- [ ] T003 [P] In `eslint.config.js`, change the `atlasComponentImports` pattern from `components/(?:Icons|Link)$` to `components/(?:Icons|Link|Busy)$`. Update its message to name Busy as a layer-0 family ([research.md § R1](./research.md#r1-where-the-busy-family-can-live-under-the-domain-imports-lint-blocking), step 1).
- [ ] T004 [P] In `eslint-rules/domain-imports.test.js`, add two cases. Valid: a family file (for example under `components/Buttons/`) imports `@atlas-vue/components/Busy`. Invalid: the same file imports `@atlas-vue/components/Busy/useDisabledControl`, which must still be rejected as a deep path. Confirm in CI (`npm run test:lint-rules`) that the valid case fails before T003 and passes after it.
- [ ] T005 [P] Create `TBUSY/dom.ts`, a test helper for jsdom tests. It provides `mount(component, props, slots)`, which creates the app on a fresh `document.body` container and returns `{ container, unmount }`, and `flush()`, which awaits `nextTick` and pending microtasks. Every DOM test file in `TBUSY/` starts with `// @vitest-environment jsdom`. Leave `PKG/vitest.config.ts` at `environment: "node"`.

**Checkpoint**: Owner gate passed, lint accepts `@atlas-vue/components/Busy`, and DOM tests can run.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Move the existing code into `BUSY` and rewire every importer, **without changing behaviour** apart from the API names fixed by [research.md § R2](./research.md#r2-public-api-names). After this phase the tree compiles, passes lint, and the moved tests pass. Every story builds on this layout.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T006 [P] Move `isPromiseLike` from `PKG/src/composables/useBusy.ts` to the new file `PKG/src/utils/isPromiseLike.ts`, and export it from `PKG/src/utils/index.ts` with JSDoc.
- [ ] T007 Create `BUSY/useBusyScope.ts` from `PKG/src/composables/useBusy.ts`. Rename the creator `useBusyScope(options)` to `provideBusyScope(options)`, and the reader `useBusy` to `useBusyScope`. Keep `injectBusyScopeOptional` and `createBusyCounter`. Import `isPromiseLike` from `@atlas-vue/utils`. Import only `vue`, `@atlas-vue/composables`, `@atlas-vue/locale`, `@atlas-vue/types` and `@atlas-vue/utils` (R1, step 2). Keep the throttle for now; T046 removes it. Depends on T006.
- [ ] T008 Create `BUSY/useDisabledControl.ts` from `PKG/src/composables/useDisabledControl.ts`, with the same behaviour and return shape. Import `injectBusyScopeOptional` from `./useBusyScope`, and import `injectFormOptional` from `@atlas-vue/composables` for now; T034 replaces it. Keep `getControlKind` exported from this file for the tests. Depends on T007.
- [ ] T009 Update `BUSY/BusyScope.vue` to import `provideBusyScope` from `./useBusyScope` instead of `useBusyScope` from `@atlas-vue/composables`. Depends on T007.
- [ ] T010 Update `BUSY/index.ts` to export `AtlasBusyScope`, `useBusyScope`, `provideBusyScope`, `injectBusyScopeOptional` and `useDisabledControl`, each with JSDoc, plus re-exports of the types `BusyScopeProps`, `BusyScopeContext` and `BusyControlProps` from `@atlas-vue/types` ([contracts/busy-api.md § Entry points](./contracts/busy-api.md#entry-points)). Depends on T007–T009.
- [ ] T011 In `PKG/src/composables/useField.ts`, make `useFieldControl` stop calling `useDisabledControl` (R1, step 3). It returns the field state plus `disabled` and `required` as getters. The `disabled` getter gives `props.disabled ?? field?.disabled.value` and must stay `undefined` when neither is set (R3 risk). Remove its `primitiveElement` and `controlAttrs` outputs.
- [ ] T012 [P] Update `PKG/src/components/Input/Input.vue` and `PKG/src/components/Input/Textarea.vue`. Each calls `useDisabledControl` from `@atlas-vue/components/Busy` with `useFieldControl`'s `disabled` and `required` getters, binds `primitiveElement`, and merges `controlAttrs` with the field attributes. Depends on T010, T011.
- [ ] T013 [P] Apply the T012 pattern to `PKG/src/components/Select/Select.vue` and `PKG/src/components/Switch/Switch.vue`. Depends on T010, T011.
- [ ] T014 [P] Apply the T012 pattern to `PKG/src/components/Checkbox/Checkbox.vue`, keeping `props.disabled ?? group?.disabled.value` free of any implicit `false` (Fact 6). Apply it also to `PKG/src/components/FileUpload/FileUploadRoot.vue`, where the `disabled` it reads at line ~91 becomes the `hard`/`disabled` value returned by `useDisabledControl`. Depends on T010, T011.
- [ ] T015 Change the `useDisabledControl` import from `@atlas-vue/composables` to `@atlas-vue/components/Busy`, with no other change, in: `PKG/src/components/Buttons/Button.vue`, `Checkbox/CheckboxGroupRoot.vue`, `Dialog/DialogClose.vue`, `Dialog/DialogTrigger.vue`, `Disclosure/DisclosureTrigger.vue`, `FileUpload/FileUploadDropzone.vue`, `FileUpload/FileUploadTrigger.vue`, `Link/Link.vue`, `Popover/PopoverClose.vue`, `Popover/PopoverTrigger.vue`, `RadioGroup/RadioGroupItem.vue`, `RadioGroup/RadioGroupRoot.vue`, `Tabs/TabsTrigger.vue`, `Toast/ToastAction.vue`, `Toast/ToastClose.vue` and `Tooltip/TooltipTrigger.vue` (all under `PKG/src/components/`). Depends on T010.
- [ ] T016 [P] In `PKG/vite.config.ts` `manualChunks`, add `id.includes("/components/Busy/")` to the condition that returns `"composables"` (Fact 2).
- [ ] T017 Update `PKG/src/components/Form/Form.vue`: import `provideBusyScope` from `@atlas-vue/components/Busy` (replacing the `useBusyScope({...})` call) and `isPromiseLike` from `@atlas-vue/utils`. Keep `provideForm` for now; T036 replaces it. Depends on T006, T010.
- [ ] T018 [P] Update the builder imports. In `PKG/src/builder/AtlasBuilder.ts`, import `injectBusyScopeOptional` from `@atlas-vue/components/Busy`. In `PKG/src/builder/FormBuilder.ts`, `PKG/src/builder/FormStepsWrapper.ts` and `PKG/src/builder/render.ts`, import `isPromiseLike` from `@atlas-vue/utils` (R1, step 4). Depends on T006, T010.
- [ ] T019 Remove the `useBusy`, `useBusyScope`, `isPromiseLike` and `useDisabledControl` exports from `PKG/src/composables/index.ts`. Delete `PKG/src/composables/useBusy.ts` and `PKG/src/composables/useDisabledControl.ts`. Depends on T008, T012–T018.
- [ ] T020 Update `PKG/src/index.ts`: remove `useBusy`, and export `useBusyScope`, `useDisabledControl` and `AtlasBusyScope` from `@atlas-vue/components/Busy` ([contracts/busy-api.md § Entry points](./contracts/busy-api.md#entry-points)). `provideBusyScope` and `injectBusyScopeOptional` must **not** be root exports. Depends on T010, T019.
- [ ] T021 [P] Move `PKG/src/tests/composables/useBusy.test.ts` to `TBUSY/useBusyScope.test.ts` and `PKG/src/tests/composables/useDisabledControl.test.ts` to `TBUSY/useDisabledControl.test.ts` ([research.md § R9](./research.md#r9-where-tests-live)). Update their imports to `@atlas-vue/components/Busy` (and `@atlas-vue/components/Busy/useDisabledControl` for `getControlKind`, which tests may import) and to the new names from T007. Fix `PKG/src/tests/builder/AtlasBuilder.test.ts` imports in the same way.
- [ ] T022 [P] In `PKG/src/tests/locale/useLocale.keys.test.ts`, change `folderOf.busy` from `"composables/useBusy.ts"` to `"components/Busy/"` ([research.md § R8](./research.md#r8-messagests-and-locale-keys)).
- [ ] T023 For `packages/libs/atlas-vue/` and `eslint.config.js`, confirm in hosted CI that `npm run lint`, `npm run test:lint-rules`, `npm run typecheck -w atlas-vue`, `npm run build -w atlas-vue` and `npm test -w atlas-vue` pass with no behaviour change. Depends on T001–T022.

**Checkpoint**: The Busy family holds all busy and disabled code, every importer uses the family entry, and CI is green.

---

## Phase 3: User Story 1 – Busy scope tracks work and exposes state (Priority: P1) 🎯 MVP

**Goal**: `AtlasBusyScope` and `useBusyScope()` expose `{ busy, blocked, track }`, nest correctly, and project state onto the DOM (R-140-1, R-140-2, R-140-3).

**Independent Test**: Run AC-140-1 from [quickstart.md](./quickstart.md#scenarios-mapped-to-acceptance-criteria). Track a deferred promise in a scope with a nested child scope, then check `busy`, `aria-busy`, `data-state` and the child's `blocked`. After it settles, everything is idle, and `track` returned the same object.

### Tests for User Story 1 ⚠️

- [ ] T024 [P] [US1] In `TBUSY/BusyScope.dom.test.ts` (jsdom), cover AC-140-1. While pending: `busy` is true, `aria-busy="true"`, `data-busy` and `data-state="busy"` are set, and a nested child scope has `blocked=true` and `busy=false`. After the promise settles (resolve and reject): idle. `track(p) === p`. The `busy` prop alone sets busy. Two overlapping promises keep it busy until both settle. A promise that settles after unmount neither throws nor changes state. Also check: the root has `class="atlas-busy"`, the default element is `div`, `as`/`asChild` are honoured, and the template ref exposes `{ busy, blocked, track }`.
- [ ] T025 [P] [US1] In `TBUSY/useBusyScope.test.ts`, add: `useBusyScope()` throws outside any scope (G-3), and returns the nearest scope inside one; `provideBusyScope()` returns `loading` and `attrs` in addition to `{ busy, blocked, track }`.

### Implementation for User Story 1

- [ ] T026 [US1] In `BUSY/useBusyScope.ts`, make `provideBusyScope` implement `data-model.md` `BusyScope.busyProp`, `BusyScope.pending`, `BusyScope.busy`, `BusyScope.blocked` and `BusyScope.track`. Its return value matches the contract signature in [contracts/busy-api.md § Composables](./contracts/busy-api.md#composables), and `attrs` gives the DOM projection in data-model.md (`aria-busy`, `data-busy`, `data-loading`, `data-state`). Task-specific addition: `track` must also accept a non-native `PromiseLike` (detected with `isPromiseLike`).
- [ ] T027 [US1] In `BUSY/BusyScope.vue`, rename the root class from `atlas-busy-scope` to `atlas-busy`, render through `AtlasPrimitive` (`as` default `"div"`, `asChild`), and bind `attrs`. Pass `{ busy, blocked, track }` to the default slot as plain values, and `defineExpose` the same object (R-140-1, R-140-2). Depends on T026.
- [ ] T028 [P] [US1] Create `BUSY/busy.css` with `@layer components { .atlas-busy { … } [data-busy][aria-disabled] { cursor: progress } }`. In `PKG/src/styles/atlas-vue.css`, replace the `/* Busy */` rule (line ~2561) with an `@import` of the family file at the same position ([research.md § R7](./research.md#r7-busycss-and-the-class-name), [contracts/busy-api.md § CSS contract](./contracts/busy-api.md#css-contract)). If the `.atlas-busy-scope` selector carried any declarations, move them to `.atlas-busy`.
- [ ] T029 [US1] Update `PKG/src/tests/components/Busy/BusyScope.test.ts` (SSR) for the class rename to `atlas-busy`. Confirm in CI that T024, T025 and this file pass. Depends on T026–T028.

**Checkpoint**: AC-140-1 passes. The scope works on its own, without any control.

---

## Phase 4: User Story 2 – Hard disabled state through a disabled scope (Priority: P1)

**Goal**: `provideDisabledScope` lets any ancestor disable its descendants, combining with OR, and `useDisabledControl` applies the hard state to native and non-native elements and follows the rendered element (R-140-5, R-140-6 hard part, R-140-7, R-140-9, D-140-2).

**Independent Test**: Run AC-140-3 and the `disabled: false` half of AC-140-5. A hard-disabled `button` gets `disabled` and `data-disabled`. An `as="a"` control gets `aria-disabled="true"`, `tabindex="-1"` and `data-disabled`, with no `disabled`. This holds both through the control's own prop and through `provideDisabledScope`. `disabled: false` opts out, and nested scopes combine with OR.

### Tests for User Story 2 ⚠️

- [ ] T030 [P] [US2] In `TBUSY/disabledScope.test.ts`, cover: a single scope (true and false, reactive changes), nested scopes ORing (an outer `true` with an inner `false` stays disabled), no scope means not disabled, and the returned `disabled` is read-only.
- [ ] T031 [P] [US2] In `TBUSY/useDisabledControl.hard.dom.test.ts` (jsdom), cover AC-140-3 for `button`, `input`, `select`, `textarea` and `fieldset` (get `disabled` and `data-disabled`), and for `a` and `div` (get `aria-disabled="true"`, `tabindex="-1"` and `data-disabled`, and no `disabled`). Cover both the control's own prop and `provideDisabledScope`. Cover AC-140-5 (part): `disabled: false` inside a disabled scope is enabled. Cover R-140-9: change `as` from `button` to `a` after mount, and the attributes follow. Also check: native `button` always gets `type` (default `"button"`); `required` becomes native `required` on `input`/`select`/`textarea` and `aria-required` elsewhere; and when neither state applies, none of the state attributes are present.

### Implementation for User Story 2

- [ ] T032 [P] [US2] Add the `DisabledScopeContext` interface (`{ disabled: Readonly<Ref<boolean>> }`, with JSDoc) to `PKG/src/types/busy.ts` and export it from `PKG/src/types/index.ts`.
- [ ] T033 [US2] Create `BUSY/disabledScope.ts` with its own `createContext`. Export `provideDisabledScope(disabled)` and an internal `injectDisabledScopeOptional()`. Implement `data-model.md` `DisabledScope.own` and `DisabledScope.disabled` ([research.md § R4](./research.md#r4-disabled-scope-r-140-5-d-140-2)). Depends on T032.
- [ ] T034 [US2] In `BUSY/useDisabledControl.ts`, replace `injectFormOptional` with `injectDisabledScopeOptional` from `./disabledScope`. Implement `data-model.md` `ControlState.disabled`, `ControlState.as`, `ControlState.type`, `ControlState.required`, `ControlState.renderedTag`, `ControlState.kind` and `ControlState.hard`, following the hard row and the "Also" rules of [contracts/busy-api.md § controlAttrs contract](./contracts/busy-api.md#controlattrs-contract). Task-specific addition (closes the R-140-7 gap): add `tabindex: -1` for a hard state on a non-native element. Rename the returned `disabled` to `hard`, with no alias ([research.md § R3](./research.md#r3-usedisabledcontrol-return-shape-and-gaps)). Depends on T033.
- [ ] T035 [US2] Update the callers that read the old `disabled` return: `PKG/src/components/Tabs/TabsTrigger.vue`, `PKG/src/components/RadioGroup/RadioGroupItem.vue`, `PKG/src/components/FileUpload/FileUploadRoot.vue`, and any field family from T012–T014 that reads it. They now use `hard`. Depends on T034.
- [ ] T036 [US2] In `PKG/src/components/Form/Form.vue`, replace `provideForm({ disabled })` with `provideDisabledScope(() => props.disabled)` from `@atlas-vue/components/Busy`. Keep the submit guard `blocked.value || disabled.value`. Delete `PKG/src/composables/useForm.ts`. Remove `provideForm` and `injectFormOptional` from `PKG/src/composables/index.ts`, and `FormContext` from `PKG/src/types/form.ts` and `PKG/src/types/index.ts`. First check with grep that nothing else uses them. Depends on T033, T034.
- [ ] T037 [US2] Export `provideDisabledScope` and the `DisabledScopeContext` type from `BUSY/index.ts` and from `PKG/src/index.ts`, with JSDoc. In `TBUSY/useDisabledControl.hard.dom.test.ts`, add the field-inheritance scenario from quickstart.md: an `AtlasInput` inside an `AtlasField` without `disabled`, inside an `AtlasForm` with `disabled`, is hard-disabled. Confirm in CI that T030, T031 and this scenario pass. Depends on T033–T036.

**Checkpoint**: AC-140-3 and the `disabled: false` part of AC-140-5 pass. The Busy family no longer reads a form context (D-140-2).

---

## Phase 5: User Story 3 – Soft busy state keeps focus and value but blocks activation (Priority: P2)

**Goal**: Inside a blocked busy scope, or while the control's own `busy` is on, a control is soft: focusable, keeps its value, `aria-disabled="true"` and `data-busy`, and ignores activation per the R6 matrix. `ignoreBusy` opts out, and `onActivate` wraps custom handlers (R-140-6 soft part, R-140-8, D-140-1).

**Independent Test**: Run AC-140-4 and the `ignoreBusy` half of AC-140-5. A soft-blocked button stays focusable and its handler never runs on click, Enter or Space. A soft-blocked text input ignores typing and paste, keeps its value, and is still in `new FormData(form)`. An `ignore-busy` button still activates.

### Tests for User Story 3 ⚠️

- [ ] T038 [P] [US3] In `TBUSY/useDisabledControl.soft.dom.test.ts` (jsdom), cover AC-140-4: a button and a text input inside a busy scope with a pending `track`. Each can be focused. The button's click handler never runs on `click`, Enter or Space. The input's value is unchanged after `beforeinput`/typing and paste, and `new FormData(form)` still contains it. Both have `aria-disabled="true"` and `data-busy`, and neither has `disabled`.
- [ ] T039 [P] [US3] In the same file, cover the rest of the R6 matrix ([research.md § R6](./research.md#r6-soft-state-input-matrix-r-140-8)). While soft: `select`, `range` and `color` block `mousedown`/`pointerdown` and keydown other than Tab and Escape; radio arrow keys are blocked; checkbox and file clicks are blocked. Also cover: `aria-busy` only when the control's own `busy` is on; a hard state wins over soft (never both); and soft clears when the scope goes idle.
- [ ] T040 [P] [US3] In the same file, cover AC-140-5 (`ignoreBusy` part): an `ignoreBusy` button inside a busy scope activates, but its own `busy` still makes it soft. Cover `onActivate(handler)`: the wrapped handler does not run while `hard` or `soft`, and does run otherwise.

### Implementation for User Story 3

- [ ] T041 [US3] In `BUSY/useDisabledControl.ts`, implement `data-model.md` `ControlState.busy`, `ControlState.ignoreBusy` and `ControlState.soft`, reading `blocked` from `injectBusyScopeOptional()`. Apply the soft row of [contracts/busy-api.md § controlAttrs contract](./contracts/busy-api.md#controlattrs-contract) (`readonly` on text kinds) and keep the existing capture listeners for the R6 matrix. Return `soft` and `onActivate`, so the shape is `{ primitiveElement, controlAttrs, onActivate, hard, soft }` ([research.md § R3](./research.md#r3-usedisabledcontrol-return-shape-and-gaps)). Depends on T034.
- [ ] T042 [US3] Add JSDoc to every new or changed export in `BUSY/useDisabledControl.ts`, and make sure there is no `any`. Confirm in CI that T038–T040 pass. Depends on T041.

**Checkpoint**: AC-140-4 and AC-140-5 pass in full.

---

## Phase 6: User Story 4 – Delayed loading state and polite announcements (Priority: P2)

**Goal**: `data-loading` appears only after `showDelay` and stays on for at least `minDuration`. `busyLabel` is announced once per busy period after the delay, and `doneLabel` on success only. Short work stays silent (R-140-1 label defaults, R-140-3 `data-loading`, R-140-4, D-140-3, R5).

**Independent Test**: Run AC-140-2a/b/c with fake timers. 100 ms of work announces nothing and never sets `data-loading`. 600 ms of work announces "Loading" once after 150 ms, keeps `data-loading` on for at least 400 ms, and announces "Saved" on resolve but nothing on reject.

### Tests for User Story 4 ⚠️

- [ ] T043 [P] [US4] In `TBUSY/announce.dom.test.ts` (jsdom, `vi.useFakeTimers()`), cover AC-140-2a, 2b and 2c from quickstart.md. Add: two separate busy periods each announce `busyLabel` (this fails while the 5 s throttle exists); `announce: false` announces nothing; custom `showDelay`/`minDuration` are honoured; a `busyLabel` prop overrides the locale default; and with no `doneLabel`, nothing is announced at the end.
- [ ] T044 [P] [US4] In `TBUSY/useBusyScope.test.ts`, add a check that the default `busyLabel` comes from `useLocale().t("busy.loading", "Loading")` and changes with the active locale.

### Implementation for User Story 4

- [ ] T045 [P] [US4] Create `BUSY/messages.ts` holding the `busy.loading` key with its default `"Loading"` ([contracts/busy-api.md § Locale contract](./contracts/busy-api.md#locale-contract), [research.md § R8](./research.md#r8-messagests-and-locale-keys)). Keep the key in `atlasMessageKeys` in `PKG/src/locale/types.ts`. Use it in `BUSY/useBusyScope.ts` for the `busyLabel` default through `useLocale().t`.
- [ ] T046 [US4] In `BUSY/useBusyScope.ts`, remove `startAnnouncementThrottle` ([research.md § R5](./research.md#r5-announcement-throttle-r-140-4); requires owner confirmation in T001). Implement `data-model.md` `BusyScope.loading`, `BusyScope.rejectedInPeriod` and `BusyScope.announcedStart`, following the state transitions in data-model.md. Announce through `useAnnouncer` with polite priority, only while `announce` is on. Depends on T045.
- [ ] T047 [US4] Confirm in CI that `TBUSY/announce.dom.test.ts` (T043) and `TBUSY/useBusyScope.test.ts` (T044) pass, and that `PKG/src/tests/locale/useLocale.keys.test.ts` (T022) still passes. Depends on T046.

**Checkpoint**: AC-140-2 passes. Every scope, including `AtlasForm`, gets the timing and announcements.

---

## Phase 7: User Story 5 – Every control family and the form follow one rule (Priority: P3)

**Goal**: Every control family uses the same hard and soft rule through `useDisabledControl`, blocks custom activation while soft, and has a soft-blocked test (Risks table). `AtlasForm` provides both scopes and tracks its submit promise.

**Independent Test**: Run the per-family soft-blocked tests, plus the Form scenario in quickstart.md: submit is prevented while the form is `blocked` or `disabled`, and a promise returned from `onSubmit` is tracked.

### Tests for User Story 5 ⚠️

- [ ] T048 [P] [US5] Create `PKG/src/tests/components/Form/Form.busy.dom.test.ts` (jsdom). Cover: submit is ignored while `blocked` or `disabled`; a promise returned from `onSubmit` makes descendants soft until it settles; `disabled` makes descendants hard; and a nested `provideDisabledScope` inside a disabled form stays disabled.
- [ ] T049 [P] [US5] Create `PKG/src/tests/components/Buttons/Button.busy.dom.test.ts` (jsdom). Inside a busy scope, `AtlasButton` is soft (focusable, click/Enter/Space ignored); its own `loading` makes it soft and sets `aria-busy`; and `ignore-busy` activates.
- [ ] T050 [P] [US5] Create `PKG/src/tests/components/Link/Link.busy.dom.test.ts` (jsdom) for the soft and hard `AtlasLink` cases. A hard link gets `tabindex="-1"` and no `href`.
- [ ] T051 [P] [US5] Create soft-blocked tests for the field families, each confirming that the value is kept and input is blocked: `PKG/src/tests/components/Input/Input.busy.dom.test.ts` (Input, Textarea), `PKG/src/tests/components/Select/Select.busy.dom.test.ts`, `PKG/src/tests/components/Switch/Switch.busy.dom.test.ts`, and `PKG/src/tests/components/Checkbox/Checkbox.busy.dom.test.ts` (Checkbox, CheckboxGroupRoot).
- [ ] T052 [P] [US5] Create `PKG/src/tests/components/FileUpload/FileUpload.busy.dom.test.ts` (Root, Trigger, Dropzone) and `PKG/src/tests/components/RadioGroup/RadioGroup.busy.dom.test.ts` (arrow keys and click blocked while soft).
- [ ] T053 [P] [US5] Create `PKG/src/tests/components/Tabs/Tabs.busy.dom.test.ts` and `PKG/src/tests/components/Disclosure/Disclosure.busy.dom.test.ts`. While soft, a trigger does not change the selected tab or open state on click or keyboard.
- [ ] T054 [P] [US5] Create soft-blocked tests for the overlay triggers: `PKG/src/tests/components/Dialog/Dialog.busy.dom.test.ts`, `PKG/src/tests/components/Popover/Popover.busy.dom.test.ts`, and `PKG/src/tests/components/Tooltip/Tooltip.busy.dom.test.ts`. A trigger inside a busy scope does not open.

### Implementation for User Story 5

- [ ] T055 [US5] In each family whose own handlers do keyboard or click activation on a non-native element, wrap those handlers with `onActivate` from `useDisabledControl`, so they do nothing while `hard` or `soft`. Review at least: `PKG/src/components/FileUpload/FileUploadDropzone.vue` (it also reads `ctx.disabled.value` for `tabindex` and drag; switch these to `hard`/`soft`), `PKG/src/components/Tabs/TabsTrigger.vue`, `PKG/src/components/RadioGroup/RadioGroupItem.vue` and `PKG/src/components/Disclosure/DisclosureTrigger.vue`. Depends on T041.
- [ ] T056 [US5] Fix every gap that T048–T054 expose, in the family file under `PKG/src/components/<Family>/`, using only `useDisabledControl` (no family-specific busy logic). Confirm in CI that T048–T054 pass. Depends on T055.
- [ ] T057 [US5] Create `PKG/src/tests/components/Toast/Toast.busy.dom.test.ts`, and add `Dialog`/`Popover` close cases to the T054 files. `DialogClose`, `PopoverClose`, `ToastClose` and `ToastAction` stay active inside a busy scope by default (`ignoreBusy` defaults to `true`, Fact 3), and are blocked when `ignore-busy="false"`.
- [ ] T058 [US5] Confirm in CI that the builder tests (`PKG/src/tests/builder/`) still pass: `AtlasBuilder` tracks render results through `injectBusyScopeOptional`, and `FormStepsWrapper` still uses `isPromiseLike` from utils.

**Checkpoint**: Every control family has a soft-blocked test (Risks mitigation), and Form uses both scopes.

---

## Phase 8: User Story 6 – Accessibility checks for idle, busy and disabled states (Priority: P3)

**Goal**: AC-140-6: axe reports no violations for the idle, busy (soft) and hard-disabled renders ([research.md § R10](./research.md#r10-accessibility-checks-ac-140-6)).

**Independent Test**: Run `TBUSY/a11y.dom.test.ts` in CI. axe-core reports zero violations for each state.

### Tests for User Story 6 ⚠️

- [ ] T059 [P] [US6] Add an `expectNoAxeViolations(container)` helper to `TBUSY/dom.ts`. It runs `axe.run(container)` from `axe-core` and fails with each violation's id and target. Depends on T002, T005.
- [ ] T060 [US6] Create `TBUSY/a11y.dom.test.ts` (jsdom). Render an `AtlasBusyScope` containing an `AtlasButton`, an `as="a"` `AtlasLink`, an `AtlasInput` with a label, and an `AtlasSelect` with a label, in four states: idle, busy/soft (pending `track`, after `showDelay` with fake timers), hard-disabled through `provideDisabledScope`, and hard-disabled through each control's own prop. Expect no axe violations in each state. Depends on T059.

### Implementation for User Story 6

- [ ] T061 [US6] Fix any violation that T060 finds in `BUSY/useDisabledControl.ts` or `BUSY/BusyScope.vue`. Do not suppress axe rules. If a violation comes from jsdom (for example, `color-contrast`, which needs layout), disable only that rule in the helper, with a comment explaining why, and tell the owner. Confirm in CI that T060 passes. Depends on T060.
- [ ] T062 [US6] Confirm in CI that `axe-core` and `jsdom` appear only in `devDependencies` of `PKG/package.json`, and that `npm run lint:package -w atlas-vue` passes. Depends on T061.

**Checkpoint**: AC-140-6 passes.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Docs, API hygiene, size caps and the full hosted-CI validation.

- [ ] T063 [P] Update `docs/components/Busy.md`. Document the API from [contracts/busy-api.md](./contracts/busy-api.md): `AtlasBusyScope` props, slot and exposed values; `useBusyScope`; `provideDisabledScope`; `useDisabledControl` and its `{ primitiveElement, controlAttrs, onActivate, hard, soft }` return; and the `controlAttrs` table. Add a **Breaking changes** section: `useBusy` → `useBusyScope()`; the class `atlas-busy-scope` → `atlas-busy`; `useDisabledControl` returns `hard` instead of `disabled`; and the removed internals `useForm`/`FormContext`.
- [ ] T064 [P] In `docs/i18n.md`, replace the `useBusy` mention in the `manualChunks` note (line ~549) with the Busy family. Check the `busy.loading` rows (lines ~27 and ~362) still match.
- [ ] T065 [P] Check every export in `BUSY/*.ts`, `PKG/src/utils/isPromiseLike.ts` and `PKG/src/types/busy.ts` for JSDoc and no `any`. Check that `BUSY` imports nothing outside the R1 step 2 list.
- [ ] T066 Run the size tests in CI: `npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts`. If a cap is exceeded, stop and report the exact raw and gzip bytes to the owner. Never raise a cap (D59).
- [ ] T067 Run the full check sequence in [quickstart.md § Check sequence](./quickstart.md#check-sequence-workflow-steps-from-repo-root) on GitHub-hosted Actions for the final head, including `npm test -w @atlas/storybook-vue`. In the PR body, record each result, the tested head SHA, and the owner decisions from T001. Do not merge without explicit owner authorisation and all gates (G-5).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 is a hard gate before any other task. T002–T005 can then run in parallel.
- **Foundational (Phase 2)**: Depends on Phase 1. Blocks every user story. Ends with a green CI run (T023).
- **US1 (Phase 3)** and **US2 (Phase 4)**: Both depend only on Phase 2, and can run in parallel. They touch different files, except that both add exports to `BUSY/index.ts`.
- **US3 (Phase 5)**: Depends on US2 (T034), since `soft` is defined as "not `hard`" and both live in `BUSY/useDisabledControl.ts`. The tests need a busy scope, which exists from Phase 2. US1 is not required.
- **US4 (Phase 6)**: Depends on Phase 2 only. It edits `BUSY/useBusyScope.ts`, so run it after US1 (T026), or coordinate with it.
- **US5 (Phase 7)**: Depends on US2 and US3. The Form tests also benefit from US4 but do not need it.
- **US6 (Phase 8)**: Depends on US1–US3, plus T002 and T005.
- **Polish (Phase 9)**: Depends on every story being delivered.

### Story completion order

```text
Setup ─▶ Foundational ─┬─▶ US1 ─▶ US4
                       └─▶ US2 ─▶ US3 ─┬─▶ US5
                                       └─▶ US6 (also needs US1)
                                                  ─▶ Polish
```

### Within each user story

- Write or move tests first, and confirm in CI that they fail where the code does not meet the contract.
- Types → context → composable → component → callers.
- Each story ends with a CI confirmation task.

### Parallel Opportunities

- Phase 1: T003, T004 and T005 after T001 (T002 may need the owner or a hosted run).
- Phase 2: T006 and T016 at once. T012, T013 and T014 after T011. T018, T021 and T022 together.
- US1: T024, T025 and T028 together.
- US2: T030, T031 and T032 together.
- US3: T038, T039 and T040, all in one test file, written by one person in one pass.
- US4: T043, T044 and T045 together.
- US5: T048–T054, all in separate files. T057 follows T054 because it adds cases to the T054 files.
- Across stories: US1 and US2 can be worked on at the same time once Phase 2 is green.

---

## Parallel Example: User Story 2

```bash
Task: "T030 disabled scope tests in packages/libs/atlas-vue/src/tests/components/Busy/disabledScope.test.ts"
Task: "T031 hard-state DOM tests in packages/libs/atlas-vue/src/tests/components/Busy/useDisabledControl.hard.dom.test.ts"
Task: "T032 DisabledScopeContext type in packages/libs/atlas-vue/src/types/busy.ts"
```

## Parallel Example: User Story 5

```bash
Task: "T049 Button soft-blocked test in packages/libs/atlas-vue/src/tests/components/Buttons/Button.busy.dom.test.ts"
Task: "T051 field family soft-blocked tests in packages/libs/atlas-vue/src/tests/components/{Input,Select,Switch,Checkbox}/"
Task: "T053 Tabs and Disclosure soft-blocked tests"
Task: "T054 overlay trigger soft-blocked tests"
```

---

## Implementation Strategy

### MVP first (User Story 1 only)

1. Phase 1, including the owner gate T001.
2. Phase 2: the move, with green CI.
3. Phase 3 (US1): the busy scope with its public reader and DOM state.
4. **Stop and validate**: AC-140-1 in hosted CI.

The MVP still ships the Phase 2 breaking rename (`useBusy` → `useBusyScope`). Do not publish it without the US1 class rename documented, or simply deliver US1 and US2 together as the first release.

### Incremental delivery

1. Setup + Foundational → no behaviour change, CI green.
2. US1 → AC-140-1.
3. US2 → AC-140-3, plus AC-140-5 (`disabled: false`).
4. US3 → AC-140-4, plus AC-140-5 (`ignoreBusy`).
5. US4 → AC-140-2.
6. US5 → Risks mitigation and Form.
7. US6 → AC-140-6.
8. Polish → docs, size caps, full quickstart run, PR body with head SHA.

All of this can ship as one PR. The spec requires the docs to be updated in the same PR.

---

## Notes

- `spec.md` is a read-only symlink to the approved spec. Never edit it. Record decisions in plan.md (T001).
- [P] tasks touch different files and do not depend on unfinished tasks.
- Every "confirm in CI" step runs on GitHub-hosted Actions only. No fallback to agent compute or the shared GKE cluster.
- Keep `useDisabledControl` the only place where busy and disabled rules live. Families must not add their own busy logic.
