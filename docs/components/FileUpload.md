# FileUpload

![FileUpload component record showing dropzone, chooser and file items](images/fileupload-board.png)

_Paper board "FileUpload — component record", approved by Tuan 2026-12-07._

Sources: `src/types/file-upload.ts`, `src/types/field.ts`, `src/components/FileUpload/`, `src/styles/atlas-vue.css` and `apps/storybook-vue/src/stories/FileUpload.stories.ts`.

## Purpose

Use FileUpload to select or drop files into a `File[]` model and a synchronized native file input, including native form submission. Uploading, progress and previews belong to the consumer; use the Item slot for custom file presentation. Use a regular Input for non-file values.

## Visual specification

| Aspect           | Actual CSS                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Color            | Dropzone: `--atlas-color-border-secondary-default`, `--atlas-color-bg-surface-primary-default`, `--atlas-color-text-secondary-default`; dragging uses `--atlas-color-border-primary-default` and `--atlas-color-bg-surface-primary-hover`; invalid uses `--atlas-color-border-danger-default`; disabled uses `--atlas-color-bg-surface-tertiary-default` and `--atlas-color-text-tertiary-default`. |
| Trigger and item | Trigger uses primary surface and text with secondary border and `--atlas-color-bg-surface-secondary-hover` on hover. Item uses `--atlas-color-border-tertiary-default`, primary text and secondary size text. Focus outline is `--atlas-color-border-accent-default`.                                                                                                                               |
| Type             | `--font-sans` with system fallback, `var(--text-sm, 0.875rem)` and its line-height token.                                                                                                                                                                                                                                                                                                           |
| Spacing          | `var(--spacing, 0.25rem)` × 3 root gap, × 6 dropzone padding, × 2 block and × 3 inline trigger and item padding.                                                                                                                                                                                                                                                                                    |
| Radius           | `var(--radius-md, 0.375rem)` for Dropzone, Trigger and Item.                                                                                                                                                                                                                                                                                                                                        |
| Transition       | None specified in FileUpload CSS.                                                                                                                                                                                                                                                                                                                                                                   |

## Screenshots and states

![FileUpload default, focused and disabled at mobile, tablet and desktop widths](images/fileupload-states.png)

`components-fileupload--basic` and `components-fileupload--disabled`, captured 2026-11-24 at 2x at 360px, 768px (`md`) and 1280px (`xl`). The Basic story's play function selects two sample files and removes one; the remaining file and Remove button are story content. The default row is blurred after the story interaction.

| State    | Status                                                                                                                             |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Default  | Supported and captured.                                                                                                            |
| Hover    | Supported on Trigger; not captured. Dropzone has no hover-specific rule.                                                           |
| Focus    | Supported and captured on Dropzone.                                                                                                |
| Active   | Not distinct: no `:active` rule. Dragging has its own border and background.                                                       |
| Disabled | Supported and captured.                                                                                                            |
| Loading  | Not supported: upload and progress belong to the consumer.                                                                         |
| Error    | Supported through `invalid`, which changes the Dropzone border; not captured. Rejected files are reported separately via `reject`. |

## API

| Part                          | Prop                              | Default                                                   | Behavior                                                                            |
| ----------------------------- | --------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Root                          | `v-model`                         | `[]`                                                      | `File[]`; emits `update:modelValue`. Synchronizes the native input.                 |
| Root                          | `accept`                          | unset                                                     | Comma-separated extensions, MIME types or wildcard MIME types.                      |
| Root                          | `multiple`                        | `false`                                                   | Allows multiple files; otherwise a successful selection replaces the previous file. |
| Root                          | `maxSize`                         | unset                                                     | Maximum bytes per file.                                                             |
| Root                          | `maxFiles`                        | unset                                                     | Maximum count when multiple is enabled.                                             |
| Root                          | `name`, `id`, `aria-describedby`  | unset                                                     | Native input attributes and field association.                                      |
| Root                          | `disabled`, `invalid`, `required` | unset                                                     | Explicit field state; may also come from a surrounding Field.                       |
| Root                          | `as`                              | `div`                                                     | Root does not support `asChild`: it also renders the input.                         |
| Dropzone, Trigger, List, Item | `as`, `asChild`                   | `div`, `button`, `ul`, `li` respectively; `asChild` false | Render another element or merge into one child.                                     |
| Item                          | `file`                            | required                                                  | File to display.                                                                    |

Root emits `reject` with `{ file, reason }[]`, where reason is `type`, `size`, or `count`. Root, Dropzone and Trigger render default slots. List's default slot receives `files` and otherwise renders Items; Item's slot receives `file` and `remove`, defaulting to name and formatted size. No other emits are declared. Dropzone opens the picker on click, Enter or Space and accepts drops.

## CSS and responsive rules

Root and List use grid; Item uses flex. Dropzone uses `data-dragging`, `data-invalid` and `data-disabled`; Trigger uses `data-disabled`. The hidden native input is 1px square and transparent. No FileUpload-specific breakpoint or reduced-motion rule is specified.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import {
  AtlasFileUploadRoot,
  AtlasFileUploadDropzone,
  AtlasFileUploadTrigger,
  AtlasFileUploadList,
} from "atlas-vue";

const files = ref<File[]>([]);
</script>

<template>
  <AtlasFileUploadRoot v-model="files" name="documents" accept=".pdf" multiple>
    <AtlasFileUploadDropzone>Drop PDF files here</AtlasFileUploadDropzone>
    <AtlasFileUploadTrigger>Choose files</AtlasFileUploadTrigger>
    <AtlasFileUploadList />
  </AtlasFileUploadRoot>
</template>
```

## Change history

| Date       | Change                                                                   |
| ---------- | ------------------------------------------------------------------------ |
| 2026-11-24 | Documented existing FileUpload behavior and captured states (ATLAS-139). |

## Recommended follow-ups

- Consider distinct Dropzone hover and active styles; neither is defined today.
- Check long file names on narrow screens: Item uses a flex row without an explicit wrapping or truncation rule.
- Review Trigger's unconditional `:hover` rule, which does not exclude disabled controls.
