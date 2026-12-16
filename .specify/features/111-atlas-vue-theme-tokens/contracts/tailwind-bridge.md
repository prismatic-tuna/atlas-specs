# Contract: `atlas-vue/tailwind.css` bridge

**Export**: `atlas-vue/tailwind.css` → `src/styles/tailwind.css` (shipped as source).
**Consumers**: apps using Tailwind CSS 4. Import it after `tailwindcss`, alongside
`atlas-vue/style.css`.

```css
@import "tailwindcss";
@import "atlas-vue/tailwind.css";
```

## Guarantees

1. The file is a single `@theme inline { … }` block with no other rules.
2. Each declaration has the form `--<ns>-atlas-<name>: var(--atlas-<category>-<name>);`:

   | Token category             | Tailwind namespace           | Example utility                                                       |
   | -------------------------- | ---------------------------- | --------------------------------------------------------------------- |
   | `color`                    | `--color-atlas-*`            | `bg-atlas-bg-fill-primary-default`, `text-atlas-text-primary-default` |
   | `radius`                   | `--radius-atlas-*`           | `rounded-atlas-pill`                                                  |
   | `text` (+ `--line-height`) | `--text-atlas-*`             | `text-atlas-2xs` (sets font-size and line-height)                     |
   | `z`                        | none (no Tailwind namespace) | use `z-(--atlas-z-popover)`                                           |

3. The bridge never contains a literal value, so all values come from `tokens.css`.
4. Every referenced `--atlas-*` token is declared in `tokens.css`.
5. Importing the bridge in either order relative to the app's theme does not change any app
   theme variable, such as `--spacing`.

## Stability

Utility names follow token names, and token renames are breaking (see
[tokens-css.md](./tokens-css.md#stability)).
