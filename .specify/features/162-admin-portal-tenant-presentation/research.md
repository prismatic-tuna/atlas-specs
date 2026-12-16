# Research: admin-portal tenant presentation

**Feature**: `162-admin-portal-tenant-presentation` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

Phase 0 settles the open points in the Technical Context. All research came from
reading the repository. Nothing was built, tested, installed or fetched.

## Finding 0: the feature largely exists, at a different path

The spec delivers into `apps/atlas-monorepo/admin-portal/`. That directory does
not exist; the workspace is `apps/admin-portal/` (`@atlas/admin-portal`). Every
delivered file is already there:

| Spec deliverable                    | Existing source                                                                                                                                                                                                                                                                  | State                                                      |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `src/api/tenant-config.ts`          | `TenantConfig` type, `validConfig` shape check, `createTenantConfigReader(api)` with `read(tenantId, sessionVersion)` and `clear()`; per-tenant `Map` of `{ etag, config }`, per-tenant pending token, session/generation fence                                                  | Meets R-162-3 except eviction on non-auth failures (GAP-1) |
| `src/tenants/presentation.ts`       | `tenantPresentation(config?)`: `Intl.Locale` with `en` fallback, `getTextInfo` or RTL script table, `/^[A-Z]{3}$/` currency with `USD`, `Intl.DateTimeFormat` time-zone probe with `UTC`, `sanitizeBranding` tokens, logo only on `/api/tenant/assets/<64 hex>.(png\|webp\|svg)` | Meets R-162-5                                              |
| `src/tenants/useTenantFormat.ts`    | `number`, `currency`, `date` using `tenant.presentation`                                                                                                                                                                                                                         | Meets R-162-6; untested (GAP-2)                            |
| (not listed) `src/stores/tenant.ts` | `enabled = DEV && VITE_TENANT_CONFIG === "true"`; config read inside `setTenant` before route commit; `presentation` computed gate; 401/403 fencing; watch that clears on session change or lost membership                                                                      | Meets R-162-1, R-162-2, R-162-4                            |
| (not listed) `src/App.vue`          | Applies `presentation.tokens` to the root element (removing every `brandingTokens` key first), `lang`/`dir` on `<html>`, logo `<img>`; header with `Account` link and `Sign out` button rendered whenever authenticated                                                          | Meets R-162-7; outage untested (GAP-5)                     |
| Tests                               | `tests/api/tenant-config.test.ts`, `tests/tenant-presentation.test.ts`, `tests/tenant-config-activation.test.ts`                                                                                                                                                                 | Gaps GAP-1 … GAP-5                                         |

The plan therefore verifies and closes gaps; it does not rebuild the feature.

## R-1 Feature flag (R-162-1, AC-162-1): gap GAP-3

- **Current state**: `enabled` is computed once per store as
  `import.meta.env.DEV && import.meta.env.VITE_TENANT_CONFIG === "true"`. When
  false, `setTenant` never calls `getAccountApi()` or the reader, and
  `presentation` is always `tenantPresentation(undefined)`. The test "does not
  fetch config when the feature is disabled" covers `"false"` in development.
- **Decision**: Keep the code. Add cases: flag unset, flag `"1"`/`"TRUE"`
  (strict string match), and flag `"true"` with `vi.stubEnv("DEV", false)`.
  Each asserts `getAccountApi` not called and `presentation.locale === "en"`.
- **Alternatives considered**: A runtime toggle from the server: rejected, the
  spec makes it a build-time development flag.

## R-2 Neutral until verified (R-162-2, D-162-1)

- **Current state**: `presentation` passes the committed config only when all
  hold: `enabled`, `session.authenticated`, `session.verified?.tenantId ===
currentTenantId`, `currentTenantId` in `session.tenantIds`, and
  `committedConfig.tenantId === currentTenantId`. Otherwise neutral. A sync
  watch clears `committedConfig` and the reader on session version change,
  sign-out, or loss of membership. During a switch, `currentTenantId` and
  `committedConfig` keep the source until commit; the source shows only while
  `verified` still names it.
- **Observation**: `session.selectTenant` sets `verified = undefined` before
  calling `setTenant`, so UI-started switches are neutral until the target
  account verifies. R-162-2 says the source "MAY" be kept, so this complies.
- **Decision**: Keep. Covered by "publishes only a verified tenant…", "keeps
  mounted presentation neutral when a failed target retires source
  verification" and "mounts authorized presentation and clears it on session
  loss".

## R-3 Cache with `If-None-Match` (R-162-3): gap GAP-1

- **Current state**: `read` sends the cached `etag` as `If-None-Match`; a 200
  with a valid body and `ETag` from the latest request (pending token matches)
  replaces the entry; a `304` returns the cached body only for the latest
  request; a session change or `clear()` empties the cache and bumps the
  generation so late results reject. On failure, the entry is deleted **only**
  for 401/403 of the latest current-generation read.
- **Gap**: a 503, network error, abort, malformed body, missing `ETag` or a
  `tenantId` mismatch on the latest read leaves the old entry, and the next read
  revalidates against an `ETag` the server just failed to confirm. R-162-3 says a
  failure MUST evict that tenant's entry.
