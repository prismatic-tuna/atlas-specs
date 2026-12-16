# Research: atlas-vue Dialog

The Technical Context comes from the spec's Stack field and Design section. It
was then checked against the existing `packages/libs/atlas-vue` source,
read-only. No network, build or test commands were run. Each item below
resolves one open question.

## R1. Closing state and waiting for exit animations

- **Decision**: `machine.ts` declares three states with `createMachine`:
  `closed`, `open` and `closing`. The events are `OPEN`, `CLOSE` and `SETTLED`.
  Entering `closing` records a token and waits on
  `element.getAnimations({ subtree: true })`. It ignores infinite animations
  and uses `Promise.allSettled` over `.finished`. It then sends `SETTLED` if
  the token still matches. `SETTLED` in `closing` goes to `closed`, whose entry
  calls `topLayer.pop` and `dialog.close()`. `OPEN` during `closing` returns
  to `open` and invalidates the token, so a stale `SETTLED` does nothing.
- **Rationale**: This matches the spec's state diagram and the wait pattern
  already in `usePresence` (`composables/usePresence.ts`). Keeping the element
  open during `closing` lets CSS exit animations play inside the top layer.
- **Alternatives considered**: (a) reuse `usePresence` directly. Rejected: it
  is a boolean presence flag, not a machine, and R-148-6 requires a machine
  that drives `data-state`. (b) `transitionend`/`animationend` listeners.
  Rejected: they miss cancelled animations and need per-property bookkeeping.

## R2. Reduced motion

- **Decision**: On entering `closing`, if
  `matchMedia("(prefers-reduced-motion: reduce)").matches` is true, or there
  are no finite running animations, send `SETTLED` straight away (still
  inside the same `send` queue). Also gate the `dialog.css` motion behind
  `@media (prefers-reduced-motion: no-preference)`.
- **Rationale**: R-148-6 says the dialog closes "at once" under reduced
  motion, even if an app stylesheet adds its own animation. Checking the media
  query explicitly makes that hold.
- **Alternatives considered**: rely only on CSS removing the animations.
  Rejected: app CSS could still animate, and the requirement is about
  behaviour.

## R3. Close requests and a controlled parent refusing them (R-148-5)

- **Decision**: Every close request writes `ctx.open.value = false`. The
  machine follows the model in a `watch(ctx.open, …, { flush: "post" })`, so
  if a controlled parent ignores the update, the model stays `true` and no
  transition happens. Escape uses `@cancel.prevent`. Chromium's close-watcher
  rules can still force-close the dialog on a repeated Escape without user
  activation. In that case the `close` event handler requests
  `open = false`. After `nextTick`, if the model is still `true` (refused), it
  calls `showModal()` again and keeps the machine in `open`.
- **Rationale**: Every close path goes through the model. Re-showing the
  dialog is the only way to honour a refusal once the browser has already
  closed the element.
- **Alternatives considered**: a `beforeClose` callback prop. Rejected: not
  in the spec, and it duplicates what `v-model` already gives.

## R4. Focus return (R-148-7)

- **Decision**: Just before the `closing → closed` entry calls
  `dialog.close()`, record whether `document.activeElement` is inside the
  dialog or is `document.body`. After closing, focus the trigger
  (`resolveElement(ctx.triggerRef.value)`) only if that was true. A close the
  browser starts follows the same path, through `syncClosed` → machine.
- **Rationale**: Today the rule only runs in `syncClosed`. Moving it to the
  machine transition covers closes from the Close button, the model and the
  backdrop.
- **Alternatives considered**: rely on the browser's own dialog focus
  restoration. Rejected: it restores to the element focused before
  `showModal()`, which may not be the trigger (for example when the dialog
  was opened by the model), and it differs between engines.

## R5. Browser test for focus return (AC-148-3)

- **Decision**: Add a second Vitest project in
  `packages/libs/atlas-vue/vitest.config.ts` that runs
  `src/tests/**/*.browser.test.ts` in Vitest browser mode with the Playwright
  Chromium provider. The hosted `quality` CI job already installs Chromium
  (`npx playwright install --with-deps --only-shell chromium`) before
  `npm test`. This needs a pinned dev dependency on the Vitest 5 Playwright
  browser provider. That dependency is **not in the Stack**, so it must be
  approved at PR review.
