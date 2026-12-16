# Research: atlas-vue route guards

**Feature**: `154-atlas-vue-route-guards` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

Phase 0 settles the open points in the Technical Context. All research came from
reading the repository. Nothing was built, tested or fetched.

## Finding 0: most of the feature already exists

`packages/libs/atlas-vue` already has the three entries that the spec's Design
section describes:

| Spec deliverable          | Existing source                                                   | Build entry (`vite.config.ts`) | `package.json` export |
| ------------------------- | ----------------------------------------------------------------- | ------------------------------ | --------------------- |
| `atlas-vue/router`        | `src/router/index.ts` (214 lines), re-exported by `src/router.ts` | `router` → `src/router.ts`     | `./router`            |
| `atlas-vue/flags/router`  | `src/flags/router.ts`                                             | `flags/router`                 | `./flags/router`      |
| `atlas-vue/policy/router` | `src/policy/router.ts`                                            | `policy/router`                | `./policy/router`     |

Tests already exist in `src/tests/router/router.test.ts` (about 30 cases) and
`src/tests/router/bundleSize.test.ts`. The plan therefore checks the existing code
against each requirement and closes the gaps. It does not rebuild the feature.
Gaps G-1 to G-5 below feed `tasks.md`.

## R-1 Which Vue Router major version

- **Decision**: Vue Router **5**. The test dev dependency is `vue-router ^5.5.3`,
  and the package declares an optional peer dependency `"vue-router": "^5"`.
- **Rationale**: The user named the spec's **Stack** field as the technical
  context, and it says Vue Router 5. The package already declares `^5`.
- **Conflict found**: The spec's **Assumes** field says "`vue-router` 4 as an
  optional peer dependency". The package does not match that. I left `spec.md`
  unedited (it is a read-only symlink). The spec owner should correct the Assumes
  field. This does not block the plan, because the Stack field and the package agree.
- **Alternatives considered**: Widening the peer range to `^4 || ^5`. Rejected
  because nothing tests against v4, and widening would change the published contract.

## R-2 Where the router entry lives

- **Decision**: Keep the package's existing convention. The code is in
  `src/router/index.ts` (alias `@atlas-vue/router`), and the thin entry file
  `src/router.ts` re-exports it. The flag and policy gates stay in
  `src/flags/router.ts` and `src/policy/router.ts`.
- **Rationale**: This matches the spec's file tree and the way every other entry
  is built (`flags.ts` → `flags/index.ts`, `policy.ts` → `policy/index.ts`).
- **Alternatives considered**: Pointing the build entry straight at
  `src/router/index.ts`. Rejected because it breaks the package convention and
  changes the `.d.ts` path that `package.json` publishes (`dist/src/router.d.ts`).

## R-3 Typing `RouteMeta` (R-154-10, AC-154-7): **gap G-1**

- **Current state**: Both gate entries augment `ComponentCustomOptions`. Nothing
  augments `vue-router`'s `RouteMeta`, so a wrong type such as
  `meta: { flag: 1 }` still type-checks. AC-154-7 is not met.
- **Decision**: In `src/router/index.ts`, add
  `declare module "vue-router" { interface RouteMeta { flag?: string | readonly string[]; policy?: PolicyRule } }`.
  Get `PolicyRule` with an `import type` from `@atlas-vue/policy/types`.
- **Rationale**: R-154-10 places the `RouteMeta` typing in the router entry. A
  type-only import is erased at build time, so no policy runtime code enters
  `router.js`, which keeps D-154-2 and AC-154-8 intact. AC-154-8 (the bundle-size
  test) proves this after the build.
- **Alternatives considered**: Having each gate entry augment `RouteMeta`.
  Arguably cleaner, because an app that skips a gate would not get its key, but
  this departs from R-154-10 as written. Raise it with the spec owner if wanted.
  This plan does not adopt it.
- **Verification**: Add `src/tests/router/types.test-d.ts`, modelled on
  `src/tests/policy/types.test-d.ts`. It holds `@ts-expect-error` cases for a
  wrong `meta.flag`, a wrong `meta.policy` and a wrong component option `flag`.
  `npm run typecheck` already covers `src/tests` through `tsconfig.test.json`.

## R-4 Waits that never settle (R-154-4, D-154-1, AC-154-3): **gap G-2**

- **Current state**: `decide()` runs
  `Promise.all(waiting.map(g => g.whenReady())).catch(() => undefined)` and then
  checks again. The existing code already covers three cases. A rejected wait
  (failed wait) makes the second check run. A gate that still answers `"wait"` on
  the second check is denied as `forbidden`. A `check` that throws is denied as
  `forbidden`.
- **Gap**: A `whenReady()` that **throws synchronously** escapes from `map`. The
  guard then rejects and the navigation ends in an error instead of a
  `forbidden` denial. R-154-4 says "a failed wait … MUST deny".
- **Decision**: Wrap each `whenReady()` call so that a synchronous throw becomes
  a rejected promise, for example `new Promise(r => r(gate.whenReady()))`. Add a
  router test with a stub gate whose `whenReady` throws.
