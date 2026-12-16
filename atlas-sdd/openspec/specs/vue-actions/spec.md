# Vue Actions Specification

## Purpose

Coordinate busy state, disabled semantics and action controls.

## Contract

### Rules 140

**Busy and disabled state** · [Acceptance](#requirement-140-busy-and-disabled-state)

**Scope** — `src/components/Busy/`: `AtlasBusyScope`, `useBusyScope`, `useDisabledControl`, `provideDisabledScope`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` and `usePrimitiveElement` from `@atlas-vue/primitive`; `createContext`, `useDelayedFlag` and `useAnnouncer` from `@atlas-vue/composables`

- **R-140-1** `AtlasBusyScope` MUST take `busy`, `announce` (default on), `busyLabel` (default locale key `busy.loading`, "Loading"), `doneLabel` (default none), `showDelay` (default 150 ms) and `minDuration` (default 400 ms), and render through `AtlasPrimitive` (default `div`).
- **R-140-2** The scope MUST expose `{ busy, blocked, track }` to its default slot and to `useBusyScope()`. `busy` is this scope's own work; `blocked` is `busy` or any ancestor scope's `blocked`; `track(promise)` counts the promise until it settles and returns it unchanged.
- **R-140-3** The scope MUST set `aria-busy` and `data-busy` while busy, `data-state="busy"` or `"idle"`, and `data-loading` only after the delayed flag (`showDelay`, `minDuration`) turns on.
- **R-140-4** When `announce` is on, the scope MUST announce `busyLabel` politely once the delayed flag turns on, and `doneLabel` (if given) when tracked work finishes without a rejection. Work shorter than `showDelay` MUST announce nothing.
- **R-140-5** `provideDisabledScope(disabled)` MUST let any ancestor (for example a form) mark descendants disabled. Nested scopes combine with OR.
- **R-140-6** `useDisabledControl(disabled, { as, type, required, busy, ignoreBusy })` MUST compute: **hard** = the control's own `disabled`, else the nearest disabled scope; **soft** = not hard, and either the control's own `busy` or (unless `ignoreBusy`) the busy scope's `blocked`. An explicit `disabled: false` MUST opt a control back in from an ancestor's disabled scope.
- **R-140-7** For hard state, a native `button`, `fieldset`, `input`, `select` or `textarea` MUST get `disabled`; any other element MUST get `aria-disabled="true"` and `tabindex="-1"`. Both MUST set `data-disabled`.
- **R-140-8** For soft state, the control MUST keep focus and its form value, get `aria-disabled="true"` and `data-busy`, and ignore activation: click, Enter and Space on click-like controls; typing and paste on text controls; opening the picker on `select`, `range` and `color`; arrow keys on radios.
- **R-140-9** `useDisabledControl` MUST read the rendered element after mount and update, so its result is right when `as`, `asChild` or the child element changes.
- **REQ-UI-004** The busy scope SHALL announce completion only after an announced start, with a completion label and no recorded rejection during the cycle.

### Rules 141

**Actions: Button and Link** · [Acceptance](#requirement-141-button-and-link)

**Scope** — `src/components/Button/`: `AtlasButton`; `src/components/Link/`: `AtlasLink`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useDelayedFlag` from `@atlas-vue/composables`; `useDisabledControl` (hard and soft disabled state, busy scope opt-out) exported by the Busy family

- **R-141-1** `AtlasButton` MUST take `intent` (`primary`, `secondary`, `outline`, `ghost`; default `primary`), `size` (`sm`, `md`, `lg`, `xl`; default `md`), `type` (default `button`, applied only to a native `button`), `disabled`, `loading`, `showDelay` (150 ms), `minDuration` (400 ms) and `ignoreBusy`, and render a native `button` by default.
- **R-141-2** `loading` MUST block activation at once as a soft disabled state, and show the spinner and `data-loading` only after `showDelay`, for at least `minDuration`. The accessible name MUST not change while loading.
- **R-141-3** The button MUST have slots `default` (label), `icon` (leading, sets `data-icon`), `trailing` (sets `data-trailing`) and `loading` (custom spinner, inside an `aria-hidden` span). With `asChild`, no spinner is rendered.
- **R-141-4** The button MUST declare no emits; native events fall through to the rendered element.
- **R-141-5** `AtlasLink` MUST take `href`, `active` and `disabled`, render an anchor by default, and emit `select(MouseEvent)` on an enabled click.
- **R-141-6** `active` MUST set `aria-current="page"`. `disabled` MUST remove `href`, set `aria-disabled="true"`, take the link out of the tab order and block the click.
- **R-141-7** Both families MUST read hard and soft disabled state through `useDisabledControl` and not compute it themselves.
- **REQ-UI-003** In the WithIcon story, the button SHALL expose the accessible name Add item and an icon marker. Its large decorative SVG SHALL be hidden from accessibility APIs.

## Requirements

### Requirement: 140 Busy and disabled state

Busy scopes MUST distinguish local work from inherited blocking independently of delayed visual indicators.

Apply [the Busy and disabled state rules](#rules-140).

#### Scenario: AC-140-1 — A scope tracks a promise

- **WHEN** a scope tracks a promise
- **THEN** A tracked promise sets `busy` and `aria-busy`; a child scope reports `blocked` while its parent is busy.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-140-2 — Work ends before the display delay

- **WHEN** work ends before the display delay
- **THEN** Work shorter than `showDelay` never sets `data-loading` or announces; longer work announces `busyLabel` once and `doneLabel` on success only.

_Verification_ — component tests with fake timers

#### Scenario: AC-140-3 — A button is hard disabled

- **WHEN** a button is hard disabled
- **THEN** A hard-disabled `button` gets `disabled`; a hard-disabled `a` gets `aria-disabled` and `tabindex="-1"`.

_Verification_ — component tests

#### Scenario: AC-140-4 — A button is softly blocked

- **WHEN** a button is softly blocked
- **THEN** A soft-blocked button stays focusable and ignores click, Enter and Space; a soft-blocked text input ignores typing but keeps its value in `FormData`.

_Verification_ — component tests

#### Scenario: AC-140-5 — Local overrides meet inherited constraints

- **WHEN** local overrides meet inherited constraints
- **THEN** `ignoreBusy` suppresses inherited busy state only. Explicit `disabled: false` overrides inherited disabling but leaves local busy state effective.

_Verification_ — component tests

#### Scenario: AC-140-6 — Busy states undergo accessibility review

- **WHEN** busy states undergo accessibility review
- **THEN** Accessibility checks pass for idle, busy and disabled states.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-140-1 — Busy ancestor

- **WHEN** the child finishes its last promise while the parent remains busy
- **THEN** the child reports no local work but remains blocked.

#### Scenario: REQ-UI-004 — Report busy state

- **GIVEN** an announced busy cycle with a done label
- **WHEN** one tracked promise rejects before the scope returns to idle
- **THEN** the done label is suppressed.

### Requirement: 141 Button and link

Buttons and links MUST preserve disabled and loading behavior across visual variants.

Apply [the Actions: Button and Link rules](#rules-141).

#### Scenario: AC-141-1 — Action variants render

- **WHEN** action variants render
- **THEN** Every intent and size renders its class and `data-*` state.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-141-2 — A loading button is activated

- **WHEN** a loading button is activated
- **THEN** A loading button ignores clicks at once; `data-loading` appears only after `showDelay` and stays for `minDuration`.

_Verification_ — component tests with fake timers

#### Scenario: AC-141-3 — A button inherits busy state

- **WHEN** a button inherits busy state
- **THEN** Inside a busy scope a button is blocked; with `ignoreBusy` it is not.

_Verification_ — component tests

#### Scenario: AC-141-4 — A disabled link is activated

- **WHEN** a disabled link is activated
- **THEN** A disabled link has no `href`, has `aria-disabled` and emits no `select`.

_Verification_ — component tests

#### Scenario: AC-141-5 — Actions undergo accessibility review

- **WHEN** actions undergo accessibility review
- **THEN** Accessibility checks pass for default, loading, disabled and active states.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-141-1 — Disabled navigation

- **WHEN** a disabled link receives keyboard activation
- **THEN** it exposes no usable destination and does not navigate.

#### Scenario: REQ-UI-003 — Display a button with an icon

- **GIVEN** the WithIcon story
- **WHEN** its play assertions run
- **THEN** the Add item button has data-icon and its SVG has aria-hidden=true and data-size=lg.
