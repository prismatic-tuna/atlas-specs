---
description: "Task list for SPEC-143 atlas-vue text inputs"
---

# Tasks: atlas-vue text inputs

**Input**: Design documents from `.specify/features/143-atlas-vue-text-inputs/`

**Prerequisites**: plan.md, spec.md (approved, read-only symlink), research.md, data-model.md, contracts/input-components.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-143-1 to AC-143-4) are defined as component tests and accessibility checks.

**Organization**: The spec has Goals and Requirements but no numbered user stories. The stories below come from the spec's Goals and its Delivers list, one per component group, so each story ships a complete, testable component:

- **US1 (P1)**: One-line text in a field (`AtlasInput`) 🎯 MVP
- **US2 (P2)**: Multi-line text in a field (`AtlasInputTextarea`)
- **US3 (P3)**: Native date and time (`AtlasInputDate`, `AtlasInputTime`)

Every story covers R-143-1, R-143-2, R-143-4, R-143-5 and R-143-6 for its own components. US3 also covers R-143-3.

**Execution rule (constitution G-1, repository policy)**: builds, tests, lint and accessibility checks run **only on GitHub-hosted Actions runners**, in the PR's job with working directory `packages/libs/atlas-vue/`. Do not run them on local compute, a developer machine, the shared GKE cluster or the retired `atlas-sandbox` VM. A task that says "verify" means "check the hosted Actions result". No new dependencies, so the lockfile stays unchanged (G-7).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- All source paths are relative to the repository root. `INPUT/` stands for `packages/libs/atlas-vue/src/components/Input/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Clear the open points from research before any code is written

- [ ] T001 Get the spec owner to confirm the research R1 reading of R-143-6: `update:modelValue` is the only declared emit, and native events are not declared. Record the answer under R1 in `.specify/features/143-atlas-vue-text-inputs/research.md`. If the owner rejects it, stop and re-plan. Do not edit `spec.md`.
- [ ] T002 [P] Find the accessibility-check helper that existing `atlas-vue` component tests already use under `packages/libs/atlas-vue/src/components/` (research R8), and note its import path for T020. If there is none, stop and raise a dependency question. Do not add a package or change the lockfile (G-7).
- [ ] T003 [P] Confirm the published import paths for `AtlasPrimitive` (`@atlas-vue/primitive`), `useControllable` (`@atlas-vue/composables`), `useFieldControl` (Field family entry) and `useDisabledControl` (Busy family entry) in `packages/libs/atlas-vue/src/components/`. Also note each one's input and return shape. Only these published entries may be imported (`domain-imports` lint, G-6).
- [ ] T004 Create the family folder `packages/libs/atlas-vue/src/components/Input/` with an empty `tests/` subfolder, following the spec's Design tree. Do not create `variants.ts` or `messages.ts` (research R4).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared types, stylesheet and root export that every component uses

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Create `packages/libs/atlas-vue/src/components/Input/index.ts` with two exported interfaces. `AtlasInputBaseProps` declares `data-model.md` `BaseInputProps.id`, `BaseInputProps.disabled`, `BaseInputProps.invalid`, `BaseInputProps.required` and `BaseInputProps.aria-describedby` (written as the camelCase prop `ariaDescribedby` so the `aria-describedby` attribute binds to it). `AtlasInputValueProps` declares `data-model.md` `ValueProps.modelValue` and `ValueProps.defaultValue`. Parts import these with `import type` only. Part exports are added by each story.
- [ ] T006 [P] Create `packages/libs/atlas-vue/src/components/Input/input.css` with `.atlas-input` inside `@layer components`, using Tailwind CSS 4. Add state styling only through `[data-invalid]`, `[aria-disabled="true"]` and `:disabled`, and style the field box only, not the native picker (contracts/input-components.md, Styling). Wire it the same way other families load their `<family>.css`.
- [ ] T007 Add `export * from './components/Input'` (or whatever pattern sibling families use) to the `atlas-vue` package root entry (the file named by the Vite library entry / `package.json` `exports` in `packages/libs/atlas-vue/`). Consumers import from the root entry only (contracts/input-components.md, Exports).

**Checkpoint**: Foundation ready. US1, US2 and US3 touch different `.vue` and test files and can start in parallel. Only their `index.ts` export lines must be added one at a time.

---

## Phase 3: User Story 1 - One-line text in a field (Priority: P1) 🎯 MVP

