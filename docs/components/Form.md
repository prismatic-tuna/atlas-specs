# Form

![Form component record showing native and builder forms](images/form-board.png)

_Paper board "Form — component record", approved by Tuan 2026-12-07._

Sources: `src/types/form.ts`, `src/types/busy.ts`, `src/components/Form/Form.vue`, `src/builder/`, `src/styles/atlas-vue.css`, and the NativeForm, FormBuilder and AtlasBuilder stories in `apps/storybook-vue/src/stories/`.

## Purpose

Use `AtlasForm` to compose native controls and optionally track an asynchronous submit. It is not a validation framework; without a submit listener the browser owns submission. Use `AtlasFormBuilder` for schema-driven fields and validation. `AtlasBuilder` is a domain-agnostic schema renderer for registered components, not specifically a form; use FormBuilder for its form-specific validation and submission behavior. Both builders are imported from `atlas-vue/builder`.

## Visual specification

| Aspect                | Actual CSS                                                                                                                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Color                 | Form itself specifies no color. Builder section titles use `--atlas-color-text-primary-default`; form errors use `--atlas-color-text-danger-default`. Controls supply their own colors.                            |
| Type                  | Form uses `--font-sans` with system fallback, `var(--text-sm, 0.875rem)` and `var(--text-sm--line-height, calc(1.25 / 0.875))`. Section title uses `var(--text-base, 1rem)` and its line-height token, weight 600. |
| Spacing               | Form and section grid gap `var(--spacing, 0.25rem)` × 4; array gap × 3, row gap × 2, steps gap × 4.                                                                                                                |
| Radius and transition | Not specified by Form CSS; child controls have their own rules.                                                                                                                                                    |

## Screenshots and states

![Native search form at mobile, tablet and desktop widths](images/form-native-states.png)

![Conditional FormBuilder at mobile, tablet and desktop widths](images/form-builder-states.png)

`components-form--native-submission` and `builder-formbuilder--conditional-fields`, captured at 360px, 768px (`md`) and 1280px (`xl`). Captures begin at 2x; each composite is uniformly scaled down to fit. The builder story's play function selects Business and fills VAT ID; Coupon is disabled. The images show two compositions rather than pretending the form container has control states.

| State    | Status                                                                                                                                   |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Default  | Supported and captured in the native form and builder.                                                                                   |
| Hover    | Not distinct on the form container; child controls have their own styles.                                                                |
| Focus    | Not distinct on the form container; child controls have their own focus styles.                                                          |
| Active   | Not distinct on the form container; no `:active` rule.                                                                                   |
| Disabled | Supported; builder screenshot includes a disabled Coupon field. `AtlasForm` can disable its controls.                                    |
| Loading  | Supported by the busy scope when a tracked promise is pending; not captured.                                                             |
| Error    | Supported by FormBuilder validation and `.atlas-form-error`; not captured. Native Form delegates validation to controls and the browser. |

## API

### AtlasForm

| Prop                       | Default                    | Behavior                                                                                                                      |
| -------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `as`, `asChild`            | `form`, `false`            | Render another element or merge into one child. Submission handling requires an HTML form element.                            |
| `disabled`                 | unset                      | Disables descendant controls unless explicitly opted back in; blocks submission.                                              |
| `busy`                     | unset                      | Marks the busy scope busy and blocks submission.                                                                              |
| `announce`                 | `true`                     | Enables the busy status announcement.                                                                                         |
| `busyLabel`, `doneLabel`   | localized `Loading`, unset | Busy and optional successful completion announcements.                                                                        |
| `showDelay`, `minDuration` | `150`, `400` ms            | Delay before loading is shown and minimum visible duration.                                                                   |
| `onSubmit` / `@submit`     | unset                      | Receives `(SubmitEvent, FormData)`; prevents navigation and tracks a returned promise. Without it native submission proceeds. |

The default slot receives `busy`, `blocked`, and `track`. No emits are declared: `onSubmit` is a prop, so event modifiers such as `.once`, `.capture` and `.passive` do not reach it.

