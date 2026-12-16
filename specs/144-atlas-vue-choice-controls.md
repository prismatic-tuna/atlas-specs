# SPEC-144: atlas-vue choice controls: Checkbox, Switch, RadioGroup, Select

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable`, `useCollection`, `restoreNativeChecked` and `restoreNativeValue` from `@atlas-vue/composables`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family |
| Delivers | `src/components/Checkbox/`: `AtlasCheckbox`, `AtlasCheckboxGroupRoot`, `AtlasCheckboxGroupLabel`, `AtlasCheckboxGroupDescription`, `AtlasCheckboxGroupMessage`; `src/components/Switch/`: `AtlasSwitch`; `src/components/RadioGroup/`: `AtlasRadioGroupRoot`, `AtlasRadioGroupItem`, `AtlasRadioGroupLabel`, `AtlasRadioGroupDescription`, `AtlasRadioGroupMessage`; `src/components/Select/`: `AtlasSelect`, `AtlasSelectOption`, `AtlasSelectGroup`; each family exported from the root entry                                                                                                                               |

## Context

Choice controls let a user pick from known values. All four wrap native
elements (`input type="checkbox"`, `input type="radio"`, `select`), so
they submit with the form, reset with it and work with the browser's
keyboard model. Groups (checkbox group, radio group) add a `fieldset` with
its own label, description and message.

One subtlety applies to all four: when a busy control ignores a click, the
browser has already changed the native checked state or value. The control
must put it back, so what the user sees matches the model.

## Goals

- Checkbox (with an indeterminate state) and checkbox group.
- Switch, a checkbox that reads as on/off.
- Radio group with arrow-key movement inside the group.
- Native select with options from data or slots.

## Out of scope

- Custom listbox or combobox popups.
- Validation.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-144-1 | Every control MUST take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, merge them with the surrounding field, and follow hard and soft disabled state.                                                                                                                                                                                |
| R-144-2 | When soft disabled blocks a change, the control MUST restore the native `checked` or `value` so the element matches the model.                                                                                                                                                                                                                         |
| R-144-3 | `AtlasCheckbox` MUST take `name`, `value` (default `on`) and `defaultChecked` (`true`, `false` or `"indeterminate"`, read once) and support `v-model:checked`. Indeterminate MUST set the native `indeterminate` property and `aria-checked="mixed"`.                                                                                                  |
| R-144-4 | The checkbox group (`AtlasCheckboxGroupRoot`, `Label`, `Description`, `Message`) MUST render a `fieldset` with `legend`, take `name`, `disabled`, `required`, `invalid`, `orientation` (default `vertical`), `requiredMessage` and `defaultValue` (string array), support `v-model` (string array) and submit checked values under the group's `name`. |
| R-144-5 | A required checkbox group MUST be invalid until one box is checked, using the native constraint API with `requiredMessage` (locale key `checkbox.requiredMessage`).                                                                                                                                                                                    |
| R-144-6 | `AtlasSwitch` MUST render a checkbox with `role="switch"`, take `name`, `value` and `defaultChecked` (read once), and support `v-model:checked` as a boolean.                                                                                                                                                                                          |
| R-144-7 | `AtlasRadioGroupRoot` MUST render a `fieldset`, take `name`, `disabled`, `required`, `invalid`, `orientation` and `defaultValue`, and support `v-model` (string). `AtlasRadioGroupItem` MUST require `value`. Arrow keys MUST move between enabled items in DOM order and select them.                                                                 |
| R-144-8 | `AtlasSelect` MUST render a native `select`, take `name`, `placeholder`, `defaultValue` and `options` (`{ value, label, disabled? }[]`), and support `v-model`. `AtlasSelectOption` and `AtlasSelectGroup` MUST render `option` and `optgroup` for slot-built lists. A placeholder MUST be a disabled, hidden first option.                            |

## Design

**Files**

```
src/components/Checkbox/
├── index.ts      # exports parts, props types
├── Checkbox.vue  CheckboxGroupRoot.vue  CheckboxGroupLabel.vue  CheckboxGroupDescription.vue
├── CheckboxGroupMessage.vue
├── checkbox.css  # @layer components { .atlas-checkbox { … } }
├── messages.ts   # keys checkbox.*
└── tests/

src/components/Switch/
├── index.ts    # exports parts, props types
├── Switch.vue
├── switch.css  # @layer components { .atlas-switch { … } }
└── tests/

src/components/RadioGroup/
├── index.ts         # exports parts, props types
├── RadioGroupRoot.vue  RadioGroupItem.vue  RadioGroupLabel.vue  RadioGroupDescription.vue
├── RadioGroupMessage.vue
├── radio-group.css  # @layer components { .atlas-radio-group { … } }
└── tests/

src/components/Select/
├── index.ts    # exports parts, props types
├── Select.vue  SelectOption.vue  SelectGroup.vue
├── select.css  # @layer components { .atlas-select { … } }
└── tests/
```

**Usage**

```vue
<AtlasCheckboxGroupRoot v-model="topics" name="topics" required>
  <AtlasCheckboxGroupLabel>Topics</AtlasCheckboxGroupLabel>
  <label><AtlasCheckbox value="news" /> News</label>
  <label><AtlasCheckbox value="offers" /> Offers</label>
</AtlasCheckboxGroupRoot>

<AtlasSwitch v-model:checked="dark" aria-label="Dark mode" />

<AtlasRadioGroupRoot v-model="plan" name="plan">
  <AtlasRadioGroupLabel>Plan</AtlasRadioGroupLabel>
  <label><AtlasRadioGroupItem value="free" /> Free</label>
  <label><AtlasRadioGroupItem value="pro" /> Pro</label>
</AtlasRadioGroupRoot>

<AtlasSelect v-model="country" placeholder="Choose" :options="countries" />
```

> **D-144-1** Native elements for every choice control. _Reason:_ form
> submission, reset, autofill and the platform keyboard model come for
> free. Rejected: `div`-based listboxes, which need a full ARIA
> implementation.

> **D-144-2** Four families in one spec. _Reason:_ they share one concern,
> a native choice control in a field, and the same restore-on-block rule;
> each is still its own folder.

## Acceptance criteria

| ID       | Check                                                                                 | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-144-1 | Each control works with `v-model` and its uncontrolled default                        | `npm run test` in `packages/libs/atlas-vue/` |
| AC-144-2 | A blocked click leaves native `checked` or `value` equal to the model                 | component tests                              |
| AC-144-3 | Indeterminate sets `aria-checked="mixed"`; a required empty checkbox group is invalid | component tests                              |
| AC-144-4 | Arrow keys move and select inside a radio group and skip disabled items               | component tests                              |
| AC-144-5 | Group values appear in `FormData` under the group's `name`                            | component tests                              |
| AC-144-6 | Accessibility checks pass for every documented state of the four families             | component tests with accessibility checks    |

## Risks

| Risk                                         | Mitigation                                                       |
| -------------------------------------------- | ---------------------------------------------------------------- |
| A visual-only label leaves a control unnamed | Accessibility checks fail when a control has no accessible name. |