- **Decision**: In the `catch` branch, after the `304` cache-hit return, delete
  `cache[tenantId]` whenever `current === generation` and the pending token
  still matches, for any error. Stale reads (token replaced) and other tenants'
  entries are untouched. Tests: (a) cache `a` and `b`, fail `a` with 503 → next
  `a` read sends no `If-None-Match`, next `b` read still sends `b`'s `ETag`;
  (b) malformed body after a cached 200 evicts; (c) a superseded read that fails
  does not evict the newer entry.
- **Alternatives considered**: Serving the stale entry during outages
  (stale-while-error): rejected by D-162-1 and R-162-3.

## R-4 401 and 403 fencing (R-162-4, AC-162-3)

- **Current state**: In `setTenant`'s `catch`, only when `allowed()` (latest
  call, same session generation, same session version, still a member): 401 →
  `session.clear(true)`; 403 and `id === currentTenantId` → advance epoch, clear
  `verified`, set `accessError = "forbidden"`, clear descriptor and committed
  config. A 403 for another id records `error`/`failedTenantId` only. The
  reader evicts on both. The four-scenario test "fences config authorization
  failure" covers current-401, stale-401, displayed-403, target-403.
- **Decision**: Keep. AC-162-3 is met. Open item O-3 records the
  `selectTenant` interaction.

## R-5 Sanitising (R-162-5, AC-162-2, AC-162-4): gap GAP-4

- **Locale**: `new Intl.Locale(value ?? "en")`, `en` on throw (empty string,
  `x_?`). Output is the canonical `toString()`.
- **Direction**: `getTextInfo?.().direction` when the engine has it; else
  `rtl` when `locale.maximize().script` is in {Adlm, Arab, Hebr, Mand, Nkoo,
  Rohg, Samr, Syrc, Thaa}. Tests cover `az-Arab`, `ku-Latn`, `ar`, `en` without
  `getTextInfo`, and `ar-EG` natively (AC-162-4).
- **Currency**: `/^[A-Z]{3}$/` else `USD`. Every well-formed code is accepted by
  `Intl.NumberFormat`, so no throw is possible downstream.
- **Time zone**: `Intl.DateTimeFormat("en", { timeZone })` probe, returning the
  resolved (canonical) zone, else `UTC`.
- **Branding**: `sanitizeBranding(config.branding).tokens`: own keys of
  `brandingTokens` only, string ≤ 64 chars, parseable colour, contrast ≥ 4.5
  (3 for borders) against atlas-vue references.
- **Logo**: kept only when `url` matches
  `^/api/tenant/assets/[a-f0-9]{64}\.(png|webp|svg)$` (same origin, no query,
  no traversal). `alt` is a string checked by the reader and rendered through a
  Vue binding (escaped).
- **Gap**: tests miss lowercase/short/long currency, empty locale/time zone,
  non-object branding, and several logo URL shapes.
- **Decision**: Add `it.each` tables to `tenant-presentation.test.ts`; no code
  change expected.

## R-6 Formatting (R-162-6): gap GAP-2

- **Current state**: `useTenantFormat()` reads `tenant.presentation` at each
  call, so it always uses the current, gated presentation. No test, no caller.
- **Decision**: Add `src/tests/tenant-format.test.ts` with a Pinia store
  stubbed via `$patch`/committed config: neutral → `en`/`USD`/`UTC` output;
  verified `ar-EG`/`EGP`/`Africa/Cairo` → output equals the same
  `Intl` call made directly in the test (avoid hard-coding ICU strings); a
  `Date` near midnight UTC shows the Cairo date. Changing the tenant changes
  output from the same composable instance.
- **Alternatives considered**: Caching formatters per presentation: not needed
  at current volumes.

## R-7 Outage keeps account controls (R-162-7): gap GAP-5

- **Current state**: `App.vue` renders the header (`Account` link, tenant
  switcher, `Sign out`) whenever `session.authenticated`, independent of
  config. The `Account` route renders even without a committed tenant. With the
  flag on, a failed config read aborts `setTenant` before routes commit, so the
  tenant dashboard is unavailable but account controls remain.
- **Decision**: Add an App-level test with the flag on: `tenantConfig` rejects
  with 503 (and a `TypeError` network error); `Sign out` click calls `logout`;
  navigating to `/account` renders the account view; presentation neutral.
- **Open item O-4**: a config outage also blocks the tenant commit (routes,
  dashboard). Kept fail closed; the owner may prefer committing routes with
  neutral presentation.

## Open items

| ID  | Item                                                                                                                 | Default taken                                                          |
| --- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| O-1 | Spec paths `apps/atlas-monorepo/admin-portal/`                                                                       | Use `apps/admin-portal/`                                               |
| O-2 | Reading of R-162-3 "a failure MUST evict only that tenant's entry"                                                   | Any failure of the latest read evicts that tenant's entry only (GAP-1) |
| O-3 | `selectTenant` retires `verified` before the switch, so on the UI path a target 403 cannot leave the source verified | "Current one" = tenant store state; session behaviour unchanged        |
| O-4 | Config outage with the flag on blocks the tenant route commit                                                        | Keep (fail closed, development-only flag)                              |
| O-5 | Gate and fencing live in `stores/tenant.ts` and `App.vue`, outside Delivers                                          | Verify in place; follow-up split (plan Complexity Tracking)            |
