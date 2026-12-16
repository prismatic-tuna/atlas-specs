# Implementation Plan: admin-portal tenant switching and tenant routes

**Branch**: `161-admin-portal-tenants` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification at `.specify/features/161-admin-portal-tenants/spec.md`
(a symlink to `specs/161-admin-portal-tenants.md`; read-only).

## Summary

Users switch between the tenants they belong to without old-tenant responses
leaking into the new tenant. Each tenant can have its own lazily loaded route
module, with a shared default for tenants that have none. The choice is
remembered per browser tab.

The feature is **already partly built** in `apps/admin-portal/`
([research R0](research.md#r0-where-is-the-app-and-does-it-already-exist)).
The epoch-based abort and rejection of stale responses, the own-key registry,
the per-tab storage and the membership-ordered restore all exist. This plan
closes the remaining gaps
([R1](research.md#r1-gap-analysis-of-the-existing-code)):

1. `setTenant` resolves a boolean and reports `tenant-not-member` (R-161-1).
2. Module routes are actually registered with the router and swapped
   atomically on commit. After a commit, the store navigates to the current
   path or `/dashboard`. Module routes are validated so they cannot shadow
   shell routes (R-161-4, G-3).
3. The hard-coded `"orca"` starting tenant is removed, so restore follows the
   saved choice and then membership order (R-161-6, G-3). Storage reads are
   made safe (R-161-5).
4. A switch hook is added for future tenant caches (R-161-8).
5. The missing acceptance tests are added: an ignored-abort transport,
   inherited registry keys, two quick switches, failed loads, restore order,
   an automated accessibility check of the switcher, and the tenant-folder
   import boundary.

## Technical Context

**Language/Version**: TypeScript 7 (`typescript@^7.0.2`, typechecked with `vue-tsc@^3`)

**Primary Dependencies**: Vue 3.5, Vue Router 5, Pinia 3, Vite 8 (exact `8.3.8`), `atlas-vue` (`AtlasSelect`, `AtlasButton`), `@atlas/pure-utils/request` (`abortOn`, `tenant`, `RequestError`). New dev dependency: `axe-core`, exact-pinned ([R4](research.md#r4-how-is-the-switchers-accessibility-tested-ac-161-5)).

**Storage**: Browser `sessionStorage` / `localStorage`, key `active-tenant`. No server storage.

**Testing**: Vitest 5 with jsdom 27 (`vitest run` in `@atlas/admin-portal`); `axe-core` for AC-161-5. Tests run only in the hosted `quality` CI job.

**Target Platform**: Evergreen browsers (SPA served with the API gateway on one origin).

**Project Type**: Web front-end (one app in an npm/Nx monorepo).

**Performance Goals**: A switch commits in one synchronous block after its route chunk loads, so no frame shows a mix of tenants. Each tenant module is a separate lazy chunk.

**Constraints**: Fail closed on unknown tenants (G-3). Requests from an old epoch never resolve. The previous tenant stays until the new routes load (D-161-1). Each tab keeps its own tenant (D-161-2). Branding, feature flags and membership management are out of scope.

**Scale/Scope**: About 8 source files touched in `apps/admin-portal/src/` (`stores/tenant.ts`, `stores/session.ts` call sites, `router/index.ts`, `App.vue` render gate, `tenants/registry.ts` types). About 6 test files added or extended, plus one `devDependency` and the lockfile.

No NEEDS CLARIFICATION items remain. Two interpretations are recorded for the
reviewer: when the epoch advances
([R2](research.md#r2-when-does-the-tenant-epoch-advance)), and whether a logo
is needed per option ([R5](research.md#r5-logos-in-the-switcher)).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Status                | Evidence                                                                                                                                                                                                                                                                                                 |
| -------------------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only               | ✅ Pass               | Acceptance runs in `.github/workflows/ci.yml` → `quality` (`ubuntu-latest`). [quickstart.md](quickstart.md) forbids agent compute, the retired VM and GKE. Nothing was run while planning.                                                                                                               |
| G-2 No secrets in Git            | ✅ Pass               | Only a tenant id is stored, in the browser. No config, keys or `.env` are touched.                                                                                                                                                                                                                       |
| G-3 Fail closed                  | ✅ Pass (after fixes) | The hard-coded `"orca"` default is removed. Non-members are rejected with an observable error. A saved id is only a candidate and is checked against memberships. Module routes that would shadow shell routes are rejected. Tenant routes render only for the verified account of the committed tenant. |
| G-4 Additive cloud IAM           | N/A                   | No infrastructure change.                                                                                                                                                                                                                                                                                |
| G-5 Approval gates               | ✅ Pass               | No deploy. Merging stays behind the existing review gates.                                                                                                                                                                                                                                               |
| G-6 One owner per contract       | ✅ Pass               | Memberships come from the session store and Auth contract. `@atlas/admin-portal` owns the tenant store, epoch, registry and switcher ([contracts/](contracts/)). `atlas-vue` and `@atlas/pure-utils` are used unchanged.                                                                                 |
| G-7 Reproducible builds          | ✅ Pass               | `axe-core` is exact-pinned and `package-lock.json` is committed. CI uses `npm ci`.                                                                                                                                                                                                                       |
| G-8 One spec, no spec references | ✅ Pass               | One concern (tenant switching and routes). These artifacts cite no other spec. Spec defect noted: its path `apps/atlas-monorepo/admin-portal/` should read `apps/admin-portal/`. This is for the spec owner; the spec is not edited here.                                                                |
| Execution & merge                | ✅ Pass               | Checks run on hosted runners only. No merge authority is assumed.                                                                                                                                                                                                                                        |

**Pre-research gate**: PASS. **Post-design re-check**: PASS. The design adds
no rule violations, and Complexity Tracking is empty.

## Design

### Switch flow (R-161-1, R-161-2, R-161-4)

```text
setTenant(id)
 ├─ not a membership → error="tenant-not-member" → false            (nothing else changes)
 ├─ sequence++; switching=true; advanceTenantEpoch()                  (aborts old requests)
 ├─ [existing, dev-only] tenant-config read                           (unchanged)
 └─ switchTenantRoutes(id, commit, allowed)                           (src/router/index.ts)
      ├─ load tenantRoute(id)(); validate routes   ── fail → error, failedTenantId → false
      ├─ superseded / !allowed()                    ── → false (no change)
      ├─ one tick: remove old routes → addRoute(new, except Dashboard)
      │            → commit(): epoch++, currentTenantId, descriptor, storage, onTenantSwitch listeners
      └─ router.replace(resolve(fullPath).name === "NotFound" ? "/dashboard" : fullPath) → true
```

The full state machine is in
[data-model.md](data-model.md#state-transitions-of-settenantid). The
guarantees are in [contracts/tenant-store.md](contracts/tenant-store.md).

### Change list (input for `/speckit-tasks`)

| File (`apps/admin-portal/…`)                   | Change                                                                                                                                                                                           | Req                 |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------- |
| `src/stores/tenant.ts`                         | Return `Promise<boolean>`. Set `tenant-not-member`. Remove the `"orca"` default and read storage safely. Remove the `navigate` argument. Add `onTenantSwitch`. Call the listeners inside commit. | R-161-1, 4, 5, 6, 8 |
| `src/router/index.ts`                          | `switchTenantRoutes` validates, swaps routes using the `addRoute` remove handles, navigates, and returns a boolean. Export `TenantRoutesInvalidError`.                                           | R-161-3, 4          |
| `src/stores/session.ts`                        | Drop the second argument at the two `setTenant` call sites. Otherwise unchanged; the restore order already matches R-161-6.                                                                      | R-161-6             |
| `src/App.vue`                                  | Tenant `RouterView` gate also requires `session.account?.tenantId === tenant.currentTenantId`.                                                                                                   | G-3                 |
| `src/tenants/registry.ts`                      | Export a `TenantRouteModule` type. Behaviour unchanged.                                                                                                                                          | R-161-3             |
| `src/api/tenant-epoch.ts`, `src/api/client.ts` | No change ([contract](contracts/tenant-epoch.md)).                                                                                                                                               | R-161-2             |
| `src/components/TenantSwitcher.vue`            | No functional change ([contract](contracts/tenant-switcher.md)).                                                                                                                                 | R-161-7             |
| `package.json` and root `package-lock.json`    | Add `axe-core` (exact) to `devDependencies`.                                                                                                                                                     | AC-161-5, G-7       |
| `README.md`                                    | Update the `setTenant` paragraph: boolean result, navigation, validation of reserved routes, the switch hook.                                                                                    | —                   |
| Tests                                          | Add or extend the files listed in [quickstart.md](quickstart.md#scenarios).                                                                                                                      | AC-161-1…5          |

## Project Structure

### Documentation (this feature)

```text
.specify/features/161-admin-portal-tenants/
├── spec.md              # symlink → specs/161-admin-portal-tenants.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/           # Phase 1
│   ├── tenant-store.md
│   ├── tenant-epoch.md
│   ├── route-modules.md
│   └── tenant-switcher.md
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
apps/admin-portal/
├── package.json                       # + axe-core devDependency
├── README.md
└── src/
    ├── App.vue                        # tenant RouterView gate
    ├── api/
    │   ├── client.ts                  # abortOn(tenantSignal) on tenant requests (unchanged)
    │   └── tenant-epoch.ts            # epoch + AbortController (unchanged)
    ├── components/
    │   └── TenantSwitcher.vue
    ├── router/
    │   └── index.ts                   # switchTenantRoutes: validate, swap, navigate
    ├── stores/
    │   ├── session.ts                 # setTenant call sites
    │   └── tenant.ts                  # setTenant → boolean, error codes, restore default, onTenantSwitch
    ├── tenants/
    │   ├── registry.ts                # tenant id → lazy module (own keys only)
    │   ├── default.routes.ts
    │   ├── orca/orca.routes.ts
    │   └── TenantDashboard.vue
    └── tests/
        ├── api/client.test.ts         # + ignored-abort transport
        ├── stores/tenant.test.ts      # + R-161-1, quick switches, failed load, navigation, storage
        ├── stores/session.test.ts     # + restore order
        ├── tenants.test.ts            # + inherited keys
        ├── tenants-boundary.test.ts   # new: cross-tenant import guard
        └── components/TenantSwitcher.test.ts   # new: axe + keyboard/marking
```

**Structure Decision**: This is a single existing front-end app,
`apps/admin-portal/`. The spec's `apps/atlas-monorepo/admin-portal/` path is
treated as a typo for it ([R0](research.md#r0-where-is-the-app-and-does-it-already-exist)).
Tests stay in the app's existing `src/tests/` tree.

## Risks

| Risk                                                                                                     | Mitigation                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| A tenant module imports another tenant's code.                                                           | The registry is the only importer, enforced by `tenants-boundary.test.ts` ([contract](contracts/route-modules.md#isolation)).                     |
| A module route shadows `/login`, `/account` or `NotFound`.                                               | Validation before commit rejects reserved names and paths, so the load fails closed.                                                              |
| A route from the previous tenant renders against the new account during verification.                    | The `App.vue` gate requires the verified account's tenant to equal `currentTenantId`. The routes are also swapped in the same tick as the tenant. |
| Removing the `"orca"` default breaks tests that relied on it.                                            | Tests set memberships or storage explicitly. The CI `quality` job is the gate.                                                                    |
| The switcher ignores a second quick selection because `session.selectTenant` returns early while `busy`. | This is by design: the control is disabled while busy. AC-161-2 is proved at store level ([quickstart #3](quickstart.md#scenarios)).              |

## Complexity Tracking

No violations. This section is intentionally empty.
