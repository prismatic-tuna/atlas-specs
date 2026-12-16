---
description: "Task list for atlas-vue Disclosure (gap-closing work on the existing family)"
---

# Tasks: atlas-vue Disclosure

**Input**: Design documents from `.specify/features/146-atlas-vue-disclosure/`

**Prerequisites**: plan.md, spec.md (symlink to the approved spec, read-only), research.md, data-model.md, contracts/disclosure-component-api.md, quickstart.md

**Tests**: Required. Every acceptance criterion (AC-146-1…4) in the spec is a component test, so each story starts with its test tasks.

**Organization**: The spec defines requirements (R-146-1…4) and acceptance criteria rather than prioritised user stories. Each acceptance criterion becomes one story, in the spec's order:

| Story | Priority  | Delivers                                                                             | Spec IDs                                                        |
| ----- | --------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| US1   | P1 🎯 MVP | Trigger toggles content; closed content unmounted; no outside-click/Escape dismissal | AC-146-1, R-146-1, R-146-2, R-146-3 (unmount), D-146-1, D-146-2 |
| US2   | P2        | `forceMount` keeps content mounted with `hidden` while closed                        | AC-146-2, R-146-3 (`forceMount`)                                |
| US3   | P3        | `disabled` blocks toggling and marks every part                                      | AC-146-3, R-146-4                                               |
| US4   | P4        | Accessibility checks pass for open, closed and disabled                              | AC-146-4                                                        |

All source paths below are relative to `packages/libs/atlas-vue/` unless they start at the repository root (`docs/`, `package-lock.json`).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1–US4)
- Constraint citations use the form `data-model.md` `Entity.field`. data-model.md holds the canonical rule; tasks state only what they add or narrow.

## Execution rules (apply to every task)

- **Where checks run**: Run every lint, typecheck, build, test and size check on **GitHub-hosted Actions** only (G-1, root repository policy, research R9). This overrides the package repository policy line "CI is currently disabled; these local checks are the gate". Do not run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.
- **Owner gates**: plan.md "Owner confirmations requested before implementation" lists two decisions. They must be recorded before the gated tasks start:
  - **Gate A** (confirmation 1, research R3: move dismissal into Dropdown and HeaderProductMenu) gates T009–T013.
  - **Gate B** (confirmation 2, research R4: `forceMount` meaning flips, plus the Navbar CSS override) gates T016–T019.

  If a gate is refused, stop that story and report back. Do not choose an alternative design.

- **Constraints** (plan Technical Context):
  - Use `@atlas-vue/...` imports; no `../` (`domain-imports` lint).
  - Every public export has JSDoc.
  - No `any`.
  - No `messages.ts` or `variants.ts`.
  - Never raise a bundle-size cap.
- **Merge**: No task grants merge authority. Merging needs explicit owner authorisation and every review gate, including the CodeRabbit review of the final head (G-5).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test tooling needed by every story's tests

- [ ] T001 Add `jsdom` `27.4.0` and `axe-core` `4.14.1` as exact-pinned (no `^`/`~`) `devDependencies` in `packages/libs/atlas-vue/package.json`, and update only the `atlas-vue` dependency edges in the root `package-lock.json`. Both versions already resolve there, so no other version may change (research R5, G-7). The hosted `npm ci` in T025 proves the lockfile is consistent.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Family CSS file and public exports that every story builds on (research R7, R8)

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T002 [P] Create `src/components/Disclosure/disclosure.css` with a single `@layer components { … }` block. Move the existing `.atlas-disclosure-trigger` rules into it unchanged from `src/styles/atlas-vue.css`. Keep the class names `atlas-disclosure-root`, `atlas-disclosure-trigger` and `atlas-disclosure-content`. Style only those classes and `[data-state]`, `[data-disabled]` and `[data-force-mount]` (contract "CSS hooks").
- [ ] T003 Edit `src/styles/atlas-vue.css` (depends on T002):
  - Delete the moved `.atlas-disclosure-trigger` rules.
  - Delete the `.atlas-disclosure-content[data-state="closed"]:not([data-force-mount])` rule.
  - Import `src/components/Disclosure/disclosure.css` so the published `style.css` still contains the family rules (research R7). The import must keep `@layer components` order. Follow the existing `@import` conventions in that file.
