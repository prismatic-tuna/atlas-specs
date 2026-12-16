# Data Model: atlas-vue Dialog

This is a UI library, so there is no persisted data. The "entities" below are
the family's reactive state, props and machine.

## DialogRootContext (provided by `AtlasDialogRoot`, `context.ts`)

| Field        | Type                                        | Source                                            | Rules                                                                                                                   |
| ------------ | ------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `open`       | `Ref<boolean>`                              | `useControllable(v-model:open, defaultOpen)`      | `defaultOpen` is read once at setup (R-148-1). Every write is a _request_; a controlled parent may ignore it (R-148-5). |
| `contentId`  | `Readonly<Ref<string>>`                     | `props.contentId ?? useAtlasId("dialog-content")` | Used as the content `id` and as the trigger's `aria-controls`.                                                          |
| `triggerRef` | `Ref<ComponentPublicInstance \| undefined>` | Set by `AtlasDialogTrigger`                       | Where focus returns (R-148-7).                                                                                          |

## DialogState / machine (`machine.ts`)

`type DialogState = "closed" | "open" | "closing"`. Content's `data-state`
reflects it (R-148-6).

| From      | Event           | To        | Effects                                                                                                                                                  |
| --------- | --------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `closed`  | `OPEN`          | `open`    | entry: `showModal()` if element is a `dialog` and not already open; `topLayer.push`                                                                      |
| `open`    | `CLOSE`         | `closing` | entry: new token; if reduced motion or no finite animations, send `SETTLED`; else wait for `getAnimations().finished`, then `SETTLED` if token unchanged |
| `closing` | `OPEN`          | `open`    | invalidate token; element is still open, so no `showModal()`                                                                                             |
| `closing` | `SETTLED`       | `closed`  | record focus location; `topLayer.pop`; `dialog.close()`; return focus to the trigger if focus was inside the dialog or on `body`                         |
| `open`    | `NATIVE_CLOSED` | `closed`  | browser closed the element: request `open = false`; if still `true` after `nextTick`, `showModal()` again and send `OPEN` (research R3)                  |

Events are sent by `watch(ctx.open, …, { flush: "post" })` (`true` → `OPEN`,
`false` → `CLOSE`) and by the native `close` event (`NATIVE_CLOSED`).
Initial state is `closed`; `onMounted` syncs with the model.

## Props

| Part                          | Prop            | Type                                    | Default                                              | Rule                                 |
| ----------------------------- | --------------- | --------------------------------------- | ---------------------------------------------------- | ------------------------------------ |
| Root                          | `defaultOpen`   | `boolean`                               | `false`                                              | read once                            |
| Root                          | `contentId`     | `string`                                | generated                                            |                                      |
| Root                          | `v-model:open`  | `boolean \| undefined`                  | `undefined` (uncontrolled)                           |                                      |
| Root, Trigger, Content, Close | `as`, `asChild` | `PrimitiveProps`                        | Root `div`, Trigger/Close `button`, Content `dialog` | Content must still render a `dialog` |
| Content                       | `side`          | `"start" \| "end" \| "left" \| "right"` | none (centred modal)                                 | `left`/`right` deprecated, warn once |
| Close                         | `ignoreBusy`    | `boolean`                               | `true`                                               |                                      |

## Validation / dev warnings (development only, once per page load)

| Condition                                              | Warning source                            |
| ------------------------------------------------------ | ----------------------------------------- |
| Content element `localName !== "dialog"`               | `warnIfNotDialog` (new)                   |
| Content has neither `aria-label` nor `aria-labelledby` | `warnIfUnnamedDialog` (new, once-guarded) |
| `side` is `left` or `right`                            | `warnIfDeprecatedDialogSide` (exists)     |
