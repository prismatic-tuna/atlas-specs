# Research: atlas-vue behaviour composables

Phase 0 output for [plan.md](./plan.md). The Technical Context had no
`NEEDS CLARIFICATION` entries; these items resolve the design questions behind
it. Sources: the spec's Stack field and Design section, the existing files in
`packages/libs/atlas-vue/src/composables/`, and `packages/libs/atlas-vue/AGENTS.md`.
Nothing was built, run or fetched.

## R-1 Existing code versus the Design layout

- **Decision**: Reconcile the existing folder with the Design. Rename
  `useMachine.ts` to `machine.ts`. Merge `restoreNativeChecked.ts` and
  `restoreNativeValue.ts` into `restoreNative.ts`. Export `usePosition` and
  `usePresence` from `index.ts`, which currently exports only `setPositionEngine`
  and does not export `usePresence`. Keep every name already exported from the
  barrel, so consumers that import through `@atlas-vue/composables` do not change.
- **Rationale**: The approved Design names the files; consumers depend on the
  barrel, not file paths, so renames are safe behind it.
- **Alternatives considered**: Keep the current file names and treat the Design
  as advisory. Rejected because it leaves the delivered layout diverging from
  the approved spec.

## R-2 Out-of-scope composables already in the folder

- **Decision**: Leave `useBusy`, `useForm`, `useField`, `useDisabledControl`,
  `useToast`, `useHasText` and `useDescribedByParts` in place and out of this
  feature's scope. Don't move, delete or test them here. Apply the import
  boundary (R-115-15) to the whole of `src/composables/` as AC-115-6 states. If
  one of those files breaks the rule, report it to the owner instead of adding an
  exemption.
- **Rationale**: The spec puts busy state, form fields, disabled controls and
  toasts out of scope, and says each belongs to its component family. Moving
  them is that family's work (G-8: one concern). Exempting them would weaken a
  check silently (G-3).
- **Alternatives considered**: Relocate them now. Rejected as scope creep.
  Scope the lint rule to the delivered files only. Rejected because AC-115-6
  names the folder.

## R-3 Test location

- **Decision**: Put tests in `src/composables/tests/` as the Design shows, and
  make sure `vitest.config.ts` includes that glob. Flag the difference from the
  package guide (`src/tests`) to the owner.
- **Rationale**: The approved spec is the contract for this feature. If the
  existing include glob covers only `src/tests/**`, tests in the new folder would
  silently not run, so the include must be checked explicitly.
- **Alternatives considered**: `src/tests/composables/`. That follows the
  package guide but contradicts the spec, so it needs a spec amendment instead
  of a plan-level choice.

## R-4 Position engine detection and the JavaScript fallback

- **Decision**: Pick the engine once per page.
  `CSS.supports("anchor-name: --a") && CSS.supports("position-anchor: --a")`
  selects `"css"`; anything else, including environments without `CSS.supports`,
  selects `"js"`. `setPositionEngine("css" | "js")` overrides detection, and
  passing nothing restores detection.
  - **CSS engine**: assign a unique `anchor-name` to the anchor and set
    `position-anchor`, `position-area` (from side and align) and
    `position-try-fallbacks: flip-block` or `flip-inline` on the content. Read the
    rendered side back after layout to report `data-side`.
  - **JS engine**: measure the anchor and content with `getBoundingClientRect`
    and the viewport. Choose `side`, flip to the opposite side when the content
    does not fit, and resolve `align` with `start` and `end` mirrored in
    right-to-left text for `top` and `bottom`. Swap `left` and `right` for
    logical placement in right-to-left text. Write `--atlas-position-x` and
    `--atlas-position-y` in px. Recompute on open, on resize, on scroll (capture,
    passive) and on `ResizeObserver` of both elements, and stop when closed.
- **Rationale**: D-115-1. jsdom has no layout and no anchor positioning, so tests
  force an engine and stub rects. For CSS, tests assert the written properties;
  for JS, they assert the computed variables and flips (AC-115-3, both
  directions, both engines).
