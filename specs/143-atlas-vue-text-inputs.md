# SPEC-143: atlas-vue text inputs

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable` from `@atlas-vue/composables`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family |
| Delivers | `src/components/Input/`: `AtlasInput`, `AtlasInputTextarea`, `AtlasInputDate`, `AtlasInputTime`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                                                                   |

## Context

Text inputs are native `input` and `textarea` elements with Atlas styling
and field wiring. They stay native on purpose: the browser already gives
correct keyboard, autofill, spell-check, mobile keyboards and date/time
pickers.

## Goals

- One-line text, multi-line text, date and time with the same props.
- Work controlled (`v-model`) or uncontrolled (`defaultValue`).
- Label, description, error and disabled state taken from the surrounding
  field.

## Out of scope

- Custom date pickers and masks.
- Choice controls (checkbox, radio, select) and file input.
- Validation.

## Requirements

| ID      | Requirement                                                                                                                                                                                      |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-143-1 | Every input MUST take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, and merge them with the surrounding field through `useFieldControl`.                                       |
| R-143-2 | `AtlasInput` and `AtlasInputTextarea` MUST support `v-model` and `defaultValue` (read once at setup). Without `v-model` the value MUST be owned by the element.                                  |
| R-143-3 | `AtlasInputDate` and `AtlasInputTime` MUST render native `type="date"` and `type="time"` and add `name`, `min`, `max` and `step`. Values MUST be the native ISO strings (`YYYY-MM-DD`, `HH:MM`). |
| R-143-4 | `invalid` MUST set `aria-invalid="true"` and `data-invalid`.                                                                                                                                     |
| R-143-5 | Inputs MUST follow soft (busy) and hard disabled state through `useDisabledControl`: a busy input keeps focus and its value but ignores typing and paste.                                        |
| R-143-6 | Inputs MUST declare no emits and no named slots; native events and attributes fall through.                                                                                                      |

## Design

**Files**

```
src/components/Input/
├── index.ts   # exports parts, props types
├── Input.vue  InputTextarea.vue  InputDate.vue  InputTime.vue
├── input.css  # @layer components { .atlas-input { … } }
└── tests/
```

**Usage**

```vue
<AtlasField
  label="Name"
><AtlasInput v-model="name" autocomplete="name" /></AtlasField>
<AtlasField
  label="Notes"
><AtlasInputTextarea default-value="" rows="4" /></AtlasField>
<AtlasField
  label="Start"
><AtlasInputDate v-model="start" min="2026-01-01" /></AtlasField>
```

> **D-143-1** Native date and time inputs, not a custom picker. _Reason:_
> native pickers are accessible and localised by the browser at no bundle
> cost. Rejected: a calendar component in this family.

> **D-143-2** Values are strings. _Reason:_ the native value is a string;
> converting to numbers or `Date` belongs to the app's validator.

## Acceptance criteria

| ID       | Check                                                                        | How it runs                                  |
| -------- | ---------------------------------------------------------------------------- | -------------------------------------------- |
| AC-143-1 | `v-model` and `defaultValue` both work and `defaultValue` is read once       | `npm run test` in `packages/libs/atlas-vue/` |
| AC-143-2 | Inside a field the input gets the field's id, description and invalid state  | component tests                              |
| AC-143-3 | A busy input ignores typing and keeps its value in `FormData`                | component tests                              |
| AC-143-4 | Accessibility checks pass for default, invalid, required and disabled states | component tests with accessibility checks    |

## Risks

| Risk                                          | Mitigation                                                                                       |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Native date input looks different per browser | Styling covers the field box only; the picker is the browser's, which is the intended trade-off. |
