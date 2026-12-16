# Contract: Busy family public API

**Feature**: `140-atlas-vue-busy-state` | **Owner**: `packages/libs/atlas-vue` (G-6)

This is the API that consumers and other atlas-vue families depend on. Every
export needs JSDoc, and `any` is not allowed.

## Entry points

| Import path                                                 | Exports                                                                                                                                                                        |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `atlas-vue` (root)                                          | `AtlasBusyScope`, `useBusyScope`, `useDisabledControl`, `provideDisabledScope`, and the types `BusyScopeProps`, `BusyScopeContext`, `BusyControlProps`, `DisabledScopeContext` |
| `@atlas-vue/components/Busy` (family entry, internal alias) | Everything above, plus `provideBusyScope` and `injectBusyScopeOptional`                                                                                                        |

Other families may import only the family entry, never a deep path. This
relies on the lint decision in [research.md § R1](../research.md#r1-where-the-busy-family-can-live-under-the-domain-imports-lint-blocking).

`useBusy` is **removed** from the root entry and replaced by `useBusyScope()`.
This is a breaking change.

## `<AtlasBusyScope>`

| Prop          | Type                   | Default                        |
| ------------- | ---------------------- | ------------------------------ |
| `as`          | `PrimitiveProps["as"]` | `"div"`                        |
| `asChild`     | `boolean`              | `false`                        |
| `busy`        | `boolean`              | `undefined`                    |
| `announce`    | `boolean`              | `true`                         |
| `busyLabel`   | `string`               | `t("busy.loading", "Loading")` |
| `doneLabel`   | `string`               | none (nothing is announced)    |
| `showDelay`   | `number` (ms)          | `150`                          |
| `minDuration` | `number` (ms)          | `400`                          |

- **Default slot props:** `{ busy: boolean, blocked: boolean, track }`.
- **Exposed through the template ref:** `{ busy, blocked, track }`.
- **Rendered attributes:**
  - `class="atlas-busy"`
  - `aria-busy` and `data-busy` while busy
  - `data-state="busy" | "idle"`
  - `data-loading` after the delayed flag turns on
- **Announcements:** polite, through a single status region, and only while
  `announce` is on.

## Composables

```ts
/** Nearest busy scope. Throws outside a scope. */
function useBusyScope(): BusyScopeContext;
// BusyScopeContext = { busy: Readonly<Ref<boolean>>; blocked: Readonly<Ref<boolean>>;
//                      track<T extends PromiseLike<unknown>>(work: T): T }

/** Creates and provides a scope (family entry only; used by AtlasBusyScope, AtlasForm). */
function provideBusyScope(options?: {
  busy?: MaybeRefOrGetter<boolean | undefined>;
  announce?: MaybeRefOrGetter<boolean | undefined>;
  busyLabel?: MaybeRefOrGetter<string | undefined>;
  doneLabel?: MaybeRefOrGetter<string | undefined>;
  showDelay?: MaybeRefOrGetter<number | undefined>;
  minDuration?: MaybeRefOrGetter<number | undefined>;
}): BusyScopeContext & {
  loading: Readonly<Ref<boolean>>;
  attrs: ComputedRef<BusyScopeAttrs>;
};

/** Marks descendants disabled; ORs with any ancestor disabled scope. */
function provideDisabledScope(
  disabled: MaybeRefOrGetter<boolean | undefined>,
): DisabledScopeContext; // { disabled: Readonly<Ref<boolean>> }

/** Hard and soft disabled state for one control. */
function useDisabledControl(
  disabled: MaybeRefOrGetter<boolean | undefined>,
  options: {
    as: MaybeRefOrGetter<PrimitiveProps["as"]>;
    type?: MaybeRefOrGetter<string | undefined>;
    required?: MaybeRefOrGetter<boolean | undefined>;
    busy?: MaybeRefOrGetter<boolean | undefined>;
    ignoreBusy?: MaybeRefOrGetter<boolean | undefined>;
  },
): {
  primitiveElement: Ref; // bind as the primitive's ref
  controlAttrs: ComputedRef<ControlAttrs>;
  onActivate: <E extends Event>(
    handler: (event: E) => void,
  ) => (event: E) => void;
  hard: Readonly<Ref<boolean>>;
  soft: Readonly<Ref<boolean>>;
};
```

## `controlAttrs` contract

| State   | Native `button` / `fieldset` / `input` / `select` / `textarea` | Other element                                            |
| ------- | -------------------------------------------------------------- | -------------------------------------------------------- |
| Hard    | `disabled`, `data-disabled`                                    | `aria-disabled="true"`, `tabindex="-1"`, `data-disabled` |
| Soft    | `aria-disabled="true"`, `data-busy`, `readonly` on text kinds  | `aria-disabled="true"`, `data-busy`                      |
| Neither | None of the attributes above                                   | None of the attributes above                             |

Also:

- Native `button` always gets `type` (default `"button"`).
- `required` goes to native `input`, `select` and `textarea`. Other elements get
  `aria-required`.
- `aria-busy` is set only while the control's own `busy` is on.
- Capture listeners block activation as described in
  [research.md § R6](../research.md#r6-soft-state-input-matrix-r-140-8).

## CSS contract

Inside `@layer components`:

- `.atlas-busy` is the scope root.
- `[data-busy][aria-disabled]` uses `cursor: progress`.

Consumers style the states with `data-state`, `data-busy`, `data-loading` and
`data-disabled`.

## Locale contract

| Key            | Default     |
| -------------- | ----------- |
| `busy.loading` | `"Loading"` |

The key is declared in `atlasMessageKeys` and used only from `src/components/Busy/`.
