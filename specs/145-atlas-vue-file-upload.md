# SPEC-145: atlas-vue file upload

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family |
| Delivers | `src/components/FileUpload/`: `AtlasFileUploadRoot`, `AtlasFileUploadTrigger`, `AtlasFileUploadDropzone`, `AtlasFileUploadList`, `AtlasFileUploadItem`; each family exported from the root entry                                                                                                                                                                                                                                                                                                           |

## Context

File upload picks files from the device by button or drag and drop, checks
them against type, size and count limits, and lists them. It does not send
them anywhere: the app reads the `File[]` model and uploads it. A real
native `input type="file"` stays inside, so the files also submit with a
plain HTML form.

## Goals

- Pick by button, by keyboard on the drop zone, or by dropping files.
- Reject files that break a limit, and tell the app why.
- A file list the app can restyle.

## Out of scope

- Sending files, progress bars and resumable uploads.
- Image previews and cropping.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-145-1 | `AtlasFileUploadRoot` MUST take `v-model` (`File[]`, default `[]`), `accept`, `multiple` (default false), `maxSize` (bytes per file), `maxFiles`, `name`, `id`, `aria-describedby`, `disabled`, `invalid` and `required`, and render a hidden native file input kept in sync with the model.                                                  |
| R-145-2 | `accept` MUST match extensions (`.pdf`), MIME types (`image/png`) and wildcards (`image/*`), case-insensitively.                                                                                                                                                                                                                              |
| R-145-3 | Files that break `accept`, `maxSize` or `maxFiles` MUST NOT enter the model and MUST be emitted once as `reject` with `{ file, reason }[]`, where reason is `type`, `size` or `count`.                                                                                                                                                        |
| R-145-4 | Without `multiple`, an accepted selection MUST replace the current file; with `multiple`, it MUST append.                                                                                                                                                                                                                                     |
| R-145-5 | `AtlasFileUploadTrigger` (default `button`) MUST open the picker. `AtlasFileUploadDropzone` (default `div`) MUST open the picker on click, Enter or Space, accept dropped files and set `data-dragging` while a drag is over it.                                                                                                              |
| R-145-6 | `AtlasFileUploadList` (default `ul`) MUST expose `files` to its slot or render one `AtlasFileUploadItem` per file. `AtlasFileUploadItem` (default `li`) MUST require `file`, expose `{ file, remove }`, and by default show the file name and its formatted size. A remove control is the app's choice, built in the item slot with `remove`. |
| R-145-7 | Disabled and busy state MUST block picking, dropping and removing.                                                                                                                                                                                                                                                                            |
| R-145-8 | The Root MUST NOT support `asChild`, because it also renders the native input.                                                                                                                                                                                                                                                                |

## Design

**Files**

```
src/components/FileUpload/
├── index.ts         # exports parts, props types
├── FileUploadRoot.vue  FileUploadTrigger.vue  FileUploadDropzone.vue  FileUploadList.vue
├── FileUploadItem.vue
├── file-upload.css  # @layer components { .atlas-file-upload { … } }
└── tests/
```

**Usage**

```vue
<AtlasFileUploadRoot
  v-model="files"
  accept="image/*,.pdf"
  :max-size="5_000_000"
  multiple
  @reject="showErrors"
>
  <AtlasFileUploadDropzone>Drop files or press to choose</AtlasFileUploadDropzone>
  <AtlasFileUploadList />
</AtlasFileUploadRoot>
```

> **D-145-1** Keep a native file input inside. _Reason:_ plain form posts
> and the browser's file dialog keep working; the input is the single
> source the browser trusts.

> **D-145-2** Limits are checked on the client only as a convenience.
> _Reason:_ `accept` and sizes can be bypassed; the server checks again.

## Acceptance criteria

| ID       | Check                                                                                                                                  | How it runs                                  |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-145-1 | Files over `maxSize`, of a wrong type, or over `maxFiles` are emitted in one `reject` with the right reasons and kept out of the model | `npm run test` in `packages/libs/atlas-vue/` |
| AC-145-2 | Single mode replaces, multiple mode appends, and the native input's files match the model                                              | component tests                              |
| AC-145-3 | The drop zone opens the picker on Enter and Space and accepts a drop                                                                   | component tests                              |
| AC-145-4 | Remove takes a file out of the model; disabled blocks pick, drop and remove                                                            | component tests                              |
| AC-145-5 | Accessibility checks pass for empty, with-files, invalid and disabled states                                                           | component tests with accessibility checks    |

## Risks

| Risk                                                                    | Mitigation                                                        |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------- |
| A trigger nested inside a drop zone creates nested interactive elements | Docs show them as siblings; accessibility checks fail on nesting. |
