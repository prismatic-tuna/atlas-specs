# Data Model: atlas-vue actions: Button and Link

There is no persistent storage. The "entities" are the components' public
props, the state they derive, and the attributes those states produce. The
contracts live in [contracts/](./contracts/).

## AtlasButton

### Props (`BaseButtonProps`)

| Prop          | Type                                                        | Default     | Rule                                                                              |
| ------------- | ----------------------------------------------------------- | ----------- | --------------------------------------------------------------------------------- |
| `as`          | `PrimitiveProps["as"]`                                      | `"button"`  | Renders a native `button` by default (R-141-1)                                    |
| `asChild`     | `boolean`                                                   | `false`     | Merges onto the single child; no spinner is rendered (R-141-3)                    |
| `intent`      | `ButtonIntent` = `primary \| secondary \| outline \| ghost` | `primary`   |                                                                                   |
| `size`        | `ButtonSize` = `sm \| md \| lg \| xl`                       | `md`        |                                                                                   |
| `type`        | `button \| submit \| reset`                                 | `button`    | Applied only when the rendered element is a native `button` (D-141-1)             |
| `disabled`    | `boolean \| undefined`                                      | `undefined` | When `undefined`, inherits the form's disabled state through `useDisabledControl` |
| `loading`     | `boolean`                                                   | `false`     | The control's own busy state                                                      |
| `showDelay`   | `number` (ms)                                               | `150`       |                                                                                   |
| `minDuration` | `number` (ms)                                               | `400`       |                                                                                   |
| `ignoreBusy`  | `boolean`                                                   | `false`     | Opts out of the surrounding busy scope only                                       |

Emits: none (R-141-4). Slots: `default`, `icon`, `trailing`, `loading`.

### Derived state (all read through `useDisabledControl` and `useDelayedFlag`)

| State     | Source                                                       | Meaning                                                                |
| --------- | ------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `hard`    | `disabled ?? form.disabled`                                  | Truly disabled. A native `button` gets `disabled` and is not focusable |
| `soft`    | `!hard && (loading \|\| (!ignoreBusy && scope.blocked))`     | Activation blocked, still focusable (D-141-2)                          |
| `spinner` | `useDelayedFlag(loading, { delay: showDelay, minDuration })` | Visual loading only                                                    |

### State transitions: `loading`

```text
idle ──loading=true──▶ blocked (soft, aria-busy, no data-loading)
blocked ──after showDelay──▶ showing (data-loading, spinner unless asChild)
blocked ──loading=false before showDelay──▶ idle   (spinner never shown)
showing ──loading=false──▶ held until minDuration has elapsed ──▶ idle
```

Click blocking starts at the first transition, not when the spinner shows.

### Root attributes

| Attribute                     | When                                                       |
| ----------------------------- | ---------------------------------------------------------- |
| `class`                       | `atlas-button atlas-button--{intent} atlas-button--{size}` |
| `data-intent`, `data-size`    | Always (R-6 in research)                                   |
| `type`                        | Native `button` only                                       |
| `disabled`                    | `hard` and native `button`                                 |
| `aria-disabled="true"`        | `soft`, or `hard` on a non-native element                  |
| `aria-busy="true"`            | `loading && !hard`                                         |
| `data-disabled` / `data-busy` | `hard` / `soft`                                            |
| `data-loading`                | `spinner`                                                  |
| `data-icon` / `data-trailing` | The slot is provided                                       |

## AtlasLink

### Props (`LinkProps`)

| Prop         | Type                   | Default     | Rule                                                                     |
| ------------ | ---------------------- | ----------- | ------------------------------------------------------------------------ |
| `as`         | `PrimitiveProps["as"]` | `"a"`       |                                                                          |
| `asChild`    | `boolean`              | `false`     | For router links; see [contracts/AtlasLink.md](./contracts/AtlasLink.md) |
| `href`       | `string \| undefined`  | —           | Removed while disabled                                                   |
| `active`     | `boolean`              | `false`     |                                                                          |
| `disabled`   | `boolean \| undefined` | `undefined` | Inherits the form's disabled state when `undefined`                      |
| `ignoreBusy` | `boolean`              | `false`     | Additive (research R-6)                                                  |

Emits: `select(event: MouseEvent)` on an enabled click only (R-141-5).

### Root attributes

| Attribute                               | When                                                        |
| --------------------------------------- | ----------------------------------------------------------- |
| `class`                                 | `atlas-link`                                                |
| `href`                                  | `!disabled`                                                 |
| `role="link"`                           | `disabled && href`, so the element keeps its link semantics |
| `aria-current="page"`, `data-active`    | `active`                                                    |
| `aria-disabled="true"`, `data-disabled` | `disabled`                                                  |
| `tabindex="-1"`                         | `disabled`                                                  |
| `data-busy`                             | Inside a blocking busy scope, unless `ignoreBusy`           |

## Validation rules

- `intent` and `size` accept only their union members. TypeScript enforces
  this; cva falls back to the defaults at runtime.
- `type` is never written to a non-`button` root, including with `asChild`.
- The accessible name comes only from the `default` and `icon` slot content.
  The spinner sits inside `aria-hidden="true"` (R-141-2, R-141-3).
