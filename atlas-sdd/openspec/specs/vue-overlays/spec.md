# Vue Overlays Specification

## Purpose

Coordinate disclosure, floating content, modal focus and announcements.

## Contract

### Rules 146

**Disclosure** · [Acceptance](#requirement-146-disclosure)

**Scope** — `src/components/Disclosure/`: `AtlasDisclosureRoot`, `AtlasDisclosureTrigger`, `AtlasDisclosureContent`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId` and `useControllable` from `@atlas-vue/composables`

- **R-146-1** `AtlasDisclosureRoot` MUST take `defaultOpen` (false, read once), `disabled` and `contentId` (generated when absent), and support `v-model:open`.
- **R-146-2** `AtlasDisclosureTrigger` MUST render a `button` by default with `aria-expanded`, `aria-controls` (the content id) and `data-state="open"` or `"closed"`, and toggle on activation unless disabled.
- **R-146-3** `AtlasDisclosureContent` MUST render with the content id and `data-state`, and be unmounted while closed unless `forceMount`, in which case it MUST stay mounted with `hidden` while closed and set `data-force-mount`.
- **R-146-4** `disabled` MUST block toggling and set `data-disabled` on every part.

### Rules 147

**Anchored overlays: Popover and Tooltip** · [Acceptance](#requirement-147-anchored-overlays)

**Scope** — `src/components/Popover/`: `AtlasPopoverRoot`, `AtlasPopoverTrigger`, `AtlasPopoverContent`, `AtlasPopoverClose`; `src/components/Tooltip/`: `AtlasTooltipProvider`, `AtlasTooltipRoot`, `AtlasTooltipTrigger`, `AtlasTooltipContent`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useDismiss`, `useAnchoredLayer` (top layer plus anchor positioning with fallback) and `usePresence` from `@atlas-vue/composables`; `useDisabledControl` exported by the Busy family

- **R-147-1** Both roots MUST take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`. Content MUST take `side` (`top`, `right`, `bottom`, `left`), `align` (`start`, `center`, `end`) and `forceMount`, and render in the top layer anchored to its trigger, flipping to stay in view.
- **R-147-2** The popover trigger MUST render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and, while content is mounted, `aria-controls`. Its `disabled` prop MUST block opening.
- **R-147-3** Popover content MUST have `role="dialog"`, default `side="bottom"`, be labelled by the trigger unless it has `aria-label` or `aria-labelledby`, and on open move focus to its first focusable element, else to itself. This MUST also work inside a shadow root.
- **R-147-4** A popover MUST close on Escape, an outside press, or focus leaving both trigger and content. Escape and `AtlasPopoverClose` MUST return focus to the trigger. Close MUST default `ignoreBusy` on. The root slot MUST expose `open` and `close`.
- **R-147-5** `AtlasTooltipProvider` MUST take `delayDuration` (700 ms) and `skipDelayDuration` (300 ms). Opening another tooltip within `skipDelayDuration` of one closing MUST skip the delay. A root MAY override `delayDuration` and take `disabled`.
- **R-147-6** A tooltip MUST open after the delay on pointer hover and at once on keyboard focus, never on touch. Pointer leave MUST cancel a pending open and close after a 150 ms grace period that lets the pointer reach the content, but MUST NOT close while the trigger has visible keyboard focus. Blur, Escape and pressing the trigger MUST close it.
- **R-147-7** Tooltip content MUST have `role="tooltip"`, default `side="top"`, contain nothing focusable, and the trigger MUST get `aria-describedby` only while open. The trigger MUST default `ignoreBusy` on.

### Rules 148

**Dialog** · [Acceptance](#requirement-148-dialog)

**Scope** — `src/components/Dialog/`: `AtlasDialogRoot`, `AtlasDialogTrigger`, `AtlasDialogContent`, `AtlasDialogClose`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useTopLayer`, `createMachine` and `useMachine` from `@atlas-vue/composables`; `useDisabledControl` exported by the Busy family

- **R-148-1** `AtlasDialogRoot` MUST take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`.
- **R-148-2** `AtlasDialogTrigger` MUST render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and `aria-controls`.
- **R-148-3** `AtlasDialogContent` MUST render a native `dialog` (also when `as` or `asChild` is used) and open it with `showModal()`. A rendered element that is not a `dialog` MUST warn once in development.
- **R-148-4** Content MUST take `side` (`start` or `end`) to render a drawer from that inline edge. `left` and `right` MAY be accepted as deprecated aliases that warn once.
- **R-148-5** Escape and a press on the backdrop MUST request close; the request MUST go through the open model so a controlled parent can refuse it.
- **R-148-6** The open state MUST be a state machine (`closed`, `open`, `closing`): `data-state` reflects it and the element is closed with `close()` only after exit animations end, or at once under reduced motion.
- **R-148-7** On close, focus MUST return to the trigger when focus was inside the dialog or on the document body; otherwise it MUST stay where the user moved it.
- **R-148-8** `AtlasDialogClose` MUST render a `button` that closes the dialog, with `ignoreBusy` on by default.
- **R-148-9** Content MUST have an accessible name; without `aria-label` or `aria-labelledby` it MUST warn once in development.

### Rules 150

**Toast** · [Acceptance](#requirement-150-toast)

**Scope** — `src/components/Toast/`: `AtlasToastProvider`, `AtlasToastViewport`, `AtlasToastRoot`, `AtlasToastTitle`, `AtlasToastDescription`, `AtlasToastAction`, `AtlasToastClose`, `useToast`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useControllable`, `useTopLayer`, `createMachine` and `useMachine` from `@atlas-vue/composables`; `AtlasIcon` exported by the Icon family

- **R-150-1** `AtlasToastProvider` MUST hold the queue and take `duration` (default 5000 ms; `Infinity` keeps toasts open), `max` (default 5 visible) and `label` (locale key `toast.label`, "Notifications").
- **R-150-2** `useToast()` MUST return `toast({ title, description, variant, duration, action })`, which returns an id, and `dismiss(id)`. `action` is `{ label, altText?, onClick? }`. Calling it outside a provider MUST throw a clear error.
- **R-150-3** `AtlasToastViewport` MUST render a labelled region in the top layer, list visible toasts (default `ol` of `li` roots), and expose `toasts` to its slot. Toasts beyond `max` MUST wait in the queue.
- **R-150-4** `AtlasToastRoot` MUST take `variant` (`neutral`, `success`, `danger`; default `neutral`), `defaultOpen` (true), `duration` and `v-model:open`, and use a state machine (`open`, `closing`, `closed`) so exit animations finish before removal.
- **R-150-5** Timers MUST pause while the viewport is hovered or holds focus, and while the window is blurred, and resume with the remaining time.
- **R-150-6** Each toast's text MUST be announced: `danger` through an assertive live region the viewport renders, other variants politely. Announcement MUST NOT move focus.
- **R-150-7** `AtlasToastAction` MUST require `altText`, which starts with its visible label and tells screen-reader users how else to reach the action. Action and Close MUST default `ignoreBusy` on.
- **R-150-8** `AtlasToastClose` MUST render a `button` labelled by `label` (locale key `toast.closeLabel`, "Close") with an X icon by default. Escape on a focused toast MUST dismiss it.

## Requirements

### Requirement: 146 Disclosure

Disclosure triggers MUST reflect actual open state and prevent disabled toggles.

Apply [the Disclosure rules](#rules-146).

#### Scenario: AC-146-1 — The trigger is activated

- **WHEN** the trigger is activated
- **THEN** Activating the trigger toggles `aria-expanded`, `data-state` and the content.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-146-2 — Closed content is force mounted

- **WHEN** closed content is force mounted
- **THEN** `forceMount` keeps content in the DOM with `hidden` while closed.

_Verification_ — component tests

#### Scenario: AC-146-3 — The trigger is disabled

- **WHEN** the trigger is disabled
- **THEN** `disabled` blocks toggling.

_Verification_ — component tests

#### Scenario: AC-146-4 — Disclosure states undergo accessibility review

- **WHEN** disclosure states undergo accessibility review
- **THEN** Accessibility checks pass for open, closed and disabled.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-146-1 — Mounted but closed

- **WHEN** closed disclosure content stays mounted and its trigger is disabled
- **THEN** activation leaves aria-expanded false and the content closed.

### Requirement: 147 Anchored overlays

Anchored overlays MUST preserve accessible naming, focus and positioning at viewport boundaries.

Apply [the Anchored overlays: Popover and Tooltip rules](#rules-147).

#### Scenario: AC-147-1 — A popover opens

- **WHEN** a popover opens
- **THEN** Popover opens, focuses its first control, and closes on Escape, outside press and focus leaving; Escape returns focus to the trigger.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-147-2 — Focus moves inside a shadow root

- **WHEN** focus moves inside a shadow root
- **THEN** Popover focus works inside a shadow root.

_Verification_ — component tests

#### Scenario: AC-147-3 — The tooltip delay elapses

- **WHEN** the tooltip delay elapses
- **THEN** Tooltip opens after `delayDuration` on hover, at once on keyboard focus, skips the delay within `skipDelayDuration`, and never opens on touch.

_Verification_ — component tests with fake timers

#### Scenario: AC-147-4 — The pointer crosses the grace area

- **WHEN** the pointer crosses the grace area
- **THEN** Tooltip stays open during the grace period and while the trigger has keyboard focus.

_Verification_ — component tests with fake timers

#### Scenario: AC-147-5 — Content would overflow

- **WHEN** content would overflow
- **THEN** Content flips side when it would overflow.

_Verification_ — browser tests in `packages/libs/atlas-vue/`

#### Scenario: AC-147-6 — Overlays undergo accessibility review

- **WHEN** overlays undergo accessibility review
- **THEN** Accessibility checks pass for open and closed states of both families.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-147-1 — Explicit name

- **WHEN** a popover supplies an explicit accessible label
- **THEN** its trigger does not override that label.

### Requirement: 148 Dialog

Modal close requests MUST respect controlled state before running native close behavior.

Apply [the Dialog rules](#rules-148).

#### Scenario: AC-148-1 — A modal opens and receives Escape

- **WHEN** a modal opens and receives Escape
- **THEN** Opening calls `showModal()`; Escape and a backdrop press close it unless a controlled parent refuses.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-148-2 — A dialog transitions between states

- **WHEN** a dialog transitions between states
- **THEN** `data-state` passes through `closing` and the element closes after the animation; under reduced motion it closes at once.

_Verification_ — component tests

#### Scenario: AC-148-3 — The modal closes

- **WHEN** the modal closes
- **THEN** Focus returns to the trigger after close from inside the dialog.

_Verification_ — browser tests in `packages/libs/atlas-vue/`

#### Scenario: AC-148-4 — A consumer substitutes a non-dialog element

- **WHEN** a consumer substitutes a non-dialog element
- **THEN** A non-`dialog` content element and a missing accessible name each warn once.

_Verification_ — component tests

#### Scenario: AC-148-5 — Dialogs undergo accessibility review

- **WHEN** dialogs undergo accessibility review
- **THEN** Accessibility checks pass for open dialog and open drawer.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-148-1 — Parent veto

- **WHEN** the parent declines an Escape close request
- **THEN** the dialog remains open and focus does not return to the trigger.

### Requirement: 150 Toast

Notifications MUST preserve announcement urgency and provide accessible alternatives for actions.

Apply [the Toast rules](#rules-150).

#### Scenario: AC-150-1 — An application creates a toast

- **WHEN** an application creates a toast
- **THEN** `toast()` shows a toast and returns an id; `dismiss(id)` removes it; more than `max` queue.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-150-2 — The duration timer runs

- **WHEN** the duration timer runs
- **THEN** A toast closes after `duration`; hover, focus and window blur pause the timer.

_Verification_ — component tests with fake timers

#### Scenario: AC-150-3 — A danger message is announced

- **WHEN** a danger message is announced
- **THEN** Danger text goes to the assertive region, other variants to the polite one.

_Verification_ — component tests

#### Scenario: AC-150-4 — An action lacks alternative text

- **WHEN** an action lacks alternative text
- **THEN** An action without `altText` fails type checking.

_Verification_ — `npm run typecheck` in `packages/libs/atlas-vue/`

#### Scenario: AC-150-5 — Toasts undergo accessibility review

- **WHEN** toasts undergo accessibility review
- **THEN** Accessibility checks pass for each variant, with and without an action.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-150-1 — Missing alternative

- **WHEN** a toast action omits its required alternative text
- **THEN** the invalid action fails its contract before it can ship.
