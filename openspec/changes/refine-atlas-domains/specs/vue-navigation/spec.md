# Spec Delta

## MODIFIED Requirements

### Requirement: Tabs

Tab focus MUST follow orientation and direction while selection follows the configured activation mode.

The local rules R-149-1 through R-149-6 apply.

#### Scenario: AC-149-1 — Navigation keys move tab focus

- **WHEN** navigation keys move tab focus
- **THEN** Arrow, Home and End move focus and skip disabled tabs, including right-to-left and vertical.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-149-2 — Focus changes across activation modes

- **WHEN** focus changes across activation modes
- **THEN** Automatic mode selects on focus; manual mode selects only on Enter or Space.

_Verification_ — component tests

#### Scenario: AC-149-3 — A tab becomes selected

- **WHEN** a tab becomes selected
- **THEN** Only the selected tab has `tabindex="0"`; panels link to tabs by id.

_Verification_ — component tests

#### Scenario: AC-149-4 — Server markup hydrates

- **WHEN** server markup hydrates
- **THEN** Server-rendered and hydrated ids match.

_Verification_ — server-render test

#### Scenario: AC-149-5 — Tab layouts undergo accessibility review

- **WHEN** tab layouts undergo accessibility review
- **THEN** Accessibility checks pass for horizontal, vertical and disabled-tab states.

_Verification_ — component tests with accessibility checks

#### Scenario: Manual navigation

- **WHEN** a user arrows past a disabled tab in manual mode
- **THEN** focus moves to an enabled tab and the active panel stays unchanged until confirmation.

### Requirement: Indicator

Indicators MUST apply content precedence consistently and respect reduced motion.

The local rules R-151-1 through R-151-6 apply.

#### Scenario: AC-151-1 — A count or slot changes

- **WHEN** a count or slot changes
- **THEN** Slot content wins. Otherwise counts above the limit show the maximum followed by +, zero hides unless requested, and absent content renders a dot.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-151-2 — The indicator lacks a label

- **WHEN** the indicator lacks a label
- **THEN** Without a label the indicator is `aria-hidden`; with one only the label is read.

_Verification_ — component tests

#### Scenario: AC-151-3 — The user requests reduced motion

- **WHEN** the user requests reduced motion
- **THEN** The pulse is off under reduced motion.

_Verification_ — style test

#### Scenario: AC-151-4 — Indicators undergo accessibility review

- **WHEN** indicators undergo accessibility review
- **THEN** Accessibility checks pass for each tone and placement.

_Verification_ — component tests with accessibility checks

#### Scenario: Slot takes precedence

- **WHEN** a slot is supplied with a count above the maximum
- **THEN** the slot renders as a pill without a competing truncated count.

### Requirement: Navigation lists and dropdown

Navigation menus MUST preserve list semantics and block disabled selections.

The local rules R-152-1 through R-152-7 apply.

#### Scenario: AC-152-1 — A navigation list renders

- **WHEN** a navigation list renders
- **THEN** `AtlasNavigation` renders `nav[aria-label] > ul > li > a`, with `aria-current` on the active item; `AtlasNavigationItems` renders no `nav`.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-152-2 — A disabled item is activated

- **WHEN** a disabled item is activated
- **THEN** A disabled item emits no `select` and has no `href`.

_Verification_ — component tests

#### Scenario: AC-152-3 — A dropdown receives Escape

- **WHEN** a dropdown receives Escape
- **THEN** The dropdown opens, closes on Escape with focus back on the trigger, on outside press, and on link activation.

_Verification_ — component tests

#### Scenario: AC-152-4 — Navigation undergoes accessibility review

- **WHEN** navigation undergoes accessibility review
- **THEN** Accessibility checks pass for both orientations and an open dropdown.

_Verification_ — component tests with accessibility checks

#### Scenario: Disabled menu choice

- **WHEN** a user activates a disabled entry inside a dropdown
- **THEN** the menu emits no selection event for that entry.

### Requirement: App navigation: Navbar, Header, Sidebar

All navigation frames MUST share the same data precedence and narrow-screen interaction model.

The local rules R-153-1 through R-153-9 apply.

#### Scenario: AC-153-1 — The viewport narrows to 360 pixels

- **WHEN** the viewport narrows to 360 pixels
- **THEN** At 360 px each frame shows its toggle; at 1280 px it shows the full layout.

_Verification_ — browser tests in `packages/libs/atlas-vue/`

#### Scenario: AC-153-2 — A narrow panel opens

- **WHEN** a narrow panel opens
- **THEN** Every frame's narrow panel traps focus, closes on Escape and returns focus to the toggle.

_Verification_ — browser tests

#### Scenario: AC-153-3 — A user follows a narrow menu link

- **WHEN** a user follows a narrow menu link
- **THEN** Activating a link in a narrow menu closes it.

_Verification_ — component tests

#### Scenario: AC-153-4 — The application overrides its locale

- **WHEN** the application overrides its locale
- **THEN** Locale overrides change the menu labels.

_Verification_ — component tests

#### Scenario: AC-153-5 — Layouts undergo accessibility review

- **WHEN** layouts undergo accessibility review
- **THEN** Accessibility checks pass at mobile and desktop widths, open and closed.

_Verification_ — component tests with accessibility checks

#### Scenario: AC-153-6 — The same interaction runs across frames

- **WHEN** the same interaction runs across frames
- **THEN** One shared test suite runs the contract (props, slots, `menuOpen`, narrow panel) against all three frames.

_Verification_ — component tests

#### Scenario: Conflicting inputs

- **WHEN** a frame receives both grouped and flat navigation
- **THEN** only the grouped data determines the visible entries.
