# Contract: gate entries

Each gate lives in its own entry, so an app loads only the gates it uses (D-154-2).
Both entries import `Gate`/`GateFactory` from `@atlas-vue/router` **as types only**.

## `atlas-vue/flags/router`

**Build entry**: `flags/router` → `src/flags/router.ts` · **Files**: `dist/flags/router.js`, `dist/src/flags/router.d.ts`

```ts
export function flagGate(): GateFactory; // gate.option === "flag"

declare module "vue" {
  interface ComponentCustomOptions {
    flag?: string | readonly string[];
  }
}
```

| ID   | Guarantee                                                                                                       | Requirement       |
| ---- | --------------------------------------------------------------------------------------------------------------- | ----------------- |
| C-F1 | The rule is a key, or an array of keys that must **all** have `enabled === true`                                | R-154-8           |
| C-F2 | Client: `"wait"` while `ATLAS_FLAGS_KEY.loading` is true. `whenReady` resolves on the first change of `loading` | R-154-8, AC-154-3 |
| C-F3 | Server (`typeof window === "undefined"`): never `"wait"`. Checks against the current bootstrap/defaults         | R-154-8, D-154-3  |
| C-F4 | A key that is off or unknown, or a malformed rule (not a string or array), gives `{ reason: "flag-off", rule }` | R-154-8           |
| C-F5 | `subscribe` watches `version` and `loading`                                                                     | R-154-7, AC-154-6 |
| C-F6 | Without a flag store, falls back to `noFlags` (never loading, every key unknown), so every flag rule denies     | G-3 fail closed   |

## `atlas-vue/policy/router`

**Build entry**: `policy/router` → `src/policy/router.ts` · **Files**: `dist/policy/router.js`, `dist/src/policy/router.d.ts`

```ts
export function policyGate(): GateFactory; // gate.option === "policy"

declare module "vue" {
  interface ComponentCustomOptions {
    policy?: PolicyRule;
  }
}
```

| ID   | Guarantee                                                                                                                      | Requirement       |
| ---- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| C-P1 | No policy store under `ATLAS_POLICY_KEY` gives `unauthenticated`                                                               | R-154-9, G-3      |
| C-P2 | Client, identity not `settled`: `"wait"`. `whenReady` resolves on the first change of `settled`                                | R-154-9, AC-154-3 |
| C-P3 | Server, not settled: `unauthenticated` (never waits)                                                                           | R-154-9, D-154-3  |
| C-P4 | Settled: `store.check(rule, to)` decides; `{ allowed: true }` gives `"allow"`, anything else is passed through as the `Denial` | R-154-9           |
| C-P5 | `subscribe` watches `version` and `identity()` deeply, so a sign-out or role change triggers a recheck                         | R-154-7, AC-154-6 |

## Type-check contract (AC-154-7)

Each of these lines must fail `npm run typecheck` (`@ts-expect-error` in `src/tests/router/types.test-d.ts`):

```ts
{ path: "/a", meta: { flag: 1 } }               // RouteMeta.flag
{ path: "/a", meta: { policy: 42 } }            // RouteMeta.policy
defineComponent({ flag: { on: true } })         // ComponentCustomOptions.flag
defineComponent({ policy: 42 })                 // ComponentCustomOptions.policy
```
