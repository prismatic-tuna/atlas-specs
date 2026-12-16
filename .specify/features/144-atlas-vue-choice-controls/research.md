# Phase 0 Research: atlas-vue choice controls

The spec's Stack field and Design section fix the technologies. No new
dependencies are introduced. The items below resolve the behavioural questions
the requirements leave open. Each one records the decision, why it was made, and
the alternatives that were considered. No NEEDS CLARIFICATION items remain.

---

## R-1 Hard vs soft disabled, and restore-on-block (R-144-1, R-144-2)

- **Decision**: _Hard_ disabled (from the `disabled` prop, the surrounding field,
  a group root, or a native disabled `fieldset`) sets the native `disabled`
  attribute. _Soft_ disabled (busy, from `useDisabledControl`) keeps the element
  enabled and focusable, sets `aria-disabled="true"` and `data-disabled`, and
  blocks model updates. In the `change` handler, a blocked control does not emit.
  Instead it calls `restoreNativeChecked(el, modelChecked)` (checkbox, switch,
  radio) or `restoreNativeValue(el, modelValue)` (select). For radios, the
  restore targets the item that holds the model value, and the newly checked item
  is cleared again.
- **Rationale**: By the time `change` fires, the browser has already flipped
  `checked` or `value`. Preventing default on `click` does not work for `select`
  and behaves inconsistently across checkbox and radio. Restoring after the event
  is one rule that works for all four controls, and the composables already exist
  for it.
- **Alternatives**: Preventing default on `click`/`keydown` (does not cover
  `select` or autofill). Using native `disabled` for busy (drops focus and
  removes the control from submission, which is wrong for a temporary busy state).

## R-2 Field merge order (R-144-1)

- **Decision**: Each control passes its own `id`, `disabled`, `invalid`,
  `required` and `aria-describedby` to `useFieldControl`. The control's own
  values combine with the field's as follows: `disabled`, `invalid` and
  `required` are OR-ed, and `aria-describedby` ids are concatenated and
  de-duplicated. Inside a group, items merge with the group root, and the group
  root merges with the field. The group root, not each item, owns the
  field-level `id`/`aria-describedby` for the `fieldset`.
- **Rationale**: A field can only tighten state, never loosen it. One merge point
  per level stops descriptions from being announced twice.
- **Alternatives**: Prop overrides field (would let a child silently re-enable a
  disabled field, which violates G-3).

## R-3 Indeterminate checkbox (R-144-3)

- **Decision**: The model `checked` type is `boolean | "indeterminate"`. When it
  is `"indeterminate"`, set the DOM property `el.indeterminate = true` in a
  post-flush watcher (it has no attribute form), keep `el.checked = false`,
  render `aria-checked="mixed"`, and set `data-state="indeterminate"`. Otherwise,
  omit `aria-checked` entirely and set `data-state="checked" | "unchecked"`. A
  user click on an indeterminate box moves it to `true`.
- **Rationale**: R-144-3 requires `aria-checked="mixed"`. Accessibility checkers
  flag `aria-checked` on a native checkbox when it conflicts with the native
  state, and `"mixed"` together with `indeterminate=true` is the consistent
  combination. Emitting `aria-checked` only for the mixed state avoids conflicts
  with the native checked state (AC-144-6).
- **Alternatives**: Always render `aria-checked` (risks checker failures and
  stale values after a native reset).

## R-4 Checkbox group membership and submission (R-144-4, AC-144-5)

- **Decision**: `AtlasCheckboxGroupRoot` provides a private context with `name`,
  merged disabled/required/invalid, the model `string[]`, and
  `toggle(value, checked)`. An `AtlasCheckbox` inside the group takes `name` from
  the group, derives `checked` from `model.includes(value)`, and calls `toggle`
  rather than its own `v-model:checked`. Submission is native: every checked
  input carries the group `name` and its `value`. Model order follows DOM order
  (from `useCollection`), not click order. `defaultChecked` and
  `"indeterminate"` are ignored inside a group.
- **Rationale**: Native submission gives `FormData.getAll(name)` for free.
  DOM-ordered values keep the model deterministic.
- **Alternatives**: A hidden input that holds a joined value (breaks native
  reset and `FormData` semantics).

## R-5 Required checkbox group via the constraint API (R-144-5)

- **Decision**: Do not put native `required` on individual boxes, because it
  would require every box. When the group is required and the model is empty,
  call `setCustomValidity(t("checkbox.requiredMessage") or requiredMessage)` on
  the **first enabled** checkbox in DOM order (from `useCollection`). Clear it on
  all boxes otherwise. Recompute when the model, the collection, or disabled
  state changes. The fieldset gets `data-invalid` while it is invalid. The
  `requiredMessage` prop overrides the locale default.
- **Rationale**: `form.checkValidity()`/`reportValidity()` then block submission
  and focus the right box. The message is localised through `useLocale().t`.
