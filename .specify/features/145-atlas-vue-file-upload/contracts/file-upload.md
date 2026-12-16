# Contract: FileUpload family (public UI API)

**Owner**: `atlas-vue` (G-6)

**Entry**: root export `atlas-vue`. Each part is re-exported from `src/components/FileUpload/index.ts` through `src/components/index.ts`.

**Types**: `FileUploadRootProps`, `FileUploadItemProps` and `FileRejection` are exported from the root entry and from the family index. Field-level detail is in [data-model.md](../data-model.md).

## Common to all parts

- Every part except the Root takes `as` and `asChild` (`PrimitiveProps`).
- Every part must sit inside `AtlasFileUploadRoot`. Outside a Root, context injection fails.
- "Blocked" means hard-disabled (the `disabled` prop, Field or Form) **or** inside a busy `AtlasBusyScope` or `AtlasForm`. While blocked, picking, dropping and removing do nothing (R-145-7).

## `AtlasFileUploadRoot`

| Kind       | Contract                                                                                                                                                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Element    | `as` (default `div`) with class `atlas-file-upload`. **No `asChild`** (R-145-8).                                                                                                                                                                                         |
| Props      | `v-model: File[]` (default `[]`), `accept`, `multiple` (default `false`), `maxSize`, `maxFiles`, `name`, `id`, `aria-describedby`, `disabled`, `invalid`, `required`                                                                                                     |
| Emits      | `update:modelValue(File[])` and `reject(FileRejection[])`. `reject` fires at most once per selection or drop, and only when at least one file was rejected.                                                                                                              |
| Slot       | `default` (no props)                                                                                                                                                                                                                                                     |
| Renders    | After the slot, a hidden `<input type="file" class="atlas-file-upload-input" tabindex="-1" aria-hidden="true">`. It carries `name`, `accept`, `multiple`, `id`, `required`, `disabled`, `aria-invalid` and `aria-describedby`, and its `files` always matches the model. |
| ARIA       | `role="group"` and `aria-labelledby` only when inside an `AtlasFieldRoot` that has a label.                                                                                                                                                                              |
| Data attrs | `data-disabled`, `data-invalid`                                                                                                                                                                                                                                          |

## `AtlasFileUploadTrigger`

| Kind       | Contract                                                                                                           |
| ---------- | ------------------------------------------------------------------------------------------------------------------ |
| Element    | `as` (default `button`, with `type="button"`) and class `atlas-file-upload-trigger`                                |
| Behaviour  | Click opens the native picker. A native `<button>` is `disabled` when hard-disabled and `aria-disabled` when busy. |
| ARIA       | Inherits `aria-describedby` from the Root.                                                                         |
| Data attrs | `data-disabled`, `data-busy`                                                                                       |
| Slot       | `default`                                                                                                          |

## `AtlasFileUploadDropzone`

| Kind             | Contract                                                                                                                                                   |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Element          | `as` (default `div`) and class `atlas-file-upload-dropzone`. Has `role="button"`, and `tabindex="0"` (`-1` when disabled).                                 |
| Behaviour        | Click, Enter or Space opens the picker; Space and Enter call `preventDefault`. A drop calls `addFiles(dataTransfer.files)`.                                |
| Data attrs       | `data-dragging` (only while a drag is over the zone and it is not blocked), `data-invalid`, `data-disabled`, `data-busy`                                   |
| ARIA             | `aria-describedby` from the Root, and `aria-disabled` when disabled or busy. Its accessible name comes from the slot content.                              |
| Slot             | `default`                                                                                                                                                  |
| Composition rule | **Do not nest** a Trigger or any other interactive element inside it. Place them side by side. Accessibility tests fail on nesting (`nested-interactive`). |

## `AtlasFileUploadList`

| Kind    | Contract                                                                                           |
| ------- | -------------------------------------------------------------------------------------------------- |
| Element | `as` (default `ul`) and class `atlas-file-upload-list`                                             |
| Slot    | `default({ files: File[] })`. With no slot content, it renders one `AtlasFileUploadItem` per file. |

## `AtlasFileUploadItem`

| Kind            | Contract                                                                                                                               |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Element         | `as` (default `li`) and class `atlas-file-upload-item`                                                                                 |
| Props           | `file: File` (required)                                                                                                                |
| Slot            | `default({ file: File, remove: () => void })`. `remove` does nothing while the Root is blocked.                                        |
| Default content | `<span class="atlas-file-upload-item-name">{file.name}</span>` and `<span class="atlas-file-upload-item-size">{localized size}</span>` |
| Remove control  | There is no built-in one. The app builds it in the slot with `remove` (R-145-6).                                                       |

## `accept` matching (R-145-2)

Matching is case-insensitive, and the rules are comma-separated.

| Rule form        | Matches when                                    |
| ---------------- | ----------------------------------------------- |
| `.pdf`           | the lowercased `file.name` ends with `.pdf`     |
| `image/png`      | the lowercased `file.type` equals `image/png`   |
| `image/*`        | the lowercased `file.type` starts with `image/` |
| (empty / absent) | always                                          |

## Locale keys

These keys are added to `atlasMessageKeys`. Override them with `installLocale` / `provideAtlasLocale` (`messages` or `resolveMessage`).

| Key                        | Default     | Params                      | Used when       |
| -------------------------- | ----------- | --------------------------- | --------------- |
| `fileUpload.sizeBytes`     | `{size} B`  | `size`, `bytes`             | `bytes < 1024`  |
| `fileUpload.sizeKilobytes` | `{size} KB` | `size` (1 decimal), `bytes` | `bytes < 1024²` |
| `fileUpload.sizeMegabytes` | `{size} MB` | `size` (1 decimal), `bytes` | otherwise       |

## CSS hooks

The styles live in `src/components/FileUpload/file-upload.css`, inside `@layer components`, and are pulled into the shipped `style.css` and `tailwind.css`. The stable selectors are:

- Classes: `.atlas-file-upload`, `-input`, `-dropzone`, `-trigger`, `-list`, `-item`, `-item-name` and `-item-size`.
- State attributes: `[data-dragging]`, `[data-invalid]`, `[data-disabled]` and `[data-busy]`.

## Security note

`accept`, `maxSize` and `maxFiles` only help the user (D-145-2). The receiving server must check the files again.
