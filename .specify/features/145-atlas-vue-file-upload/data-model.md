# Data Model: atlas-vue file upload

Everything here is client-side, in-memory component state. Nothing is stored or sent. The type source is `packages/libs/atlas-vue/src/types/file-upload.ts`.

## Entities

### Model: `File[]` (`v-model` on `AtlasFileUploadRoot`)

| Field | Type     | Rules                                                                                                                                                  |
| ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| value | `File[]` | Default `[]`. Only files that pass every limit can enter it (R-145-3). It is compared by object identity, so `remove(file)` removes that exact `File`. |

**Invariant**: after every change, the hidden native input's `files` holds the same `File` objects in the same order (R-145-1, D-145-1).

### `FileUploadRootProps`

Extends `FieldControlProps` without `asChild` (R-145-8).

| Field                             | Type              | Default     | Validation / meaning                                                                                                                           |
| --------------------------------- | ----------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `as`                              | tag/component     | `"div"`     | The Root element.                                                                                                                              |
| `accept`                          | `string?`         | —           | A comma-separated list of rules. Each rule is trimmed and lowercased, and blank rules are dropped. An empty list accepts every file (R-145-2). |
| `multiple`                        | `boolean`         | `false`     | `false` means replace; `true` means append (R-145-4).                                                                                          |
| `maxSize`                         | `number?` (bytes) | —           | Applies to each file. If `file.size > maxSize`, the reason is `size`.                                                                          |
| `maxFiles`                        | `number?`         | —           | Total number of files after the selection, used only when `multiple` is on. Without `multiple` the limit is 1.                                 |
| `name`                            | `string?`         | —           | The native input's `name`, used in form posts.                                                                                                 |
| `id`, `aria-describedby`          | `string?`         | —           | Merged with the surrounding Field by `useFieldControl`.                                                                                        |
| `disabled`, `invalid`, `required` | `boolean?`        | `undefined` | `undefined` means the value is inherited from the Field or Form.                                                                               |

### `FileRejection`

| Field    | Type                          | Rules                                                                                                         |
| -------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `file`   | `File`                        | The rejected file.                                                                                            |
| `reason` | `"type" \| "size" \| "count"` | Checks run in the order type, then size, then count, and the first failure wins. One entry per rejected file. |

### `FileUploadItemProps`

Extends `PrimitiveProps`.

| Field  | Type          | Rules               |
| ------ | ------------- | ------------------- |
| `as`   | tag/component | Default `"li"`.     |
| `file` | `File`        | Required (R-145-6). |

### `FileUploadRootContext` (provided by the Root, injected by the parts)

| Field             | Type                                 | Change                                                                         |
| ----------------- | ------------------------------------ | ------------------------------------------------------------------------------ |
| `files`           | `Readonly<Ref<File[]>>`              | Existing.                                                                      |
| `disabled`        | `Readonly<Ref<boolean>>`             | Existing. Hard disabled only; drives `data-disabled`.                          |
| `blocked`         | `Readonly<Ref<boolean>>`             | **New.** `disabled` or busy scope `blocked` (R-145-7; research R-1).           |
| `invalid`         | `Readonly<Ref<boolean>>`             | Existing.                                                                      |
| `describedBy`     | `Readonly<Ref<string \| undefined>>` | Existing.                                                                      |
| `open()`          | `void`                               | Does nothing when `blocked`.                                                   |
| `addFiles(files)` | `void`                               | Does nothing when `blocked`. Otherwise validates, emits and updates the model. |
| `remove(file)`    | `void`                               | Does nothing when `blocked`.                                                   |

### Dropzone local state

| Field      | Type      | Rules                                                                                                                                                     |
| ---------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dragging` | `boolean` | Becomes true on `dragenter` only when not `blocked`. Becomes false on `drop`, or on `dragleave` to an element outside the zone. Shown as `data-dragging`. |

## Relationships

```text
AtlasFieldRoot (optional) ──provides──▶ AtlasFileUploadRoot ──provides FileUploadRootContext──▶ Trigger, Dropzone, List, Item
AtlasBusyScope / AtlasForm (optional) ──busy scope──▶ Root.blocked
AtlasFileUploadList ──renders 0..n──▶ AtlasFileUploadItem (one per model file, unless slot overrides)
Root ──owns 1──▶ hidden <input type="file"> (sync target)
```

## State transitions

### `addFiles(incoming)`

This is used by the input's `change` event and by drops.

```text
blocked ───────────────────────────────▶ no-op (no emit, model unchanged)
otherwise:
  current := multiple ? model : []
  limit   := multiple ? (maxFiles ?? ∞) : 1
  for each file in incoming (in order):
    !accept(file)            → rejected += {file, "type"}
    maxSize && size > maxSize → rejected += {file, "size"}
    |current|+|accepted| ≥ limit → rejected += {file, "count"}
    else                     → accepted += file
  rejected ≠ ∅ → emit reject(rejected)   # exactly once
  accepted ≠ ∅ → model := current ++ accepted
  else         → model unchanged         # single mode keeps its file when all are rejected
  sync(model) → native input.files := model
```

### `remove(file)`

```text
blocked → no-op
else    → model := model without file (by identity) → watcher syncs native input
```

### Dropzone

```text
idle ──dragenter (not blocked)──▶ dragging ──drop──▶ idle (+ addFiles)
dragging ──dragleave outside zone──▶ idle
any ──click / Enter / Space──▶ open() (no-op when blocked)
```
