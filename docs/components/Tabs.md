# Tabs

![Tabs component record showing selected tab, panel and keyboard focus](images/tabs-board.png)

_Paper board "Tabs — component record", approved by Tuan 2026-12-07._

Source: `components/Tabs/`, `types/tabs.ts`, and tab styles in `styles/atlas-vue.css`; Storybook `Tabs.stories.ts`.

## Purpose

Use for switching among related panels in one view with WAI-ARIA tab semantics and keyboard navigation. Use links when changing route/page rather than panel content.

## Visual specification

| Aspect             | Tokens actually used                                                                                                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Text and underline | `--atlas-color-text-secondary-default`, `--atlas-color-text-primary-default`, `--atlas-color-text-accent-default`, `--atlas-color-border-subtle`, `--atlas-color-border-primary-default` |
| Type               | `--text-sm` and paired line height; inherited sans font                                                                                                                                  |
| Spacing            | `var(--spacing, 0.25rem)` multiples                                                                                                                                                      |

## Screenshots and states

![Tabs states at mobile, md, and xl](images/tabs-states.png)

Default and focus captured from `components-tabs--default` at 360/768/1280px, 2x, 2026-11-25. Focus targets the unselected Security tab. Hover and active are omitted because neither produced a visible difference on that unselected trigger. The capture crop excludes the adjacent “After tabs” story fixture. Disabled is supported on individual triggers but not shown; loading/error are not supported by Tabs.

## API

Root: `defaultValue`, `orientation` (`horizontal` default), `activationMode` (`automatic` default), `dir` (computed direction if omitted), `baseId`, `unmountOnHide` (false); `v-model` value emits `update:modelValue`. Root slot receives `value`. List: `loop` (true), primitive `as`/`asChild`; default slot. Trigger: required `value`, optional `disabled` (unset); default slot. Content: required `value`, `forceMount` false; default slot. Primitive roots default to `div`, triggers to `button`; List defaults to `div`.

## CSS and responsive rules

If two panels briefly share a value while one replaces the other, the trigger keeps its `aria-controls` link until the last panel for that value unmounts. Use unique values for panels that remain mounted together.

Horizontal list is flex with bottom border; vertical root/list becomes column with inline-end border. No breakpoint-specific behavior, wrapping or overflow handling is implemented. Trigger exposes active/disabled state and focus-visible outline. `unmountOnHide` removes inactive panel contents while retaining panel element; `forceMount` suppresses hidden behavior for consumer-managed visibility.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasTabsRoot,
  AtlasTabsList,
  AtlasTabsTrigger,
  AtlasTabsContent,
} from "atlas-vue";
</script>
<template>
  <AtlasTabsRoot default-value="profile"
    ><AtlasTabsList aria-label="Settings"
      ><AtlasTabsTrigger value="profile"
        >Profile</AtlasTabsTrigger
      ></AtlasTabsList
    ><AtlasTabsContent value="profile"
      >Profile settings</AtlasTabsContent
    ></AtlasTabsRoot
  >
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- Add explicit small-screen overflow/wrapping behavior for long horizontal tab lists.
- Capture disabled trigger and focus directly on a trigger; loading/error do not apply.
- Hover and active interactions on a trigger have no distinct visible styling in the current implementation.