- [ ] T004 [P] Update `src/components/Disclosure/index.ts`:
  - Re-export the `DisclosureRootProps` and `DisclosureContentProps` types, each with JSDoc. They also stay exported from `@atlas-vue/types`.
  - Keep the existing `injectDisclosureRootContext` export for compatibility.
  - Make sure all three parts carry JSDoc (contract "Exports", research R8).
  - `src/components/index.ts` already has `export * from "./Disclosure"`; leave it unchanged.

**Checkpoint**: The family CSS ships from its own file and the public exports match the contract. User story work can begin.

---

## Phase 3: User Story 1 - Toggle a disclosure (Priority: P1) 🎯 MVP

**Goal**: Activating the trigger shows or hides one section of page content. Closed content is unmounted. Only the trigger closes the disclosure (no outside-click or Escape dismissal). Dropdown and HeaderProductMenu keep their own dismissal.

**Independent Test**: In jsdom, mount the spec's usage example and click the trigger twice. `aria-expanded` and `data-state` go closed→open→closed, the content is added and then removed, and outside click or Escape does not close it (quickstart scenarios 1–4, 7, 8, 10).

### Tests for User Story 1 ⚠️

> Write these first. T005 must fail on the unmount and no-dismiss assertions before T006–T008. T009 and T010 pass today and must still pass after T012/T013 (regression guards).

- [ ] T005 [P] [US1] Create `src/tests/components/Disclosure/disclosure.toggle.test.ts`. Start the file with `// @vitest-environment jsdom`, mount with `createApp(...).mount(container)` (no `@vue/test-utils`) and dispatch real `click`/`keydown` events. Cover these cases:
  - **Scenario 1**: `aria-expanded` and `data-state` on all mounted parts, and the content present only while open.
  - **Scenario 2**: `v-model:open` emits `update:open`, and the DOM follows a parent write.
  - **Scenario 3**: a later `defaultOpen` change is ignored.
  - **Scenario 4**: a generated `contentId` matches `aria-controls`, and an explicit `contentId="x"` is used on both parts. `aria-controls` is still present while the content is unmounted.
  - **Scenario 7**: outside click and Escape leave it open (D-146-2).
  - **Scenario 8**: Trigger or Content rendered without a Root throws (G-3).
  - Root default slot props `{ open, close }`, with `close()` closing.
- [ ] T006 [P] [US1] Create `src/tests/components/Dropdowns/dropdownDismiss.test.ts` (jsdom, same mounting style as T005). Open `AtlasDropdown`, then check that an outside click closes it, and that reopening it and pressing Escape closes it (quickstart scenario 10).
- [ ] T007 [P] [US1] Create `src/tests/components/Headers/productMenuDismiss.test.ts` (jsdom, same mounting style as T005). Make the same outside-click and Escape assertions for `AtlasHeaderProductMenu`. Keep `src/tests/components/Headers/productMenuDefaultOpen.test.ts` passing.

### Implementation for User Story 1

- [ ] T008 [US1] Edit `src/components/Disclosure/DisclosureRoot.vue` (Gate A):
  - Remove the `useDismiss(...)` call and its import (G1, research R3). Only the trigger toggles state.
  - Keep `useControllable(model, props.defaultOpen)` and `contentId ?? useAtlasId("disclosure-content")` as they are. Satisfy:
    - `data-model.md` `DisclosureRoot.open`
    - `data-model.md` `DisclosureRoot.defaultOpen`
    - `data-model.md` `DisclosureRoot.contentId`
    - `data-model.md` `DisclosureRoot.as` / `DisclosureRoot.asChild`
  - Provide the context per:
    - `data-model.md` `DisclosureRootContext.open`
    - `data-model.md` `DisclosureRootContext.toggle`
    - `data-model.md` `DisclosureRootContext.close`
  - Expose `{ open, close }` as default slot props, and render the contract's Root attributes.
- [ ] T009 [US1] Edit `src/components/Disclosure/context.ts` and `src/components/Disclosure/DisclosureTrigger.vue` (depends on T008):
  - Search `src/components/` for any remaining reader of `triggerRef`/`contentRef` (including Dropdown, HeaderProductMenu and Navbar). If none remain, remove both from the context type and from the Trigger's binding, per `data-model.md` `DisclosureRootContext.triggerRef` / `DisclosureRootContext.contentRef`.
  - Keep `createContext("AtlasDisclosureRoot")` throwing outside a Root (G-3).
  - Keep the members `data-model.md` `DisclosureRootContext.disabled` and `data-model.md` `DisclosureRootContext.contentId`.
  - Trigger: no behavioural change. Keep the default `as` from `data-model.md` `DisclosureTrigger.as` / `DisclosureTrigger.asChild`. Keep `aria-controls` even while the content is unmounted.
