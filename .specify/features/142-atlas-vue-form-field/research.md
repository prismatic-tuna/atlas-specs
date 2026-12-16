# Research: atlas-vue Form and Field (SPEC-142)

These findings come from reading the spec, the constitution and the current
`packages/libs/atlas-vue` sources. Nothing was fetched from the network and
nothing was built or run.

## R-1 Existing code: rework, not rewrite

- **Decision**: Rework the existing `Form/` and `Field/` folders in place. Keep
  `Form.vue`'s submit logic, which already meets R-142-2 and R-142-3, and
  keep `useDisabledControl`'s merging of hard and soft disabled state.
- **Rationale**: `Form.vue` already prevents navigation only when there is a
  handler. It builds `new FormData(form, submitter)`, tracks a returned
  promise-like with `isPromiseLike`, and refuses submission when `blocked` or
  `disabled`. Rewriting this would risk regressions in shipped consumers.
- **Alternatives considered**: A clean rewrite was rejected because it
  duplicates working, consumed logic.

## R-2 Busy and disabled scopes come from the Busy family

- **Decision**: `AtlasForm` calls `useBusyScope` and `provideDisabledScope`
  through the Busy family's public entry (`@atlas-vue/components/Busy` or
  the alias the `domain-imports` lint allows). The Form family does not
  define its own disabled scope.
- **Finding**: Today the Busy family's `index.ts` exports only `AtlasBusyScope`.
  `useBusyScope` lives in `src/composables/useBusy.ts`. **`provideDisabledScope`
  does not exist.** Form-level disabling is done by `provideForm({ disabled })`
  and read by `useDisabledControl` through `injectFormOptional()`.
- **Rationale**: The spec lists these exports under _Assumes_. G-6 says each
  contract has one owner, and G-8 limits this spec to one concern. Building the
  disabled scope here would give it two owners.
- **Consequence**: This is a precondition for the Form tasks. Field tasks do not
  depend on it. If the exports are missing when implementation starts,
  the Form work stops and the gap goes to the Busy family's owner. Work does not
  fall back silently (G-3).
- **Alternatives considered**: (a) Keep `provideForm` as the disabled scope.
  This was rejected because it contradicts the spec's _Assumes_ and keeps
  disabled-scope semantics tied to Form, so a non-form scope could not disable
  controls. (b) Add `provideDisabledScope` to Busy as part of this work. This was
  rejected because that work belongs to another family's spec.

## R-3 `useForm()` context shape

- **Decision**: `FormContext` becomes `{ busy, blocked, track, disabled }`. The
  three busy members are the same refs and function that the default slot
  receives. `disabled` is the form's own `disabled` prop as
  `Readonly<Ref<boolean>>`, defaulting to `false`. `useForm()` throws outside an
  `AtlasForm`, through `createContext`. An optional variant
  (`injectFormOptional`) stays internal for controls.
- **Rationale**: This is R-142-4. Throwing outside a form follows G-3 and
  matches `createContext`'s first tuple member.
- **Alternatives considered**: Returning `undefined` outside a form was
  rejected because a caller asking for a form must have one. Controls that
  work with or without a form use the internal optional injector.

## R-4 Where `useFieldControl` and `useForm` live

- **Decision**: Move the implementations to `Field/useFieldControl.ts` and
  `Form/useForm.ts`, and export them from each family's `index.ts` and from the
  root entry. Control families (Input, Textarea, Checkbox, Select, Switch and
  FileUpload) import `useFieldControl` from the Field family's public entry.
  `useDisabledControl` reads the disabled scope from Busy (R-2) and no longer
  imports a Form internal.
- **Lint check during implementation**: If `domain-imports` forbids one
  component family from importing another's public entry, keep a one-line
  re-export in `src/composables/index.ts`. Controls then import from
  `@atlas-vue/composables`, and the implementation stays in the family folder.
  The re-export is not a second implementation.
- **Rationale**: The spec's Design section places both files in their family
  folders. The package's "parts must not know another family's internals"
  rule allows use of a public entry.
- **Alternatives considered**: Leaving both files in `src/composables` was
  rejected because it contradicts the spec's file layout.

## R-5 Render-time registration of label, description and message (D-142-2, R-142-6)

- **Decision**: The field root holds a reactive registry:
  `{ label: boolean, description: boolean, message: boolean }`. Each part
  computes `hasText` from its own vnodes in its render function or template
  computed. It walks the default slot's vnodes, skips `Comment` nodes,
  recurses into `Fragment` and array children, and treats a text node
  as text when `trim() !== ""`. Element and component vnodes count as
  content. The part writes to the registry only when the value changes. It
  renders its `id` only when `hasText` is true. On unmount it clears its entry.
- **Rationale**: Today the message checks `textContent` in `onMounted` and
  `onUpdated`. That runs after the DOM commits, so there is one frame where
  `aria-describedby` and the DOM disagree, and a state flip forces a second
  render pass. The description and label do not check emptiness at all.
  Deciding at render time lets the control's computed `aria-describedby`
  update in the same flush. The write only happens on change, so the loop
  stops after one round.
- **Edge cases**:
  - **Component vnodes** whose output is empty, such as a child that renders
    nothing, are counted as content. A component's output cannot be known
    before it renders. This is documented in the contract.
  - **SSR**: SSR is not in the stack. Under SSR a part that renders after the
    control would not be in the control's first-pass `aria-describedby`.
    This is recorded as a known limitation; no work is planned.
- **Alternatives considered**: (a) `MutationObserver` on the part element. This
  was rejected because it is asynchronous, adds cost and needs a DOM. (b) App-supplied
  `v-if`. This was rejected because D-142-2 rules it out explicitly.

