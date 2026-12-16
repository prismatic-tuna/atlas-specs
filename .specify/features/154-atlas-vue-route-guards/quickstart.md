# Quickstart: validate atlas-vue route guards

**Feature**: `154-atlas-vue-route-guards` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

This guide proves the feature works from end to end. The full API is in
[contracts/router-entry.md](contracts/router-entry.md) and
[contracts/gate-entries.md](contracts/gate-entries.md). The state rules are in
[data-model.md](data-model.md).

## Where it runs

Every command below runs on the **GitHub-hosted `quality` job** in
`.github/workflows/ci.yml` (`ubuntu-latest`), which runs on pull requests
(constitution G-1). Do not run the commands on agent compute, a VM or the shared
GKE cluster. If hosted Actions is unavailable, queue the run or escalate. The
PR body records the head SHA the run tested.

## Prerequisites

- Node 24 and the committed `package-lock.json` (`npm ci`), as the workflow sets them up.
- `vue-router ^5` (a dev dependency of `atlas-vue`).
- The flag store (`ATLAS_FLAGS_KEY`) and the policy store (`ATLAS_POLICY_KEY`).
  The existing `atlas-vue/flags` and `atlas-vue/policy` entries provide them.

## Steps and expected results

The `quality` job runs these steps in order. `build` comes before `test`, so
the size tests can read `dist/`.

| #   | Command (from the repo root)                       | Proves                                                                                                        | Expected                                                                                        |
| --- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1   | `npm run typecheck`                                | AC-154-7: `src/tests/router/types.test-d.ts` rejects a wrong `meta.flag`, `meta.policy` and component options | Exit 0. Every `@ts-expect-error` is used                                                        |
| 2   | `npm run build`                                    | The `router`, `flags/router` and `policy/router` entries are emitted                                          | `dist/router.js`, `dist/flags/router.js`, `dist/policy/router.js` and their `.d.ts` files exist |
| 3   | `npm run lint:package -w atlas-vue`                | The exports map and types resolve (publint, attw)                                                             | No errors for `./router`, `./flags/router` or `./policy/router`                                 |
| 4   | `npm test` → `src/tests/router/router.test.ts`     | AC-154-1 … AC-154-6 (table below)                                                                             | All pass                                                                                        |
| 5   | `npm test` → `src/tests/router/bundleSize.test.ts` | AC-154-8: caps hold, and no router or gate code is in `atlas-vue.js` or `flags.js`                            | All pass. If a cap fails, report the exact bytes to the owner; never edit the cap               |

### What each router test proves

| AC        | Scenario                                                                                                     | Expected outcome                                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| AC-154-1  | Navigate to a lazy route whose `meta.policy` denies                                                          | Redirected to the `onDenied` target. The page loader is **never called**                                                                  |
| AC-154-2  | Named view `side` has the component option `policy: "Admin"`; the user is not an admin                       | Denied in `beforeResolve`                                                                                                                 |
| AC-154-3  | The flag store is loading; navigate to `meta.flag`                                                           | The navigation waits, then completes when loading ends                                                                                    |
| AC-154-3  | The identity `ready` rejects / a gate's `whenReady` throws synchronously (gap G-2) / a gate's `check` throws | Denied: the policy store denies as `unauthenticated` when `ready` rejects; the stub gates deny as `forbidden`. The navigation never hangs |
| AC-154-4  | The route fails policy (guest), policy (role) and a flag at once                                             | `onDenied` receives `unauthenticated`; without the guest case, `forbidden`                                                                |
| AC-154-5  | `onDenied` returns the denied route, a denied target, `false`, or throws                                     | The navigation is cancelled. No loop                                                                                                      |
| AC-154-6  | On an allowed page: turn the flag off / sign out / downgrade the role                                        | `router.replace` to the `onDenied` target                                                                                                 |
| R-154-7   | `app.unmount()`, then change a flag                                                                          | No recheck, no navigation                                                                                                                 |
| R-154-8/9 | Server (no `window`): the flag store is loading / the identity is unsettled                                  | No wait. `flag-off` / `unauthenticated`                                                                                                   |

## Manual usage check (optional, in a consuming app's PR preview)

Use the snippet in the spec's Design section. Expected:

- A guest who opens `/admin` lands on `/login?next=%2Fadmin`.
- Turning off `new-billing` while on the billing page moves the user to `not-found`.

These guards only shape navigation. The server still enforces access (see
`docs/policy.md`).