- **Alternatives considered**: Always use JS. Rejected by D-115-1 because of the
  scroll cost. A third-party floating library is also rejected: it would add a
  runtime dependency and the package keeps its runtime dependencies minimal.

## R-5 Presence and exit animations

- **Decision**: `isPresent` becomes `true` immediately when `open` becomes
  `true`. When `open` becomes `false`, read
  `getComputedStyle(content).animationName`. If it is `none` or empty, or there
  is no content, unmount at once. Otherwise wait for `animationend` or
  `animationcancel` on the content itself, ignoring events that bubble from
  children. Reopening during the exit cancels the wait.
- **Rationale**: R-115-6. jsdom reports no animations, so the "no animation"
  path runs naturally and tests stub `getComputedStyle` for the animated path.
- **Alternatives considered**: A timeout based on `animation-duration`. Rejected
  because it is fragile with delays and multiple animations.

## R-6 Top-layer stack

- **Decision**: Keep a module-level `shallowReactive` array of layer records
  `{ id, element }`. `useTopLayer()` returns `register(el)` and `unregister()`
  bound to the calling component, plus `isTop` (computed) and `host` (computed:
  the element of the topmost layer, or `document.body` when the stack is empty).
  The caller unregisters on scope dispose. `resetTopLayer()` empties the array.
- **Rationale**: D-115-3, R-115-7. One stack per page lets `useDismiss` and
  `useAnnouncer` agree on what is on top.
- **Alternatives considered**: Provide/inject the stack. Rejected because sibling
  trees and teleported content would not share it. The native `<dialog>` top
  layer is also rejected: it cannot be queried and it does not cover popovers.

## R-7 Dismissal semantics

- **Decision**:
  - **Escape**: listen to `keydown` on `document` in the bubble phase. Ignore the
    event when `event.defaultPrevented` is true ("already handled") or when the
    layer is not on top. On dismissal, call `preventDefault()` so outer layers
    see the event as handled.
  - **Outside press**: listen to `pointerdown` on `document` in the capture
    phase. Dismiss when the target is outside the content and the trigger
    (`contains`, using the `composedPath()` check for shadow roots).
  - **Focus outside**: when `focusOutside` is set, listen to `focusin` on
    `document` and dismiss when the target is outside both elements.
  - Install listeners only while `open` is true.
- **Rationale**: R-115-8 and AC-115-2. Two layers open plus one `Escape` closes
  only the top one, because only the top layer reacts and `preventDefault` marks
  the event as handled.
- **Alternatives considered**: `stopPropagation`. Rejected because it breaks
  unrelated listeners.

## R-8 Roving focus

- **Decision**: Use `useRovingFocus({ collection, orientation, loop, dir })`.
  Arrow keys map by orientation (`horizontal`, `vertical` or `both`). In
  right-to-left text `ArrowLeft` and `ArrowRight` swap. `Home` and `End` go to
  the first and last enabled items. Only the active item has `tabindex="0"`;
  the others have `-1`. Disabled items are skipped by working from
  `collection.items({ enabled: true })`. With `loop`, focus wraps at the ends;
  without it, focus stops.
- **Rationale**: R-115-4 and R-115-5. The collection orders items with
  `compareDocumentPosition`, so the order does not depend on registration.
- **Alternatives considered**: Sort by registration order. Rejected because
  conditional rendering breaks it.

## R-9 Delayed flag timing

- **Decision**: Use a four-state machine: `idle → pending → shown → holding`.
  When `source` becomes true, start a timer for `delay`. If `source` becomes
  false before the timer ends, go back to `idle` without ever showing. When the
  timer ends, the flag becomes `true` and the `shown` time is recorded. When
  `source` becomes false, the flag stays `true` until `minDuration` has passed
  since it was shown. If `source` becomes true again while holding, cancel the
  hide. Clear timers on scope dispose.
- **Rationale**: R-115-11 and AC-115-4, testable with `vi.useFakeTimers()`.
- **Alternatives considered**: Debounce only. Rejected because it gives no
  minimum display time.