- [ ] T010 [US1] Edit `src/components/Disclosure/DisclosureContent.vue` (depends on T009):
  - When `forceMount` is false, render only while open (`v-if`), giving the unmounted row of the data-model rendering table for `data-model.md` `DisclosureContent.forceMount` (G2, D-146-1).
  - Keep `id`, `class="atlas-disclosure-content"`, `data-state`, `data-disabled`, `inheritAttrs: false` and `data-model.md` `DisclosureContent.as` / `DisclosureContent.asChild`.
  - Drop the `contentRef` binding if T009 removed it.
  - Leave the `forceMount` branch as it is; US2 changes it.
- [ ] T011 [P] [US1] Edit `src/components/Dropdowns/Dropdown.vue` (Gate A, depends on T008):
  - Call `useDismiss` locally with the Dropdown's own trigger and content elements.
  - Close through the Root's `close` slot prop (`data-model.md` `DisclosureRootContext.close`) or the Dropdown's own `v-model:open`, so outside click and Escape still close it (research R3).
  - Then check that the Dropdown works with its content unmounted while closed. If it relies on closed content being in the DOM, stop and report to the owner rather than adding `forceMount`.
- [ ] T012 [P] [US1] Make the same change as T011 in `src/components/Headers/HeaderProductMenu.vue` (Gate A, depends on T008). Include the check that the menu tolerates unmounted closed content. `src/tests/components/Headers/duplicateIds.test.ts` and `productMenuDefaultOpen.test.ts` must keep passing.

**Checkpoint**: US1 is functional. T005–T007 pass on hosted Actions. Disclosure toggles only from its trigger, and Dropdown and the product menu still dismiss.

---

## Phase 4: User Story 2 - Keep content mounted with `forceMount` (Priority: P2)

**Goal**: With `forceMount`, content stays in the DOM while closed, with `hidden` and `data-force-mount`, so consumers can animate it (keying on `data-state`) or find it. Navbar's desktop navigation stays visible after the meaning flips.

**Independent Test**: In jsdom, render `forceMount` content closed and then open. It is always in the DOM with `data-force-mount=""`, and `hidden` is present only while closed (quickstart scenario 5). The Navbar check passes (scenario 11).

### Tests for User Story 2 ⚠️

- [ ] T013 [P] [US2] Create `src/tests/components/Disclosure/disclosure.forceMount.test.ts` (jsdom, same mounting style as T005). Assert the two `forceMount` rows of the data-model rendering table through a close→open→close cycle: presence, `hidden`, `data-force-mount` and `data-state`. Include a controlled (`v-model:open`) case.
- [ ] T014 [P] [US2] Create `src/tests/components/Navbar/navbarForceMount.test.ts` (jsdom):
  - With the mobile menu closed, the navigation element is mounted with `hidden` and `data-force-mount`. After the menu toggle, `hidden` is gone.
  - `axe.run(container)` reports zero violations in both states.
  - The `md`-and-up `display` override for `.atlas-navbar-navigation` exists in `src/styles/atlas-vue.css`. Read the file as text, in the style of the existing `src/tests/styles/*.test.ts`.
  - The existing SSR tests in `src/tests/components/Navbar/Navbar.test.ts` must keep passing.

### Implementation for User Story 2

- [ ] T015 [US2] Edit `src/components/Disclosure/DisclosureContent.vue` (Gate B, depends on T010). With `forceMount` true:
  - Always render.
  - Set `hidden` while `data-model.md` `DisclosureRoot.open` is false.
  - Always set `data-force-mount=""`.

  This implements the `forceMount` rows for `data-model.md` `DisclosureContent.forceMount` (G3). Remove the old suppression of `hidden`.

- [ ] T016 [P] [US2] Rewrite the `forceMount` JSDoc in `src/types/disclosure.ts` (Gate B) to match `data-model.md` `DisclosureContent.forceMount`. Add that consumers animate on `data-state` and must not rely on the content staying visible while closed (contract "CSS hooks").
- [ ] T017 [P] [US2] Add the Navbar override to `src/styles/atlas-vue.css` (Gate B; T003 has already edited this file). At the `md` breakpoint and up, give `.atlas-navbar-navigation` an explicit `display`, so it beats the UA `[hidden]{display:none}` rule. Below `md`, keep relying on `hidden` (research R4).
  - Touch `src/components/Navbar/Navbar.vue` only if the navigation's `AtlasDisclosureContent` lacks that class.
  - Report the research R4 "open risk" (rendered element with `hidden` present) in the PR body with the T014 result.

