# Data Model: atlas-vue static families (SPEC-117)

These families have no stored data and no state. The "entities" are each component's props, its rendered DOM, and the single injected value (the icon resolver). Public signatures are in [contracts/components.md](./contracts/components.md).

## IconSize

| Value          | Box (spacing units) | Class            |
| -------------- | ------------------- | ---------------- |
| `sm`           | 4                   | `atlas-icon--sm` |
| `md` (default) | 5                   | `atlas-icon--md` |
| `lg`           | 6                   | `atlas-icon--lg` |
| `xl`           | 8                   | `atlas-icon--xl` |

Validation: TypeScript union `"sm" | "md" | "lg" | "xl"`. Owner: `Icon/iconKey.ts`, with the classes in `Icon/variants.ts`.

## AtlasIconProps

| Field  | Type       | Required | Default | Rule    |
| ------ | ---------- | -------- | ------- | ------- |
| `name` | `string`   | yes      | n/a     | R-117-1 |
| `size` | `IconSize` | no       | `"md"`  | R-117-1 |

## AtlasIconResolver (injected via `AtlasIconKey`)

- Shape: `(props: { name: string; size: IconSize }) => Component | null | undefined`
- Provided by the app: `app.provide(AtlasIconKey, resolver)` (R-117-2).
- Relationship: `AtlasIcon` reads at most one resolver from `inject`. Each family owns its own key; no other family defines one.

### Resolution rules

| Resolver present | Resolver result    | Name is a built-in | Renders            | Dev warning   |
| ---------------- | ------------------ | ------------------ | ------------------ | ------------- |
| yes              | a component        | n/a                | resolved component | none          |
| yes              | `null`/`undefined` | yes                | that built-in      | none          |
| yes              | `null`/`undefined` | no                 | `image-off`        | once per name |
| no               | n/a                | yes                | that built-in      | none          |
| no               | n/a                | no                 | `image-off`        | once per name |

Built-in names (case-sensitive): `Menu`, `X`, `ChevronDown`, `image-off`.

Warning text (exact): `[AtlasIcon] no icon is registered for "<name>".`

Every rendered icon element carries `class="atlas-icon atlas-icon--<size>"`, `aria-hidden="true"`, `focusable="false"`, `data-name="<name>"` and `data-size="<size>"`.

## AtlasSkeleton props

| Field     | Type                  | Default | Rule              |
| --------- | --------------------- | ------- | ----------------- |
| `as`      | `string \| Component` | `"div"` | R-117-4, AC-117-2 |
| `asChild` | `boolean`             | `false` | AC-117-2          |

Rendered: `class="atlas-skeleton"`, `aria-hidden="true"`. Size comes from the consumer's classes, for example `h-4 w-32`.

## AvatarSize

`"8" | "10" | "12" | "14" | "16" | "20"`, in spacing units, default `"8"`. The cva in `Avatar/variants.ts` maps each value to `atlas-avatar--<size>`.

## AvatarProps

| Field     | Type                  | Default                    | Rule     |
| --------- | --------------------- | -------------------------- | -------- |
| `src`     | `string`              | n/a                        | R-117-5  |
| `alt`     | `string`              | `""` (decorative, D-117-2) | R-117-5  |
| `size`    | `AvatarSize`          | `"8"`                      | R-117-5  |
| `as`      | `string \| Component` | `"div"`                    | AC-117-2 |
| `asChild` | `boolean`             | `false`                    | AC-117-2 |

The root renders with `class="atlas-avatar atlas-avatar--<size>"` and `data-size`. The default slot holds `<img class="atlas-avatar-image" :src :alt>`, and slot content replaces it.

## Card parts

| Part               | Class                | Default tag | Props           |
| ------------------ | -------------------- | ----------- | --------------- |
| `AtlasCardRoot`    | `atlas-card`         | `div`       | `as`, `asChild` |
| `AtlasCardHeader`  | `atlas-card-header`  | `div`       | `as`, `asChild` |
| `AtlasCardContent` | `atlas-card-content` | `div`       | `as`, `asChild` |
| `AtlasCardFooter`  | `atlas-card-footer`  | `div`       | `as`, `asChild` |

Relationship: Header, Content and Footer are composed inside Root by the consumer. There is no provide/inject between the parts, and each part renders on its own.

## Styling tokens (R-117-7)

| Family   | Colour tokens (`--atlas-*` only)                                                                                                        | Spacing/radius (theme var + fallback)             |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Icon     | inherits `currentColor`                                                                                                                 | `--spacing`                                       |
| Skeleton | `--atlas-color-bg-surface-tertiary-default`                                                                                             | `--radius-md` (0.375rem), `--animate-atlas-pulse` |
| Avatar   | a `--atlas-*` surface token for the slot background                                                                                     | `--spacing`, `--atlas-radius-pill`                |
| Card     | `--atlas-color-border-inverse-tertiary-default`, `--atlas-color-bg-surface-inverse-slate-default`, `--atlas-color-text-inverse-default` | `--spacing`, `--radius-lg` (0.5rem)               |

## State transitions

None. All four families are stateless (spec Context).