- **Alternatives**: Custom validity on every box (`reportValidity` shows the
  message once anyway, but each box becomes `:invalid`, which is noisy for
  styling). Using a hidden required input (not focusable, and the browser cannot
  anchor its message to it).

## R-6 Switch semantics (R-144-6)

- **Decision**: Render `<input type="checkbox" role="switch">` with a boolean
  `checked` model, `value` (default `on`) and `name`. Never set `aria-checked`,
  because the native checked state conveys on/off. Expose
  `data-state="on" | "off"`.
- **Rationale**: `role="switch"` is permitted on a checkbox input, and assistive
  technology reads the native state.
- **Alternatives**: A `button` with `aria-pressed` or `role=switch` (loses form
  submission and reset, which contradicts D-144-1).

## R-7 Radio arrow-key movement (R-144-7, AC-144-4)

- **Decision**: `AtlasRadioGroupRoot` handles `keydown` for
  `ArrowDown`/`ArrowRight` (next) and `ArrowUp`/`ArrowLeft` (previous), with
  `ArrowRight`/`ArrowLeft` swapped when the computed direction is `rtl`. It calls
  `preventDefault`, then finds the next item in DOM order (from `useCollection`)
  that is neither hard nor soft disabled, wrapping at the ends. It focuses that
  item and selects it, updating the model and native `checked`. If the group
  itself is soft disabled, it moves focus but does not change the selection.
  `orientation` sets `data-orientation` only. The `fieldset` keeps its native
  `group` role, and no `aria-orientation` is set, because that attribute is not
  valid on `group`.
- **Rationale**: Native radio arrow behaviour would select soft-disabled items,
  because they are not natively disabled. jsdom also does not implement native
  radio arrow navigation, so a handled implementation is what makes AC-144-4
  testable and the behaviour consistent.
- **Alternatives**: Relying on native arrows (selects busy items, and cannot be
  tested in jsdom). Restricting arrows by orientation (deviates from native
  radio behaviour that users expect).

## R-8 Missing group context (G-3)

- **Decision**: `AtlasRadioGroupItem`, and the Label, Description and Message
  parts of both groups, throw an `Error` naming the component and its required
  root when they are used outside that root. `AtlasCheckbox` and
  `AtlasSelectOption`/`AtlasSelectGroup` work standalone, because the checkbox
  is a valid control on its own and options are plain native elements.
- **Rationale**: Fail closed (G-3). A radio without a group name would submit
  nothing and could not be navigated with the keyboard.
- **Alternatives**: Dev-only warnings (fail open in production).

## R-9 Accessibility checks in component tests (AC-144-6)

- **Decision**: Use the accessibility-check helper that the `atlas-vue` test
  setup already provides for existing families, and add no new dependency. Every
  documented state in [data-model.md](./data-model.md) (unchecked, checked,
  indeterminate, hard/soft disabled, invalid, required, grouped, with
  placeholder) gets a check. The check must fail when a control has no
  accessible name, which covers the spec's risk row. If the package has no such
  helper, implementation stops and raises the gap. It must not add a
  dependency, because the spec's Stack does not list one (G-7).
- **Rationale**: This keeps the Stack field authoritative and the lockfile
  unchanged.
- **Alternatives**: Adding an a11y engine as part of this feature (outside the
  approved Stack).

## R-10 Select placeholder, options and value sync (R-144-8)

- **Decision**: When `placeholder` is set, render
  `<option value="" disabled hidden>` first, and mark it selected while the
  model is `undefined` or `""`. Next, render `options` (`{ value, label,
disabled? }[]`), then the default slot (`AtlasSelectOption`/`AtlasSelectGroup`
  → `option`/`optgroup`). After mount and after every render that changes
  options, set `el.value` from the model in a post-flush hook. Slot-built
  options may mount after the `select`, so a value set earlier would be lost.
  `required` plus a placeholder fails native validation while nothing is
  chosen. The model type is `string`.
- **Rationale**: These are native semantics. Re-syncing after render keeps the
  DOM matched to the model (the same invariant as R-144-2).
- **Alternatives**: A visible placeholder option that is still selectable
  (would submit `""` as a real choice).

## R-11 Uncontrolled defaults and form reset

- **Decision**: `defaultChecked`/`defaultValue` are read once (through
  `useControllable`) and also reflected as the native default (`defaultChecked`
  DOM property, or `defaultSelected` on the matching option), so native form
  reset restores them. On the owning form's `reset` event, each control
  re-reads the native state after the browser applies the reset (next
  microtask) and emits it to the model, so the model and the DOM stay equal.
- **Rationale**: The spec's Context promises "reset with the form". The model
  must follow the DOM after a native reset.
- **Alternatives**: Ignoring reset (the model would drift from the DOM).
  Re-applying the props on reset (wrong for controlled usage, where the parent
  owns the state).
