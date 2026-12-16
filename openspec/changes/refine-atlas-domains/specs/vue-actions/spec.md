# Spec Delta

## MODIFIED Requirements

### Requirement: Busy and disabled state

Busy scopes MUST distinguish local work from inherited blocking independently of delayed visual indicators.

The local rules R-140-1 through R-140-9 apply.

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

#### Scenario: Busy ancestor

- **WHEN** the child finishes its last promise while the parent remains busy
- **THEN** the child reports no local work but remains blocked.

### Requirement: Actions: Button and Link

Buttons and links MUST preserve disabled and loading behavior across visual variants.

The local rules R-141-1 through R-141-7 apply.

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

#### Scenario: Disabled navigation

- **WHEN** a disabled link receives keyboard activation
- **THEN** it exposes no usable destination and does not navigate.
