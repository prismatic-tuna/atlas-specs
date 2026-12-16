# Data model: admin-portal tenant switching and tenant routes

**Feature**: `161-admin-portal-tenants` | **Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md)

This model is client-side state only. There are no server schemas, and
memberships are owned by the session store and the Auth service (G-6).

## Membership (consumed, not owned)

Source: `useSessionStore().memberships` (type `Membership` in `src/api/client.ts`).

| Field      | Type              | Rules                                                                       |
| ---------- | ----------------- | --------------------------------------------------------------------------- |
| `tenantId` | `string`          | Identity. Compared exactly (case-sensitive).                                |
| `label`    | `string?`         | Display name. An empty or missing value falls back to `tenantId` (R-161-7). |
| `logoUrl`  | `string \| null?` | Optional, same-origin. Shown decoratively and hidden on load error.         |

The order of the array is the restore order (R-161-6).

## Tenant store state (`src/stores/tenant.ts`)

| Field                             | Type                                                                      | Meaning / rules                                                                                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `currentTenantId`                 | `string`                                                                  | The committed tenant. Starts as the saved preference (R-161-5) or `""` when there is none. **Never** a hard-coded tenant (G-3). It counts as active only while it is in `session.tenantIds`. |
| `descriptor`                      | `{ tenantId, generation, routes } \| undefined`                           | The committed routes for `currentTenantId`, stamped with the session generation.                                                                                                             |
| `navItems`                        | `RouteRecordRaw[]` (computed)                                             | `descriptor.routes`.                                                                                                                                                                         |
| `switching`                       | `boolean`                                                                 | True while the latest `setTenant` call is in flight.                                                                                                                                         |
| `error`                           | `"tenant-not-member" \| TenantRoutesInvalidError \| unknown \| undefined` | Last failure (research R7). Cleared on commit.                                                                                                                                               |
| `failedTenantId`                  | `string \| undefined`                                                     | The tenant whose load failed. Not set for `tenant-not-member`.                                                                                                                               |
| `committedConfig`, `presentation` | (existing)                                                                | Branding. Out of scope and unchanged.                                                                                                                                                        |

Module-private state:

| Name              | Meaning                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| `sequence`        | Increments on every valid `setTenant` call. A load commits only if its number is still the latest. |
| `switchListeners` | `Set<(prev: string, next: string) => void>`, for R-161-8 (research R6).                            |

## Tenant epoch (`src/api/tenant-epoch.ts`)

| Name         | Type              | Rules                                                    |
| ------------ | ----------------- | -------------------------------------------------------- |
| `epoch`      | `Ref<number>`     | Only ever increases. Advanced by `advanceTenantEpoch()`. |
| `controller` | `AbortController` | Replaced on every advance. The old one is aborted first. |

Invariant: a request captures `tenantSignal()` when it starts. If that signal
is aborted when the response arrives, the request rejects with
`RequestError{ kind: "aborted" }`, even if the transport resolved (R-161-2).

## Route registry (`src/tenants/registry.ts`)

| Entity              | Shape                                                | Rules                                                                                                                                   |
| ------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `tenantRoutes`      | `Record<tenantId, () => Promise<TenantRouteModule>>` | Lazy imports only. Lookup uses own keys only (`Object.hasOwn`). Inherited names such as `constructor` resolve to the default (R-161-3). |
| `TenantRouteModule` | `{ routes: RouteRecordRaw[] }`                       | Each `src/tenants/<id>/<id>.routes.ts` and `default.routes.ts` has this shape.                                                          |

### Module route validation (applied before commit)

- `routes` must be an array.
- A record named `Dashboard` is optional. If present, it is rendered through
  `TenantDashboard.vue` and is **not** added to the router.
- No other top-level record may use the names `Dashboard`, `Login`,
  `Account` or `NotFound`, or the paths `/`, `/dashboard`, `/login` or
  `/account`.
- If validation fails, the load counts as failed with
  `TenantRoutesInvalidError` and the previous tenant stays.

## Router tenant slot (`src/router/index.ts`)

| Name           | Meaning                                                                       |
| -------------- | ----------------------------------------------------------------------------- |
| `latest`       | Sequence used to detect superseded loads (existing).                          |
| `removeActive` | `(() => void)[]`, the remove handles from the last commit's `addRoute` calls. |

## Persistence (R-161-5)

| Store            | Key             | Written         | Read                                                  |
| ---------------- | --------------- | --------------- | ----------------------------------------------------- |
| `sessionStorage` | `active-tenant` | On every commit | Store creation (first choice)                         |
| `localStorage`   | `active-tenant` | On every commit | Store creation, only if `sessionStorage` has no value |

Storage errors are ignored on both read and write. A stored value is only a
_candidate_: restore validates it against memberships (R-161-6). It never
grants access.

## State transitions of `setTenant(id)`

```text
                 ┌── id ∉ memberships ──► REJECTED  (error="tenant-not-member"; nothing else changes; → false)
call ────────────┤
                 └── member ──► LOADING  (sequence++, switching=true, epoch++ [aborts old requests])
                                   │
         ┌─────────────────────────┼───────────────────────────────┐
   newer call / session changed    load or validation fails        routes loaded & still latest
         │                         │                               │
     SUPERSEDED                 FAILED                         COMMITTED (one tick):
     (no change; → false)      (error=cause, failedTenantId=id;   remove old routes → add new routes →
                                previous tenant kept; → false)    epoch++ → currentTenantId/descriptor →
                                                                  save preference → switch listeners →
                                                                  replace(current path | /dashboard); → true
```

`switching` resets to `false` only when the call that ends is still the latest.

## Restore order (R-161-6)

`candidates = [saved, ...memberships.map(m => m.tenantId)]`. Duplicates are
removed and any id that is not a current membership is skipped. The first
candidate whose account read succeeds and whose `setTenant` commits wins. This
is implemented by `session.restore() → loadAccount → readAccount`, which
exists today. The fix is only that `saved` is `""` when nothing was stored.
