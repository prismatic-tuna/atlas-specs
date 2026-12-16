# Quickstart: validating the behaviour composables

## Where this runs

Every command below runs **only on GitHub-hosted Actions runners** (constitution
G-1). Do not run them on a developer machine, on local compute or on the shared
cluster. If hosted Actions is unavailable, queue or escalate
([research.md § R-13](./research.md#r-13-where-acceptance-checks-run)).

## Prerequisites

- The `atlas-vue` package builds, and `vue` is installed from the committed
  lockfile (`npm ci`).
- `vitest.config.ts` includes `src/composables/tests/**/*.test.ts`, and the type
  tests `src/composables/tests/**/*.test-d.ts` run in typecheck mode
  ([research.md § R-3](./research.md#r-3-test-location)).
- `@atlas-vue/composables` resolves to `src/composables/index.ts`.

## Workflow steps (run from the repository root, in CI)

```sh
npm ci
npm run lint
npm run test:lint-rules                 # AC-115-6 boundary negative test
npm run typecheck -w atlas-vue
npm test -w atlas-vue -- src/composables/tests   # AC-115-1 … AC-115-5
npm run build -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
```

The last command checks that the composables leave the package's fixed size
caps intact. If a cap is exceeded, report the exact byte counts to the owner and
never raise the cap.

## Scenarios and expected outcomes

| #   | Scenario                                                                                                                                                            | Expected                                                                                                                       | Proves           |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| 1   | Call `inject()` from `createContext("AtlasTabsRoot")` without a provider                                                                                            | Throws `Use this part inside <AtlasTabsRoot>: context missing`                                                                 | R-115-1          |
| 2   | Render the same component on the server and hydrate it; read `useAtlasId("tab")`                                                                                    | Ids match and have the form `atlas-tab-…`                                                                                      | R-115-2          |
| 3   | Write to `useControllableProp` value, once with a `get` value and once with `get` returning `undefined`                                                             | Emits each time; local copy changes only when uncontrolled                                                                     | R-115-3          |
| 4   | Register items out of DOM order, one of them disabled                                                                                                               | `items()` is in document order; `items({ enabled: true })` leaves out the disabled one                                         | R-115-4          |
| 5   | Press arrows, `Home` and `End` in both orientations, in LTR and RTL, with and without `loop`                                                                        | Focus moves, wraps or stops as specified and skips disabled items; left and right swap in RTL                                  | R-115-5          |
| 6   | Close content with no animation, then close it with a stubbed animation                                                                                             | Unmounts at once; with the animation, unmounts only after `animationend`                                                       | R-115-6          |
| 7   | Open two layers and press `Escape` once                                                                                                                             | Only the top layer's `dismiss` is called (AC-115-2); a second `Escape` closes the other                                        | R-115-7, R-115-8 |
| 8   | Pointer press inside the trigger, inside the content, and outside both                                                                                              | Only the outside press dismisses                                                                                               | R-115-8          |
| 9   | Force each engine with `setPositionEngine`; shrink the viewport so `bottom` does not fit; repeat in RTL                                                             | Side flips to `top`; JS writes `--atlas-position-x/y`; CSS writes anchor properties (AC-115-3)                                 | R-115-9          |
| 10  | Open and close a `useAnchoredLayer`                                                                                                                                 | `data-state`, `data-side` and `data-align` reflect the state                                                                   | R-115-10         |
| 11  | With fake timers: source true for 100 ms, then for 200 ms followed by false                                                                                         | First is never shown; second shows at 150 ms and stays until 550 ms (AC-115-4)                                                 | R-115-11         |
| 12  | Call `announce("Saved")` twice                                                                                                                                      | One `role="status"` polite region inside the top-layer host; text announced both times                                         | R-115-12         |
| 13  | Machine: send events for a nested transition, a parallel transition, a guarded transition (pass and fail), and an unknown event; type test `send({ type: "nope" })` | States, context and hooks as specified; ignored event leaves the state unchanged; type test reports a compile error (AC-115-5) | R-115-13         |
| 14  | Let the browser change a native checkbox or input, then call `restoreNative*`                                                                                       | The element's `checked` or `value` matches component state again                                                               | R-115-14         |
| 15  | Lint-rule test cases from [contracts/lint-boundary.md](./contracts/lint-boundary.md)                                                                                | Forbidden imports fail; allowed imports pass                                                                                   | R-115-15         |

The API is described in [contracts/composables-api.md](./contracts/composables-api.md)
and the state rules in [data-model.md](./data-model.md).
