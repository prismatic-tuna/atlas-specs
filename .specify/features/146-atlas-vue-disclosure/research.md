# Research: atlas-vue Disclosure

Phase 0 for [plan.md](plan.md). Technical context comes from the spec's **Stack** field
and **Design** section. Each topic was checked against the current repository source
(read only; nothing was built, tested or fetched). Every topic below is resolved; no
`NEEDS CLARIFICATION` remains. R3 and R4 also go to the owner for confirmation because
they change consumer-visible behaviour.

## R1 Current state of the family

- **Decision**: Treat this as gap-closing work on the existing
  `packages/libs/atlas-vue/src/components/Disclosure/`. Do not rewrite it.
- **Rationale**: The three parts, `context.ts`, `src/types/disclosure.ts` and the
  root-entry export (`src/components/index.ts`: `export * from "./Disclosure"`) already
  exist. Root already satisfies R-146-1 (`defaultOpen` read once through
  `useControllable(model, props.defaultOpen)`, `contentId ?? useAtlasId(...)`,
  `v-model:open`). The trigger already satisfies R-146-2: it defaults to `button`, has
  `aria-expanded`, `aria-controls` and `data-state`, and `toggle()` is guarded by
  `disabled`.
- **Alternatives considered**: A clean rewrite. Rejected: three families depend on the
  current API, and a rewrite adds risk with no requirement behind it.

## R2 Disabled handling (R-146-4)

- **Decision**: Keep `useDisabledControl(ctx.disabled, { as })` on the trigger.
- **Rationale**: For a native `button` it emits `disabled` and `data-disabled=""`. For
  non-native `as`/`asChild` it emits `aria-disabled` plus a click-capture guard. Root and
  Content already set `data-disabled`. `toggle()` checks `disabled` again, so even
  programmatic activation is blocked.
- **Alternatives considered**: Hand-written `disabled` attributes. Rejected because they
  would duplicate the shared composable.

## R3 Dismissal (D-146-2): remove `useDismiss` from Root

- **Decision**: Delete the `useDismiss(...)` call, and the now-unused `triggerRef` /
  `contentRef` wiring if nothing else needs it. Only the trigger toggles open state.
  `AtlasDropdown` and `AtlasHeaderProductMenu` currently get outside-click/Escape close
  for free. They will call `useDismiss` themselves, with their own trigger/content
  elements and the Root's `close` slot prop or their `v-model:open`, so their behaviour
  stays the same.
- **Rationale**: D-146-2 says a disclosure is page content and only its trigger closes it.
  Dropdown and the product menu behave like floating menus. The spec's own risk
  mitigation sends such content to its own families, so the dismissal behaviour belongs
  to them.
- **Alternatives considered**:
  - An opt-in `dismissible` prop on Root. Rejected: it contradicts D-146-2 and widens
    the API.
  - Dropping dismissal in consumers too. Rejected: that is a silent user-facing
    regression.
  - Migrating Dropdown to Popover. Rejected: it is a separate concern and out of scope.
- **Check**: The bundle-size tests (builder and flags) must still pass. Moving
  `useDismiss` into consumers must not exceed the caps; if it does, bring the exact bytes
  to the owner and never raise a cap.

## R4 Content mounting and `forceMount` (R-146-3, D-146-1)

- **Decision**:
  - `forceMount` false: render Content only while open (`v-if`), so it is unmounted while
    closed.
  - `forceMount` true: always render, set `hidden` while closed, and always set
    `data-force-mount=""`.
  - `data-state` and `data-disabled` keep their current meaning.
- **Rationale**: This is a direct reading of R-146-3. Unmounted content cannot be reached
  by tab and costs nothing (D-146-1). With `forceMount`, content that is closed but still
  mounted stays findable in the DOM for animation, and `hidden` keeps it out of the
  accessibility tree.
- **Impact**: The current meaning is the opposite: `forceMount` suppresses `hidden`. It
  is documented that way in `docs/components/Disclosure.md` and the `DisclosureContentProps`
  JSDoc. `AtlasNavbar` relies on it: its navigation stays visible at `md` and up while
  the mobile menu is "closed". Required follow-through:
  - Navbar CSS at `md` and up gives `.atlas-navbar-navigation` an explicit `display`.
    Author CSS beats the UA `[hidden]{display:none}` rule, so the desktop nav stays
    visible.
  - The navbar mobile breakpoint keeps relying on `hidden`.
  - Update the docs and the type JSDoc in the same PR.
- **Alternatives considered**:
  - Keep the old meaning. Rejected: it violates R-146-3 and AC-146-2.
  - Make Navbar stop using `AtlasDisclosureContent`. Rejected: a larger change in
    another family.
