# Avatar

![Avatar component record showing circular image at six sizes](images/avatar-board.png)

_Paper board "Avatar — component record", approved by Tuan 2026-12-07._

Source: `packages/libs/atlas-vue/src/components/Avatar/Avatar.vue`, `src/types/avatar.ts`, styles in `src/styles/atlas-vue.css`, Storybook story `apps/storybook-vue/src/stories/Avatar.stories.ts`.

## Purpose

Use `AtlasAvatar` to display a person's or entity's image at one of the supported fixed scale sizes. Use adjacent text to identify the person when the image is decorative. It does not provide initials or a fallback UI; use a separately composed fallback when needed.

## Visual specification

| Aspect     | Tokens and values                                                                           |
| ---------- | ------------------------------------------------------------------------------------------- |
| Size       | `--spacing` fallback `0.25rem`, multiplied by 8, 10, 12, 14, 16 or 20 for square dimensions |
| Shape      | `--atlas-radius-pill`                                                                       |
| Image      | `object-fit: cover`                                                                         |
| Layout gap | `--spacing` fallback `0.25rem`, multiplied by 4                                             |

## Screenshots and states

![Avatar default render at mobile, tablet and desktop widths](images/avatar-states.png)

Default story (`components-avatar--default`), captured 2026-11-25 at 2x on mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). Rows show sizes 8 and 20; the Decorate and AsChild stories are covered in the API, not as redundant or misleading visuals.

| State                    | Status                                       |
| ------------------------ | -------------------------------------------- |
| Default                  | supported; image and size variants           |
| Hover, Focus, Active     | not distinct; component has no state styling |
| Disabled, Loading, Error | not supported; Avatar defines no such state  |

## API

Props: `src?: string`; `alt?: string` (default `""`; decorative by default; provide meaningful alt when no adjacent name labels the avatar); `size?: "8" | "10" | "12" | "14" | "16" | "20"` (default `"8"`); `asChild?: boolean` from `PrimitiveProps` (default false, merge root attrs into the single child). Default slot replaces the default `<img>` rendering. No emits are declared; native events fall through.

## CSS and responsive rules

`.atlas-avatar` uses flex alignment and a fixed gap. `.atlas-avatar-image` is block-level, circular, cover-cropped, and square at the selected spacing scale. No responsive breakpoint or interaction selectors are defined; dimensions remain the selected size at all viewports.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasAvatar } from "atlas-vue";
</script>

<template>
  <AtlasAvatar src="/people/ada.png" alt="Ada Lovelace" size="12" />
  <AtlasAvatar src="/people/ada.png" alt="" />
  <AtlasAvatar as-child>
    <img
      src="/people/ada.png"
      alt="Ada Lovelace"
      class="size-20 rounded-full object-cover"
    />
  </AtlasAvatar>
</template>
```

With `asChild`, provide sizing and shape classes on the single slotted child; the Avatar size variant is not applied to that child.

## Change history

| Date       | Change                                                                        |
| ---------- | ----------------------------------------------------------------------------- |
| 2026-11-24 | Initial evidence-based family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- High priority: **AsChild drops avatar sizing and shape**; slotted children must provide their own dimensions and border radius.
- Define and document a fallback treatment for missing or failed images; current component renders only its image unless the consumer supplies slot content.
- Add a visible keyboard focus treatment when the Avatar is used as an interactive child; none is defined by this component.