**Goal**: `AtlasInput` renders a native `<input>` with Atlas styling. It works controlled (`v-model`) or uncontrolled (`defaultValue`), takes its id, description, invalid and required state from the surrounding field, follows busy and hard-disabled state, and passes native attributes and listeners through.

**Independent Test**: The quickstart scenarios 1, 3, 4, 5 and 8, run against `AtlasInput` only, pass in `INPUT/tests/Input.test.ts` on the hosted Actions job.

### Tests for User Story 1 ⚠️

> Write these first and confirm on hosted Actions that they FAIL before implementing.

- [ ] T008 [P] [US1] Write value and fall-through tests in `packages/libs/atlas-vue/src/components/Input/tests/Input.test.ts`:
  - `v-model` both ways (quickstart 1).
  - `defaultValue` seeds the element, a later prop change is ignored, and `form.reset()` restores the seed (AC-143-1, research R2).
  - `autocomplete`, `placeholder` and `@focus` land on the native `<input>`.
  - The component declares only the `update:modelValue` emit and has no named slots (quickstart 8, R-143-6).
- [ ] T009 [US1] In the same file, `packages/libs/atlas-vue/src/components/Input/tests/Input.test.ts`, add field and state tests:
  - Inside `AtlasField` the input gets the field's `id` and `aria-describedby`, and an invalid state renders `aria-invalid="true"` and `data-invalid` (quickstart 3, AC-143-2, R-143-4).
  - When busy, focus stays, typing and paste do not change the value, and `new FormData(form)` still contains it (quickstart 4, AC-143-3).
  - When hard-disabled, the element has `disabled` and is absent from `FormData` (quickstart 5).
  - Outside a field, the input renders only its own props (G-3).

### Implementation for User Story 1

- [ ] T010 [US1] Implement `packages/libs/atlas-vue/src/components/Input/Input.vue` (`<script setup lang="ts">`, exported props type `AtlasInputProps` extending `AtlasInputBaseProps` and `AtlasInputValueProps`):
  - Render a single native `<input>` root through `AtlasPrimitive` with class `atlas-input`. Keep the default `inheritAttrs` and add no slots (research R7).
  - Pass `data-model.md` `BaseInputProps.*` unchanged to `useFieldControl`, and render `data-model.md` `ResolvedControlState.id`, `ResolvedControlState.describedBy`, `ResolvedControlState.invalid` and `ResolvedControlState.required` exactly as the data model's "Rendered as" column says. Do not merge anything locally (research R5).
  - Map `data-model.md` `ResolvedControlState.disabledMode` from `useDisabledControl` using the data model's `disabledMode` table. Busy must never set `disabled` (research R3).
  - Choose controlled or uncontrolled once at setup through `useControllable`, based on whether `ValueProps.modelValue` was passed. If uncontrolled, seed the element's default from `data-model.md` `ValueProps.defaultValue` once and don't bind `value` reactively afterwards (research R2).
  - Declare only `update:modelValue`, emitted with the element's string value on native `input` (research R1, contract Model).
- [ ] T011 [US1] Export `AtlasInput` and `AtlasInputProps` from `packages/libs/atlas-vue/src/components/Input/index.ts`.

**Checkpoint**: `AtlasInput` is complete and usable from the root entry. T008 and T009 pass on hosted Actions.

---

## Phase 4: User Story 2 - Multi-line text in a field (Priority: P2)

**Goal**: `AtlasInputTextarea` renders a native `<textarea>` with the same props, field wiring, value modes, busy/disabled behaviour and fall-through as `AtlasInput`.

**Independent Test**: Quickstart scenario 2, plus scenarios 3, 4, 5 and 8 run against `AtlasInputTextarea`, pass in `INPUT/tests/InputTextarea.test.ts` on hosted Actions.

### Tests for User Story 2 ⚠️

- [ ] T012 [P] [US2] Write tests in `packages/libs/atlas-vue/src/components/Input/tests/InputTextarea.test.ts`:
  - `default-value="x"` shows `x`, a prop change to `"y"` is ignored, user edits are kept, and `form.reset()` restores `x` (quickstart 2, AC-143-1).
  - `v-model` both ways.
  - Field `id`, `aria-describedby` and invalid state (AC-143-2, R-143-4).
  - Busy keeps focus and stays in `FormData` while ignoring typing and paste (AC-143-3). Hard disabled sets `disabled`.
  - `rows`, `placeholder` and `@focus` fall through. Only `update:modelValue` is declared, and there are no named slots (R-143-6).