### AtlasFormBuilder

| Prop                                          | Default                          | Behavior                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `schema`                                      | required                         | `FormSchema` with `fields`, optional `validateOn` (`submit`, `blur`, `change`) and optional `submit` configuration or `false`. Fields can have `name`, `type`, label, description, default, props, rules, validation and visibility/disabled/required conditions. Sections group fields; array rendering requires registering `formArray`. |
| `v-model`                                     | unset                            | Controlled form values; emits `update:modelValue`.                                                                                                                                                                                                                                                                                         |
| `defaultValues`                               | unset                            | Initial values merged over schema defaults.                                                                                                                                                                                                                                                                                                |
| `validator`                                   | unset                            | Standard Schema validator.                                                                                                                                                                                                                                                                                                                 |
| `onSubmit` / `@submit`                        | unset                            | Receives validated values and context containing raw input, event, FormData and `setErrors`; may return errors or a promise.                                                                                                                                                                                                               |
| `components`, `allow`, `untrusted`, `actions` | unset                            | Registry overrides, allowed types, schema restrictions and named actions.                                                                                                                                                                                                                                                                  |
| `disabled` and busy-scope options             | unset except busy defaults above | Passed through to the underlying Form.                                                                                                                                                                                                                                                                                                     |

Slots are `header`, `footer`, `actions` (busy, blocked, reset, values), `field-<name>`, `control-<name>`, `row-<name>` and `array-actions-<name>`. Field/control slots receive field, props, value, update, invalid, disabled and required; field slots also receive message. Array slots expose row movement/removal or append and their availability. The component exposes `append`, `remove`, `move`, `validate`, `validateField`, `reset`, `setErrors`, and `clearErrors`. No other emits are declared.

### AtlasBuilder

| Prop                            | Default  | Behavior                                                                                                                                     |
| ------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `schema`                        | required | A node or array of nodes with registry `type`, optional key, props, children, named slots, condition, bindings and event-to-action mappings. |
| `components`                    | unset    | Per-instance registry, overriding provided and plugin registries.                                                                            |
| `allow`, `untrusted`, `actions` | unset    | Allowlist, untrusted-schema restrictions and named action callbacks.                                                                         |
| `v-model:state`, `defaultState` | unset    | Controlled state with `update:state`, or initial uncontrolled state.                                                                         |

Keyed nodes support `node-<key>` slots; schema nodes can provide default children and named slots. No other emits are declared. The AtlasBuilder story demonstrates a card, disclosure and action in an `AtlasBusyScope`.

## CSS and responsive rules

`.atlas-form` and sections use grid; array rows and steps use wrapping flex. Form has no breakpoint-specific or reduced-motion rule; child components own their own behavior. Section titles use logical `margin-block-end`; rows have `min-inline-size: 0`. The stylesheet declares `.atlas-form` gap twice, with the later × 4 rule winning over × 2.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasForm, AtlasInput, AtlasButton } from "atlas-vue";

function submit(_event: SubmitEvent, data: FormData) {
  console.log(data.get("query"));
}
</script>

<template>
  <AtlasForm aria-label="Search" @submit="submit">
    <AtlasInput name="query" aria-label="Search term" />
    <AtlasButton type="submit">Search</AtlasButton>
  </AtlasForm>
</template>
```

For a schema form, import `AtlasFormBuilder` and `defineForm` from `atlas-vue/builder`; the FormBuilder stories show `defineForm({ fields: [{ name: "name", type: "input", label: "Full name" }] })` passed as `:schema`.

## Change history

| Date       | Change                                                                                               |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| 2026-11-24 | Documented native and schema-driven Form usage and captured representative compositions (ATLAS-139). |

## Recommended follow-ups

- Consolidate the two `.atlas-form` gap declarations; the later declaration currently overrides the earlier one.
- Capture explicit busy and validation-error states in a dedicated story; the current composite shows neither.
