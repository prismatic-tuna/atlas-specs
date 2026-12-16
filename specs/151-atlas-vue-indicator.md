# SPEC-151: atlas-vue Indicator

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                    |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                 |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive` |
| Delivers | `src/components/Indicator/`: `AtlasIndicatorRoot`, `AtlasIndicator`; each family exported from the root entry                                                                                                                                                                                                                                                                                            |

## Context

An **indicator** is a small dot or pill placed on the corner of something
else: an unread count on a bell icon, an online dot on an avatar. It is
decoration unless the app gives it a label; it never announces changes by
itself.

## Goals

- A dot, a count with a maximum ("99+"), or custom text.
- Placement over a host element at any corner.
- Readable to screen readers only when the app labels it.

## Out of scope

- Announcing new counts: that needs a live region or a toast.
- Status text badges inside lists.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-151-1 | `AtlasIndicatorRoot` (default `span`) MUST position its child indicator relative to the host content it wraps.                                                                                                                                                                                                                                                                                |
| R-151-2 | `AtlasIndicator` (default `span`) MUST take `placement` (`top-start`, `top-end`, `bottom-start`, `bottom-end`; default `top-end`), `tone` (`neutral`, `primary`, `success`, `warning`, `danger`; default `danger`), `size` (`sm`, `md`, `lg`; default `md`), `overlap` (`rectangular`, `circular`; default `rectangular`), `count`, `max` (default 99), `showZero`, `processing` and `label`. |
| R-151-3 | Slot content MUST render as a pill and win over `count`. A `count` above `max` MUST show `<max>+`. A zero count MUST render nothing unless `showZero`. With neither, it MUST render a dot.                                                                                                                                                                                                    |
| R-151-4 | Without `label`, the indicator MUST be `aria-hidden="true"`. With `label`, the visible content MUST be hidden from assistive technology and the label rendered as visually hidden text.                                                                                                                                                                                                       |
| R-151-5 | `processing` MUST show a pulse that stops under `prefers-reduced-motion: reduce`.                                                                                                                                                                                                                                                                                                             |
| R-151-6 | Logical placement MUST mirror in right-to-left layouts.                                                                                                                                                                                                                                                                                                                                       |

## Design

**Files**

```
src/components/Indicator/
├── index.ts       # exports parts, props types, variants
├── IndicatorRoot.vue  Indicator.vue
├── indicator.css  # @layer components { .atlas-indicator { … } }
├── variants.ts    # cva(…)
└── tests/
```

**Usage**

```vue
<AtlasIndicatorRoot>
  <AtlasButton intent="ghost" aria-label="Notifications"><AtlasIcon name="Bell" /></AtlasButton>
  <AtlasIndicator :count="unread" label="3 unread notifications" />
</AtlasIndicatorRoot>
```

> **D-151-1** Hidden by default. _Reason:_ most indicators repeat
> information the host already names; a label is an explicit choice.
> Rejected: always reading the number.

## Acceptance criteria

| ID       | Check                                                                           | How it runs                                  |
| -------- | ------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-151-1 | Count, max, zero, dot and slot rules render as specified                        | `npm run test` in `packages/libs/atlas-vue/` |
| AC-151-2 | Without a label the indicator is `aria-hidden`; with one only the label is read | component tests                              |
| AC-151-3 | The pulse is off under reduced motion                                           | style test                                   |
| AC-151-4 | Accessibility checks pass for each tone and placement                           | component tests with accessibility checks    |

## Risks

| Risk                                       | Mitigation                                     |
| ------------------------------------------ | ---------------------------------------------- |
| Teams expect count changes to be announced | Docs state the indicator is not a live region. |