- **A promise that never resolves**: The guard adds **no timer**. Neither the
  spec nor the Design section gives a duration, and a guessed timeout would be
  an invented constant. The gates own their deadlines instead: the flag store
  ends `loading` when its adapter fails, and the policy store settles when its
  `ready` rejects. The existing test "denies, without hanging, when the identity
  never becomes ready" covers the policy case. On the server, D-154-3 already
  stops any wait.
- **Follow-up for the owner**: D-154-1 says "waiting that never settles denies".
  If the owner means a gate whose `whenReady` hangs forever, the guard needs a
  bounded wait, and the spec owner must supply the duration. This is recorded as
  a risk in the plan. It does not block the work, because the two shipped gates
  always settle.
- **Alternatives considered**: A fixed guard timeout of N ms. Rejected for now
  because there is no source for N.

## R-5 Router entry size budget (AC-154-8): **open item for the owner (G-3)**

- **Current state**: `src/tests/router/bundleSize.test.ts` enforces caps that it
  labels as "Proposed D79": `router.js` 1,600 raw / 800 gzip,
  `policy/router.js` 555 / 372, and `flags/router.js` 530 / 380. The package's
  repository policy lists the fixed caps, says only the owner may change them (D59),
  and contains **no router caps**. Its size-test command also omits the router
  test.
- **Decision**: Treat the existing numbers as the working budget. **Do not
  change them.** Ask the owner to ratify the "Proposed D79" caps, or to supply
  others, before merge. If the G-1 or G-2 change pushes a cap over, report the
  exact byte counts to the owner and never raise a cap, as D59 requires.
- **Rationale**: Under D59, cap values are the owner's decision. A plan cannot
  set them.
- **Status**: Implementation is not blocked, but **merge is blocked** until the
  owner ratifies the caps.

## R-6 Keeping vue-router out of the router bundle

- **Current state**: `rollupOptions.external` lists `vue`,
  `class-variance-authority`, `clsx` and `ts-pattern`, but not `vue-router`.
  Today `src/router/index.ts` imports only types from `vue-router`, so nothing
  from it is bundled.
- **Decision**: Add `/^vue-router/` to `external` (gap G-4). It is cheap
  insurance: if someone later adds a runtime import from vue-router, it will
  resolve to the app's copy and will not be inlined into `router.js` or break
  the size cap.
- **Alternatives considered**: Leave it as is and rely on the size test.
  Rejected because a silently inlined second router instance would also break
  `RouteMeta` augmentation and router identity checks.

## R-7 Where checks run (G-1 of the constitution)

- **Decision**: All acceptance checks run on the GitHub-hosted `quality` job in
  `.github/workflows/ci.yml` (`ubuntu-latest`). It runs typecheck, build,
  `lint:package` and `npm test`, in that order, so `dist/` exists when the size
  tests run. If hosted Actions is unavailable, queue or escalate. Do not run the
  checks on local compute or the shared GKE cluster.
- **Conflict found**: The package's repository policy says "CI is currently disabled;
  these local checks are the gate". That conflicts with constitution G-1 and the
  root repository policy, which take precedence. The `quality` job also has no
  `if: false`, so the note looks stale. The package repository policy should be updated
  in the same PR (gap G-5), which also adds the router size test to its command list.

## R-8 Best practices confirmed in the existing design

- **Two-phase checking** (`meta` in `beforeEach`, `meta` plus component options
  in `beforeResolve`). This is the only way to deny before a lazy chunk loads
  (AC-154-1) and still see options on lazy components (AC-154-2). Keep it.
- **Loop safety**: Three checks prevent redirect loops. The guard keeps the last
  redirect target in `redirected` and refuses to redirect from it. It compares
  the resolved `fullPath` with the denied route. A throw from `onDenied` cancels
  the navigation. This meets R-154-6.
- **Cleanup**: `app.onUnmount` stops all router hooks and gate subscriptions
  (R-154-7). There is a test for this.
- **Server rendering**: Gates check `typeof window === "undefined"` and never
  wait on the server (D-154-3). Tests stub `window` for the client path.

## Summary of gaps feeding tasks

| Gap | Requirement / AC            | Change                                                                                                                                                                                                      |
| --- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 | R-154-10, AC-154-7          | Augment `RouteMeta` in the router entry and add a router type test                                                                                                                                          |
| G-2 | R-154-4, AC-154-3           | Catch a synchronous throw from `whenReady` and add a test                                                                                                                                                   |
| G-3 | AC-154-8                    | Get the owner to ratify the router caps (no cap edits)                                                                                                                                                      |
| G-4 | AC-154-8, D-154-2           | Mark `vue-router` as external in `vite.config.ts`                                                                                                                                                           |
| G-5 | Constitution G-1, docs rule | Update package repository policy (hosted CI, router size test); update `docs/policy.md` §5 for typed `RouteMeta`. The risk mitigation ("not security") is already in `docs/policy.md` and `docs/feature-flags.md` |

All `NEEDS CLARIFICATION` items are resolved. Open items for the owner, not
blocking the design: the stale Assumes text (R-1), the never-settling timeout
(R-4) and the cap ratification (R-5).
