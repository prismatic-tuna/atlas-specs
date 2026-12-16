# Disclosure, overlays and notifications

[UI library](README.md) / Disclosure, overlays and notifications

When a dialog opens over a menu, only the top layer handles dismissal. Verify which control receives focus after the layer closes and what a screen reader announces.

[Disclosure](#disclosure) · [Popover and Tooltip](#popover-and-tooltip) · [Dialog](#dialog) · [Toast](#toast)

## Disclosure

Disclosure triggers must reflect actual open state and prevent disabled toggles.

- `AtlasDisclosureRoot` must take `defaultOpen` (false, read once), `disabled` and `contentId` (generated when absent), and support `v-model:open`.
- `AtlasDisclosureTrigger` must render a `button` by default with `aria-expanded`, `aria-controls` (the content id) and `data-state="open"` or `"closed"`, and toggle on activation unless disabled.
- `AtlasDisclosureContent` must render with the content id and `data-state`, and be unmounted while closed unless `forceMount`, in which case it must stay mounted with `hidden` while closed and set `data-force-mount`.
- `disabled` must block toggling and set `data-disabled` on every part.

**Acceptance checks**

- Activating the trigger toggles `aria-expanded`, `data-state` and the content.
- `forceMount` keeps content in the DOM with `hidden` while closed.
- `disabled` blocks toggling.
- Accessibility checks pass for open, closed and disabled.
- When closed disclosure content stays mounted and its trigger is disabled, activation leaves aria-expanded false and the content closed.

## Popover and Tooltip

Anchored overlays must preserve accessible naming, focus and positioning at viewport boundaries.

- Both roots must take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`. Content must take `side` (`top`, `right`, `bottom`, `left`), `align` (`start`, `center`, `end`) and `forceMount`, and render in the top layer anchored to its trigger, flipping to stay in view.
- The popover trigger must render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and, while content is mounted, `aria-controls`. Its `disabled` prop must block opening.
- Popover content must have `role="dialog"`, default `side="bottom"`, be labelled by the trigger unless it has `aria-label` or `aria-labelledby`, and on open move focus to its first focusable element, else to itself. This must also work inside a shadow root.
- A popover must close on Escape, an outside press, or focus leaving both trigger and content. Escape and `AtlasPopoverClose` must return focus to the trigger. Close must default `ignoreBusy` on. The root slot must expose `open` and `close`.
- `AtlasTooltipProvider` must take `delayDuration` (700 ms) and `skipDelayDuration` (300 ms). Opening another tooltip within `skipDelayDuration` of one closing must skip the delay. A root may override `delayDuration` and take `disabled`.
- A tooltip must open after the delay on pointer hover and at once on keyboard focus, never on touch. Pointer leave must cancel a pending open and close after a 150 ms grace period that lets the pointer reach the content, but must not close while the trigger has visible keyboard focus. Blur, Escape and pressing the trigger must close it.
- Tooltip content must have `role="tooltip"`, default `side="top"`, contain nothing focusable, and the trigger must get `aria-describedby` only while open. The trigger must default `ignoreBusy` on.

**Acceptance checks**

- Popover opens, focuses its first control, and closes on Escape, outside press and focus leaving. Escape returns focus to the trigger.
- Popover focus works inside a shadow root.
- Tooltip opens after `delayDuration` on hover, at once on keyboard focus, skips the delay within `skipDelayDuration`, and never opens on touch.
- Tooltip stays open during the grace period and while the trigger has keyboard focus.
- Content flips side when it would overflow.
- Accessibility checks pass for open and closed states of both families.
- When a popover supplies an explicit accessible label, its trigger does not override that label.

## Dialog

Modal close requests must respect controlled state before running native close behavior.

- `AtlasDialogRoot` must take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`.
- `AtlasDialogTrigger` must render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and `aria-controls`.
- `AtlasDialogContent` must render a native `dialog` (also when `as` or `asChild` is used) and open it with `showModal()`. A rendered element that is not a `dialog` must warn once in development.
- Content must take `side` (`start` or `end`) to render a drawer from that inline edge. `left` and `right` may be accepted as deprecated aliases that warn once.
- Escape and a press on the backdrop must request close. The request must go through the open model so a controlled parent can refuse it.
- The open state must be a state machine (`closed`, `open`, `closing`). Reflect it in `data-state` and close the element with `close()` only after exit animations end, or at once under reduced motion.
- On close, focus must return to the trigger when focus was inside the dialog or on the document body. Otherwise it must stay where the user moved it.
- `AtlasDialogClose` must render a `button` that closes the dialog, with `ignoreBusy` on by default.
- Content must have an accessible name. Without `aria-label` or `aria-labelledby` it must warn once in development.

**Acceptance checks**

- Opening calls `showModal()`. Escape and a backdrop press close it unless a controlled parent refuses.
- `data-state` passes through `closing` and the element closes after the animation. Under reduced motion it closes at once.
- Focus returns to the trigger after close from inside the dialog.
- A non-`dialog` content element and a missing accessible name each warn once.
- Accessibility checks pass for open dialog and open drawer.
- When the parent declines an Escape close request, the dialog remains open and focus does not return to the trigger.

## Toast

Notifications must preserve announcement urgency and provide accessible alternatives for actions.

- `AtlasToastProvider` must hold the queue and take `duration` (default 5000 ms. `Infinity` keeps toasts open), `max` (default 5 visible) and `label` (locale key `toast.label`, "Notifications").
- `useToast()` must return `toast({ title, description, variant, duration, action })`, which returns an id, and `dismiss(id)`. `action` is `{ label, altText?, onClick? }`. Calling it outside a provider must throw a clear error.
- `AtlasToastViewport` must render a labelled region in the top layer, list visible toasts (default `ol` of `li` roots), and expose `toasts` to its slot. Toasts beyond `max` must wait in the queue.
- `AtlasToastRoot` must take `variant` (`neutral`, `success`, `danger`, default `neutral`), `defaultOpen` (true), `duration` and `v-model:open`, and use a state machine (`open`, `closing`, `closed`) so exit animations finish before removal.
- Timers must pause while the viewport is hovered or holds focus, and while the window is blurred, and resume with the remaining time.
- Use the viewport’s assertive live region for `danger` toasts. Announce all other variants politely. Announcement must not move focus.
- `AtlasToastAction` must require `altText`, which starts with its visible label and tells screen-reader users how else to reach the action. Action and Close must default `ignoreBusy` on.
- `AtlasToastClose` must render a `button` labelled by `label` (locale key `toast.closeLabel`, "Close") with an X icon by default. Escape on a focused toast must dismiss it.

**Acceptance checks**

- `toast()` shows a toast and returns an id. `dismiss(id)` removes it. More than `max` queue.
- A toast closes after `duration`. Hover, focus and window blur pause the timer.
- Danger text goes to the assertive region, other variants to the polite one.
- An action without `altText` fails type checking.
- Accessibility checks pass for each variant, with and without an action.
- When a toast action omits its required alternative text, the invalid action fails its contract before it can ship.
