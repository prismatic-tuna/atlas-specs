# Contract: Indicator family public API

**Owner**: `packages/libs/atlas-vue` (G-6). Consumers import only from the
package root entry `atlas-vue`.

## Exports from the root entry

These are exported through `src/components/Indicator/index.ts` →
`src/components/index.ts` → `src/index.ts`. Each one has JSDoc.

| Name                    | Kind         | Source file                   |
| ----------------------- | ------------ | ----------------------------- |
| `AtlasIndicatorRoot`    | component    | `Indicator/IndicatorRoot.vue` |
| `AtlasIndicator`        | component    | `Indicator/Indicator.vue`     |
| `IndicatorVariants`     | cva function | `Indicator/variants.ts`       |
| `IndicatorVariantProps` | type         | `Indicator/variants.ts`       |
| `IndicatorRootProps`    | type         | `Indicator/variants.ts`       |
| `IndicatorProps`        | type         | `Indicator/variants.ts`       |

These names must not also be exported from `src/types/index.ts`, because the
root `export *` would then be ambiguous.

## Props

Field types and defaults are listed in [../data-model.md](../data-model.md).
The prop names, defaults and union members are this contract. Removing or
renaming any of them is a breaking change.

## Slots

| Part                 | Slot    | Meaning                                          |
| -------------------- | ------- | ------------------------------------------------ |
| `AtlasIndicatorRoot` | default | Host content and indicators                      |
| `AtlasIndicator`     | default | Custom pill content; takes priority over `count` |

## Rendered DOM contract

```html
<!-- AtlasIndicatorRoot -->
<span class="atlas-indicator-root">…host…<!-- indicators --></span>

<!-- AtlasIndicator, count=120, label="120 unread", processing -->
<span
  class="atlas-indicator atlas-indicator--top-end atlas-indicator--danger
             atlas-indicator--md atlas-indicator--rectangular atlas-indicator--pill"
  data-processing=""
>
  <span class="atlas-indicator-ping" aria-hidden="true"></span>
  <span class="atlas-indicator-content" aria-hidden="true">99+</span>
  <span class="atlas-sr-only">120 unread</span>
</span>

<!-- AtlasIndicator, no props (dot, unlabelled) -->
<span class="atlas-indicator … atlas-indicator--dot" aria-hidden="true"></span>
```

| Hook                                 | Values                    | Use                                 |
| ------------------------------------ | ------------------------- | ----------------------------------- |
| class `atlas-indicator--{placement}` | 4 placements              | Positioning                         |
| class `atlas-indicator--{tone}`      | 5 tones                   | Sets `--atlas-indicator-bg` / `-fg` |
| class `atlas-indicator--{size}`      | `sm`, `md`, `lg`          | Dimensions                          |
| class `atlas-indicator--{overlap}`   | `rectangular`, `circular` | Inset                               |
| class `atlas-indicator--{dot\|pill}` | derived                   | Shape                               |
| `data-processing`                    | present / absent          | State                               |

## CSS contract (`Indicator/indicator.css`, `@layer components`)

- `.atlas-indicator-root` has `position: relative`. Its direct child
  `.atlas-indicator` is absolutely positioned using `inset-inline-*` and
  `top`/`bottom` only, with no physical `left`/`right`. The `:dir(rtl)` rules
  flip the translate (R-151-6).
- `.atlas-indicator-ping` animates and has
  `@media (prefers-reduced-motion: reduce) { display: none }` (R-151-5).
- Custom properties consumers may override: `--atlas-indicator-bg`,
  `--atlas-indicator-fg`, `--atlas-indicator-inset` and
  `--atlas-indicator-ring-width` (the last one is a theme token).

## Behaviour guarantees

- The indicator is never a live region. It never sets `role`, `aria-live`
  or `aria-atomic`.
