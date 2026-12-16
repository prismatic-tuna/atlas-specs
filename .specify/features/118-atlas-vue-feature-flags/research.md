# Research: atlas-vue feature flags

**Feature**: 118-atlas-vue-feature-flags | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

Phase 0 of the plan. Technical context comes from the spec's Stack field and
Design section. The package `packages/libs/atlas-vue/` already contains a flags
implementation. These findings come from reading that code. No builds, tests or
network calls were run.

## R1. Starting point: build on the existing implementation

- **Decision**: Treat the existing `src/flags/` code as the baseline. Plan only
  the gaps between it and the spec (listed in [plan.md](plan.md#gap-analysis)).
- **Rationale**: The store, `useFlags`, expressions, `memoryFlags`, both adapters,
  the contract kit, SSR handling, package exports and size tests are already
  there and covered by `src/tests/flags/*.test.ts`. A rewrite would add risk and
  give nothing back.
- **Alternatives considered**: A green-field rewrite in the exact layout of the
  spec's Design tree. Rejected: same behaviour, more churn.

## R2. File layout versus the Design tree

- **Decision**: Keep the current layout:
  - `src/flags.ts` is the `atlas-vue/flags` build entry and re-exports `src/flags/index.ts`.
  - `src/flags/unleash.ts` and `src/flags/flagsmith.ts` are thin entries over `src/flags/adapters/*.ts`.
  - `useFlags.ts`, `expr.ts`, `memory.ts` and `types.ts` are split out of `index.ts`.
  - Tests live in `src/tests/flags/`, not `src/flags/tests/`.
- **Rationale**: `vitest.config.ts` only collects `src/tests/**/*.test.ts`. The
  `@atlas-vue/flags` path alias and the `vite.config.ts` entries already point at
  these files. The public entry names match the spec's **Delivers** field exactly,
  and that is the contract consumers see.
- **Alternatives considered**: Moving files to match the tree literally. Rejected:
  this changes the Vitest include pattern and aliases with no change visible to
  consumers.

## R3. What "default" means when bootstrap is present (R-118-3 vs R-118-4/5)

- **Decision**: While the adapter is **not ready**, which covers before start,
  after `readyTimeout` and after a failed `start`, a read answers **only** from
  `bootstrap`. Keys that are not in `bootstrap` read as off, and payloads read as
  their fallback. Once the adapter is ready, only the adapter answers.
- **Rationale**: R-118-4 is the specific rule for the not-ready window and names
  bootstrap as the source. Bootstrap values are set on purpose by the app, so
  serving them does not turn anything on "by accident" (D-118-1, G-3). Today,
  `store.ts` `read()` falls through to `adapter.read()` before ready. A vendor
  client with a warm local cache (for example Unleash storage) can therefore
  answer `enabled: true` before the service has confirmed it, which breaks the
  "service is not ready → false" rule of R-118-3. This is **GAP-1**.
- **Alternatives considered**:
  - _A failed `start` ignores bootstrap too (strict R-118-3)._ Rejected: it
    contradicts R-118-4 and the existing tested behaviour ("falls back to
    bootstrap and defaults when startup fails").
  - _Keep falling through to the adapter before ready._ Rejected: this is the
    accidental-enable path that D-118-1 forbids.
- **Reviewer note**: This reading of the spec should be confirmed when the plan
  is reviewed. If the strict reading is wanted, only `store.ts` `read()` and its
  tests change.

## R4. Strength of the contract kit (R-118-10)

- **Decision**: Tighten `runFlagAdapterContract`:
  1. Throw if `probeKeys` is empty. Today an empty list silently checks nothing.
  2. Throw if `start` does not reach ready. Today the R-118-4 and R-118-6
     checks are skipped when it fails, so a broken adapter passes. Contract runs
     use fake or mocked clients that must start.
  3. Prefix each failure with the rule it breaks, for example
     `Flag adapter contract broken (R-118-6): …`.
  4. Add checks that probe reads never throw (R-118-3), that `setContext`
     settles, and that two queued store `setContext` calls end on the second
     context (R-118-6 order).
- **Rationale**: R-118-10 says the kit must check R-118-3, R-118-4 and R-118-6
  and name the broken rule. Passing an adapter without checking it is the
  failure mode the kit exists to prevent.
- **Alternatives considered**: Return a list of results instead of throwing.
  Rejected: the spec says throw, and existing callers `await` it inside `it(...)`.

## R5. Proving entry isolation (R-118-9, R-118-12, AC-118-3)

- **Decision**: Add three static assertions to the size tests that run on the
  built `dist/`:
  - The import graph of `flags.js`, `flags/unleash.js` and `flags/flagsmith.js`
    reaches no component code. This is checked on the source graph: no module
    under `src/components/` and no `.vue` file is reachable from `src/flags.ts`,
    `src/flags/unleash.ts` or `src/flags/flagsmith.ts`.
  - `dist/flags/unleash.js` and `dist/flags/flagsmith.js` contain no import of
    `unleash-proxy-client` or `flagsmith`, and no inlined vendor code. The size
    caps are a weak proxy for this, so an explicit check is added.
  - The Unleash and Flagsmith budgets count the entry **plus its exclusive
    chunks**, as the existing test names already claim. Today they measure only
    the entry file.
- **Rationale**: The existing test (`atlas:flags` not in `atlas-vue.js`) already
  covers "root entry has no flag code". The other two halves of R-118-12 and
  R-118-9 have no automated check.
- **Alternatives considered**: An ESLint `no-restricted-imports` rule. Rejected
  as the only guard because it cannot see transitive imports through `@atlas-vue/*`
  aliases. It could still be added later as a fast early check.

## R6. `atlas-vue/flags/router`

- **Decision**: Out of scope. Leave `src/flags/router.ts` and its export as they
  are, and do not depend on them.
- **Rationale**: The spec puts route guards out of scope and does not list the
  entry under **Delivers**. G-8 limits a spec to one concern. Removing a
  published export would be a breaking change that this feature has no authority
  to make.
- **Alternatives considered**: Removing it or folding it in. Both rejected for
  the reasons above.

## R7. Vendor SDK practice (Unleash 3.8, Flagsmith 10)

- **Decision**: Keep the structural client interfaces (`UnleashClient`,
  `FlagsmithClient`). Keep both SDKs as exact-pinned devDependencies used only by
  tests, and keep one test per vendor that runs the contract against the **real**
  SDK client with `fetch` mocked.
- **Rationale**: This follows D-118-2: the app owns the SDK and atlas-vue ships
  no vendor code. Contract runs against the real SDK cover the spec's risk that
  a vendor client changes its API.
- **Note**: Flagsmith receives `bootstrap` as SDK default flags, while Unleash
  bootstrap stays in Atlas. Both are acceptable under R-118-4 because the store
  applies bootstrap itself until ready (R3). No change is needed.

## R8. SSR (R-118-11)

- **Decision**: No change. `installFlags` provides the store and returns before
  `subscribe` and `start` when `window` is undefined. The test "never starts
  during SSR" covers this.
- **Note**: `loading` stays `true` on the server. The spec does not cover this,
  so it is not changed.

## Open clarifications

None block the plan. R3 is resolved with a recorded interpretation that
reviewers should confirm.
