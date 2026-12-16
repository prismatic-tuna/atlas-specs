# Spec Delta

## MODIFIED Requirements

### Requirement: Disclosure

Disclosure triggers MUST reflect actual open state and prevent disabled toggles.

The local rules R-146-1 through R-146-4 apply.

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

#### Scenario: Mounted but closed

- **WHEN** closed disclosure content stays mounted and its trigger is disabled
- **THEN** activation leaves aria-expanded false and the content closed.

### Requirement: Anchored overlays: Popover and Tooltip

Anchored overlays MUST preserve accessible naming, focus and positioning at viewport boundaries.

The local rules R-147-1 through R-147-7 apply.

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

#### Scenario: Explicit name

- **WHEN** a popover supplies an explicit accessible label
- **THEN** its trigger does not override that label.

### Requirement: Dialog

Modal close requests MUST respect controlled state before running native close behavior.

The local rules R-148-1 through R-148-9 apply.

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

#### Scenario: Parent veto

- **WHEN** the parent declines an Escape close request
- **THEN** the dialog remains open and focus does not return to the trigger.

### Requirement: Toast

Notifications MUST preserve announcement urgency and provide accessible alternatives for actions.

The local rules R-150-1 through R-150-8 apply.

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

#### Scenario: Missing alternative

- **WHEN** a toast action omits its required alternative text
- **THEN** the invalid action fails its contract before it can ship.
