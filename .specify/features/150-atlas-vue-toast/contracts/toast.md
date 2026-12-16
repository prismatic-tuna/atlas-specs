# Contract: Toast family public API

Owner: `atlas-vue` (G-6). Exported from the family `index.ts`
(`src/components/Toast/index.ts`) and from the package root entry. Internal files
(`context.ts`, `machine.ts`) are not exported.

## Exports

| Export                                                                                                                                                   | Kind         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `AtlasToastProvider`, `AtlasToastViewport`, `AtlasToastRoot`, `AtlasToastTitle`, `AtlasToastDescription`, `AtlasToastAction`, `AtlasToastClose`          | components   |
| `useToast`                                                                                                                                               | composable   |
| `toastVariants`                                                                                                                                          | cva function |
| `ToastVariant`, `ToastOptions`, `ToastProviderProps`, `ToastViewportProps`, `ToastRootProps`, `ToastActionProps`, `ToastCloseProps`, `ToastVariantProps` | types        |

Removed from `@atlas-vue/composables`: `useToast`, `injectToastContext`,
`provideToastContext` (moved into the family). The root entry still exports
`useToast`. `injectToastRootContext` is no longer exported from the family
`index.ts`.

## `useToast()`

```ts
function useToast(): {
  toast(options: ToastOptions): string; // returns the toast id
  dismiss(id: string): void;
};
```

- Throws `Error("useToast() must be called inside <AtlasToastProvider>")` when no
  provider is an ancestor.
- `toast()` appends to the queue. The toast becomes visible when fewer than `max`
  toasts are ahead of it.
- `dismiss(id)` removes a queued toast at once, closes a visible one through its
  exit animation, and ignores unknown ids.

## `AtlasToastProvider`

| Prop       | Type     | Default                              |
| ---------- | -------- | ------------------------------------ |
| `duration` | `number` | `5000` (`Infinity` = stays open)     |
| `max`      | `number` | `5`                                  |
| `label`    | `string` | `t("toast.label")` → "Notifications" |

Slots: `default`. Renders no element of its own.

## `AtlasToastViewport`

Props: `PrimitiveProps` (`as` default `"div"`, `asChild`).

Renders (in the top-layer host):

- A visually hidden assertive region: `role="alert"`, `aria-live="assertive"`,
  `aria-atomic="true"`.
- The region element: `role="region"`, `aria-label` = provider `label`,
  `popover="manual"` where supported, `hidden` when there is nothing to show.
  It contains an `ol` of visible toasts (each an `li` `AtlasToastRoot`).

Slot `default`, scoped: `{ toasts: ToastRecord[] }` (visible toasts only). It
replaces the default `li` rendering inside the `ol`.

Hovering the region or focusing inside it pauses every toast.

## `AtlasToastRoot`

| Prop / model     | Type                                 | Default             |
| ---------------- | ------------------------------------ | ------------------- |
| `variant`        | `"neutral" \| "success" \| "danger"` | `"neutral"`         |
| `defaultOpen`    | `boolean`                            | `true`              |
| `duration`       | `number`                             | provider `duration` |
| `v-model:open`   | `boolean`                            | uncontrolled        |
| `as` / `asChild` | `PrimitiveProps`                     | `"li"`              |

Attributes: `tabindex="0"`, `aria-labelledby` (title), `aria-describedby`
(description), `data-state="open|closing|closed"`, `data-timer`,
`data-variant`, `class` from `toastVariants`. `hidden` when `closed`.

Keyboard: `Escape` on the root or inside it closes the toast.

## `AtlasToastTitle`, `AtlasToastDescription`

Props: `PrimitiveProps` (`as` default `"div"`). Each sets its id so the root can
reference it, and registers its presence with the root.

## `AtlasToastAction`

| Prop             | Type             | Default                              |
| ---------------- | ---------------- | ------------------------------------ |
| `altText`        | `string`         | **required** (type error if missing) |
| `ignoreBusy`     | `boolean`        | `true`                               |
| `as` / `asChild` | `PrimitiveProps` | `"button"`                           |

`aria-label` = `altText`. Click runs listeners, then closes the toast. In
development, warns if `altText` does not start with the visible text.

## `AtlasToastClose`

| Prop             | Type             | Default                           |
| ---------------- | ---------------- | --------------------------------- |
| `label`          | `string`         | `t("toast.closeLabel")` → "Close" |
| `ignoreBusy`     | `boolean`        | `true`                            |
| `as` / `asChild` | `PrimitiveProps` | `"button"`                        |

Default slot: `<AtlasIcon name="X" />` (decorative). Click closes the toast.

## Messages

| Key                | Default         |
| ------------------ | --------------- |
| `toast.label`      | "Notifications" |
| `toast.closeLabel` | "Close"         |

Declared on `AtlasMessages` in `messages.ts`; read through `useLocale().t`.

## CSS

`toast.css`, `@layer components`. Hooks: `.atlas-toast`, `.atlas-toast-viewport`,
`.atlas-toast-list`, `.atlas-toast-title`, `.atlas-toast-description`,
`.atlas-toast-action`, `.atlas-toast-close`, `[data-variant]`, `[data-state]`.
Animations are disabled under `prefers-reduced-motion: reduce`.
