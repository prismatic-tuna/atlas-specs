# Contract: `atlas-vue/style.css` tokens

**Export**: `atlas-vue/style.css` → `dist/atlas-vue.css`. Its source is
`src/styles/tokens.css`, which `src/styles/atlas-vue.css` inlines.
**Consumers**: any app, with or without Tailwind, and tenant branding at run time.

## Guarantees

1. The output begins with the layer order `@layer theme, base, components, utilities;`.
2. All tokens are declared in `@layer theme` on `:root, :host`, so they also work inside
   shadow roots.
3. Names follow the grammar in [data-model.md](../data-model.md#token). The categories
   are `color`, `radius`, `text` and `z`.
4. Every key of `brandingTokens` is declared, and every `brandingReferences` pair is
   declared verbatim (`name: value;`).
5. Colours are `oklch()` or `color-mix()`. The only exceptions are the `brandingReferences`
   pairs.
6. Every `--atlas-text-<size>` has an `--atlas-text-<size>--line-height`.
7. The file declares no Tailwind theme variables (`--spacing`, `--color-*` other than
   `--color-atlas-*`, `--radius-*`, `--text-*`, `--font-*`, `--breakpoint-*`).
8. The file contains no physical `left`/`right` properties.

## Overriding (tenant / app)

Any rule in a later layer, or unlayered, overrides the tokens without `!important`:

```css
@layer base {
  :root {
    --atlas-color-bg-fill-primary-default: oklch(55% 0.2 150);
  }
}
```

## Stability

Token names are public API. Renaming or removing one is a breaking change for consumers.
Adding a token is non-breaking.
