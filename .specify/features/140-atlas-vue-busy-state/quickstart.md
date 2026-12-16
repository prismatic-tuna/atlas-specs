# Quickstart: validating atlas-vue busy and disabled state

**Feature**: `140-atlas-vue-busy-state` | **Contract**: [contracts/busy-api.md](./contracts/busy-api.md) | **Model**: [data-model.md](./data-model.md)

## Where this runs

All commands below run **only on GitHub-hosted Actions runners**, under
constitution G-1 and the root repository policy. Do not run them on local compute,
the retired `atlas-sandbox` VM or the shared GKE cluster.

If hosted Actions is unavailable, queue the work or escalate it. Record the
results and the tested head SHA in the PR body.

## Prerequisites

- The PR head contains the Busy family under
  `packages/libs/atlas-vue/src/components/Busy/` and tests under
  `packages/libs/atlas-vue/src/tests/components/Busy/`.
- The lint allow-list change from [research.md § R1](./research.md#r1-where-the-busy-family-can-live-under-the-domain-imports-lint-blocking)
  is approved and included.
- `axe-core` is pinned as a devDependency, with the lockfile committed ([R10](./research.md#r10-accessibility-checks-ac-140-6)).

## Check sequence (workflow steps, from repo root)

```sh
npm ci
npm run lint                     # domain-imports: families import @atlas-vue/components/Busy, no deep paths
npm run format:check
npm run test:lint-rules          # includes the new Busy allow-list case
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

If a size test goes over a cap, stop. Report the exact raw and gzip bytes to
the owner, and do not change the cap.

## Scenarios mapped to acceptance criteria

All component tests use jsdom. Timing tests use fake timers.

| AC        | Scenario                                                                                                           | Expected outcome                                                                                                                                                                                                                 |
| --------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-140-1  | `track(deferred)` inside `AtlasBusyScope`, then resolve it. A nested child scope reads its slot `blocked`.         | While pending: `busy` is true, `aria-busy="true"`, `data-state="busy"`, and the child scope has `blocked=true` and `busy=false`. After the promise settles, everything returns to idle. `track` returns the same promise object. |
| AC-140-2a | Track work that resolves at 100 ms, with `showDelay` 150.                                                          | `data-loading` never appears, and the status region stays empty.                                                                                                                                                                 |
| AC-140-2b | Track work that resolves at 600 ms, with `doneLabel="Saved"`.                                                      | `busyLabel` ("Loading") is announced once after 150 ms. `data-loading` stays on for at least 400 ms. "Saved" is announced after the promise resolves.                                                                            |
| AC-140-2c | The same as 2b, but the promise rejects.                                                                           | "Loading" is announced. No `doneLabel` is announced.                                                                                                                                                                             |
| AC-140-3  | Hard-disable a `button` and an `as="a"` control, both through their own prop and through `provideDisabledScope`.   | The button has `disabled` and `data-disabled`. The `a` has `aria-disabled="true"`, `tabindex="-1"` and `data-disabled`, and no `disabled`.                                                                                       |
| AC-140-4  | A button and a text input inside a busy scope. Focus each one, then click, press Enter and Space, type, and paste. | Both stay focusable. The button's handler never runs. The input value stays the same, and `new FormData(form)` still contains it. `aria-disabled="true"` and `data-busy` are present.                                            |
| AC-140-5  | A button with `ignore-busy` inside a busy scope. A control with `disabled: false` inside a disabled scope.         | The `ignore-busy` button activates. The `disabled: false` control is enabled. Nested disabled scopes combine with OR.                                                                                                            |
| AC-140-6  | Run axe on the idle, busy (soft) and hard-disabled renders.                                                        | No violations.                                                                                                                                                                                                                   |

Extra regression scenarios:

- **R-140-9:** Switch `as` from `button` to `a` after mount. The attributes follow
  the rendered element.
- **R-140-8, select/range/color/radio:** While soft, the picker does not open on
  `mousedown` or `pointerdown`, and radio arrow keys are blocked.
- **Field inheritance:** An Input inside an `AtlasField` that does not set
  `disabled`, inside an `AtlasForm` with `disabled`, is hard-disabled.
- **Form:** Submitting while the form is `blocked` or `disabled` is prevented.
  A promise returned from `onSubmit` is tracked.
- **Locale keys:** `useLocale.keys.test.ts` passes with `busy` mapped to
  `components/Busy/`.

## Done when

- Every command above passes on the hosted runner for the final head.
- The PR body lists each result and the head SHA.
- `docs/components/Busy.md` is updated in the same PR. It documents the API
  rename (`useBusy` → `useBusyScope`), the class rename (`atlas-busy-scope` →
  `atlas-busy`) and `provideDisabledScope`.

Merging also needs explicit owner authorisation and every review, spend and
deployment gate. This guide grants none of them.
