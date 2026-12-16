# SPEC-154: atlas-vue route guards

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                  |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                  |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                               |
| Assumes  | The `atlas-vue` package builds with a way to add a public entry; `vue-router` 4 as an optional peer dependency; the flag store provided under `ATLAS_FLAGS_KEY` (with `loading`, `version` and `read(key)`); the policy store provided under `ATLAS_POLICY_KEY` (with `settled`, `version`, `identity()` and `check(rule, route)` returning allowed, `unauthenticated` or `forbidden`) |
| Delivers | Entries `atlas-vue/router` (`atlasGuard`, `Gate`, `GateFactory`, `Denial`, `DenyReason`), `atlas-vue/flags/router` (`flagGate`) and `atlas-vue/policy/router` (`policyGate`)                                                                                                                                                                                                           |

## Context

Some pages may only be shown when a feature flag is on, or when the user
passes an access rule. A route declares that need, for example
`meta: { flag: "new-billing", policy: { role: "admin" } }` or the same as
component options, and a router guard enforces it before the page shows.

The guard is generic: it runs **gates**. A gate reads one route option
(`flag` or `policy`), answers allow, deny or wait, and can say when its
answers may have changed. Flags and policy each ship a gate, in their own
entry, so an app that uses neither never loads them.

## Goals

- Declarative route rules on `meta` or on the page component.
- No page chunk loaded for a denied route when the rule is on `meta`.
- Pages that become denied (flag turned off, user signed out) leave at once.
- Never a redirect loop.

## Out of scope

- How flags are fetched and how identity is known: the gates read existing
  stores.
- Hiding links or buttons inside a page.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-154-1  | `atlasGuard(router, { gates, onDenied })` MUST return a Vue plugin. `gates` are factories `(app) => Gate`, so a gate can read the app's injected stores. `onDenied(to, denial)` returns a location to redirect to, or `false`/nothing to cancel.                  |
| R-154-2  | A `Gate` MUST have `option` (the rule name), `check(rule, to)` returning `"allow"`, `"wait"` or a `Denial` `{ reason, rule }`, `whenReady()` and `subscribe(onChange)` returning a stop function. After `whenReady()` resolves, `check` MUST NOT return `"wait"`. |
| R-154-3  | The guard MUST check rules from `meta` in `beforeEach` (before lazy chunks load) and rules from component options and `meta` in `beforeResolve`, across every matched record and every named view.                                                                |
| R-154-4  | When gates answer `"wait"`, the guard MUST await their `whenReady()` and check again; still waiting, a failed wait or a gate that throws MUST deny as `forbidden`.                                                                                                |
| R-154-5  | With several denials, the guard MUST report the most urgent: `unauthenticated`, then `forbidden`, then `flag-off`.                                                                                                                                                |
| R-154-6  | The guard MUST NOT redirect to the route it is denying, MUST NOT redirect again from a redirect target it just produced, and MUST cancel if `onDenied` throws.                                                                                                    |
| R-154-7  | When any gate's `subscribe` fires, the guard MUST recheck the current route and replace it with the `onDenied` target if it is now denied. All hooks and subscriptions MUST stop when the app unmounts.                                                           |
| R-154-8  | `flagGate()` MUST read rule `flag` (a key or keys that must all be on). On the client it MUST wait while the flag store is loading; on the server it MUST NOT wait. A key that is off or unknown MUST deny as `flag-off`.                                         |
| R-154-9  | `policyGate()` MUST read rule `policy`. It MUST wait on the client until identity is settled; on the server, or without a policy store, it MUST deny as `unauthenticated`. Otherwise the store's answer decides.                                                  |
| R-154-10 | Each gate entry MUST augment Vue's `ComponentCustomOptions` with its option (`flag?: string \| readonly string[]`, `policy?: PolicyRule`), and the router entry MUST type `RouteMeta` the same way, so rules are type-checked.                                    |

## Design

```ts
import { atlasGuard } from "atlas-vue/router";
import { flagGate } from "atlas-vue/flags/router";
import { policyGate } from "atlas-vue/policy/router";

app.use(
  atlasGuard(router, {
    gates: [policyGate(), flagGate()],
    onDenied: (to, { reason }) =>
      reason === "unauthenticated"
        ? { name: "login", query: { next: to.fullPath } }
        : reason === "forbidden"
          ? { name: "forbidden" }
          : { name: "not-found" },
  }),
);
```

```mermaid
flowchart TD
  N[navigation] --> M["beforeEach: meta rules"]
  M -->|allow| C["beforeResolve: meta + component rules"]
  M -->|wait| W["await whenReady, check again"]
  W --> C
  C -->|deny| D["onDenied target, or cancel"]
  C -->|allow| P[page shown]
  S[gate change] --> R["recheck current route"] --> D
```

> **D-154-1** Waiting that never settles denies. _Reason:_ fail closed; a
> page behind a rule never shows on a guess.

> **D-154-2** Gates live in the flags and policy entries, not the router
> entry. _Reason:_ the router entry stays free of both, so apps load only
> the gates they use.

> **D-154-3** The server never waits. _Reason:_ server rendering must
> finish; identity and flags that are not known yet deny, and the client
> rechecks after hydration.

## Acceptance criteria

| ID       | Check                                                                                                              | How it runs                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| AC-154-1 | A denied `meta` rule redirects without loading the page chunk                                                      | `npm run test` in `packages/libs/atlas-vue/`      |
| AC-154-2 | Component-option rules on a named view are enforced                                                                | router tests                                      |
| AC-154-3 | A route waiting on loading flags resolves after loading; a gate that never settles or throws denies as `forbidden` | router tests                                      |
| AC-154-4 | `unauthenticated` wins over `forbidden`, which wins over `flag-off`                                                | router tests                                      |
| AC-154-5 | A redirect to a denied target cancels instead of looping                                                           | router tests                                      |
| AC-154-6 | Turning a flag off or signing out while on a page redirects away                                                   | router tests                                      |
| AC-154-7 | A wrong rule type in `meta` or a component option fails type checking                                              | `npm run typecheck` in `packages/libs/atlas-vue/` |
| AC-154-8 | The router entry stays inside its size budget and contains no flag or policy code                                  | size test after build                             |

## Risks

| Risk                                 | Mitigation                                                           |
| ------------------------------------ | -------------------------------------------------------------------- |
| Teams treat route guards as security | Docs state the server enforces access; guards only shape navigation. |
