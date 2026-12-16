# Research: atlas-vue Popover and Tooltip

Technical context comes only from the spec's **Stack** field and **Design** section. No NEEDS CLARIFICATION items remain. Each open design point is settled below, and the assumptions that must be confirmed during implementation are listed at the end.

## R-1 Tooltip provider: required or optional

- **Decision**: `AtlasTooltipRoot` requires an ancestor `AtlasTooltipProvider`. Without one, `createContext`'s injector throws a named error (`AtlasTooltipRoot must be used within AtlasTooltipProvider`). The same rule applies to every part outside its root.
- **Rationale**: The skip-delay window (R-147-5) is shared state across tooltips, and only a provider can own it. Silently creating one provider per root would break the toolbar skip-delay behaviour without anyone noticing. G-3 asks for errors, not silent defaults. The spec's usage example always wraps roots in a provider.
- **Alternatives considered**: a module-level singleton default provider (hidden global state, leaks between apps and tests); a per-root implicit provider (no shared skip window).

## R-2 Skip-delay mechanics

- **Decision**: The provider holds `isOpenDelayed` (initially `true`) and a `skipTimer`.
  - When any tooltip opens, the provider clears `skipTimer` and sets `isOpenDelayed = false`.
  - When a tooltip closes, the provider starts `skipTimer` for `skipDelayDuration`. When the timer fires, it sets `isOpenDelayed = true`.
  - A root uses `0` ms when `isOpenDelayed` is false, and otherwise its own `delayDuration ?? provider.delayDuration`.
- **Rationale**: This matches R-147-5 exactly and is easy to check with fake timers (AC-147-3).
- **Alternatives considered**: timestamp comparison with `performance.now()`. It is harder to drive with fake timers and gives the same behaviour.

## R-3 Touch and keyboard-focus detection

- **Decision**:
  - Hover opening listens to `pointerenter`/`pointermove` and ignores `event.pointerType === 'touch'`.
  - A `pointerdown` with `pointerType === 'touch'` sets a `touchInteraction` flag on the root. While the flag is set, the following `focus` does not open the tooltip. The flag clears on the next non-touch pointer or key event.
  - Keyboard focus is detected on `focus` with `trigger.matches(':focus-visible')`, falling back to `true` if the selector throws.
- **Rationale**: This covers D-147-1: tapping a button focuses it, and that focus must not open a tooltip. `:focus-visible` also tells us whether the trigger has "visible keyboard focus" for R-147-6.
- **Alternatives considered**: `(hover: none)` media query (wrong on hybrid devices); long-press tooltips (rejected in D-147-1).

## R-4 Grace period on pointer leave

- **Decision**:
  - On trigger `pointerleave`, a pending open timer is cancelled and a 150 ms `graceTimer` starts.
  - `pointerenter` on the content or the trigger cancels the `graceTimer`.
  - `pointerleave` on the content starts it again.
  - When the timer fires, the tooltip closes, unless the trigger currently `matches(':focus-visible')`.
- **Rationale**: R-147-6 calls for a fixed 150 ms grace and the keyboard-focus exception. A timer is deterministic under fake timers (AC-147-4).
- **Alternatives considered**: pointer-safe-polygon tracking. It is more precise but heavier, and the spec asks for a timed grace.

## R-5 Tooltip close triggers

- **Decision**:
  - `blur` closes the tooltip at once.
  - `Escape`, through `useDismiss` with outside-press disabled, closes it at once.
  - `pointerdown` on the trigger closes it and sets `suppressUntilLeave`, so hover does not reopen it until the pointer leaves and comes back.
  - Closing from a trigger press does not block the trigger's own click.
- **Rationale**: These are the rules in R-147-6. Suppressing reopen after a press avoids a tooltip that flickers back over the button the user just pressed.
- **Alternatives considered**: closing on `click` (fires after the press; keyboard activation would close a tooltip opened by focus, which is fine either way, but `pointerdown` is earlier and avoids a flash).

## R-6 Popover focus, including inside a shadow root

- **Decision**:
  - On open, after `usePresence` mounts and the layer is shown (`nextTick`), focus moves to the first focusable descendant of the content element. If there is none, it goes to the content itself (`tabindex="-1"`).
  - Focusable descendants are found with `content.querySelectorAll(FOCUSABLE_SELECTOR)`, filtered by `!disabled`, not `inert`, and visible. `querySelectorAll` works within the content's own subtree, so the search is the same in light DOM and shadow DOM.
  - "Focus left both" uses `focusout` on content and trigger and checks `event.relatedTarget`. When `relatedTarget` is null (focus moved into a shadow boundary or nowhere), the check falls back to `root.activeElement`, where `root = content.getRootNode()`, read on the next microtask.
