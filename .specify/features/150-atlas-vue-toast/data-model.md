# Data Model: atlas-vue Toast

All state is client-side and in memory. Nothing is stored. Paths are relative to
`packages/libs/atlas-vue/src/components/Toast/`.

## Entities

### ToastOptions (input to `toast()`)

| Field         | Type                 | Required | Rule                                                                        |
| ------------- | -------------------- | -------- | --------------------------------------------------------------------------- |
| `title`       | `string`             | no       | Rendered in `AtlasToastTitle`; part of the announcement.                    |
| `description` | `string`             | no       | Rendered in `AtlasToastDescription`; part of the announcement.              |
| `variant`     | `ToastVariant`       | no       | Default `neutral`. Chooses polite or assertive announcement.                |
| `duration`    | `number`             | no       | ms. Overrides the provider. `Infinity` keeps the toast open. Must be `> 0`. |
| `action`      | `ToastActionOptions` | no       | See below.                                                                  |

At least one of `title` or `description` should be set; a toast with neither is
shown but not announced.

### ToastActionOptions

| Field     | Type         | Required | Rule                                                                  |
| --------- | ------------ | -------- | --------------------------------------------------------------------- |
| `label`   | `string`     | yes      | Visible button text.                                                  |
| `altText` | `string`     | no       | Defaults to `label`. Must start with `label` (dev warning otherwise). |
| `onClick` | `() => void` | no       | Called before the toast closes.                                       |

### ToastVariant

`"neutral" | "success" | "danger"`. Only `danger` is announced assertively.

### ToastRecord (provider queue entry; was `ToastItem`)

| Field             | Type      | Rule                                                                       |
| ----------------- | --------- | -------------------------------------------------------------------------- |
| `id`              | `string`  | `"<useAtlasId('toast')>-<n>"`, unique per provider, returned by `toast()`. |
| `...ToastOptions` |           | Copied at creation; not changed later.                                     |
| `open`            | `boolean` | `true` at creation; `false` once `dismiss(id)` is called while visible.    |

**Derived**: `visible = queue.slice(0, max)`; `queued = queue.slice(max)`.

### Provider state (`AtlasToastProvider`)

| Field            | Type            | Default / source                                |
| ---------------- | --------------- | ----------------------------------------------- |
| `duration`       | `number`        | prop, default `5000`                            |
| `max`            | `number`        | prop, default `5`; integer `>= 1`               |
| `label`          | `string`        | prop, else `t("toast.label")` → "Notifications" |
| `queue`          | `ToastRecord[]` | `[]`                                            |
| `windowFocused`  | `boolean`       | `document.hasFocus()` on mount; `true` in SSR   |
| `regionPaused`   | `boolean`       | written by the viewport (hover or focus within) |
| `assertiveText`  | `string`        | written by `announce`, rendered by the viewport |
| polite announcer | `useAnnouncer`  | shared polite region                            |

### Root state (`AtlasToastRoot`)

| Field                      | Type           | Source                                              |
| -------------------------- | -------------- | --------------------------------------------------- |
| `variant`                  | `ToastVariant` | prop, default `neutral`                             |
| `open`                     | `boolean`      | `v-model:open`, else `defaultOpen` (default `true`) |
| `duration`                 | `number`       | prop, else provider `duration`                      |
| `titleId`, `descriptionId` | `string`       | `useDescribedByParts("toast")`                      |
| machine                    | see below      | `machine.ts` via `useMachine`                       |

### Toast root context (internal, `context.ts`)

`titleId`, `descriptionId`, `setPartMounted(part, present)`, `close()`. Consumed by
Title, Description, Action and Close. Not exported publicly.

## Relationships

```text
AtlasToastProvider 1 ── * ToastRecord           (queue, ordered)
AtlasToastProvider 1 ── 1 AtlasToastViewport    (renders visible records, assertive region)
ToastRecord        1 ── 0..1 AtlasToastRoot     (only while visible)
AtlasToastRoot     1 ── 0..1 Title / Description / Action / Close
```

`AtlasToastRoot` can also be used directly in the viewport slot, without a record.
In that case its `open` comes from `v-model:open` / `defaultOpen` only.

## State machine (`machine.ts`)

Parallel machine, built with `createMachine`, run with `useMachine`.

### Region `visibility` (drives `data-state`)

| From      | Event    | To        | Effect                                                 |
| --------- | -------- | --------- | ------------------------------------------------------ |
| `open`    | `CLOSE`  | `closing` | set `open` model `false`                               |
| `open`    | `EXPIRE` | `closing` | set `open` model `false`                               |
| `closing` | `EXITED` | `closed`  | emit `update:open(false)`; provider removes the record |
| `closing` | `OPEN`   | `open`    | cancel exit; announce again                            |
| `closed`  | `OPEN`   | `open`    | announce                                               |

- Entering `closing` waits for exit animations (`getAnimations()` settled, or the
  next tick if there are none) and then sends `EXITED`.
- Initial state: `open` if `open` is true at setup, else `closed`.
- `closed` renders `hidden`.

### Region `timer` (drives `data-timer`)

Context: `remaining: number` (ms), `startedAt: number`.

| From      | Event    | Guard    | To        | Action                         |
| --------- | -------- | -------- | --------- | ------------------------------ |
| `idle`    | `OPEN`   | `paused` | `paused`  | `remaining = duration`         |
| `idle`    | `OPEN`   | —        | `running` | `remaining = duration`         |
| `running` | `PAUSE`  | —        | `paused`  | `remaining -= now - startedAt` |
| `running` | `EXPIRE` | —        | `idle`    | —                              |
| `running` | `CLOSE`  | —        | `idle`    | —                              |
| `paused`  | `RESUME` | —        | `running` | —                              |
| `paused`  | `CLOSE`  | —        | `idle`    | —                              |

- `running` entry sets `startedAt = now` and, if `remaining` is finite, a timeout
  that sends `EXPIRE`. `running` exit clears the timeout.
- `paused` is `regionPaused || !windowFocused`; watching it sends `PAUSE` or
  `RESUME`.

## Validation rules

| Rule                                                  | Where              | Source            |
| ----------------------------------------------------- | ------------------ | ----------------- |
| `useToast()` outside a provider throws a named error  | `useToast.ts`      | R-150-2, G-3      |
| `AtlasToastAction` without `altText` is a type error  | `ToastActionProps` | R-150-7, AC-150-4 |
| `altText` starts with the visible label (dev warning) | `ToastAction.vue`  | R-150-7           |
| Records beyond `max` are not rendered                 | viewport           | R-150-3           |
| Non-finite `duration` never expires                   | machine            | R-150-1           |
| `dismiss` of an unknown or closing id does nothing    | provider           | R-150-2           |
