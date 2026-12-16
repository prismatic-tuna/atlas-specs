# Schema builders

Use `AtlasBuilder` to render a Vue UI from data and `AtlasFormBuilder` when that UI collects, validates, and submits values. Both ship from `atlas-vue/builder`. Import `atlas-vue/style.css` once in your app, as you would for a hand-written Atlas form. Neither builder needs a plugin for local use.

## Register components and render a schema

`AtlasBuilder` has no built-in controls. Each node's `type` names a component you registered, not a Vue component name or an HTML tag. Start with a per-instance registry:

```vue
<script setup lang="ts">
import { ref } from "vue";
import {
  AtlasButton,
  AtlasDisclosureContent,
  AtlasDisclosureRoot,
  AtlasDisclosureTrigger,
} from "atlas-vue";
import {
  AtlasBuilder,
  defineRegistry,
  defineSchema,
  type BuilderActions,
} from "atlas-vue/builder";

const registry = defineRegistry({
  Disclosure: AtlasDisclosureRoot,
  Trigger: AtlasDisclosureTrigger,
  Content: AtlasDisclosureContent,
  Button: AtlasButton,
});

const state = ref({ detailsOpen: false });
const schema = defineSchema(registry, [
  {
    type: "Disclosure",
    bind: { open: "detailsOpen" },
    children: [
      { type: "Trigger", children: ["Show details"] },
      { type: "Content", children: ["All regions healthy."] },
    ],
  },
  { type: "Button", on: { click: "close" }, children: ["Close details"] },
]);

const actions: BuilderActions = {
  close: ({ update }) => update("detailsOpen", false),
};
</script>

<template>
  <AtlasBuilder
    v-model:state="state"
    :schema="schema"
    :components="registry"
    :actions="actions"
  />
</template>
```

`defineRegistry` preserves keys and `defineSchema` checks each node's types and props in TypeScript. Neither installs the registry or validates JSON at runtime. A schema can be one node or an array of nodes. `children` fills the default slot and `slots` maps other slot names to child arrays. Strings and numbers in those arrays render as text.

Use `v-model:state` to own the state in your app or `:default-state` to seed internal state. A string `bind: "search.query"` binds `modelValue`; an object maps named model props to dot paths. `on` maps emitted events to app-owned action names. Each action gets `{ state, update, args, node }`. An action that returns a promise inside an `AtlasBusyScope` is tracked by that scope.

To reuse a registry throughout an app, call `app.use(createAtlas({ builder: { components: registry } }))` with `createAtlas` from `atlas-vue`. In an ancestor component's setup, call `provideAtlasBuilder({ components: { Button: LocalButton } })` to override a key for its descendants. Import `provideAtlasBuilder` from either entry point.

Resolution checks `:allow` first, then the instance's `:components`, the nearest provider, the app registry, and finally the built-in preset for `AtlasFormBuilder`. Without a match, a renderer skips the node. An `AtlasBuilder` `#fallback="{ node }"` slot can render an alternative.

### Conditions

Use booleans or JSON conditions for `node.if` and for a form field's `visible`, `disabled`, and `required`. Sections accept `visible` and `disabled`:

```ts
const visible = { eq: ["accountType", "business"] } as const;
const required = {
  all: [visible, { filled: "billingCountry" }],
} as const;
```

Conditions include `eq`, `ne`, `in`, `gt`, `gte`, `lt`, `lte`, `filled`, `empty`, `all`, `any`, and `not`. Ordered comparisons require numeric state; a number input's draft value is still a string. Trusted schemas can also use a function of the current state.

## Build a form

`AtlasFormBuilder` includes these preset keys: `input`, `textarea`, `date`, `time`, `select`, `checkbox`, `switch`, `radio-group`, and `checkbox-group`. Selects and groups take `props.options` entries with a string `value`, a string `label`, and optional `disabled`. The builder renders radio and checkbox groups as standalone fieldsets, so they use their own legends instead of an input label.

```vue
<script setup lang="ts">
import { ref } from "vue";
import {
  AtlasFormBuilder,
  defineForm,
  type FormValues,
} from "atlas-vue/builder";

const schema = defineForm({
  fields: [
    {
      section: "Team",
      fields: [
        {
          name: "email",
          type: "input",
          label: "Work email",
          required: true,
          props: { type: "email" },
        },
        {
          name: "seats",
          type: "input",
          label: "Seats",
          default: "1",
          required: true,
          rules: { min: 1 },
          props: { type: "number" },
        },
      ],
    },
  ],
  submit: { label: "Save team" },
});

const draft = ref<FormValues<typeof schema>>({ email: "", seats: "1" });
const saved = ref("");

function submit(values: FormValues<typeof schema>) {
  saved.value = `Saved ${values.seats} seat(s) for ${values.email}`;
}
</script>

<template>
  <AtlasFormBuilder
    v-model="draft"
    :schema="schema"
    aria-label="Team settings"
    @submit="submit"
  />
  <p>{{ saved }}</p>
</template>
```