**Checkpoint**: US1 and US2 both work. The desktop navbar is unchanged for users.

---

## Phase 5: User Story 3 - Disabled disclosure (Priority: P3)

**Goal**: `disabled` blocks every toggle and sets `data-disabled` on every part. The trigger gets native `disabled`, or `aria-disabled="true"` when it is not a button.

**Independent Test**: In jsdom, render with `disabled` and click the trigger. The state is unchanged, no `update:open` is emitted, and `data-disabled` is on Root, Trigger and Content (quickstart scenario 6).

### Tests for User Story 3 ⚠️

- [ ] T018 [P] [US3] Create `src/tests/components/Disclosure/disclosure.disabled.test.ts` (jsdom, same mounting style as T005). Cover:
  - A click on a disabled trigger changes nothing, in both uncontrolled and `v-model:open` modes (no `update:open` emitted).
  - A Root slot or context `toggle()` call is also blocked.
  - `data-disabled=""` is on Root, on Trigger, and on Content when mounted (use `defaultOpen` and `forceMount` to mount it).
  - The trigger has native `disabled`. With a non-button `as`, it has `aria-disabled="true"` and the click is still blocked.

### Implementation for User Story 3

- [ ] T019 [US3] Check `src/components/Disclosure/DisclosureRoot.vue`, `DisclosureTrigger.vue` and `DisclosureContent.vue` against T018 (depends on T010, T015). They must satisfy:
  - `data-model.md` `DisclosureRoot.disabled`
  - `data-model.md` `DisclosureRootContext.disabled`
  - `data-model.md` `DisclosureRootContext.toggle`

  Keep `useDisabledControl(ctx.disabled, { as })` on the trigger (research R2). No change is expected; fix only what T018 shows failing, and do not hand-write `disabled` attributes.

**Checkpoint**: US1–US3 work independently.

---

## Phase 6: User Story 4 - Accessibility checks (Priority: P4)

**Goal**: axe-core finds no violations in the open, closed and disabled states.

**Independent Test**: `disclosure.a11y.test.ts` passes on hosted Actions (quickstart scenario 9).

### Tests for User Story 4 ⚠️

- [ ] T020 [US4] Create `src/tests/components/Disclosure/disclosure.a11y.test.ts` (jsdom, depends on T010, T015, T019). Run `axe.run(container)` with the default rules for these states:
  - open
  - closed, where `aria-controls` points at an unmounted id (research R5)
  - disabled
  - `forceMount` closed

  Assert zero violations in each.

### Implementation for User Story 4

- [ ] T021 [US4] If T020 reports a violation, fix it in the part that owns the attribute: `src/components/Disclosure/DisclosureRoot.vue`, `DisclosureTrigger.vue` or `DisclosureContent.vue`. Never disable or filter an axe rule to pass. If a fix would conflict with R-146-2 (`aria-controls` must stay), stop and report to the owner.

**Checkpoint**: All four acceptance criteria are covered by passing component tests.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Docs, review and hosted validation across all stories

- [ ] T022 [P] Update `docs/components/Disclosure.md` (quickstart scenario 13):
  - The API and CSS sections match `contracts/disclosure-component-api.md`, including the new `forceMount` meaning and the absence of dismissal.
  - Point menus and floating content to their own families (spec "Risks").
  - Add a change-history entry listing the contract's three breaking changes.
- [ ] T023 [P] Read through the changed files and fix any problems found: `src/components/Disclosure/*`, `Dropdowns/Dropdown.vue`, `Headers/HeaderProductMenu.vue`, `src/types/disclosure.ts`, `src/styles/atlas-vue.css` and the new tests. Check for:
  - JSDoc on every public export
  - no `any`
  - only `@atlas-vue/...` imports, no `../`
  - no user-visible text
  - no leftover `useDismiss` import in Root
