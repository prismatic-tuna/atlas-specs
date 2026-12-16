# SPEC-161: admin-portal tenant switching and tenant routes

| Field    | Value                                                                                                                                                                                                                                                                               |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                               |
| Phase    | Monorepo                                                                                                                                                                                                                                                                            |
| Assumes  | The admin-portal shell with a Pinia session store exposing the signed-in user's `memberships` (`{ tenantId, label?, logoUrl? }`) and an API client that sends `X-Tenant-ID`; Vue Router; `atlas-vue` components                                                                     |
| Delivers | `src/stores/tenant.ts`, `src/api/tenant-epoch.ts`, `src/tenants/registry.ts`, `src/tenants/default.routes.ts`, `src/tenants/<tenant>/<tenant>.routes.ts`, `src/tenants/TenantDashboard.vue`, `src/components/TenantSwitcher.vue`, and tests, in `apps/atlas-monorepo/admin-portal/` |

## Context

A user can belong to several **tenants** (companies) and works in one at a
time. Switching tenant must be clean: requests still running for the old
tenant must not land in the new one, and a tenant may have its own screens,
loaded only when it becomes active.

## Goals

- Switch tenants safely while requests are in flight.
- Per-tenant route modules, with a default for tenants that have none.
- Remember the active tenant per tab, with a sensible default for new tabs.

## Out of scope

- Tenant branding and formatting.
- Feature flags.
- Membership management.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                         |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-161-1 | `setTenant(id)` MUST accept only a tenant in the session's memberships.                                                                                                                                                                                                             |
| R-161-2 | Switching MUST advance a **tenant epoch** and abort in-flight API requests of the old epoch. A response from an older epoch MUST be rejected even if its transport ignored the abort.                                                                                               |
| R-161-3 | Route modules MUST be listed in `src/tenants/registry.ts` as lazy imports keyed by tenant id (own keys only); a tenant without one MUST use `default.routes.ts`. Each module exports `routes: RouteRecordRaw[]`.                                                                    |
| R-161-4 | Only when its routes have loaded MUST a switch commit, at once, the tenant, its routes, navigation and the saved preference, then navigate to the current path, or `/dashboard` if that path no longer exists. A failed or superseded load MUST leave the previous tenant in place. |
| R-161-5 | The active tenant MUST be saved in `sessionStorage` (`active-tenant`) per tab. `localStorage` MUST hold the last-used tenant only as the starting choice for a new tab.                                                                                                             |
| R-161-6 | On restore, the portal MUST try the saved tenant only if it is still a membership, then the remaining memberships in order.                                                                                                                                                         |
| R-161-7 | The switcher MUST list memberships by label (falling back to tenant id) with an optional logo, and be operable by keyboard with the current tenant marked.                                                                                                                          |
| R-161-8 | Any future tenant data cache MUST key entries by tenant id and evict the previous tenant's entries on switch.                                                                                                                                                                       |

## Design

```ts
// src/tenants/registry.ts
export const tenantRoutes = {
  orca: () => import("@/tenants/orca/orca.routes"),
} satisfies Record<string, () => Promise<{ routes: RouteRecordRaw[] }>>;
```

> **D-161-1** Commit only after routes load. _Reason:_ the user never sees
> a tenant whose screens are missing; a failed load changes nothing.

> **D-161-2** Per-tab tenant. _Reason:_ users compare tenants side by side
> in two tabs; a shared choice would flip the other tab.

## Acceptance criteria

| ID       | Check                                                                                       | How it runs                                           |
| -------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| AC-161-1 | A switch aborts old requests and rejects a late old-epoch response                          | `npm run test` in `apps/atlas-monorepo/admin-portal/` |
| AC-161-2 | Two quick switches commit only the last; a failed route load keeps the old tenant           | tenant store tests                                    |
| AC-161-3 | A tenant without a module gets the default routes; unknown ids never resolve inherited keys | registry tests                                        |
| AC-161-4 | Restore follows R-161-6 with removed memberships skipped                                    | tenant store tests                                    |
| AC-161-5 | The switcher passes an automated accessibility check                                        | component tests                                       |

## Risks

| Risk                                          | Mitigation                                                |
| --------------------------------------------- | --------------------------------------------------------- |
| A tenant module imports another tenant's code | Each tenant folder is imported only through the registry. |
