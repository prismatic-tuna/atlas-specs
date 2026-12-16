# Research: admin-portal tenant switching and tenant routes

**Feature**: `161-admin-portal-tenants` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

Phase 0 resolves every open point in the Technical Context. The inputs are the
spec's Stack field and Design section, plus a read of the existing
`apps/admin-portal/` code. Nothing was built, run or fetched.

---

## R0. Where is the app, and does it already exist?

- **Decision**: Work in `apps/admin-portal/` (npm workspace `@atlas/admin-portal`).
  Treat the feature as **brownfield**: every file in the spec's Delivers list
  already exists. The work is to close the gaps against R-161-1…R-161-8 and to
  add the acceptance tests that are missing.
- **Rationale**: The spec says `apps/atlas-monorepo/admin-portal/`, but that
  path does not exist. The repository root _is_ `atlas-monorepo`, and
  `apps/admin-portal/` holds `src/stores/tenant.ts`, `src/api/tenant-epoch.ts`,
  `src/tenants/registry.ts`, `src/tenants/default.routes.ts`,
  `src/tenants/orca/orca.routes.ts`, `src/tenants/TenantDashboard.vue` and
  `src/components/TenantSwitcher.vue`, plus tests.
- **Alternatives considered**: Create a new `apps/atlas-monorepo/admin-portal/`
  tree. Rejected because it would duplicate a live app and fork ownership of
  the session store and API client (G-6).
- **Follow-up for the spec owner**: correct the path in the spec's Delivers
  field and AC-161-1. This plan does not edit the spec.

## R1. Gap analysis of the existing code

| Req     | Today                                                                                                                                                                                                                                                                                    | Gap                                                                                                                                                                                                                                              |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-161-1 | `setTenant` returns `undefined` for a non-member and sets no error.                                                                                                                                                                                                                      | Return `Promise<boolean>`. For a non-member, set `error = "tenant-not-member"` and change nothing else.                                                                                                                                          |
| R-161-2 | `advanceTenantEpoch()` aborts the shared controller. `abortOn(tenantSignal)` in `api/client.ts` captures the signal at request start and calls `throwIfAborted()` after the response arrives, so a late response is rejected. `tests/api/client.test.ts` already covers a late response. | Mostly done. Add a test where a transport **ignores** the abort and still resolves.                                                                                                                                                              |
| R-161-3 | `registry.ts` uses `Object.hasOwn` and falls back to `default.routes`.                                                                                                                                                                                                                   | Done. Add AC-161-3 tests for inherited keys (`constructor`, `toString`, `__proto__`, `hasOwnProperty`).                                                                                                                                          |
| R-161-4 | `switchTenantRoutes` calls `commit(routes)` but never adds routes to the router and never navigates (`_navigate` is unused). Only a module's `Dashboard` component is rendered, through `TenantDashboard.vue`.                                                                           | Register module routes on commit and remove the previous tenant's routes. Then navigate to the current full path, or to `/dashboard` if it now resolves to `NotFound`. Return `true` on commit and `false` when the load fails or is superseded. |
| R-161-5 | `sessionStorage` is read before `localStorage`, and both are written on commit. Reads are not wrapped in try/catch.                                                                                                                                                                      | Make storage reads safe: a throwing `getItem` is treated as "no preference".                                                                                                                                                                     |
| R-161-6 | `session.restore()` calls `loadAccount([tenant.currentTenantId, ...tenantIds])`, and `readAccount` skips non-members. But `currentTenantId` defaults to the hard-coded `"orca"` when nothing is saved.                                                                                   | Remove the hard-coded default (it breaks G-3 and the R-161-6 order). With no saved value, the initial id is `""` and restore tries memberships in order.                                                                                         |
| R-161-7 | `AtlasSelect` (a native `<select>`) lists `label \|\| tenantId`. The current tenant's logo is shown beside the select.                                                                                                                                                                   | Done apart from AC-161-5: add an automated accessibility test (see R4).                                                                                                                                                                          |
| R-161-8 | README states the rule. No tenant data cache exists.                                                                                                                                                                                                                                     | Add no cache. Add a store hook so a future cache can evict on switch (see R6).                                                                                                                                                                   |