## R-6 Label specifics

- **Decision**: `AtlasFieldLabel` renders `label` by default, with `for` set to the
  field's effective control id. It registers `label` in the registry only while
  it renders text. Controls whose element cannot be targeted by `for` use the
  label id that `useFieldControl` returns as `labelId` for `aria-labelledby`.
  `labelId` is `undefined` while the label is empty. The existing double-click
  text-selection guard (`onMouseDown`) is kept.
- **Rationale**: This is R-142-6. Custom controls such as the Select trigger and
  Switch already read `labelId`.

## R-7 Control id precedence (R-142-5, R-142-7)

- **Decision**: The effective control id is the control's own `id` prop, then
  the root's `controlId`, then a generated `useAtlasId("field-control")`. When a
  control passes its own `id`, `useFieldControl` registers it with the root
  through `setControlId`. The label's `for` then follows the control. The root
  clears the override when the control unmounts.
- **Finding**: Today the code uses `field?.id.value ?? props.id`, so the field
  beats the control. That breaks R-142-7's "control's own props winning".
- **Rationale**: Under R-142-7 the control's own props win. Without the
  registration, a control's own `id` would silently break the label link.
- **Alternatives considered**: Ignoring the control's `id` inside a field was
  rejected because it violates R-142-7.

## R-8 Merge rules for disabled, invalid and required

- **Decision**: For each flag, the control's own prop, when not `undefined`,
  wins. Otherwise the field's value applies, then the nearest disabled scope
  (form or other), then `false`. `disabled: false` on a control therefore stays
  enabled inside a disabled form (AC-142-4). `aria-describedby` is the control's
  own value, then the description id, then the message id, joined with spaces,
  or `undefined` if all are empty. `aria-invalid` is `true` or absent, never
  `"false"`. `required` is native `required` on `input`, `textarea` and `select`,
  and `aria-required` otherwise. That mapping already lives in `useDisabledControl`.
- **Rationale**: These rules are R-142-7 and AC-142-4, and they keep the current
  native-versus-ARIA mapping.

## R-9 Accessibility checks for AC-142-5

- **Decision**: Add `axe-core` as an exact-pinned devDependency of `atlas-vue`
  and commit the lockfile (G-7). Write a small test helper that runs
  `axe.run(container)` on the mounted fixture. The `color-contrast` rule is
  disabled, because jsdom does not compute layout or colour. Contrast is left
  to Storybook's `@storybook/addon-a11y`. The checks cover valid, invalid,
  required and disabled fields.
- **Finding**: There is no axe tooling in `atlas-vue` today. The only
  accessibility tool in the repo is `@storybook/addon-a11y` in `apps/storybook-vue`.
- **Rationale**: AC-142-5 says "component tests with accessibility checks", which
  means Vitest. `axe-core` is the engine that the Storybook add-on uses.
- **Alternatives considered**: (a) `vitest-axe` or `jest-axe` wrappers. These were
  rejected because they add another dependency for one matcher. (b) Checking only
  in Storybook. This was rejected because the AC requires component tests.
- **Version**: Pin the latest `axe-core` release available when the PR is made.
  Choosing the exact version requires the registry, which was not consulted here.

## R-10 Test location

- **Decision**: Put tests in `packages/libs/atlas-vue/src/tests/components/Form/`
  and `.../Field/`.
- **Conflict**: The spec's Design tree shows `tests/` inside each family folder.
  The package repository policy says to put tests in `src/tests`, enforced by lint.
  Every existing family follows the package rule.
- **Rationale**: A layout that fails the lint gate cannot merge. **The owner must
  confirm** this deviation, or the lint rule must be widened. The spec is not
  edited.

## R-11 Rename `AtlasFormField` to `AtlasField`

- **Decision**: Rename `FormField.vue` to `Field.vue` (`AtlasField`) and
  `FormFieldProps` to `FieldProps`. Update all in-repo consumers in the same PR:
  `FormBuilder.ts`, `LoginView.vue`, the Storybook stories, and
  `docs/components/FormField.md` → `Field.md`. Export
  `AtlasFormField` as a `@deprecated` alias of `AtlasField` for one minor
  release.
- **Rationale**: R-142-8 and _Delivers_ name `AtlasField`. The alias keeps
  external consumers of the published package working, and it is not part of
  the spec's contract.
- **Alternatives considered**: A hard rename with no alias was rejected for the
  published package. If the owner prefers a clean break, drop the alias. That
  choice does not affect the spec.
- **Also**: `AtlasField` renders `AtlasFieldMessage` always, so its emptiness
  check applies (R-5). It renders `AtlasFieldLabel` and `AtlasFieldDescription`
  only when a prop or slot is given. Slot order is label, control, description,
  message.

## R-12 Styles, messages and variants

- **Decision**: Add `form.css` and `field.css`, each wrapped in
  `@layer components`. They use only theme CSS variables and `data-*` state
  selectors: `[data-invalid]`, `[data-disabled]`, `[data-busy]` and
  `[data-empty]` on the message. No `variants.ts` is needed because neither
  family has visual variants. No `messages.ts` is needed because Form's only
  default text, the busy announcement, already comes from
  `t("busy.loading", "Loading")` inside `useBusyScope`. `doneLabel` has no
  default, so nothing is announced unless the app sets it.
- **`AtlasFieldMessage` live region**: Keep `aria-live="polite"` on the
  message, which is always mounted inside `AtlasField`. A message that appears
  after an async check is then announced. This is not a spec requirement but
  is already shipped behaviour.
- **Rationale**: These follow the component-family rules in the spec's
  _Assumes_.