- **Fallback, if the reviewer rejects the new dev dependency**: cover AC-148-3
  in jsdom with a `showModal`/`close` stub and real focus calls, and add a
  Chromium story in `@atlas/storybook-vue`. That suite already runs in hosted
  CI. Under this fallback, the spec's "browser tests in
  `packages/libs/atlas-vue/`" would not be met as written, so the owner needs
  to accept it explicitly.
- **Rationale**: jsdom 27 does not implement modal top-layer focus behaviour,
  so focus return after a native close can only be proven in a browser.
- **Alternatives considered**: running checks on a developer machine or a VM.
  Rejected by G-1 and the root repository policy.

## R6. Accessibility checks (AC-148-5)

- **Decision**: Use explicit assertions that stay inside the Stack. For the
  open dialog and the open drawer, assert: the rendered element is a `dialog`
  with `open` set by `showModal`; it has an accessible name (`aria-label` or
  `aria-labelledby` that points to an existing element); the trigger has
  `aria-haspopup="dialog"`, `aria-expanded="true"` and `aria-controls` equal
  to the content `id`; Close is a `button` with `type="button"`; and
  `data-side` is logical. If the reviewer wants an automated rule engine
  (axe-core), adding it as a pinned dev dependency is a separate,
  reviewer-approved step.
- **Rationale**: The Stack names no accessibility engine, and the package has
  no axe-core usage today.
- **Alternatives considered**: adding axe-core now. Deferred because it is a
  dependency outside the Stack.

## R7. Test location

- **Decision**: `src/tests/components/Dialog/`.
- **Rationale**: The package repository policy and the `exported-jsdoc` lint expect
  tests in `src/tests`. The Vitest `include` is `src/tests/**/*.test.ts`. A
  `tests/` folder inside the family folder would not be collected.
- **Alternatives considered**: `src/components/Dialog/tests/`, as in the
  spec's Design tree. Rejected because it breaks the test-location rule and
  the test runner config. This deviates from the Design tree, which the plan
  records.

## R8. Stylesheet location

- **Decision**: Move the `.atlas-dialog-trigger`, `.atlas-dialog-close` and
  `.atlas-dialog-content` rules from `src/styles/atlas-vue.css` into
  `src/components/Dialog/dialog.css`, wrapped in `@layer components`, with
  `@reference "tailwindcss/theme.css";` at the top. Import it from
  `Dialog/index.ts`. Vite merges it into the shipped `atlas-vue.css`
  (`package.json` `sideEffects: ["**/*.css"]`). Add `[data-state="closing"]`
  exit motion and drawer slide motion by `data-side`, using logical
  `translate` with `:dir(rtl)` handling.
- **Rationale**: This follows the family rule (`<family>.css` in
  `@layer components`) and keeps the single shipped stylesheet. The browser
  targets (Firefox 115+) support `@layer` and logical properties.
- **Alternatives considered**: keep the rules in `atlas-vue.css`. Rejected by
  the family rules and the Design section.

## R9. Dev warnings that fire once

- **Decision**: Add `warnIfNotDialog(element)` and
  `warnIfUnnamedDialog(element)` in `utils/devWarnings.ts`. Each is guarded by
  a module-level flag and warns once per page load, like
  `warnIfDeprecatedDialogSide` and `warnIfUnknownIcon`. Both run in
  `onMounted`. Tests reset the module with `vi.resetModules()`.
- **Rationale**: "Warn once" (R-148-3, R-148-9, AC-148-4), consistent with
  the existing once-only warnings. A non-`dialog` element also skips
  `showModal()` and never pretends to be modal (fail closed).
- **Alternatives considered**: warning once per instance. Rejected: it gets
  noisy in lists and is inconsistent with the side-alias warning.

## R10. Where `useDisabledControl` comes from

- **Finding**: The spec's Assumes field says `useDisabledControl` is
  "exported by the Busy family". In source, it lives in
  `src/composables/useDisabledControl.ts` and is exported from
  `@atlas-vue/composables`, which Trigger and Close already import.
- **Decision**: Keep importing it from `@atlas-vue/composables`. This only
  affects the import path, not behaviour.

## R11. `showModal` in jsdom

- **Decision**: Component tests stub `HTMLDialogElement.prototype.showModal`
  and `close` where jsdom lacks them. The stubs set or clear `open` and fire
  `close`. Tests also stub `Element.prototype.getAnimations` and
  `window.matchMedia` to control R1 and R2.
- **Rationale**: This gives deterministic coverage of AC-148-1, AC-148-2 and
  AC-148-4 under the Stack's jsdom 27.
