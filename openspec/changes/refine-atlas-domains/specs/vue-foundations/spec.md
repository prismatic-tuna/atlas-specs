# Spec Delta

## MODIFIED Requirements

### Requirement: Library packaging and exports

The library MUST publish typed ESM entry points without bundling Vue.

The local rules R-110-1 through R-110-10 apply.

#### Scenario: AC-110-1 — The library builds without components

- **WHEN** the library builds without components
- **THEN** The empty package builds and emits `dist/atlas-vue.js` and `dist/src/index.d.ts`.

_Verification_ — `npm run build` in `packages/libs/atlas-vue/`

#### Scenario: AC-110-2 — Package metadata is checked

- **WHEN** package metadata is checked
- **THEN** `publint` and `attw --profile esm-only` pass.

_Verification_ — `npm run lint:package`

#### Scenario: AC-110-3 — Source and declarations are type-checked

- **WHEN** source and declarations are type-checked
- **THEN** Type-check passes for source and tests.

_Verification_ — `npm run typecheck`

#### Scenario: AC-110-4 — Source crosses a forbidden import boundary

- **WHEN** source crosses a forbidden import boundary
- **THEN** A source file importing through `../` fails lint.

_Verification_ — lint negative test

#### Scenario: AC-110-5 — An entry exceeds its budget

- **WHEN** an entry exceeds its budget
- **THEN** The size test fails when an entry exceeds its budget.

_Verification_ — size test with a deliberately low budget

#### Scenario: AC-110-6 — Vue is resolved during bundling

- **WHEN** Vue is resolved during bundling
- **THEN** `vue` does not appear inside any file in `dist/`.

_Verification_ — build output check

#### Scenario: Incomplete export

- **WHEN** an entry exposes an import path but omits its types condition
- **THEN** package acceptance fails for that entry.

### Requirement: Theme tokens

Theme overrides MUST preserve the public token vocabulary and logical layout direction.

The local rules R-111-1 through R-111-8 apply.

#### Scenario: AC-111-1 — Theme tokens are resolved

- **WHEN** theme tokens are resolved
- **THEN** Every branding token and reference is present in the built CSS.

_Verification_ — branding token test

#### Scenario: AC-111-2 — An app overrides a theme token

- **WHEN** an app overrides a theme token
- **THEN** Compiling an app theme with `--spacing: 0.3rem` together with atlas-vue's CSS, in both import orders, keeps `0.3rem`.

_Verification_ — theme order test with `@tailwindcss/node`

#### Scenario: AC-111-3 — Styles are checked for directionality

- **WHEN** styles are checked for directionality
- **THEN** No physical property (`left`, `right`, `margin-left`, …) appears in token CSS.

_Verification_ — logical properties test

#### Scenario: AC-111-4 — Tailwind resolves theme references

- **WHEN** Tailwind resolves theme references
- **THEN** Every token referenced by `tailwind.css` is declared in `tokens.css`.

_Verification_ — token cross-check test

#### Scenario: Direction change

- **WHEN** an app switches direction while keeping the same theme
- **THEN** logical spacing follows the new direction without renaming any branding token.

### Requirement: Core utilities

Core helpers MUST work without Vue or component dependencies.

The local rules R-112-1 through R-112-5 apply.

#### Scenario: AC-112-1 — Class inputs are combined

- **WHEN** class inputs are combined
- **THEN** `cn` matches `clsx` output for strings, arrays, objects and falsy values.

_Verification_ — unit tests in `packages/libs/atlas-vue/`

#### Scenario: AC-112-2 — The environment lacks development signals

- **WHEN** the environment lacks development signals
- **THEN** `isDev` returns `false` with `NODE_ENV=production` and when `process` is undefined.

_Verification_ — unit tests

#### Scenario: AC-112-3 — A warning repeats under the same ID

- **WHEN** a warning repeats under the same ID
- **THEN** `warnOnce` prints once per id in development and never in production.

_Verification_ — unit tests with a spied `console.warn`

#### Scenario: AC-112-4 — A helper imports a forbidden dependency

- **WHEN** a helper imports a forbidden dependency
- **THEN** Importing a Vue or `@atlas-vue/*` module from `src/utils/` fails lint.

_Verification_ — lint negative test

#### Scenario: Repeated diagnostics

- **WHEN** two different warning IDs each fire twice in development
- **THEN** each ID produces one warning independently.

### Requirement: Primitive

Primitives MUST preserve child event precedence and resolve the rendered element within bounded traversal.

The local rules R-113-1 through R-113-7 apply.

#### Scenario: AC-113-1 — A consumer supplies an element type

- **WHEN** a consumer supplies an element type
- **THEN** `as` renders the given tag or component; void tags render no children.

_Verification_ — component tests in `packages/libs/atlas-vue/`

#### Scenario: AC-113-2 — One child receives forwarded props

- **WHEN** one child receives forwarded props
- **THEN** `asChild` with one child merges class, style and attributes onto it; with two children or text only it renders them unchanged and warns once in development.

_Verification_ — component tests

#### Scenario: AC-113-3 — The child cancels an event

- **WHEN** the child cancels an event
- **THEN** Child handler runs first; a `preventDefault()` in it stops the parent handler.

_Verification_ — `mergeSlotProps` tests

#### Scenario: AC-113-4 — Nested roots expose an element

- **WHEN** nested roots expose an element
- **THEN** `usePrimitiveElement` finds the element through three nested components and inside a multi-root component.

_Verification_ — component tests

#### Scenario: AC-113-5 — A primitive imports outside its allowlist

- **WHEN** a primitive imports outside its allowlist
- **THEN** Importing anything but `@atlas-vue/utils`, `vue` and `ts-pattern` from `src/components/Primitive/` fails lint.

_Verification_ — lint negative test