### Implementation for User Story 2

- [ ] T013 [P] [US2] Implement `packages/libs/atlas-vue/src/components/Input/InputTextarea.vue` (exported `AtlasInputTextareaProps` extending `AtlasInputBaseProps` and `AtlasInputValueProps`) with the same rules as T010, citing the same fields: `data-model.md` `BaseInputProps.*`, `ValueProps.modelValue`, `ValueProps.defaultValue`, `ResolvedControlState.*` and `ResolvedControlState.disabledMode`. The root is a single native `<textarea>` through `AtlasPrimitive` with class `atlas-input`. The uncontrolled seed goes into the textarea's default content / `defaultValue`, not a reactive `value` (research R2).
- [ ] T014 [US2] Export `AtlasInputTextarea` and `AtlasInputTextareaProps` from `packages/libs/atlas-vue/src/components/Input/index.ts`. This edits the same file as T011 and T019, so do not run it alongside them.

**Checkpoint**: `AtlasInputTextarea` works on its own. T012 passes on hosted Actions.

---

## Phase 5: User Story 3 - Native date and time (Priority: P3)

**Goal**: `AtlasInputDate` and `AtlasInputTime` render native `type="date"` and `type="time"` inputs. They have the shared props plus `name`, `min`, `max` and `step`, and their values are native ISO strings (D-143-1, D-143-2).

**Independent Test**: Quickstart scenarios 6 and 7, plus field, busy/disabled and fall-through checks for both parts, pass in `INPUT/tests/InputDate.test.ts` and `INPUT/tests/InputTime.test.ts` on hosted Actions.

### Tests for User Story 3 ⚠️

- [ ] T015 [P] [US3] Write tests in `packages/libs/atlas-vue/src/components/Input/tests/InputDate.test.ts`:
  - `type="date"`. `min`, `max`, `step` and `name` are rendered when set.
  - `v-model` set to `"2026-03-04"` stays that exact string, and an empty value is `""` (quickstart 6).
  - `defaultValue` is read once.
  - Field merge and invalid state, busy (stays in `FormData`), hard disabled, and fall-through.
- [ ] T016 [P] [US3] Write tests in `packages/libs/atlas-vue/src/components/Input/tests/InputTime.test.ts`:
  - `type="time"` with `step="60"`, and a model value of `"09:30"` stays a string (quickstart 7).
  - `HH:MM:SS` is accepted when `step` < 60.
  - `min`, `max` and `name` are rendered.
  - `defaultValue` is read once.
  - Field merge and invalid state, busy, hard disabled, and fall-through.

### Implementation for User Story 3

- [ ] T017 [P] [US3] Implement `packages/libs/atlas-vue/src/components/Input/InputDate.vue` with the same base rules as T010 (`data-model.md` `BaseInputProps.*`, `ValueProps.modelValue`, `ValueProps.defaultValue`, `ResolvedControlState.*`, `ResolvedControlState.disabledMode`). Fix the native `type="date"`. Add typed props `data-model.md` `DateTimeProps.name`, `DateTimeProps.min`, `DateTimeProps.max` and `DateTimeProps.step` in the exported `AtlasInputDateProps`, and render each one only when it is set. Pass string values through unparsed, with no `Date` conversion (D-143-2).
- [ ] T018 [P] [US3] Implement `packages/libs/atlas-vue/src/components/Input/InputTime.vue` the same way as T017, with a fixed native `type="time"` and an exported `AtlasInputTimeProps`, citing `data-model.md` `DateTimeProps.name`, `DateTimeProps.min`, `DateTimeProps.max` and `DateTimeProps.step` plus the same base, value and resolved fields as T017.
- [ ] T019 [US3] Export `AtlasInputDate`, `AtlasInputDateProps`, `AtlasInputTime` and `AtlasInputTimeProps` from `packages/libs/atlas-vue/src/components/Input/index.ts`. This edits the same file as T011 and T014, so do not run it alongside them.

**Checkpoint**: All four components are exported and independently tested.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility acceptance, lint and final validation across all parts

