# Buttons, links and busy states

[UI library](README.md) / Buttons, links and busy states

When Maya submits the login form, the button immediately blocks another submission. A fast response should never flash a spinner. A slow response keeps focus and announces progress.

[Busy and disabled state](#busy-and-disabled-state) · [Button and Link](#button-and-link)

## Busy and disabled state

Busy scopes must distinguish local work from inherited blocking independently of delayed visual indicators.

- `AtlasBusyScope` must take `busy`, `announce` (default on), `busyLabel` (default locale key `busy.loading`, "Loading"), `doneLabel` (default none), `showDelay` (default 150 ms) and `minDuration` (default 400 ms), and render through `AtlasPrimitive` (default `div`).
- The scope must expose `{ busy, blocked, track }` to its default slot and to `useBusyScope()`. `busy` is this scope's own work. `blocked` is `busy` or any ancestor scope's `blocked`. `track(promise)` counts the promise until it settles and returns it unchanged.
- The scope must set `aria-busy` and `data-busy` while busy, `data-state="busy"` or `"idle"`, and `data-loading` only after the delayed flag (`showDelay`, `minDuration`) turns on.
- When `announce` is on, the scope must announce `busyLabel` politely once the delayed flag turns on, and `doneLabel` (if given) when tracked work finishes without a rejection. Work shorter than `showDelay` must announce nothing.
- `provideDisabledScope(disabled)` must let any ancestor (for example a form) mark descendants disabled. Nested scopes combine with OR.
- `useDisabledControl(disabled, { as, type, required, busy, ignoreBusy })` must compute the following states. **hard** = the control's own `disabled`, else the nearest disabled scope. **soft** = not hard, and either the control's own `busy` or (unless `ignoreBusy`) the busy scope's `blocked`. An explicit `disabled: false` must opt a control back in from an ancestor's disabled scope.
- For hard state, a native `button`, `fieldset`, `input`, `select` or `textarea` must get `disabled`. Any other element must get `aria-disabled="true"` and `tabindex="-1"`. Both must set `data-disabled`.
- For soft state, the control must keep focus and its form value, get `aria-disabled="true"` and `data-busy`, and ignore activation. Block clicks, Enter and Space on click-like controls, typing and paste on text controls, picker opening on `select`, `range` and `color`, and arrow keys on radios.
- `useDisabledControl` must read the rendered element after mount and update, so its result is right when `as`, `asChild` or the child element changes.
- The busy scope must announce completion only after an announced start, with a completion label and no recorded rejection during the cycle.

**Acceptance checks**

- A tracked promise sets `busy` and `aria-busy`. A child scope reports `blocked` while its parent is busy.
- Work shorter than `showDelay` never sets `data-loading` or announces. Longer work announces `busyLabel` once and `doneLabel` on success only.
- A hard-disabled `button` gets `disabled`. A hard-disabled `a` gets `aria-disabled` and `tabindex="-1"`.
- A soft-blocked button stays focusable and ignores click, Enter and Space. A soft-blocked text input ignores typing but keeps its value in `FormData`.
- `ignoreBusy` suppresses inherited busy state only. Explicit `disabled: false` overrides inherited disabling but leaves local busy state effective.
- Accessibility checks pass for idle, busy and disabled states.
- When the child finishes its last promise while the parent remains busy, the child reports no local work but remains blocked.
- Given an announced busy cycle with a done label, when one tracked promise rejects before the scope returns to idle, the done label is suppressed.

## Button and Link

Buttons and links must preserve disabled and loading behavior across visual variants.

- `AtlasButton` must take `intent` (`primary`, `secondary`, `outline`, `ghost`, default `primary`), `size` (`sm`, `md`, `lg`, `xl`, default `md`), `type` (default `button`, applied only to a native `button`), `disabled`, `loading`, `showDelay` (150 ms), `minDuration` (400 ms) and `ignoreBusy`, and render a native `button` by default.
- `loading` must block activation at once as a soft disabled state and show the spinner and `data-loading` only after `showDelay`, for at least `minDuration`. The accessible name must not change while loading.
- The button must have slots `default` (label), `icon` (leading, sets `data-icon`), `trailing` (sets `data-trailing`) and `loading` (custom spinner, inside an `aria-hidden` span). With `asChild`, no spinner is rendered.
- The button must declare no emits. Native events fall through to the rendered element.
- `AtlasLink` must take `href`, `active` and `disabled`, render an anchor by default, and emit `select(MouseEvent)` on an enabled click.
- `active` must set `aria-current="page"`. `disabled` must remove `href`, set `aria-disabled="true"`, take the link out of the tab order and block the click.
- Both families must read hard and soft disabled state through `useDisabledControl` and not compute it themselves.
- In the WithIcon story, the button must expose the accessible name Add item and an icon marker. Its large decorative SVG must be hidden from accessibility APIs.

**Acceptance checks**

- Every intent and size renders its class and `data-*` state.
- A loading button ignores clicks at once. `data-loading` appears only after `showDelay` and stays for `minDuration`.
- Inside a busy scope a button is blocked. With `ignoreBusy` it is not.
- A disabled link has no `href`, has `aria-disabled` and emits no `select`.
- Accessibility checks pass for default, loading, disabled and active states.
- When a disabled link receives keyboard activation, it exposes no usable destination and does not navigate.
- Given the WithIcon story, when its play assertions run, the Add item button has data-icon and its SVG has aria-hidden=true and data-size=lg.