#### Scenario: Cancelled child action

- **WHEN** a slotted child prevents the default action
- **THEN** the merged handler respects cancellation and does not perform the parent action.

### Requirement: Locale

Message resolution MUST respect overrides and substitute only explicitly supplied parameters.

The local rules R-114-1 through R-114-7 apply.

#### Scenario: AC-114-1 — Translations have multiple sources

- **WHEN** translations have multiple sources
- **THEN** Defaults, app messages, `resolveMessage` and nested `provideAtlasLocale` resolve in that order.

_Verification_ — unit tests in `packages/libs/atlas-vue/`

#### Scenario: AC-114-2 — A message contains placeholders

- **WHEN** a message contains placeholders
- **THEN** Placeholders fill from own params only; unknown placeholders stay.

_Verification_ — unit tests

#### Scenario: AC-114-3 — A caller uses an unknown translation key

- **WHEN** a caller uses an unknown translation key
- **THEN** `t("unknown.key", "x")` is a type error.

_Verification_ — type test

#### Scenario: AC-114-4 — A family declares messages

- **WHEN** a family declares messages
- **THEN** A component family's keys are all used in its source, and every key it uses is declared.

_Verification_ — key coverage test per family

#### Scenario: Inherited placeholder

- **WHEN** the only matching parameter is inherited from an object's prototype
- **THEN** the placeholder remains literal.

### Requirement: Behaviour composables

Composable behavior MUST isolate instance state and route dismissal to the topmost active layer.

The local rules R-115-1 through R-115-15 apply.

#### Scenario: AC-115-1 — A composable runs through its lifecycle

- **WHEN** a composable runs through its lifecycle
- **THEN** Each composable has unit tests for the behaviour its requirement states.

_Verification_ — `npm test` in `packages/libs/atlas-vue/`

#### Scenario: AC-115-2 — Escape reaches two open layers

- **WHEN** Escape reaches two open layers
- **THEN** With two layers open, `Escape` closes only the top one.

_Verification_ — `useDismiss` test

#### Scenario: AC-115-3 — Floating content meets a viewport edge

- **WHEN** floating content meets a viewport edge
- **THEN** Floating content flips side when the viewport is too small, in left-to-right and right-to-left text, with both engines.

_Verification_ — `usePosition` tests

#### Scenario: AC-115-4 — A signal ends before its delay

- **WHEN** a signal ends before its delay
- **THEN** A flag shorter than `delay` never shows; a shown flag stays for `minDuration`.

_Verification_ — `useDelayedFlag` tests with fake timers

#### Scenario: AC-115-5 — A machine processes transitions

- **WHEN** a machine processes transitions
- **THEN** Machine tests cover nested, parallel, guarded and ignored transitions, and type errors for unknown events.

_Verification_ — `useMachine` tests and type tests

#### Scenario: AC-115-6 — A composable imports a higher layer

- **WHEN** a composable imports a higher layer
- **THEN** Importing a component, locale or style module from `src/composables/` fails lint.

_Verification_ — lint negative test

#### Scenario: Nested dismissal

- **WHEN** a user presses Escape once with two dismissible layers open
- **THEN** only the top layer receives the dismissal.

### Requirement: Component family contract

Each component family MUST own its styles, messages and types and expose only its public entry to peers.

The local rules R-116-1 through R-116-12 apply.

#### Scenario: AC-116-1 — A family reaches into another family

- **WHEN** a family reaches into another family
- **THEN** Importing another family's internal file, the root entry, flags or policy from a family fails lint.

_Verification_ — `domain-imports` rule tests

#### Scenario: AC-116-2 — A component embeds visible copy

- **WHEN** a component embeds visible copy
- **THEN** A literal user-facing string in a template fails lint; the same line with `i18n-exempt` and a reason passes.

_Verification_ — i18n lint rule tests

#### Scenario: AC-116-3 — Family CSS uses a literal color

- **WHEN** family CSS uses a literal color
- **THEN** A literal colour in a family stylesheet fails the check.

_Verification_ — stylesheet check

#### Scenario: AC-116-4 — A component family is published

- **WHEN** a component family is published
- **THEN** Every family has an `index.ts`, a stylesheet in `@layer components`, and accessibility checks in its tests.

_Verification_ — family layout check script

#### Scenario: Private type import

- **WHEN** a family imports a sibling's internal type using a type-only import
- **THEN** the import is rejected even though it produces no runtime code.

### Requirement: Static families: Icon, Skeleton, Avatar, Card

Static components MUST preserve accessible output when an optional icon resolver or motion is unavailable.

The local rules R-117-1 through R-117-7 apply.

#### Scenario: AC-117-1 — An icon resolver is configured

- **WHEN** an icon resolver is configured
- **THEN** With a resolver, `AtlasIcon` renders the resolved component; without one, built-in names render and unknown names render `image-off` and warn once.

_Verification_ — component tests in `packages/libs/atlas-vue/`

#### Scenario: AC-117-2 — A consumer changes the rendered element

- **WHEN** a consumer changes the rendered element
- **THEN** Every part supports `as` and `asChild` (except the icon's `svg`).

_Verification_ — component tests

#### Scenario: AC-117-3 — Static components undergo accessibility review

- **WHEN** static components undergo accessibility review
- **THEN** Automated accessibility checks pass for every documented state of all four families.

_Verification_ — component tests with accessibility checks

#### Scenario: AC-117-4 — The user requests reduced motion

- **WHEN** the user requests reduced motion
- **THEN** Skeleton animation is off under `prefers-reduced-motion: reduce`.

_Verification_ — style test

#### Scenario: No icon provider

- **WHEN** an unknown icon is rendered twice without a resolver
- **THEN** both instances use the missing-image fallback and the warning is emitted once.