- [ ] T024 Map each scenario (1–13) in `.specify/features/146-atlas-vue-disclosure/quickstart.md` to the test or doc that covers it. Add any missing assertion to the matching test file from T005–T020.
- [ ] T025 On **GitHub-hosted Actions**, run every command in the quickstart.md "Commands" block against the final PR head, including:
  - `npm ci`
  - the builder and flags `bundleSize` tests
  - `lint:package`, which confirms `disclosure.css` ships in `style.css`
  - `npm test -w @atlas/storybook-vue`

  Record each result and the tested head SHA in the PR body. If a size cap is exceeded, report the exact bytes to the owner and never raise the cap. If hosted Actions is unavailable, queue or escalate; do not run locally.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup. T003 depends on T002. Blocks all stories.
- **US1 (Phase 3)**: Depends on Foundational and Gate A.
- **US2 (Phase 4)**: Depends on Foundational and Gate B. T015 edits the same file as T010, so it runs after US1's Content change.
- **US3 (Phase 5)**: Depends on Foundational. T018 can be written anytime after Phase 2. T019 runs after T010 and T015.
- **US4 (Phase 6)**: Depends on US1–US3 implementation (T010, T015, T019), because it checks their combined states.
- **Polish (Phase 7)**: Depends on all stories. T025 is last.

### User Story Dependencies

```text
Setup → Foundational ─┬─ US1 (P1, Gate A) ──┬─ US2 (P2, Gate B) ──┐
                      │                     │                     ├─ US3 impl (T019) ─ US4 (P4) ─ Polish
                      └─ US3 test (T018) ───┴─────────────────────┘
```

- US1 is independently testable on its own.
- US2 is independently testable through T013 and T014, but shares `DisclosureContent.vue` with US1.
- US3 is mostly a verification story: its code is already compliant (research R2).
- US4 is a cross-state check and needs the other three.

### Within Each User Story

- Tests are written first. New-behaviour tests (T005, T013) fail before implementation; regression guards (T006, T007, T014's SSR part) pass before and after.
- In US1, Root (T008) comes before context/Trigger (T009), then Content (T010), then the consumers (T011, T012).
- Each story is complete before the next priority starts.

## Parallel Opportunities

- Phase 2: T002 ∥ T004.
- US1: T005 ∥ T006 ∥ T007 (tests); then T011 ∥ T012 after T008.
- US2: T013 ∥ T014 (tests); T016 ∥ T017 alongside T015.
- US3: T018 can be written in parallel with any US1/US2 work.
- Polish: T022 ∥ T023.

### Parallel Example: User Story 1

```text
Task: "Create disclosure.toggle.test.ts in src/tests/components/Disclosure/"           (T005)
Task: "Create dropdownDismiss.test.ts in src/tests/components/Dropdowns/"              (T006)
Task: "Create productMenuDismiss.test.ts in src/tests/components/Headers/"             (T007)
# after T008:
Task: "Move dismissal into src/components/Dropdowns/Dropdown.vue"                      (T011)
Task: "Move dismissal into src/components/Headers/HeaderProductMenu.vue"               (T012)
```

### Parallel Example: User Story 2

```text
Task: "Create disclosure.forceMount.test.ts in src/tests/components/Disclosure/"       (T013)
Task: "Create navbarForceMount.test.ts in src/tests/components/Navbar/"                (T014)
# with T015:
Task: "Rewrite forceMount JSDoc in src/types/disclosure.ts"                            (T016)
Task: "Add md+ .atlas-navbar-navigation display override in src/styles/atlas-vue.css" (T017)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Record Gate A.
2. Phase 1 (T001), then Phase 2 (T002–T004).
3. Phase 3 (T005–T012).
4. **Stop and validate** on hosted Actions: T005–T007 pass, plus the existing Headers and Navbar tests.

The MVP alone already changes behaviour: closed content is unmounted and Root no longer dismisses. Do not ship it without the T022 docs entry for those two breaking changes.

### Incremental Delivery

1. Add US1 and validate.
2. Add US2 (after Gate B) and validate Navbar visibility.
3. Add US3 and validate.
4. Add US4 and validate.
5. Finish with Polish (T022–T025).

All of this goes in a single PR for the one concern (G-8). Merge only with explicit owner authorisation and all review gates passing.

---

## Notes

- `spec.md` is a read-only symlink to the approved spec; never edit it.
- Tests go in `src/tests/components/…`, not in the spec's `Disclosure/tests/`: the Vitest `include` only collects `src/tests/**` (research R6).
- `disclosure.css` is the first family CSS file in the package, so it sets the pattern (research R7).
