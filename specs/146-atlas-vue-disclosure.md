# SPEC-146: atlas-vue Disclosure

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId` and `useControllable` from `@atlas-vue/composables` |
| Delivers | `src/components/Disclosure/`: `AtlasDisclosureRoot`, `AtlasDisclosureTrigger`, `AtlasDisclosureContent`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                           |

## Context

A **disclosure** is a button that shows and hides one section of content,
such as "Show details". The content stays in the page flow; nothing floats
above it. It is the simplest open/closed component and follows the WAI-ARIA
disclosure pattern.

## Goals

- A trigger and content linked by `aria-expanded` and `aria-controls`.
- Open state that is controlled or uncontrolled.
- Content that can stay mounted while hidden, for animation or search.

## Out of scope

- Floating content (popovers, menus) and modal content.
- Accordions that coordinate several disclosures.

## Requirements

| ID      | Requirement                                                                                                                                                                                                             |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-146-1 | `AtlasDisclosureRoot` MUST take `defaultOpen` (false, read once), `disabled` and `contentId` (generated when absent), and support `v-model:open`.                                                                       |
| R-146-2 | `AtlasDisclosureTrigger` MUST render a `button` by default with `aria-expanded`, `aria-controls` (the content id) and `data-state="open"` or `"closed"`, and toggle on activation unless disabled.                      |
| R-146-3 | `AtlasDisclosureContent` MUST render with the content id and `data-state`, and be unmounted while closed unless `forceMount`, in which case it MUST stay mounted with `hidden` while closed and set `data-force-mount`. |
| R-146-4 | `disabled` MUST block toggling and set `data-disabled` on every part.                                                                                                                                                   |

## Design

**Files**

```
src/components/Disclosure/
├── index.ts        # exports parts, props types
├── DisclosureRoot.vue  DisclosureTrigger.vue  DisclosureContent.vue
├── disclosure.css  # @layer components { .atlas-disclosure { … } }
└── tests/
```

**Usage**

```vue
<AtlasDisclosureRoot v-model:open="open">
  <AtlasDisclosureTrigger>Show details</AtlasDisclosureTrigger>
  <AtlasDisclosureContent>All regions healthy.</AtlasDisclosureContent>
</AtlasDisclosureRoot>
```

> **D-146-1** Closed content is unmounted by default. _Reason:_ hidden
> content costs nothing and cannot be reached by tab; `forceMount` exists
> for the cases that need it mounted.

> **D-146-2** No dismiss on outside click or Escape. _Reason:_ a disclosure
> is page content, not an overlay; only its trigger closes it.

## Acceptance criteria

| ID       | Check                                                                        | How it runs                                  |
| -------- | ---------------------------------------------------------------------------- | -------------------------------------------- |
| AC-146-1 | Activating the trigger toggles `aria-expanded`, `data-state` and the content | `npm run test` in `packages/libs/atlas-vue/` |
| AC-146-2 | `forceMount` keeps content in the DOM with `hidden` while closed             | component tests                              |
| AC-146-3 | `disabled` blocks toggling                                                   | component tests                              |
| AC-146-4 | Accessibility checks pass for open, closed and disabled                      | component tests with accessibility checks    |

## Risks

| Risk                                         | Mitigation                                                   |
| -------------------------------------------- | ------------------------------------------------------------ |
| Disclosure used for a menu that should float | Docs point menus and floating content to their own families. |
