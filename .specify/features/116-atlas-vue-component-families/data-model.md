# Data model: atlas-vue component family contract

This feature has no persistent storage. The "entities" are the source artefacts that the
lint rules and the check script reason about, plus the one data file this feature adds,
the legacy baseline.

## Family

A folder directly under `packages/libs/atlas-vue/src/components/`, apart from
`Primitive` and `index.ts`. Families are discovered from disk and never listed by hand
(R-116-12).

| Field        | Source                                                 | Rule                                                                                          |
| ------------ | ------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `name`       | folder name, PascalCase (`Card`, `RadioGroup`)         | `^[A-Z][A-Za-z0-9]*$`                                                                         |
| `slug`       | `name` in kebab-case (`card`, `radio-group`)           | Used in the CSS file name, class names, tokens and message keys.                              |
| `entry`      | `<Family>/index.ts`                                    | Required (R-116-1).                                                                           |
| `stylesheet` | `<Family>/<slug>.css`                                  | Required (R-116-4).                                                                           |
| `variants`   | `<Family>/variants.ts`                                 | Required if `entry` exports any `*Variants` (R-116-5).                                        |
| `messages`   | `<Family>/messages.ts`                                 | Required if any part calls `t(...)` (R-116-7).                                                |
| `parts`      | `<Family>/*.vue`                                       | At least one.                                                                                 |
| `tests`      | `<Family>/tests/**/*.test.ts`                          | At least one, and at least one must call `expectAccessible` (R-116-8, AC-116-4).              |
| `logic`      | other `<Family>/*.ts` (`context.ts`, `use<Family>…ts`) | Family-local feature logic (R-116-10). Exported from `entry` only if another family needs it. |

**Relationships**

- A Family has 1..n **Parts**, 0..1 **VariantSet**, 0..1 **MessageSet** and 1
  **Stylesheet**.
- It may import other Families, but only through their `entry` (R-116-9, D-116-2).
- It is listed exactly once in `src/components/index.ts` (`export * from "./<Family>";`),
  and its stylesheet is imported exactly once in `src/styles/atlas-vue.css`.

## Part

A public Vue component in a family.

| Field                     | Rule                                                                                                                                                                                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| file                      | `<Family>/<Family><Part>.vue`, or `<Family>/<Family>.vue` for a single-part family                                                                                                                                       |
| export name               | `Atlas<Family><Part>`, or `Atlas<Family>` (R-116-3)                                                                                                                                                                      |
| `defineOptions({ name })` | equals the export name (R-116-3)                                                                                                                                                                                         |
| props                     | extend `PrimitiveProps` (`as`, `asChild`) from `@atlas-vue/primitive`. If the element is fixed for accessibility, it is exempt, and the exemption is stated in the part's JSDoc with `@fixedElement <reason>` (R-116-2). |
| root render               | `<AtlasPrimitive>`, unless it is `@fixedElement`                                                                                                                                                                         |
| root class                | `atlas-<slug>` for the root part, `atlas-<slug>-<part>` for the others                                                                                                                                                   |
| state                     | exposed as `data-*` attributes only (R-116-6)                                                                                                                                                                            |

## Stylesheet

| Field           | Rule                                                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| layer           | every rule sits inside `@layer components { … }` (R-116-4)                                                                 |
| class selectors | `atlas-<slug>[-<part>][--<modifier>]`. A modifier never encodes state (R-116-6).                                           |
| colour values   | only `var(--atlas-*)`, or `color-mix()` over `var(--atlas-*)` and the keywords `transparent`, `currentColor` and `inherit` |
| theme values    | `var(--spacing…)`, `var(--radius-*)` and `var(--font-*)` must have a fallback                                              |
| family tokens   | `--atlas-<slug>-*` used here must be declared here                                                                         |
| properties      | logical only (R-116-11)                                                                                                    |

## VariantSet

`variants.ts` exports one or more `const <part>Variants = cva(base, { variants, defaultVariants })`,
plus `type <Part>VariantProps = VariantProps<typeof <part>Variants>`. Part props extend
these types. `index.ts` re-exports the variants and their types (R-116-1, R-116-5).

## MessageSet

`messages.ts` does two things:

- augments `AtlasMessages` with
  `declare module "@atlas-vue/locale" { interface AtlasMessages { "<slug>.<name>": string } }`
- exports nothing at runtime

Every key used in `t("<slug>.<name>", "<default>")` inside the family must be declared
here, and every declared key must be used. `vue-tsc` enforces the first through the
`AtlasMessages` key type. The layout check enforces the second.

## LegacyBaseline (`scripts/family-baseline.json`)

```text
{
  "$comment": "Closed list. Entries may only be removed. New families may not be added.",
  "families": {
    "Card": ["stylesheet", "types", "tests", "registration"],
    "Busy": ["stylesheet", "types", "logic", "tests"]
    // …
  }
}
```

| Field     | Rule                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------ |
| keys      | must be existing family folders. An unknown key is an error.                                     |
| values    | non-empty arrays of check IDs taken from [check-families](contracts/check-families.md#check-ids) |
| staleness | an entry listing a check the family now passes is an error, so the entry must be trimmed         |
| absence   | a missing or unparseable file is an error (G-3)                                                  |

**Lifecycle for each family**

1. `legacy (n checks)`
2. `legacy (n-1 checks)`, then fewer, as the family is migrated
3. `conforming`: the entry is removed

The reverse direction is never allowed. A family's state only moves towards
conforming.
