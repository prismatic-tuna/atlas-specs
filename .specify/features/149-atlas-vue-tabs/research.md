# Research: atlas-vue Tabs

Phase 0 for [plan.md](./plan.md). Each entry gives the decision, the rationale and the alternatives considered. The evidence is the current repository (read-only). Nothing was built, run or fetched.

## R0. Build new or close gaps in the existing family?

- **Decision**: Close gaps. Keep the existing `src/components/Tabs/*` parts, `context.ts` and `types/tabs.ts` as the base.
- **Rationale**: The existing code already covers most requirements:
  - R-149-1: props and defaults, `defineModel`, and the root slot gets `value`.
  - R-149-2: `role="tablist"`, `aria-orientation`, and `loop` defaults to true.
  - R-149-3: `button`, `role="tab"`, `aria-selected`, `aria-controls`, `data-state`, and a tab stop through `useRovingFocus`.
  - R-149-4: `getFocusIntent` swaps the arrow keys for RTL and handles Home and End. `getNextIndex` handles `loop`. `useCollection` leaves out disabled items.
  - R-149-5: `role="tabpanel"`, `aria-labelledby`, `tabindex="0"` and `hidden`.
  - R-149-6: `baseId`, or SSR-safe `useId`, plus a collision-free encoding of the value.

  Rewriting these parts would put a component that `docs/components/Tabs.md` (approved 2026-12-07) already documents at risk, and gain nothing.

- **Alternatives**: A greenfield rewrite was rejected for that churn and risk.

## R1. `forceMount` together with `unmountOnHide`

- **Decision**: In `TabsContent.vue`, render the slot when `selected || forceMount || !unmountOnHide`.
- **Rationale**: R-149-5 says "`forceMount` MUST keep a panel mounted". Today the slot is gated by `selected || !unmountOnHide` only, so a force-mounted inactive panel loses its content when `unmountOnHide` is true.
- **Alternatives**: Documenting the current behaviour was rejected because it contradicts R-149-5.

## R2. What "unmounted when `unmountOnHide`" removes

- **Decision**: The panel element (`role="tabpanel"`, with its id, `hidden` and `aria-labelledby`) stays in the DOM. Only its **content** is unmounted. This is the current behaviour, and it is documented in `types/tabs.ts` and `Tabs.md`.
- **Rationale**: Every trigger's `aria-controls` must point at an element that exists (R-149-3, AC-149-3). Panel registration (`registerContent`, `hasContent`) depends on the panel being mounted. Removing the element would leave `aria-controls` dangling or make it flicker. The heavy part that apps want to drop is the content, and that is what gets removed (D-149-1 rationale).
- **Alternatives**: Removing the whole panel element was rejected because it breaks the tab–panel link for inactive tabs.
- **Reviewer note**: The spec says "unmounted" without saying which part. This plan reads it as "content unmounted". The spec is read-only here, so confirm this reading in review.

## R3. Where `tabs.css` lives and how it is loaded

- **Decision**: Create `src/components/Tabs/tabs.css` holding `@layer components { … }` with the `.atlas-tabs-root/-list/-trigger/-content` rules moved verbatim from `src/styles/atlas-vue.css` (about lines 361–460). `atlas-vue.css` pulls the file in with a CSS `@import` placed right after its `@layer` order statement. Extend the style tests (`logicalProperties`, `branding`, and `themeOrder` if it is affected) to scan `src/components/**/*.css` as well as `atlas-vue.css`.
- **Rationale**: The spec's family rule and Design need a family `<family>.css` in `@layer components`. Keeping one CSS entry (`vite.config.ts` injects `./styles/atlas-vue.css` into `index.ts`) leaves the `style.css` export, the build and the JS bundle-size caps (D59) unchanged. The style tests read `atlas-vue.css` as raw text, so without the change they would silently stop covering the tab rules.
- **Keep class names**: The spec draws `.atlas-tabs { … }` as a placeholder. The part classes `atlas-tabs-*` are already public styling hooks, and renaming them would break consumers.
- **Alternatives**:
  - (a) `import "./tabs.css"` from `Tabs/index.ts`. This adds a side-effect import to the JS graph and might change the chunks and bytes the size tests measure (the caps are fixed). Rejected.
  - (b) Leave the rules in `atlas-vue.css`. This does not meet the Design. Rejected.
- **Risk**: `themeOrder.test.ts` compiles `atlas-vue.css` from a string. A relative `@import` may need a `base` or loader option in that test. Fix the test harness, not the cap or the CSS order.

## R4. Manual activation with Enter and Space

- **Decision**: Rely on the native `button` click: Enter and Space on a focused `<button>` fire `click`, which calls `ctx.select`. Do not add a separate key handler. Add tests that prove Enter and Space select in manual mode and that arrow keys do not.
- **Rationale**: R-149-3 requires a `button`, so the native behaviour applies and a duplicate handler is avoided. `useRovingFocus` returns early for keys that are not navigation keys, so Enter and Space reach the button unchanged. In jsdom the tests send `click` for Enter and Space, because jsdom does not synthesise click from key events. One more test asserts that the rendered tag is `button`.
- **Alternatives**: An explicit `keydown` handler for Enter and Space was rejected. It double-fires on real buttons and only helps with `asChild` non-buttons, which the spec does not allow.

## R5. `variants.ts` and `messages.ts`