- **Rationale**: `document.activeElement` points at the shadow host, not the inner element. `getRootNode()` gives the correct `ShadowRoot.activeElement` (R-147-3, AC-147-2).
- **Alternatives considered**: `focusin` on `document` (does not see inside closed shadow roots, and retargets for open ones); a focus-trap library (not wanted for a non-modal popover, and adds a dependency against G-7).

## R-7 Popover dismissal and returning focus

- **Decision**: `useDismiss` gets `inside: [triggerEl, contentEl]` and handles Escape and outside press.
  - Close reasons are tracked as `'escape' | 'outside' | 'focus-out' | 'close-button' | 'trigger' | 'programmatic'`.
  - Focus goes back to the trigger only for `'escape'` and `'close-button'` (R-147-4).
  - For `'outside'` and `'focus-out'`, focus stays where the user put it.
  - A trigger press while open toggles the popover closed. Focus is already on the trigger.
- **Rationale**: Taking focus back after an outside press would steal focus from whatever the user clicked.
- **Alternatives considered**: always returning focus (bad for outside press).

## R-8 Top layer and anchoring

- **Decision**: Both contents call `useAnchoredLayer({ anchor: triggerEl, layer: contentEl, side, align, flip: true })`.
  - The composable owns the `popover="manual"` / `showPopover()` top-layer behaviour, CSS anchor positioning (`anchor-name`, `position-anchor`, `position-try-fallbacks: flip-block, flip-inline`) and the measured fallback.
  - The resolved side and align are written to `data-side` and `data-align` so CSS can choose the arrow or transform origin.
- **Rationale**: D-147-3 and R-147-1. The anchoring code exists once, in the composables package (G-6).
- **Alternatives considered**: `popover="auto"`. Its built-in light dismiss would duplicate `useDismiss` and close tooltips when a popover opens. Teleport to body (rejected by D-147-3).

## R-9 Presence and `forceMount`

- **Decision**: `usePresence(open, contentEl)` handles mount and unmount with exit animations. With `forceMount`, the content stays mounted, hidden through the closed top-layer state, with `data-state="closed"`.
  - `aria-controls` on the popover trigger is set whenever the content is mounted (`presence.isPresent || forceMount`).
  - `aria-describedby` on the tooltip trigger is set only while `open` is true, whatever `forceMount` says.
- **Rationale**: These are the exact wording of R-147-2 and R-147-7.
- **Alternatives considered**: always setting `aria-controls` (points at an id that is not in the DOM).

## R-10 Busy and disabled integration

- **Decision**:
  - `AtlasPopoverTrigger` uses `useDisabledControl({ disabled, ignoreBusy: false })`. While disabled it blocks opening and renders `disabled`.
  - `AtlasPopoverClose` and `AtlasTooltipTrigger` default `ignoreBusy: true`, so they stay usable during a busy region (R-147-4, R-147-7).
  - A `disabled` tooltip root never opens.
- **Rationale**: These follow the spec wording. Closing and describing should never be blocked by a busy state.
- **Alternatives considered**: none.

## R-11 Family files: variants and messages

- **Decision**: There is no `variants.ts` and no `messages.ts`. Styling uses the `.atlas-popover` / `.atlas-tooltip` classes plus `data-state`, `data-side` and `data-align` selectors in `@layer components`. Neither family renders text of its own, so no `AtlasMessages` keys are added.
- **Rationale**: The family rules make these files "when needed", and the spec defines no visual variants. Accessible names come from the trigger or from `aria-label` set by the consumer.
- **Alternatives considered**: a CVA `size` variant (not asked for; would widen the API).

## R-12 Labelling the popover

- **Decision**: The trigger gets an id from `useAtlasId`. Content sets `aria-labelledby=<triggerId>` only when the consumer supplied neither `aria-label` nor `aria-labelledby` in `$attrs`.
- **Rationale**: This is R-147-3.

## R-13 Escape with stacked overlays

- **Decision**: Rely on `useDismiss`'s layer stack, so that only the topmost dismissable layer handles Escape. A tooltip open inside an open popover closes first. A second Escape closes the popover.
- **Rationale**: This is the expected behaviour for nested layers, and it is already a feature of `useDismiss`.

## Assumptions to confirm during implementation

These come from the spec's **Assumes** field. They were not checked against source in this planning step, because the work was limited to the feature folder.

1. `useAnchoredLayer` accepts `side`/`align`/`flip` and exposes the resolved placement. If it does not, the content reads placement from the layer element.
2. `useDismiss` supports an `inside` element list, Escape-only mode and a layer stack.
3. The `atlas-vue` Vitest config already defines a browser test project for AC-147-5. If it does not, adding one is a tasks-phase item that still runs only on hosted CI.
4. jsdom 27 supports `:focus-visible` in `matches()`. If it does not, tests stub `matches` for the keyboard-focus cases (R-3 fallback).
