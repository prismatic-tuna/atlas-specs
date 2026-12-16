# SPEC-118: atlas-vue feature flags

| Field    | Value                                                                                                                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                              |
| Phase    | Monorepo                                                                                                                           |
| Assumes  | The `atlas-vue` package builds; `isDev()` from `@atlas-vue/utils`; `vue` available                                                 |
| Delivers | Entries `atlas-vue/flags`, `atlas-vue/flags/unleash`, `atlas-vue/flags/flagsmith`; `runFlagAdapterContract` in `atlas-vue/testing` |

## Context

A **feature flag** turns a feature on or off without a new release, for
example to show a new page to one tenant first. Flags come from a flag
service such as Unleash or Flagsmith. Apps must not depend on one
particular service, so atlas-vue defines a **flag adapter**, a small
interface any service can implement, and reads flags only through it.

If the flag service is slow or down, the app must keep working: every flag
then falls back to a safe default.

## Goals

- Apps read flags the same way whatever the flag service.
- A flag service outage never turns a feature on by accident.
- A test kit that proves any adapter behaves correctly.

## Out of scope

- Route guards based on flags.
- Hiding UI by permission (access policy).
- Running a flag service.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-118-1  | A flag adapter MUST implement `name`, `start(context)`, `setContext(context)`, `read(key) → { enabled, variant?, value? } \| undefined`, `subscribe(listener) → unsubscribe` and optionally `stop()`. Context is `{ userId?, tenantId?, attributes? }`.                              |
| R-118-2  | `useFlags()` MUST return `flag(key)`, `all(...)`, `any(...)`, `not(...)`, and the reactive `ready`, `loading`, `error`, `context` and `setContext`. `flag(key)` MUST be a reactive boolean with `.variant` and `.payload(fallback)`, and every expression MUST support `.is(value)`. |
| R-118-3  | A flag MUST read `false`, and a payload its `fallback`, when the key is unknown, the service is not ready, `start` failed, `read` threw, or the payload type differs from the fallback's type. None of these may throw into the app.                                                 |
| R-118-4  | Before the adapter is ready, values from `bootstrap` MUST be used; once ready, the adapter's values MUST replace them.                                                                                                                                                               |
| R-118-5  | If the adapter is not ready after `readyTimeout` (default 3,000 ms), `loading` MUST become `false` and defaults MUST apply until it is.                                                                                                                                              |
| R-118-6  | `setContext` calls MUST run one at a time, in order. Until a call settles, reads MUST answer for the previous context. A failed call MUST keep the previous context and set `error`.                                                                                                 |
| R-118-7  | Each problem MUST be reported once per key in development, prefixed `[atlas-flags:<adapter name>]`.                                                                                                                                                                                  |
| R-118-8  | `memoryFlags(initial)` MUST provide an in-memory adapter with `set(key, value)`, for tests and demos.                                                                                                                                                                                |
| R-118-9  | `atlas-vue/flags/unleash` and `atlas-vue/flags/flagsmith` MUST adapt a client object the app creates, without importing the vendor SDKs, and pass the adapter contract.                                                                                                              |
| R-118-10 | `runFlagAdapterContract(makeAdapter, probeKeys)` MUST check R-118-3, R-118-4 and R-118-6 against any adapter and throw a message naming the broken rule.                                                                                                                             |
| R-118-11 | During server-side rendering the plugin MUST provide the store but not start the adapter.                                                                                                                                                                                            |
| R-118-12 | The flags entries MUST NOT import any component, and the root entry MUST NOT include flag code.                                                                                                                                                                                      |

## Design

```ts
// App setup
import { unleash } from "atlas-vue/flags/unleash";
app.use(unleash({ client }, { bootstrap, readyTimeout: 2000 }));

// In a component
const { flag, all } = useFlags();
const newBilling = flag("new-billing");
const showBeta = all(flag("beta"), flag("plan").is("pro"));
const limit = flag("upload-limit").payload(10);
```

> **D-118-1** Flags fall back to off or their default on any failure.
> _Reason:_ a feature turned on by accident is worse than one left off
> during an outage.

> **D-118-2** Adapters wrap a client the app creates. _Reason:_ the app
> controls the vendor SDK version and setup; atlas-vue stays free of vendor
> code.

## Acceptance criteria

| ID       | Check                                                                                                              | How it runs                              |
| -------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| AC-118-1 | Store tests cover bootstrap, ready, timeout, start failure, read errors, type mismatch and ordered context updates | `npm test` in `packages/libs/atlas-vue/` |
| AC-118-2 | Memory, Unleash and Flagsmith adapters pass `runFlagAdapterContract`                                               | contract tests with fake clients         |
| AC-118-3 | The root entry's output contains no flag code; each flags entry stays within its size budget                       | build output and size tests              |

## Risks

| Risk                            | Mitigation                                                                             |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| A vendor client changes its API | Each adapter is tested against the vendor's client interface through the contract kit. |