- **Decision**: Neither is needed.
- **Rationale**: The family rule asks for them "when needed". Tabs has no size or tone variants in the spec or docs. It renders no library-owned text: labels come from the consumer slot, and the list's accessible name comes from the consumer's `aria-label`. `class-variance-authority` stays unused here.
- **Alternatives**: A `variants.ts` with only a default variant would be dead code. Rejected.

## R6. Where tests live

- **Decision**: `packages/libs/atlas-vue/src/tests/tabs/`.
- **Rationale**: `vitest.config.ts` includes only `src/tests/**/*.test.ts`. The package rule says "put tests in `src/tests`". The existing `tabsIds.test.ts` is already there. The `tests/` folder in the spec's Design tree would never run unless the config changed.
- **Alternatives**: Adding `src/components/**/tests` to the include was rejected because it breaks the package rule and creates two test homes.

## R7. DOM environment for component tests

- **Decision**: Keep the global `environment: "node"`. Component tests that mount into a DOM start with `// @vitest-environment jsdom`. Add `jsdom` as an exact-pinned devDependency of `atlas-vue` at `27.4.0`, the version already in `package-lock.json`.
- **Rationale**: The spec Stack names jsdom 27. The existing SSR tests stay on node and keep their speed. G-7 requires pinned tool versions and a committed lockfile. Today jsdom is only present through other workspaces, which is fragile and undeclared.
- **Alternatives**:
  - Switching the whole package to jsdom changes every existing test's environment. Rejected.
  - happy-dom is not in the Stack. Rejected.
  - `@vue/test-utils` is not used anywhere in the package. Tests mount with `createApp` or `createSSRApp` and `h`, following the existing tests. Not added.

## R8. Accessibility checks (AC-149-5)

- **Decision**: Run `axe-core` (exact `4.14.1`, already in the lockfile through the Storybook a11y addon) against the mounted jsdom DOM for three states: horizontal, vertical, and a disabled tab. Assert zero violations. Also add explicit ARIA assertions for the tabs pattern, because axe does not check the keyboard model.
- **Rationale**: The AC needs automated accessibility checks inside component tests. axe-core is the de facto engine, runs in jsdom, and is already used in the monorepo through Storybook. Using it directly avoids a wrapper dependency. Rules that need layout (for example `color-contrast`) cannot run in jsdom. Disable only those, by name, in the test, and leave contrast to the Storybook a11y run.
- **Alternatives**:
  - `vitest-axe` or `jest-axe` add a wrapper dependency for a single matcher. Rejected.
  - Storybook-only checks would not be "component tests" as the AC requires. Rejected.

## R9. Server render and hydration ids (AC-149-4, R-149-6)

- **Decision**: Add `tabsHydration.test.ts` (jsdom). Render with `renderToString`, put the HTML into a container, and hydrate it with `createSSRApp(...).mount(container)`. Spy on `console.warn` and assert no hydration-mismatch warning. Check that trigger and panel ids, `aria-controls` and `aria-labelledby` are unchanged after hydration. Run the test both with and without `baseId`.
- **Rationale**: `useId` (inside `useAtlasId`) is stable between server and client only when the component tree matches. Hydrating is the only real proof. The existing `tabsIds.test.ts` only checks that ids are distinct on the server.
- **Alternatives**: Comparing two separate `renderToString` outputs does not exercise the client path. Rejected.
- **Note**: `aria-controls` is set only after a panel registers in `onMounted`, which does not run on the server. Server HTML therefore has no `aria-controls`, and the client adds it after mount. That is a post-mount update, not a hydration mismatch. The test must assert that no mismatch warning appears and that `aria-controls` is present after `await nextTick()`.

## R10. Text direction when `dir` is absent

- **Decision**: Keep the current resolution: `toValue(dir) ?? getComputedStyle(trigger).direction`.
- **Rationale**: Computed direction inherits from the document (`<html dir>`) and from any ancestor `dir`, so it meets "from the document when absent" and also honours local `dir` islands. This matches the existing JSDoc and `Tabs.md`.
- **Test**: In jsdom set `document.documentElement.dir = "rtl"`. jsdom maps the `dir` attribute to computed `direction`. The test confirms that ArrowLeft moves to the next tab. If the jsdom version does not compute `direction` from `dir`, the test passes `dir="rtl"` explicitly and records the limitation in a code comment.
- **Alternatives**: Reading `document.dir` only would ignore local `dir` islands. Rejected.

## R11. Where checks run

- **Decision**: All validation runs in the hosted `quality` job of `.github/workflows/ci.yml`, triggered by the PR. Nothing runs on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.
- **Rationale**: Constitution G-1 and the Atlas execution rules, plus the root `AGENTS.md`. The `quality` job already runs `npm ci`, lint, `test:lint-rules`, `format:check`, typecheck, build, `lint:package -w atlas-vue`, and `npm test`, which runs every workspace's Vitest through nx.
- **Conflict found**: `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That contradicts G-1 and is out of date, because `quality` is not paused (only `data-contracts` has `if: false`). The constitution takes precedence. Flag this for the package owner. This plan does not edit that file because it is outside the feature directory.
- **Gap**: The bundle-size tests (`src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts`) are under `src/tests`, so `npm test` in `quality` already runs them. The Storybook Playwright suite (`@atlas/storybook-vue`) also runs inside `npm test` once Chromium is installed in that job.