## R2. When does the tenant epoch advance?

- **Decision**: Keep the current two-step behaviour. `setTenant` advances the
  epoch once when a valid switch **starts**, after the membership check, and
  again when it **commits**. A non-member call never advances it (R-161-1).
- **Rationale**: The advance at the start aborts the old tenant's in-flight
  requests straight away (R-161-2). It also cancels any target-tenant reads
  from a switch that has been superseded. The advance at commit makes sure no
  request started during the load survives into the new tenant. R-161-4 and
  D-161-1 list what a failed load must leave alone: the tenant, its routes,
  navigation and the saved preference. All four stay unchanged. Requests that
  were aborted are not part of that state, and the old tenant's views can
  simply refetch.
- **Alternatives considered**: Advance only at commit. Rejected because the
  old tenant's requests could finish _during_ the switch and update views that
  are about to be replaced. It also leaves a superseded switch's config read
  running.
- **Reviewer note**: If the spec owner reads D-161-1 ("a failed load changes
  nothing") as also covering aborted requests, drop the advance at the start.
  The tests in quickstart scenario 1 would then need adjusting.

## R3. How do module routes reach the router?

- **Decision**: `switchTenantRoutes(id, commit, allowed)` in `src/router/index.ts`:
  1. Loads `tenantRoute(id)()` and validates `routes`. It must be an array.
     No top-level record may reuse a shell route **name** (`Login`,
     `Account`, `NotFound`) or **path** (`/`, `/login`, `/account`). If
     validation fails, the load counts as failed (`TenantRoutesInvalidError`,
     G-3).
  2. If the load is superseded (`sequence !== latest || !allowed()`), it
     returns `false` and changes nothing.
  3. Commits **synchronously**, in one tick: it calls each `remove()` handle
     from the previous commit, then `router.addRoute(record)` for every module
     route except the one named `Dashboard`, and keeps the new handles. Then it
     calls `commit(routes)`, which advances the epoch, sets the tenant and
     descriptor, and saves the preference.
  4. Navigates with `router.replace(target)`. `target` is the current
     `fullPath` (query and hash kept) if `router.resolve(fullPath).name !==
"NotFound"`, and `/dashboard` otherwise.
- **Rationale**: The `Dashboard` record stays out of the router. The static
  `/dashboard` route keeps rendering `TenantDashboard.vue`, which shows the
  module's component only for the committed, verified account. That keeps
  `tests/fixed-route.test.ts` passing. The handles returned by `addRoute`
  remove exactly the routes this feature added. A deep link that matched
  `NotFound` at startup is resolved again once the routes are added, so
  restore keeps the path.
- **Alternatives considered**: Nest all tenant routes under one named parent
  route and remove it by name. Rejected because it changes how module route
  paths and names must be written. Add the routes before the load finishes.
  Rejected by D-161-1.
- **Navigation flag**: Drop the boolean `navigate` argument from
  `setTenant(id, navigate)`. Commit always resolves the location again with
  `replace`, which never adds a history entry. A replace to the same full path
  is harmless during restore, including on `/login`. Update the two callers in
  `session.ts`.
- **Render gate**: A module route other than `Dashboard` must render only when
  `session.account?.tenantId === tenant.currentTenantId` and the tenant is
  still a membership. Today `App.vue` only checks `session.account` plus
  membership. Tighten that `RouterView` condition so a route from the previous
  tenant can never render against the next tenant's account, or the reverse.

## R4. How is the switcher's accessibility tested (AC-161-5)?

- **Decision**: Add `axe-core` as an exact-pinned `devDependency` of
  `@atlas/admin-portal` and commit the lockfile update (G-7). The component
  test mounts `TenantSwitcher` with `createApp` in jsdom, as the existing tests
  do, and runs `axe.run(element)`. It asserts zero violations, with
  `color-contrast` disabled because jsdom has no layout. The test also checks
  the keyboard contract: the control is a native `<select>` that is focusable,
  changes value with the arrow keys, and keeps the current tenant `selected`.
- **Rationale**: The repository has no accessibility test tool today (no
  `axe-core`, `vitest-axe` or `@testing-library`). Plain `axe-core` is one
  small dependency and needs no matcher package. The native select gives full
  keyboard support and marks the current tenant (`selected`) without custom
  ARIA.
- **Alternatives considered**: `vitest-axe` or `jest-axe`. Rejected as an
  extra wrapper layer; a single `expect(violations).toEqual([])` is enough.
  Playwright plus axe in Storybook. Rejected because it is heavier and lives
  in another package.
- **Install step**: Adding the dependency needs `npm install`, a network
  command. That happens in the implementation phase, and the lockfile is
  verified by `npm ci` in the hosted `quality` job.

## R5. Logos in the switcher

- **Decision**: Keep `AtlasSelect`. Show the **current** tenant's logo
  (decorative, `alt=""`) beside the control, and hide it when it fails to
  load. Options show `label || tenantId`.
- **Rationale**: Native `<option>` elements cannot contain images. A custom
  listbox with a logo per option would trade proven keyboard and
  screen-reader behaviour for decoration. R-161-7 makes the logo optional.
- **Alternatives considered**: A custom ARIA listbox with logos. Rejected
  because it carries a higher accessibility risk and branding is out of scope.
- **Reviewer note**: If "with an optional logo" means a logo per option,
  this needs a custom listbox and the R4 test still applies.

## R6. Hook for a future tenant data cache (R-161-8)

- **Decision**: The tenant store exposes `onTenantSwitch(listener)`, which
  returns an unsubscribe function. It runs synchronously inside the commit
  with `(previousId, nextId)`. Any future cache must key entries as
  `${tenantId}:…` and evict `previousId` entries in that listener. No cache
  ships in this feature.
- **Rationale**: This gives the R-161-8 rule a single enforcement point
  without building a speculative cache.
- **Scope note**: The tenant-config ETag cache in `src/api/tenant-config.ts`
  is keyed by tenant id but is not evicted on switch. It serves branding,
  which is out of scope, and is development-only and off by default. It is
  left unchanged and recorded here for whoever owns branding.

## R7. Error model

- **Decision**: `error` holds one of three values. The literal string
  `"tenant-not-member"` (R-161-1). A `TenantRoutesInvalidError` when module
  routes fail validation (R3). Otherwise the existing cause object, such as a
  `RequestError` or an import failure, which keeps the 401 and 403 handling in
  `setTenant` and the `tenant.error` checks in `session.ts` and `App.vue`.
  `failedTenantId` is set only for load failures, not for `tenant-not-member`.
  A successful commit clears both.
- **Rationale**: This is the smallest change that makes R-161-1 observable
  without breaking the recovery UI (`recoverDashboard` in `App.vue` keys off
  `failedTenantId`).
- **Alternatives considered**: One typed error union for every failure.
  Rejected because it would mean rewriting the session store's 401 and 403
  paths, which this feature does not own.

## R8. Stack notes

- **Vue Router 5**: `addRoute` returns a remove function; `removeRoute`,
  `resolve`, `replace` and `isReady` behave as they do in v4. This is assumed
  from the installed major and confirmed by CI typecheck and tests, not by a
  local run.
- **TypeScript 7 / vue-tsc 3**: `npm run typecheck` in the hosted `quality`
  job is the gate.
- **Vite 8**: Every `() => import(...)` in the registry becomes its own chunk.
  The cross-tenant import test (plan, Risks) keeps tenant folders isolated.
- **Where tests run (G-1)**: `.github/workflows/ci.yml` job `quality` runs
  `npm ci`, `typecheck`, `build` and `npm test` on `ubuntu-latest` for every
  PR. The `data-contracts` job is paused, but it does not cover this app.