- **Open risk for the owner**: With the CSS override, the desktop nav renders with the
  `hidden` attribute present. Browsers expose rendered elements despite `hidden` when
  author CSS overrides `display`. The a11y tests for Navbar (existing SSR tests plus a
  jsdom check) must confirm this. The owner confirms the change of meaning (plan, "Owner
  confirmations").

## R5 Test environment and accessibility checks (AC-146-1…4)

- **Decision**:
  - Interaction tests run under jsdom with a per-file `// @vitest-environment jsdom`
    comment, so the package default `environment: "node"` and the existing SSR tests stay
    untouched.
  - Mount with `createApp(...).mount(container)` and dispatch `click` events. No
    `@vue/test-utils`: it is not in the Stack, and the repository tests do not use it.
  - Run accessibility checks with `axe-core` (`axe.run(container)`) for the open, closed
    and disabled states.
  - Add `jsdom` `27.4.0` and `axe-core` `4.14.1` to `atlas-vue` devDependencies with
    exact pins. Both versions already resolve in the root `package-lock.json`, so only
    the lockfile's dependency edges change.
- **Rationale**: The spec Stack names jsdom 27. AC-146-4 requires accessibility checks,
  and axe-core is already in the lockfile. Exact pins satisfy G-7.
- **Known axe interaction**: When closed, the trigger's `aria-controls` points to an id
  that is not in the DOM, because the content is unmounted. R-146-2 still requires
  `aria-controls`. axe-core's `aria-valid-attr-value` rule allows a missing `aria-controls`
  target when `aria-expanded="false"`. The closed-state a11y test asserts no violations,
  which guards this.
- **Alternatives considered**:
  - happy-dom. Rejected: not in the Stack.
  - Switching the whole package to jsdom. Rejected: it changes every existing test's
    environment.
  - Storybook a11y addon only. Rejected: AC-146-4 says "component tests".

## R6 Test location

- **Decision**: Put tests in `packages/libs/atlas-vue/src/tests/components/Disclosure/`.
- **Rationale**: `vitest.config.ts` only includes `src/tests/**/*.test.ts`, and the package
  guide says "put tests in `src/tests`". The spec's Design tree shows
  `Disclosure/tests/`. Those tests would never be collected, so the acceptance criteria
  could not run.
- **Alternatives considered**: Widening the Vitest `include`. Rejected: it changes
  discovery for every family.

## R7 Family CSS (`disclosure.css`, `@layer components`)

- **Decision**:
  - Create `src/components/Disclosure/disclosure.css` wrapped in `@layer components { … }`.
  - Move the existing `.atlas-disclosure-trigger` rules into it from
    `src/styles/atlas-vue.css`.
  - Delete the old `.atlas-disclosure-content[data-state="closed"]:not([data-force-mount])`
    rule. Unmounting and `hidden` now do its job.
  - Pull the file into the styles entry so the published `style.css` still contains it.
  - Keep the existing class names (`atlas-disclosure-root`, `-trigger`, `-content`).
    Consumers and docs depend on them. The spec's `.atlas-disclosure { … }` is
    illustrative.
- **Rationale**: This satisfies the Design. No family has a `<family>.css` file yet, so
  this one sets the pattern, and the spec's "Assumes" row does not match the repository
  today. The hosted build plus `lint:package` must confirm the CSS still ships in
  `style.css`.
- **Alternatives considered**: Leaving the rules in `atlas-vue.css`. Rejected: it does
  not deliver the Design's file.

## R8 Messages, variants and exports

- **Decision**:
  - No `messages.ts`: the family renders no text of its own (the trigger label is
    slotted).
  - No `variants.ts`: there are no variants.
  - `index.ts` re-exports the parts and, per the Design ("exports parts, props types"),
    the `DisclosureRootProps` and `DisclosureContentProps` types, each with JSDoc. Those
    types also stay exported from `@atlas-vue/types`.
- **Rationale**: The component family rules only ask for those files when needed.
- **Alternatives considered**: None material.

## R9 Where checks run

- **Decision**: Run every check from `packages/libs/atlas-vue/AGENTS.md` on GitHub-hosted
  Actions against the final PR head, including the builder and flags size tests and the
  Storybook test. Record the results and head SHA in the PR body.
- **Rationale**: G-1 and the root `AGENTS.md` take precedence over the package guide's
  "CI is currently disabled; these local checks are the gate". If hosted Actions is
  unavailable, queue or escalate. Do not fall back to agent compute, the retired VM or the
  shared GKE cluster.
