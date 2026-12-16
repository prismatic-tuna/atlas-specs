# Contract: `AtlasDialog*` public API

Owner: `atlas-vue` (`packages/libs/atlas-vue`). Consumers import from the root
entry `atlas-vue`. The `Dialog` family is re-exported by
`src/components/index.ts`.

## Exports

| Export                                  | Kind      | Notes                                   |
| --------------------------------------- | --------- | --------------------------------------- |
| `AtlasDialogRoot`                       | component |                                         |
| `AtlasDialogTrigger`                    | component |                                         |
| `AtlasDialogContent`                    | component |                                         |
| `AtlasDialogClose`                      | component |                                         |
| `DialogRootProps`, `DialogContentProps` | types     | from `@atlas-vue/types`                 |
| `DialogState`                           | type      | `"closed" \| "open" \| "closing"` (new) |
| `injectDialogRootContext`               | function  | existing export; unchanged              |

Each export has JSDoc (`exported-jsdoc` lint).

## Rendered DOM contract

| Part    | Element         | Attributes                                                                                                    | Behaviour                                                                                                    |
| ------- | --------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Root    | `div` (or `as`) | `class="atlas-dialog-root"`, `data-state="open\|closed"` (model)                                              | provides context                                                                                             |
| Trigger | `button`        | `type="button"`, `aria-haspopup="dialog"`, `aria-expanded`, `aria-controls={contentId}`, `data-state`         | click → request `open = true`                                                                                |
| Content | `dialog`        | `id={contentId}`, `class="atlas-dialog-content"`, `data-state="closed\|open\|closing"` (machine), `data-side` | opened with `showModal()`; Escape and backdrop press request `open = false`; `close()` after exit animations |
| Close   | `button`        | `type="button"`, `class="atlas-dialog-close"`, busy attrs ignored by default                                  | click → request `open = false`                                                                               |

## Events / model

- `v-model:open` (`update:open`) is the only output. Every open or close
  request goes through it. If the parent does not update its bound value, the
  request is refused.

## CSS contract (`dialog.css`, `@layer components`)

- Selectors: `.atlas-dialog-trigger`, `.atlas-dialog-close` and
  `.atlas-dialog-content`, plus their `::backdrop`.
- State hooks: `[data-state="open"]`, `[data-state="closing"]`,
  `[data-side="start"|"end"]`, and the deprecated `"left"|"right"`.
- Exit motion is defined only inside
  `@media (prefers-reduced-motion: no-preference)`.

## Usage

See the spec's Design → Usage example. The contract does not change it.
