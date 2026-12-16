# Quickstart: validating tenant switching and tenant routes

**Feature**: `161-admin-portal-tenants` | **Plan**: [plan.md](plan.md)

## Where it runs (G-1)

All checks run on **GitHub-hosted Actions**: the `quality` job in
`.github/workflows/ci.yml`, triggered by the PR. Do not run them on agent
compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted
Actions is unavailable, queue the run or escalate.

The `quality` job runs, from the repository root:

```sh
npm ci                # verifies the committed lockfile, including the new axe-core devDependency
npm run typecheck
npm run build
npm test              # includes the @atlas/admin-portal workspace (vitest run, jsdom)
```

To narrow a CI rerun to this app: `npm test -w @atlas/admin-portal`.

## Scenarios

Each scenario maps to an acceptance criterion and a test file under
`apps/admin-portal/src/tests/`. "Expected" is what the test asserts.

| #   | AC         | Test file                                                            | Scenario                                                                                                 | Expected                                                                                                                        |
| --- | ---------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 1   | AC-161-1   | `api/client.test.ts`                                                 | Start a `me()` request, advance the epoch, then resolve the transport anyway, ignoring the abort.        | The signal is aborted and the promise rejects with `kind: "aborted"`. A request started after the advance succeeds.             |
| 2   | AC-161-1   | `stores/tenant.test.ts`                                              | Start a request for tenant A, then `setTenant("B")`.                                                     | The request for A is aborted before B's routes load.                                                                            |
| 3   | AC-161-2   | `stores/tenant.test.ts`                                              | `setTenant("A")` and `setTenant("B")` back-to-back, with A's loader resolving last.                      | Only B commits. A resolves `false`. `currentTenantId === "B"`, the router has only B's routes, and storage holds B.             |
| 4   | AC-161-2   | `stores/tenant.test.ts`                                              | With A committed, `setTenant("B")` where B's loader rejects, or its routes reuse a reserved name.        | Resolves `false`. `currentTenantId === "A"`, A's routes are still registered, storage is unchanged, `failedTenantId === "B"`.   |
| 5   | R-161-1    | `stores/tenant.test.ts`                                              | `setTenant("not-a-member")`.                                                                             | Resolves `false`, `error === "tenant-not-member"`, and the tenant, storage and `tenantEpoch()` are unchanged.                   |
| 6   | R-161-4    | `stores/tenant.test.ts`                                              | On `/orca-only?x=1#h`, switch to a tenant without that path. Then switch back while on `/dashboard`.     | The first switch lands on `/dashboard`. On a path the new tenant has, the full path is kept, query and hash included.           |
| 7   | AC-161-3   | `tenants.test.ts`                                                    | `tenantRoute(id)` for `orca`, `new-tenant`, `constructor`, `toString`, `__proto__` and `hasOwnProperty`. | `orca` gets the override. All the others get `default.routes`.                                                                  |
| 8   | Risk       | `tenants-boundary.test.ts`                                           | Scan the raw text of `src/**/*.{ts,vue}`.                                                                | No `@/tenants/<id>/` imports outside `registry.ts` and that tenant's own folder.                                                |
| 9   | AC-161-4   | `stores/session.test.ts`                                             | Saved tenant `C` is no longer a membership; memberships are `[A, B]`. Run restore.                       | `C` is never requested. A is tried first and commits. If A's `/me` returns 403, B commits.                                      |
| 10  | AC-161-4   | `stores/session.test.ts`                                             | Nothing saved; memberships are `[B, A]`. Run restore.                                                    | B is tried first; there is no hard-coded default.                                                                               |
| 11  | R-161-5    | `stores/tenant.test.ts` (existing test extended)                     | Two tabs (separate `sessionStorage`, shared `localStorage`). Switch in tab A.                            | Tab A is unchanged by tab B's switch. A new tab starts from the last-used tenant. A `getItem` that throws counts as empty.      |
| 12  | AC-161-5   | `components/TenantSwitcher.test.ts`                                  | Mount with `[{orca, label, logo}, {acme}]`.                                                              | axe reports zero violations. Options read `Orca` and `acme`. The current tenant is `selected`. The accessible name is "Tenant". |
| 13  | Regression | `fixed-route.test.ts`, `dashboard-recovery.test.ts`, `smoke.test.ts` | Existing suites.                                                                                         | Still pass. The Dashboard renders only for the committed, verified account.                                                     |

## Manual smoke (optional, local dev, not an acceptance gate)

Follow `apps/admin-portal/README.md` to sign in as the seeded demo account.
Switch between the two tenants with the keyboard. The URL should stay the
same, or fall back to `/dashboard`. A second tab should keep its own tenant.