## R-10 Announcer

- **Decision**: Create one shared live region per page, lazily:
  a visually hidden `<div role="status" aria-live="polite" aria-atomic="true">`
  appended to the top-layer `host`, and re-parented when the host changes.
  `announce(text)` clears the region, then sets the text on the next animation
  frame, so the same message is announced again.
- **Rationale**: R-115-12. The region must stay in the top layer, or modal
  content makes it inert to screen readers. Creating a DOM node is not "markup
  rendering" in the R-115-15 sense: no template or component is involved.
- **Alternatives considered**: An assertive region. Rejected because the spec
  says polite. A region per component is also rejected, because duplicate
  regions cause duplicate announcements.

## R-11 Ids

- **Decision**: `useAtlasId(part)` returns `` `atlas-${part}-${useId()}` `` and
  throws when it is called outside `setup()`, because `useId()` then returns
  `undefined` and warns.
- **Rationale**: R-115-2 and G-3. Server and client ids must match, and a
  fabricated fallback id would break that silently.
- **Alternatives considered**: A counter fallback. Rejected because it is not
  SSR-stable.

## R-12 State-chart runner and type tests

- **Decision**: `createMachine(config)` returns a pure, typed definition, and
  `useMachine(machine, options)` returns a reactive `state` (a value plus
  context), `send(event)` and `matches(value)`. Supported:
  - nested (`states`) and parallel (`type: "parallel"`) nodes
  - transitions written as a target or as `{ target, guard, actions }`
  - actions that return `Partial<Context>`, merged in order
  - `entry` and `exit` hooks, run from the deepest exit to the shallowest entry
  - `onTransition(state, event)`

  Unknown events are dropped at run time. Event names are a string-literal union
  inferred from the config, so `send({ type: "nope" })` is a compile error.
  Type tests live in `tests/machine.test-d.ts` and run in Vitest typecheck mode
  with `expectTypeOf` and `@ts-expect-error`.

- **Rationale**: D-115-2, R-115-13 and AC-115-5. The existing `useMachine.ts`
  already exports `MachineConfig`, `MachineNode`, `StateValue` and related types,
  so keep those names to avoid churn.
- **Alternatives considered**: XState. Rejected by D-115-2.

## R-13 Where acceptance checks run

- **Decision**: Run every check (`npm test`, typecheck, type tests, lint and the
  lint-rule tests) on GitHub-hosted Actions only. The package guide states that
  "CI is currently disabled" and that local checks are the gate. That conflicts
  with constitution G-1 and the repository `AGENTS.md`, which take precedence. If
  hosted Actions is unavailable, queue or escalate. Do not run the checks on a
  developer machine, on agent compute or on the shared cluster.
- **Rationale**: G-1 and the Atlas execution rules.
- **Alternatives considered**: Follow the package guide's local gate. Rejected
  because it violates G-1.

## R-14 Import boundary enforcement

- **Decision**: Add an ESLint restriction for files under `src/composables/**`
  that forbids imports of `@atlas-vue/components/**`, `@atlas-vue/locale/**`,
  style modules (`*.css`, `@atlas-vue/styles/**`) and feature modules
  (`@atlas-vue/builder`, `@atlas-vue/flags`, `@atlas-vue/policy`,
  `@atlas-vue/router`, `@atlas-vue/registry`, `@atlas-vue/plugin`). Extend the
  existing domain-imports rule if it supports per-folder deny lists; otherwise
  use `no-restricted-imports` overrides. The negative test is a rule test that
  asserts an error for each forbidden category (see
  [contracts/lint-boundary.md](./contracts/lint-boundary.md)).
- **Rationale**: R-115-15 and AC-115-6. The package already enforces domain
  boundaries through lint rules with tests (`npm run test:lint-rules`).
- **Alternatives considered**: A review checklist. Rejected because it is not
  mechanical. The exact alias list must be confirmed against the package's
  `tsconfig.json` paths when the work is done.
