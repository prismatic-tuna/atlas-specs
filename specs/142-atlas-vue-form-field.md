# SPEC-142: atlas-vue Form and Field

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext` and `useAtlasId` from `@atlas-vue/composables`; `AtlasBusyScope`, `useBusyScope` and `provideDisabledScope` exported by the Busy family |
| Delivers | `src/components/Form/`: `AtlasForm`, `useForm`; `src/components/Field/`: `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`, `AtlasFieldMessage`, `AtlasField`, `useFieldControl`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                             |

## Context

A **form** wraps native controls and, optionally, an asynchronous submit.
A **field** wires one control to its label, help text and error message so
assistive technology reads them together. Every form control family (text
inputs, checkboxes, selects, file upload) reads the field it sits in
through `useFieldControl`, so a control never needs its own label props.

This spec is not a validation library: the form tracks submission, the
field shows a message the app gives it.

## Goals

- Submit handlers that return a promise block double submission and
  announce progress.
- Labels, descriptions and messages linked to their control with no manual
  ids.
- Disabled, invalid and required set once on a field or form and read by
  every control inside.

## Out of scope

- Validation rules and schema-driven forms.
- The controls themselves.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                   |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-142-1 | `AtlasForm` MUST render a `form` by default and be a busy scope (`busy`, `announce` default on, `busyLabel`, `doneLabel`, `showDelay`, `minDuration`) and a disabled scope (`disabled`).                                                                      |
| R-142-2 | With an `onSubmit` handler, the form MUST prevent navigation, call `onSubmit(event, formData)` and track a returned promise. Without one, native submission MUST proceed.                                                                                     |
| R-142-3 | While `busy`, blocked by a parent scope, or `disabled`, the form MUST refuse to submit.                                                                                                                                                                       |
| R-142-4 | The form's default slot MUST receive `{ busy, blocked, track }`. `useForm()` MUST give descendants the same, plus `disabled`.                                                                                                                                 |
| R-142-5 | `AtlasFieldRoot` MUST take `controlId`, `disabled`, `invalid` and `required`, generate a control id when none is given, and provide them to its parts and control.                                                                                            |
| R-142-6 | `AtlasFieldLabel` (default `label`, `for` the control), `AtlasFieldDescription` and `AtlasFieldMessage` (default `p`) MUST register their ids only while they render text, so `aria-describedby` never points to an empty or missing element.                 |
| R-142-7 | `useFieldControl(props)` MUST return the control's `id`, `aria-describedby` (the control's own value first, then description, then message), `aria-invalid` and `required`, and the merged `disabled`, with the control's own props winning over the field's. |
| R-142-8 | `AtlasField` MUST compose the parts from `label`, `description` and `message` props, with same-named slots overriding them and the default slot holding the control.                                                                                          |

## Design

**Files**

```
src/components/Form/
├── index.ts    # exports parts, props types
├── Form.vue
├── useForm.ts  # form context
├── form.css    # @layer components { .atlas-form { … } }
└── tests/

src/components/Field/
├── index.ts            # exports parts, props types
├── FieldRoot.vue  FieldLabel.vue  FieldDescription.vue  FieldMessage.vue
├── Field.vue
├── useFieldControl.ts  # id, aria-describedby, invalid, required
├── field.css           # @layer components { .atlas-field { … } }
└── tests/
```

**Usage**

```vue
<AtlasForm :on-submit="save" done-label="Saved" v-slot="{ blocked }">
  <AtlasField label="Email" description="Used for sign-in" :message="errors.email" :invalid="!!errors.email" required>
    <AtlasInput v-model="email" type="email" />
  </AtlasField>
  <AtlasButton type="submit">Save</AtlasButton>
</AtlasForm>
```

> **D-142-1** `onSubmit` is a prop, not an emitted event. _Reason:_ the form
> must know whether a handler exists (to decide between native and tracked
> submission) and must receive its returned promise. The cost: event
> modifiers such as `.once` do not apply.

> **D-142-2** Field parts register their ids on render, not on mount.
> _Reason:_ a message that is empty now and filled later must link and
> unlink itself without the app tracking it.

> **D-142-3** Form and Field are two families. _Reason:_ a field is used
> outside forms (a search box) and a form holds non-field content.

## Acceptance criteria

| ID       | Check                                                                                                                    | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| AC-142-1 | A submit handler returning a promise sets busy; a second submit while busy is ignored                                    | `npm run test` in `packages/libs/atlas-vue/` |
| AC-142-2 | Without a handler the native submit event is not prevented                                                               | component tests                              |
| AC-142-3 | A field's control is labelled by its label and described by description then message; an empty message is not referenced | component tests                              |
| AC-142-4 | `disabled` on a form disables every control inside; a control with `disabled: false` stays enabled                       | component tests                              |
| AC-142-5 | Accessibility checks pass for valid, invalid, required and disabled fields                                               | component tests with accessibility checks    |

## Risks

| Risk                                 | Mitigation                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Apps expect validation from the form | The form's docs and description state it shows messages only; schema forms are a separate builder. |
