# Contract: component family layout

This is the contract a family must meet. It is enforced by
[`domain-imports`](domain-imports.md), the [i18n lint](i18n-lint.md),
[`check-families`](check-families.md), `vue-tsc` and the family's own tests. Field-level
rules are in [data-model.md](../data-model.md).

## Folder

```text
src/components/<Family>/
├── index.ts                 # REQUIRED: public parts, props types, variants (and shared logic, if any)
├── <Family><Part>.vue …     # REQUIRED: ≥1 part
├── <slug>.css               # REQUIRED: @layer components
├── variants.ts              # REQUIRED iff index.ts exports *Variants
├── messages.ts              # REQUIRED iff any part calls t()
├── context.ts / use*.ts     # OPTIONAL: family-local logic
└── tests/*.test.ts          # REQUIRED: includes expectAccessible() for every documented state
```

## Rules by requirement

| Req      | Rule                                                                                                                                                        | Enforced by                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| R-116-1  | Types, CSS and messages live only in the family folder. `index.ts` exports the public surface.                                                              | `check-families` (`entry`, `types`), `domain-imports` (no `@atlas-vue/types`) |
| R-116-2  | Every part renders `AtlasPrimitive` with `as` and `asChild`, or carries `@fixedElement <reason>` in its JSDoc                                               | `check-families` (`primitive`)                                                |
| R-116-3  | Export `Atlas<Family><Part>` (or `Atlas<Family>`) with a matching `defineOptions({ name })`                                                                 | `check-families` (`naming`)                                                   |
| R-116-4  | `<slug>.css` in `@layer components`, with `atlas-<slug>…` classes, `--atlas-*` colours, theme variables with a fallback, and family tokens declared locally | `check-families` (`stylesheet`)                                               |
| R-116-5  | Variants defined with `cva` in `variants.ts`, and props typed with `VariantProps`                                                                           | `check-families` (`variants`), `vue-tsc`                                      |
| R-116-6  | Style-visible state uses `data-*`, never modifier classes                                                                                                   | `check-families` (`stylesheet`)                                               |
| R-116-7  | Text comes from `useLocale().t("<slug>.<name>", "<default>")`, and keys are declared in `messages.ts`                                                       | i18n lint, `vue-tsc`, `check-families` (`messages`)                           |
| R-116-8  | WCAG 2.2 AA, with axe run on every documented state, plus explicit keyboard and focus tests                                                                 | family tests, `check-families` (`tests`)                                      |
| R-116-9  | Only allowed imports                                                                                                                                        | `domain-imports`                                                              |
| R-116-10 | Single-family logic stays in the folder                                                                                                                     | `check-families` (`logic`), `domain-imports`                                  |
| R-116-11 | Logical CSS properties only                                                                                                                                 | `check-families` (`stylesheet`)                                               |
| R-116-12 | Adding a family touches only its folder, one line in `components/index.ts` and one `@import` line in `styles/atlas-vue.css`                                 | `check-families` (`registration`). There are no family lists anywhere else.   |

## Registration

Each family is registered in exactly two places, one line each:

```ts
// src/components/index.ts
export * from "./<Family>";
```

```css
/* src/styles/atlas-vue.css */
@import "../components/<Family>/<slug>.css" layer(components);
```

`check-families` fails if either line is missing, duplicated, or points to a folder that
doesn't exist.
