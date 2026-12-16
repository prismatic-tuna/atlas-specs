# Quickstart: validating atlas-vue Disclosure

The guide to proving the feature works. Behaviour is defined in
[contracts/disclosure-component-api.md](contracts/disclosure-component-api.md) and
[data-model.md](data-model.md).

## Where this runs

Run all commands on **GitHub-hosted Actions** against the final PR head (G-1). Do not
use local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted
Actions is unavailable, queue or escalate. Record each result and the tested head SHA in
the PR body.

## Prerequisites

- `packages/libs/atlas-vue/package.json` lists `jsdom` and `axe-core` as exact-pinned
  devDependencies, and the updated `package-lock.json` is committed (research R5).
- Disclosure tests exist under `packages/libs/atlas-vue/src/tests/components/Disclosure/`.

## Commands (from the repository root)

```sh
npm ci
npm run lint
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

To focus on the family, run `npm test -w atlas-vue -- src/tests/components/Disclosure`.

## Scenarios and expected outcomes

| #   | Scenario                                                                      | Expected                                                                                                                                            | Covers              |
| --- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1   | Mount the usage example from the spec (uncontrolled). Click the trigger twice | `aria-expanded` goes `false`→`true`→`false`; `data-state` goes `closed`→`open`→`closed` on all parts; content appears, then is removed from the DOM | AC-146-1, R-146-2/3 |
| 2   | Bind `v-model:open` to a ref. Toggle, then set the ref from outside           | `update:open` fires on toggle; the DOM follows the ref                                                                                              | R-146-1             |
| 3   | `defaultOpen` true, then change the prop to false                             | Starts open; the prop change has no effect                                                                                                          | R-146-1             |
| 4   | No `contentId`, then `contentId="x"`                                          | A generated id is used and matched by `aria-controls`; with the prop, both are `x`                                                                  | R-146-1/2           |
| 5   | `forceMount`, closed then open                                                | Content is always in the DOM with `data-force-mount`; `hidden` is present only while closed                                                         | AC-146-2, R-146-3   |
| 6   | `disabled`, click the trigger                                                 | State is unchanged; `data-disabled` is on Root, Trigger and Content; the trigger has native `disabled`                                              | AC-146-3, R-146-4   |
| 7   | Open, then click outside and press Escape                                     | Stays open                                                                                                                                          | D-146-2             |
| 8   | Render Trigger without Root                                                   | Throws (fail closed)                                                                                                                                | G-3                 |
| 9   | axe-core run in open, closed and disabled states                              | Zero violations, including closed `aria-controls` with unmounted content                                                                            | AC-146-4            |
| 10  | Dropdown and HeaderProductMenu: outside click / Escape while open             | Still close, behaviour preserved                                                                                                                    | research R3         |
| 11  | Navbar at `md` and up with the mobile menu closed                             | Navigation visible; below `md`, hidden until toggled                                                                                                | research R4         |
| 12  | Size tests                                                                    | Under the caps. If over, report the exact bytes to the owner; never raise a cap                                                                     | Repository size rule    |
| 13  | `docs/components/Disclosure.md`                                               | API and CSS sections match the contract; change history lists the three breaking changes                                                            | Docs rule           |