Supply `v-model` for a controlled form. If you leave it out, the builder seeds its draft from each field's `default` (or the preset's empty value) and applies `default-values` on top. Form values are keyed by field name even inside sections. An item without a `name` or a `section` is a layout node rendered through the same registry and isn't part of the submitted values.

Give every field an accessible label. Use a section's `section` string for its legend, and `description` for supporting text. Form-level `disabled` is inherited unless a field explicitly opts back in with `disabled: false`; fields in a disabled section stay disabled. The form still blocks submission while it's disabled.

### Validation and submission

Built-in validation checks `required` and rules such as `minLength`, `maxLength`, `min`, `max`, and `pattern`. Then the builder collects issues from trusted field `validate(value, values)` callbacks and an optional Standard Schema validator. The first error for each field wins. On failed submit the builder focuses the first invalid control it can focus, or the form-level message when there's no such control.

- `validateOn: "submit"` is the default. Once a field has an error, editing it revalidates that field. Use `"blur"` to validate when focus leaves a field or `"change"` to validate on every update.
- Hidden and disabled fields don't reach the validator or the submitted payload. A validator for a conditional field must accommodate its absence. The full raw draft is still available as `context.input`.
- `@submit="save"` receives `(output, context)`. Without a validator, `output` is the active values; with one, it's the validator's parsed output. `context` also includes the native submit `event`, its `formData`, and `setErrors`. `formData` uses the native controls' serialization, not the parsed output.
- When a validator or submit handler returns a promise, the form tracks it and blocks duplicate submits while it's pending. A synchronous validation failure doesn't enter the busy state.

Return `{ errors: { email: "This email is already in use." }, formError: "Check the highlighted fields." }` from a submit handler to display server errors, or call `context.setErrors(fieldErrors, formError)`. A template ref exposes `validate()`, `validateField(name)`, `reset(nextValues?)`, `setErrors(fieldErrors, formError?)`, and `clearErrors(name?)`.

Built-in validation and the default submit label are localisable with `createAtlas({ locale })`. For example, `messages: { "builder.min": "Use at least {min}." }` substitutes the rule's value. A live locale switch updates displayed built-in errors. App labels, custom validation messages, and server errors are your responsibility to translate.

### Standard Schema recipes

Install only the validator you want in your app. Pass its schema directly to `:validator`; atlas-vue doesn't depend on any of these libraries. With the team form, add `:validator="validator"` and change the submit handler to accept `{ email: string; seats: number }`. The draft still uses strings.

**Zod (3.24+ or 4):**

```ts
import { z } from "zod";

const validator = z.object({
  email: z.string().email(),
  seats: z.coerce.number().int().min(1),
});
```

**Valibot (1+):**

```ts
import * as v from "valibot";

const validator = v.object({
  email: v.pipe(v.string(), v.email()),
  seats: v.pipe(v.string(), v.toNumber(), v.integer(), v.minValue(1)),
});
```

**ArkType (2+):**

```ts
import { type } from "arktype";

const validator = type({
  email: "string.email",
  seats: type("string.numeric.parse").to("number.integer >= 1"),
});
```

The builder maps standard issue paths to active fields. An issue without a matching field is shown at form level. Keep server-side validation even if the client uses the same validator.

## Repeat fields with arrays

Arrays are opt-in: import `formArray` and register it under the `array` key. You can pass it per instance, provide it with `provideAtlasBuilder`, or add it to `createAtlas({ builder: { components } })`. Without registration, an array field is skipped and a development warning is emitted. Apps that don't import the renderer don't pull its array implementation into their form consumer.

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasFormBuilder, defineForm, formArray } from "atlas-vue/builder";

const components = { array: formArray };
const schema = defineForm({
  fields: [
    {
      type: "array",
      name: "contacts",
      label: "Contacts",
      min: 1,
      max: 3,
      fields: [
        { type: "input", name: "email", label: "Email", required: true },
      ],
    },
  ],
});
const draft = ref({ contacts: [{ email: "" }] });
</script>

<template>
  <AtlasFormBuilder v-model="draft" :schema="schema" :components="components" />
