# Research: atlas-vue text inputs

The technical context comes from the spec's Stack field and Design section. The
Technical Context in [plan.md](plan.md) has no open NEEDS CLARIFICATION items.
The points below are places where the spec's wording leaves a decision to the
plan. R1 should be confirmed by the spec owner.

## R1: v-model under "declare no emits" (R-143-2 vs R-143-6)

- **Decision**: Declare exactly one model, `modelValue` / `update:modelValue`
  (through `defineModel` or an equivalent declaration), and no other emits. Read
  "no emits" in R-143-6 as "no custom events": the `v-model` update is the one
  required exception, and native events (`input`, `change`, `focus`, `blur`, …)
  are not redeclared, so they pass through to the element.
- **Rationale**: A component can't support `v-model` without `update:modelValue`
  (R-143-2). If native events were declared as emits, they would stop
  falling through, which would break R-143-6.
- **Alternatives considered**: (a) Call an undeclared `update:modelValue` emit
  through `$attrs`. That is fragile, untyped and still an emit in practice.
  Rejected. (b) Drop `v-model`. That contradicts R-143-2 and the Usage section.
  Rejected.
- **Open point for the spec owner**: please confirm this reading. The spec is
  read-only from this plan.

## R2: Uncontrolled value ownership and "read once"

- **Decision**: When no `v-model` is bound, read `defaultValue` once at setup and
  use it to seed the element's own default (the `value` attribute for `input`,
  the text content / `defaultValue` for `textarea`). After that, don't bind
  `value` reactively. Later changes to the `defaultValue` prop are ignored.
  Controlled mode is decided by whether `modelValue` was passed, not by whether
  its value is `undefined`, using `useControllable`'s published contract.
- **Rationale**: R-143-2 says the element owns the value. Seeding the element's
  default rather than its live value also makes native `form.reset()` restore the
  initial value.
- **Alternatives considered**: Keep internal reactive state from
  `useControllable` and bind `:value` to it. Then the component, not the element,
  owns the value, and `form.reset()` drifts from the state. Rejected for
  uncontrolled mode. `useControllable` is still used to choose the mode and drive
  the controlled path.

## R3: Busy (soft) vs hard disabled (R-143-5, AC-143-3)

- **Decision**: Take the state from `useDisabledControl`. If it is hard disabled,
  set native `disabled`. If it is busy (soft disabled), set `readonly` and
  `aria-disabled="true"`, keep the element focusable, and don't set `disabled`.
  Any `data-*` state attributes come from what `useDisabledControl` provides.
- **Rationale**: Native `disabled` removes the element from tab order and from
  `FormData`, which breaks AC-143-3. `readonly` blocks typing, paste and drop
  natively on `input` and `textarea` (including date and time), keeps focus and
  keeps the value submitted.
- **Alternatives considered**: Cancel `beforeinput`, `paste` and `keydown` events.
  That takes more code, misses IME and drag-drop edge cases, and duplicates
  behaviour the browser already has. Rejected as the main mechanism. It can be
  added later if tests find a gap.

## R4: Family files: no `variants.ts`, no `messages.ts`

- **Decision**: Keep the family to `index.ts`, the four `.vue` parts, `input.css`
  and `tests/`, matching the spec's Design tree.
- **Rationale**: The family rules ask for those files only "when needed". The
  inputs have no visual variants (state styling uses `data-*` and ARIA selectors
  in `input.css`) and render no text, so there are no `AtlasMessages` keys.
- **Alternatives considered**: A cva size or variant map was rejected because the
  spec doesn't ask for it.

## R5: Field merge precedence (R-143-1, AC-143-2)

- **Decision**: Pass the input's own `id`, `disabled`, `invalid`, `required` and
  `aria-describedby` to `useFieldControl` without changes, and render what it
  returns. This family doesn't decide precedence or how `aria-describedby` is
  joined.
- **Rationale**: G-6. The Field family owns the merge contract, so defining it
  here too would give the contract a second owner.
- **Alternatives considered**: Merge locally (for example, a local `id` wins and
  `describedby` values are joined). Rejected because it would duplicate the
  Field family's rules.

## R6: Date and time props and value format (R-143-3, D-143-1, D-143-2)

- **Decision**: `AtlasInputDate` and `AtlasInputTime` add `name`, `min`, `max`
  and `step` as typed props. Values and bounds are strings in native ISO form
  (`YYYY-MM-DD`, `HH:MM`, and `HH:MM:SS` when `step` < 60). An empty value is
  `""`. Both also support `v-model` and `defaultValue`, following the Goals
  ("same props") and the Usage example.
- **Rationale**: These match the native `value` / `min` / `max`. Any parsing
  belongs to the app's validator (D-143-2).
- **Alternatives considered**: `Date` or number models. Rejected by D-143-2.

## R7: Rendering root and attribute fallthrough (R-143-6)

- **Decision**: Each component renders a single root, the native element, through
  `AtlasPrimitive` as the family rules require. It keeps default
  `inheritAttrs` so unknown attributes and native listeners (`autocomplete`,
  `rows`, `placeholder`, `onInput`, …) land on the element. There are no slots.
- **Rationale**: With one native root, fallthrough works without extra code, and
  the browser's keyboard, autofill, spell-check and mobile-keyboard behaviour is
  preserved, as the spec's Context section intends.
- **Alternatives considered**: A wrapper `div` with `inheritAttrs: false` and
  manual `v-bind="$attrs"`. Rejected: it adds a node and breaks
  `class`/`style` expectations.

## R8: Accessibility checks (AC-143-4)

- **Decision**: Use the accessibility-check helper `atlas-vue` already uses in
  its component tests, covering the default, invalid, required and disabled
  states (and busy, to check that `aria-disabled` is valid).
- **Rationale**: The Stack lists no new accessibility dependency, and G-7 means
  adding one would need a reviewed lockfile change.
- **Alternatives considered**: Adding a new accessibility library. That is out of
  scope for this plan. If the package has no such helper, raise it as a
  dependency question before implementation instead of adding one quietly.
