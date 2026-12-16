# Data model: atlas-vue route guards

**Feature**: `154-atlas-vue-route-guards` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

Nothing here is stored. The "entities" are the TypeScript types and the runtime
state that the guard and its gates share. The public signatures are in
[contracts/](contracts/).

## Entities

### DenyReason

A union of three strings, listed from most to least urgent:

| Rank | Value               | Produced by                                                                         |
| ---- | ------------------- | ----------------------------------------------------------------------------------- |
| 0    | `"unauthenticated"` | `policyGate` (no store, server before settle, or store answer)                      |
| 1    | `"forbidden"`       | `policyGate` (store answer); the guard itself (throw, failed or never-settled wait) |
| 2    | `"flag-off"`        | `flagGate`                                                                          |

Rule: when several denials apply, the guard reports the one with the lowest
rank (R-154-5).

### Denial

| Field    | Type         | Notes                                                                                         |
| -------- | ------------ | --------------------------------------------------------------------------------------------- |
| `reason` | `DenyReason` | Required                                                                                      |
| `rule`   | `unknown`    | The rule value that denied. `undefined` when the guard denies after a wait that never settled |

### GateDecision

`"allow" | "wait" | Denial`. Once a gate's `whenReady()` has resolved, its
`check` must not return `"wait"` again (R-154-2). If it does, the guard treats
it as `forbidden`.

### Gate

| Field                 | Type            | Rule                                                                              |
| --------------------- | --------------- | --------------------------------------------------------------------------------- |
| `option`              | `string`        | The rule name. The guard reads `meta[option]` and the component option `[option]` |
| `check(rule, to)`     | `GateDecision`  | Synchronous. A throw is treated as `forbidden`                                    |
| `whenReady()`         | `Promise<void>` | A rejection or a synchronous throw counts as a failed wait (after gap G-2)        |
| `subscribe(onChange)` | `() => void`    | Returns a stop function. Called once at install time                              |

### GateFactory

`(app: App) => Gate`. The guard calls it once in `install`, so the gate can
`inject` the app's stores with `app.runWithContext`.

### GuardOptions

| Field                  | Type                                                                     |
| ---------------------- | ------------------------------------------------------------------------ |
| `gates`                | `readonly GateFactory[]` (their order does not affect which reason wins) |
| `onDenied(to, denial)` | `RouteLocationRaw \| false \| undefined`                                 |

### Route rules (where they come from)

For each gate option, the guard collects rules from every `to.matched` record:

| Source                                                  | Read in                              | Covers                                |
| ------------------------------------------------------- | ------------------------------------ | ------------------------------------- |
| `record.meta[option]`                                   | `beforeEach` **and** `beforeResolve` | Checked before any lazy chunk loads   |
| `record.components[view][option]`, for every named view | `beforeResolve` only                 | Lazy components have resolved by then |

Every rule found must pass. There is no "closest record wins".

Typing (after gap G-1):

| Location                                                | `flag`                        | `policy`     |
| ------------------------------------------------------- | ----------------------------- | ------------ |
| `RouteMeta` (augmented in the router entry)             | `string \| readonly string[]` | `PolicyRule` |
| `ComponentCustomOptions` (augmented in each gate entry) | same                          | same         |

### External stores the gates read (owned by other entries)

| Store                                | Injection key      | Fields used                                                                                                       |
| ------------------------------------ | ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Flag store (`src/flags/store.ts`)    | `ATLAS_FLAGS_KEY`  | `loading: Ref<boolean>`, `version: Ref<number>`, `read(key) → { enabled } \| undefined`                           |
| Policy store (`src/policy/store.ts`) | `ATLAS_POLICY_KEY` | `settled: Ref<boolean>`, `version: Ref<number>`, `identity()`, `check(rule, route) → { allowed: true } \| Denial` |

The guard consumes these through the store APIs only and never changes them
(constitution G-6).

## Guard runtime state

| State                             | Lifetime                                                                                      | Purpose                                                |
| --------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `gates: Gate[]`                   | From install to unmount                                                                       | Built from the factories                               |
| `redirected: string \| undefined` | Set by a denial; cleared by `afterEach`, `onError` or the next navigation to a different path | Loop guard (R-154-6)                                   |
| `stops: (() => void)[]`           | Until unmount                                                                                 | Router hook removers plus gate subscriptions (R-154-7) |

## State transitions

### One navigation

```text
start ──beforeEach(meta)──► evaluate
  evaluate: all allow ─────────────────────► beforeResolve
  evaluate: some deny, none wait ───────────► DENY
  evaluate: some wait ──► await whenReady (failures ignored) ──► evaluate again
        still wait ─────────────────────────► DENY(forbidden)
        else allow / deny as above
beforeResolve(meta + component) ──► same evaluate cycle ──► allow ──► page shown
DENY ──► to.fullPath == redirected ──────────► cancel (false)
     ──► onDenied throws ───────────────────► cancel
     ──► target falsy or resolves to to.fullPath ─► cancel
     ──► else redirected := target.fullPath; redirect
```

### Change on an open page

```text
gate.subscribe fires ──► recheck(currentRoute, meta + component)
  allowed, or the route changed meanwhile ──► nothing
  denied ──► DENY rules above ──► router.replace(target) (errors ignored)
```

### Flag gate: client and server

| Store state                               | Client     | Server                                   |
| ----------------------------------------- | ---------- | ---------------------------------------- |
| `loading`                                 | `wait`     | Check against the bootstrap/defaults now |
| loaded, every key `enabled === true`      | `allow`    | `allow`                                  |
| any key off, unknown, or a malformed rule | `flag-off` | `flag-off`                               |

### Policy gate: client and server

| Store state       | Client                     | Server                     |
| ----------------- | -------------------------- | -------------------------- |
| No store injected | `unauthenticated`          | `unauthenticated`          |
| Not `settled`     | `wait`                     | `unauthenticated`          |
| `settled`         | The store's `check` answer | The store's `check` answer |