</template>
```

Each row is a plain object; row keys are internal and aren't submitted. The builder supplies Add, Remove, Move up and Move down controls. In the absence of an initial array value, `min` seeds rows using field defaults; it also blocks removal at the limit. A supplied array shorter than `min` fails validation. `max` blocks adding rows. If a controlled value already exceeds `max`, no rows are dropped and validation reports the limit. Nested arrays inside rows aren't supported. For untrusted schemas, `max` is capped at 200 and the overall schema traversal limit still applies.

Rows keep their controls and errors when moved or when a parent shallow-copies the array. By default an object row is keyed by its identity; if your rows have an ID, set `rowKey: "id"` to keep controls and focus stable even when the parent replaces rows with clones. A trusted schema can also supply a `rowKey(row, index)` function. Return a unique, stable string or number per row. A retained row-slot action is ignored if its row is gone.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:95fe8fe12d6e30c3c9279641aed4c5e6591e744d1924769dceeed1f1ec4b30d1 -->

Keep the key in an immutable ID field. Using an editable field as the row key is unsupported: changing it replaces the row and can drop focus.

<!-- /coderabbit-ai-generated:v1 -->

Issue paths still address row fields by position, for example `contacts.1.email`. A builder template ref exposes `append(name, row?)`, `remove(name, index)`, and `move(name, from, to)`. The `row-<name>` slot replaces the row contents, including its default fields and controls; `array-actions-<name>` replaces the Add action.

## Split a form into steps

Import `AtlasFormSteps` directly from `atlas-vue/builder`; it is a wrapper around the form builder, not a `steps` key in `FormSchema` or a registry renderer. Importing neither the wrapper nor `formArray` keeps their opt-in code out of an ordinary form consumer. Register `formArray` as above if any step contains an array.

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasFormSteps, defineForm, formArray } from "atlas-vue/builder";

const components = { array: formArray };
const draft = ref({ email: "", contacts: [{ email: "" }] });
const steps = [
  {
    title: "Account",
    schema: defineForm({
      fields: [
        { type: "input", name: "email", label: "Email", required: true },
      ],
    }),
  },
  {
    title: "Contacts",
    schema: defineForm({
      fields: [
        {
          type: "array",
          name: "contacts",
          label: "Contacts",
          fields: [{ type: "input", name: "email", label: "Email" }],
        },
      ],
    }),
  },
];

function submit(values: unknown) {
  console.log(values);
}
</script>

<template>
  <AtlasFormSteps
    v-model="draft"
    :steps="steps"
    :components="components"
    @submit="submit"
  />
</template>
```

The progress list is display-only; use Back to return to an earlier step. Next validates the current step's active fields, while the optional whole-form `validator` and `@submit` run only on the last step. Pending async validation or submission blocks navigation and duplicate submission. If an outside `v-model` update changes active values on a previously passed step, final submission returns to the earliest changed step and validates it again; focus moves to the first invalid control, or the heading if it is valid. The user continues with Next.

Whole-form validation issues and server errors for a field on another step move the form to that step. If a server error does not match any step and no explicit form error was supplied, the first unmatched message appears as the form error. A template ref exposes `reset(values?)`, which returns to the first step, and `setErrors(errors, message?)`. The progress and navigation labels use the builder locale keys; step titles and app-provided messages are translated by the app.

## Escape hatches

- `AtlasBuilder` exposes `#node-<key>="{ node, state, update, children }"` on keyed nodes. Use it for a Vue template in place of one schema node; `children()` renders the planned default children.
- `AtlasFormBuilder` exposes `#field-<name>="{ field, value, update, message, invalid, disabled, required }"` to replace the field contents and supply your own label, control, and message. For a non-standalone field, use `#control-<name>` to keep the default field label and message but replace the control. That slot supplies `props` as well as the field's value, updater, and state.
- Use `#header` and `#footer` for static content, or `#actions="{ busy, blocked, reset, values }"` to replace the action buttons. Set `schema.submit: false` to remove the default button when you don't need an actions slot.

For a file field, declare `{ name: "avatar", type: "file", label: "Avatar", default: [] }` in the schema, then compose the control in its slot. Keep the dropzone and trigger as siblings so interactive elements don't nest:

```vue
<template #control-avatar="{ value, update }">
  <AtlasFileUploadRoot
    name="avatar"
    :model-value="value"
    @update:model-value="update"
  >
    <AtlasFileUploadDropzone>Drop avatar here</AtlasFileUploadDropzone>
    <AtlasFileUploadTrigger>Choose file</AtlasFileUploadTrigger>
    <AtlasFileUploadList />
  </AtlasFileUploadRoot>
</template>
```

Import the four file upload components from `atlas-vue`. To give `value` a `File[]` type in this slot, augment the builder's preset value map from any app TypeScript module:

```ts
import "atlas-vue/builder";

declare module "atlas-vue/builder" {
  interface FormFieldValues {
    file: File[];
  }
}
```

## Checklist for remote schemas

1. Set `untrusted` for schemas from APIs, databases, or a CMS. Supply an explicit `:allow` list. A local components map alone doesn't hide globally registered types; the allowlist applies across every registry tier, including form presets.
2. Register only audited components and give remote schemas only the actions they need. The builder checks top-level props and binding names, not the behavior of a registered component or the shape of its nested props. Review components that render rich text, navigate or read remote resources.
3. Keep permissions, payload checks, and size limits on the server. Showing or hiding a field is presentation, not authorization. Restrict allowed URL origins separately if your app needs that; the builder checks URL schemes, not hosts.

Both modes block destructive DOM props, inline handlers, unsafe URL schemes and prototype paths. Untrusted mode additionally strips `as`, `asChild`, `style` and function-valued props. It rejects function conditions and ignores schema field validators and patterns. Keep executable validation in an app-owned Standard Schema validator, outside the remote schema. Malformed visibility conditions fail closed and schema traversal is bounded.

## Server rendering and hydration

Create a fresh `createSSRApp` for each request. If you use an app-wide registry, install `createAtlas({ builder: { components } })` on both the server and the hydrating client. Use the same component keys, schema, initial values, and locale on both sides so the visible fields, labels and generated IDs agree. Don't read browser APIs or generate random values inside render-time conditions. Put interactions and file selection in client event handlers.
