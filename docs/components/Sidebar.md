# Sidebar

![Sidebar component record showing desktop aside and mobile drawer](images/sidebar-board.png)

_Paper board "Sidebar — component record", approved by Tuan 2026-12-07._

Source: `components/Sidebar/Sidebar.vue`, `SidebarContent.vue`, `types/sidebar.ts`; CSS in `styles/atlas-vue.css`; Storybook `Sidebar.stories.ts`.

## Purpose

Use for grouped application navigation: a persistent aside on desktop and modal drawer on smaller screens. Use `AtlasNavbar` for site-level top navigation.

## Visual specification

| Aspect       | Tokens actually used                                                                                      |
| ------------ | --------------------------------------------------------------------------------------------------------- |
| Surface/text | `--atlas-color-bg-surface-inverse-secondary-default` and semantic text/border tokens in Sidebar selectors |
| Spacing/type | Shared `--spacing` and typography variables where specified in Sidebar CSS                                |
| Drawer       | Dialog styles and logical `side="start"` placement                                                        |

## Screenshots and states

![Sidebar aside on desktop at xl](images/sidebar-desktop.png)

![Sidebar mobile drawer open](images/sidebar-mobile-drawer-open.png)

Desktop aside at 1280px and mobile drawer open at 360px, 2x, Storybook `components-sidebar--default`, captured 2026-11-25. The mobile drawer was opened by clicking the actual trigger. Tablet is not captured; the component follows the same drawer layout as mobile. Hover, focus and active are not shown because this family image documents layout modes; disabled is inherited per NavigationItem. Loading/error are not supported.

## API

Props: `groups: SidebarGroup[]` (default `[]`), `label` (default localized “Sidebar”), `menuLabel` (“Open sidebar”), `closeLabel` (“Close sidebar”), `headingLevel` (2–6, default 2), `defaultOpen` (false, initial state read once). `v-model:open` controls state and emits `update:open`. Slots: `trigger`, `brand`, default content, `footer`. The same slot content renders in aside and drawer; avoid fixed IDs. `SidebarGroup` has optional label and items; `SidebarItem` extends NavigationItem with optional string/number badge.

## CSS and responsive rules

Persistent aside appears at `lg` (64rem); below, a dialog drawer is toggled by the trigger. ResizeObserver closes an open drawer when the aside becomes visible. Drawer placement uses logical `start`. Aside content may scroll according to its container rules; no text truncation behavior is declared. The component includes open/close labels and modal dialog semantics.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasSidebar } from "atlas-vue";
const groups = [
  { label: "Workspace", items: [{ name: "Projects", href: "/projects" }] },
];
</script>
<template>
  <AtlasSidebar :groups="groups" label="Workspace navigation" />
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- Add a dedicated drawer-open capture; current image only shows closed state on mobile/tablet.
- Confirm responsive overflow and long group-label handling; no explicit wrapping/truncation contract is documented.
- Audit physical edge declarations in composed drawer styles; this component requests logical `start` placement.
