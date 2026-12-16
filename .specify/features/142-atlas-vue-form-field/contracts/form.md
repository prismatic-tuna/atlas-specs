# Contract: Form family

Public entry: `packages/libs/atlas-vue/src/components/Form/index.ts`, re-exported
from the package root entry (`atlas-vue`).

## Exports

| Export        | Kind      | JSDoc summary                                                                                |
| ------------- | --------- | -------------------------------------------------------------------------------------------- |
| `AtlasForm`   | component | Renders a form that is a busy scope and a disabled scope, with optional tracked submission.  |
| `useForm`     | function  | Returns the nearest form's `{ busy, blocked, track, disabled }`. Throws outside `AtlasForm`. |
| `FormProps`   | type      | Props of `AtlasForm`.                                                                        |
| `FormContext` | type      | Return type of `useForm`.                                                                    |

## `AtlasForm`

### Props

| Prop          | Type                                                  | Default                        | Requirement                                                             |
| ------------- | ----------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------- |
| `as`          | `PrimitiveProps["as"]`                                | `"form"`                       | R-142-1                                                                 |
| `asChild`     | `boolean`                                             | `false`                        | (Primitive)                                                             |
| `busy`        | `boolean \| undefined`                                | `undefined`                    | R-142-1. Marks the form busy regardless of tracked work                 |
| `announce`    | `boolean \| undefined`                                | on                             | R-142-1. Announces busy and done through the shared announcer           |
| `busyLabel`   | `string \| undefined`                                 | `t("busy.loading", "Loading")` | R-142-1                                                                 |
| `doneLabel`   | `string \| undefined`                                 | none (no announcement)         | R-142-1                                                                 |
| `showDelay`   | `number \| undefined`                                 | Busy-family default            | R-142-1                                                                 |
| `minDuration` | `number \| undefined`                                 | Busy-family default            | R-142-1                                                                 |
| `disabled`    | `boolean \| undefined`                                | `false`                        | R-142-1. Disabled scope for every control inside, and blocks submission |
| `onSubmit`    | `(event: SubmitEvent, formData: FormData) => unknown` | none                           | R-142-2, D-142-1. A prop, not an emit                                   |

### Behaviour

1. When `blocked` (own busy or a parent scope's) or `disabled` is true, a submit
   event is `preventDefault()`-ed and ignored (R-142-3).
2. With `onSubmit`, the form calls `preventDefault()` and then calls
   `onSubmit(event, new FormData(form, event.submitter))`. If the result is a
   promise-like, the form calls `track(result)` (R-142-2).
3. Without `onSubmit`, the event is not prevented and native submission proceeds
   (R-142-2, AC-142-2).
4. A rejected promise clears busy and suppresses the `doneLabel` announcement.

### Default slot

`{ busy: boolean, blocked: boolean, track: (work) => work }` (R-142-4).

### Rendered attributes

`class="atlas-form"` plus the busy-scope attributes from `useBusyScope`
(`aria-busy` and `data-busy` when busy). Styles are in `form.css` under
`@layer components`.

## `useForm()`

```ts
function useForm(): {
  busy: Readonly<Ref<boolean>>;
  blocked: Readonly<Ref<boolean>>;
  track: <T extends PromiseLike<unknown>>(work: T) => T;
  disabled: Readonly<Ref<boolean>>;
};
```

It must be called in `setup` of a descendant of `AtlasForm`, and it throws otherwise.

## Non-goals

There are no validation rules, no schema and no `.once`/`.prevent` modifiers on
`onSubmit` (D-142-1).