- [ ] T020 Write the AC-143-4 accessibility test in `packages/libs/atlas-vue/src/components/Input/tests/a11y.test.ts`, using the helper found in T002. For each of the four parts, inside and outside `AtlasField`, check the default, invalid, required, disabled and busy states (busy checks that `aria-disabled="true"` with `readonly` is valid). Expect no violations (quickstart 9, research R8).
- [ ] T021 [P] Review `packages/libs/atlas-vue/src/components/Input/` against the family rules:
  - `Atlas<Family><Part>` names.
  - State is shown through `data-*` and ARIA attributes only.
  - Text-like `type` values pass through on `AtlasInput` (contract Exports).
  - No `useLocale` and no `AtlasMessages` keys (the components render no text).
  - Imports come only from published entries (`domain-imports`).
  - No custom date picker or mask, no choice controls, no validation (spec Out of scope).
- [ ] T022 Push the branch and check the hosted Actions PR job in `packages/libs/atlas-vue/` (`npm ci`, `npm run test`, plus the package's existing lint job including `domain-imports`). Every quickstart scenario (1 to 9) must be green, and the lockfile must be unchanged. If hosted Actions is unavailable, queue or escalate. Do not fall back to local compute, a VM or the shared GKE cluster. Merging needs explicit owner authorization and all existing gates. This task grants neither.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: starts immediately. T001 (R1 confirmation) blocks every `.vue` task (T010, T013, T017, T018). T002 blocks T020. T003 blocks Phase 2.
- **Foundational (Phase 2)**: depends on T003 and T004. T005 blocks all stories. T006 and T007 can run alongside T005 once the folder exists (T007 resolves fully after the first part is exported).
- **User Stories (Phases 3–5)**: each depends only on Phase 2. They do not depend on each other.
- **Polish (Phase 6)**: T020 and T021 depend on whichever stories are in scope. T022 runs last.

### User Story Dependencies

- **US1 (P1)**: depends only on Phase 2.
- **US2 (P2)**: depends only on Phase 2. It reuses US1's rules as documentation, not as code.
- **US3 (P3)**: depends only on Phase 2.
- **Shared file**: T011, T014 and T019 all edit `INPUT/index.ts` and must be applied one at a time.

### Within Each User Story

- Tests are written first and must FAIL on hosted Actions before implementation.
- The component (`.vue`) comes before its `index.ts` export.
- A story is complete when its checkpoint is green on hosted Actions.

### Parallel Opportunities

- Setup: T002 and T003 in parallel.
- Foundational: T006 alongside T005.
- After Phase 2, US1, US2 and US3 can be built in parallel because they use separate `.vue` and test files.
- Within US3, T015 and T016 can run in parallel, and so can T017 and T018.
- Polish: T021 can run alongside T020.

---

## Parallel Example: User Story 3

```bash
# Tests together:
Task: "Write date tests in packages/libs/atlas-vue/src/components/Input/tests/InputDate.test.ts"
Task: "Write time tests in packages/libs/atlas-vue/src/components/Input/tests/InputTime.test.ts"

# Then components together:
Task: "Implement packages/libs/atlas-vue/src/components/Input/InputDate.vue"
Task: "Implement packages/libs/atlas-vue/src/components/Input/InputTime.vue"

# Then, one at a time:
Task: "Export date/time parts from packages/libs/atlas-vue/src/components/Input/index.ts"
```

## Parallel Example: Across stories (after Phase 2)

```bash
Task: "US1: Input.test.ts → Input.vue"
Task: "US2: InputTextarea.test.ts → InputTextarea.vue"
Task: "US3: InputDate/InputTime tests → InputDate.vue, InputTime.vue"
# index.ts export edits (T011, T014, T019) applied one at a time afterwards
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (with R1 confirmed) → Phase 2.
2. Phase 3: `AtlasInput`.
3. **STOP and VALIDATE** on hosted Actions: T008 and T009 green, lint green.
4. Optionally add T020 limited to `AtlasInput` to check AC-143-4 early.

### Incremental Delivery

1. Setup + Foundational → family folder, shared types, stylesheet, root export.
2. US1 → `AtlasInput` (MVP).
3. US2 → `AtlasInputTextarea`.
4. US3 → `AtlasInputDate`, `AtlasInputTime`. This finishes the spec's Delivers list.
5. Polish → full AC-143-4 matrix and the final hosted-Actions run.

Each increment ships through normal PR review. A merged PR is not approval to deploy (G-5).

---

## Notes

- `spec.md` is a read-only symlink to the approved spec. Never edit it, and raise spec questions (for example R1) with the spec owner.
- Field constraints are defined only in `data-model.md`. Tasks cite `Entity.field` instead of restating them.
- [P] means a different file with no incomplete dependency. [USn] maps a task to its story.
