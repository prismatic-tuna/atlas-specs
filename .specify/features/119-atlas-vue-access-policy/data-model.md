# Data Model: atlas-vue access policy

All entities live in memory in the browser. Nothing is persisted. Field
types are summarised here; the exact TypeScript signatures are in
[contracts/policy-entry.md](./contracts/policy-entry.md).

## Identity

A snapshot of who the user is, read synchronously.

| Field           | Type                              | Required | Rules                                                                       |
| --------------- | --------------------------------- | -------- | --------------------------------------------------------------------------- |
| `authenticated` | boolean                           | yes      | `false` means signed out. Any denial is then reported as `unauthenticated`. |
| `userId`        | string                            | no       | `jwtClaims` sets it from `sub` when `sub` is a string.                      |
| `tenantId`      | string                            | no       | Supplied by the app adapter.                                                |
| `roles`         | readonly string[]                 | yes      | Used for unnamed-rule fallback (R-119-3).                                   |
| `permissions`   | readonly string[]                 | yes      | Checked before `roles` for an unnamed rule.                                 |
| `claims`        | Readonly<Record<string, unknown>> | no       | The raw JWT payload, for app predicates.                                    |

**Signed-out identity**: one frozen `{ authenticated: false, roles: [], permissions: [] }`.
It is used for anonymous users, before readiness, and for bad, expired or
unverified tokens.

## IdentityAdapter

| Member                            | Required | Rules                                                                                                                                |
| --------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `read(): Identity`                | yes      | Must be synchronous. If it throws, the check denies (warn id `read`).                                                                |
| `ready: Promise<void>`            | no       | When absent, the adapter is ready immediately. While pending, checks deny. If it rejects, checks deny permanently (warn id `ready`). |
| `subscribe(listener): () => void` | no       | Bumps the store version. The returned function is called on app unmount.                                                             |

Two built-in implementations:

- **fromStore(get, ready?)**: `read = get`. Vue tracks the getter, so it has
  no `subscribe`.
- **jwtClaims(getToken, options)**: see the state machines below.

### JwtClaimsOptions

| Field         | Type            | Required | Default         | Rules                                                                                                           |
| ------------- | --------------- | -------- | --------------- | --------------------------------------------------------------------------------------------------------------- |
| `verified`    | `() => boolean` | **yes**  | none            | Must read reactive state. Only an exact `true` counts. If it throws, it counts as `false` (warn id `verified`). |
| `roles`       | string          | no       | `"roles"`       | Claim name. The value can be a space-separated string or an array; non-strings are dropped.                     |
| `permissions` | string          | no       | `"permissions"` | Same rules as `roles`.                                                                                          |

## Rule (PolicyRule) and PolicyNode

A rule takes one of these forms:

- **Name** (`AtlasPolicy`): it becomes `{ kind: "policy", name }`.
- **Predicate** `(identity, route?) => boolean`: it becomes
  `{ kind: "predicate", check }`.
- **Node**: one of `all(...)`, `any(...)` or `not(...)`, which become
  `{ kind: "all" | "any", of: PolicyNode[] }` or `{ kind: "not", of: PolicyNode }`.
- **Array**: means all of its items. A cyclic array, or one nested more than
  32 levels, becomes an `invalid` node, which always fails.

Validation:

- **Depth**: the root is level 1, and level 33 or deeper fails the whole
  check (R-119-4; [research R6](./research.md#r6-depth-limit-counting)).
- **Unknown `kind` at runtime**: the whole check fails.
- **Predicate result**: anything other than a boolean makes the whole check
  fail. That includes a promise, which is consumed so it doesn't cause an
  unhandled rejection. Only `true` passes.
- **A failed evaluation is never turned into an allow by `not`**: the
  `failed` flag denies the whole check.

## PolicyRules

A map from `AtlasPolicy` names to `PolicyPredicate`. Lookup uses the map's
own properties only, so inherited names such as `toString` never match. If a
name has no rule, it passes when `permissions` or `roles` includes it.

## PolicyResult and DenyReason

- `{ allowed: true }`
- `{ allowed: false, reason: "unauthenticated" | "forbidden", rule: PolicyNode }`

The reason is `unauthenticated` when the identity is unavailable (no plugin,
not ready, `ready` rejected, `read` threw) or `authenticated` is false.
Otherwise it is `forbidden`. `rule` is the first failing child, descending
through `all` nodes, or the root otherwise. The full matrix is in
[contracts/deny-matrix.md](./contracts/deny-matrix.md).

## PolicyRegistry

An empty interface that apps augment with `names: "a" | "b"`. Then
`AtlasPolicy` becomes that union. Without augmentation it is `string`.

## PolicyStore (internal)

Created once per app by `policies()`. It holds:

- `version: Ref<number>`;
- `ready: Ref<boolean>`;
- `settled: Ref<boolean>`;
- `identity()` and `check(rule, route?)`.

The module-level `noPolicy` store is used when no plugin is installed: it is
never ready, already settled, and warns `missing` once.

## State machines

### Store readiness

```text
            adapter.ready absent
  [create] ───────────────────────────► READY (settled)
     │
     │ adapter.ready present
     ▼
  PENDING ──resolve──► READY (settled)
     │
     └──reject───► FAILED (settled, never ready; warn "ready")
```

Checks are evaluated only in READY. In every other state they deny with
`unauthenticated`.

### jwtClaims session

```text
  UNVERIFIED ──verified() === true (first time)──► VERIFIED   (adapter.ready resolves)
      ▲                                              │
      └──────── verified() !== true ─────────────────┘   (ready stays resolved; read() → signed-out)
```

In VERIFIED, the token state decides `read()`:

| Token                                                                          | `read()` result                                              |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| missing / empty                                                                | signed-out                                                   |
| malformed (no payload segment, bad base64 or JSON, payload not a plain object) | signed-out                                                   |
| numeric `exp` ≤ now                                                            | signed-out                                                   |
| valid, no `exp` or `exp` > now                                                 | `authenticated: true`, roles and permissions from the claims |

**Expiry timer**: on each authenticated read with a numeric `exp`, the
adapter re-arms one timeout for `min(exp − now, 2³¹−1 ms)`. When it fires,
it notifies the subscribers, the store bumps `version`, and `useCan`
recomputes ([research R5](./research.md#r5-expiry-follows-the-clock)).
