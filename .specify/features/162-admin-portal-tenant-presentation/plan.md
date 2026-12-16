# Implementation Plan: admin-portal tenant presentation

**Branch**: `162-admin-portal-tenant-presentation` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/162-admin-portal-tenant-presentation/spec.md` (symlink to `specs/162-admin-portal-tenant-presentation.md`, read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Give the active tenant its own presentation (brand tokens, logo, locale and
text direction, currency, time zone) in the admin portal, and show **neutral**
presentation whenever the portal is not sure the account and membership are
verified (D-162-1). Config is read from `GET /api/tenant/config` through a
per-tenant cache that revalidates with `If-None-Match`; every value is
sanitised in the portal before it becomes a CSS custom property or an `Intl`
argument (D-162-2). The feature is off unless `VITE_TENANT_CONFIG=true` in a
Vite development build.

Research ([research.md](research.md), Finding 0) showed that all three
delivered source files **already exist** in `apps/admin-portal/` (not
`apps/atlas-monorepo/admin-portal/` as the spec says), together with the
presentation gate in `src/stores/tenant.ts`, the token/`lang`/`dir`
application in `src/App.vue`, and tests for most requirements. The approach is
to verify the existing code against R-162-1 … R-162-7 and close five gaps
(numbered GAP-n to avoid confusion with constitution rules G-1 … G-8):

| Gap   | Requirement       | Change                                                                                                                                                                                                                                                                                                            |
| ----- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GAP-1 | R-162-3           | The reader evicts a tenant's cache entry only on 401/403. Evict that tenant's entry on **any** failure of the latest, current-generation read (5xx, network, abort, malformed body, missing `ETag`, wrong `tenantId`), except a `304` answered from the cache. Other tenants' entries and stale reads never evict |
| GAP-2 | R-162-6           | `useTenantFormat()` has no tests and no caller. Add tests for number, currency and date formatting with neutral and with verified tenant presentation, and for following a tenant change without re-creating the composable                                                                                       |
| GAP-3 | R-162-1, AC-162-1 | Only `VITE_TENANT_CONFIG=false` in development is tested. Add cases for the flag unset, a non-`"true"` value, and `"true"` in a non-development build (`DEV=false`): no config request, neutral presentation                                                                                                      |
| GAP-4 | R-162-5, AC-162-2 | Fallback tests miss several invalid values. Add table cases for currency (lowercase, 2/4 letters, empty), locale (empty, malformed), time zone (empty, unknown), branding (`null`, array, unknown key, non-string) and logo (absent, other extension, uppercase hex, short hash, query/fragment, absolute URL)    |
| GAP-5 | R-162-7           | No test proves the account and sign-out controls stay usable during a config outage with the flag on. Add an App-level test where `tenantConfig` fails with 503 and a network error: the `Account` link navigates, `Sign out` calls `logout`, presentation stays neutral                                          |

## Technical Context

**Language/Version**: TypeScript 7 (`strict`), Vue 3.5 SFC with `<script setup lang="ts">` (spec Stack)

**Primary Dependencies**: Vue 3.5, Vue Router 5 (`^5.5.3`), Pinia 3 (`^3.0.4`), Vite 8 (`8.3.8`), `@atlas/pure-utils/branding` (`sanitizeBranding`, `brandingTokens`, `BrandingToken`), `@atlas/pure-utils/request` (`isRequestError`, `RequestError`, `abortOn`, `tenant`), `atlas-vue` theme tokens (`--atlas-color-*`). Platform `Intl` (`Locale`, `NumberFormat`, `DateTimeFormat`). No new dependency

**Storage**: In-memory only: the reader's per-tenant `Map<tenantId, { etag, config }>`, cleared on session change. No browser storage is written by this feature (see [data-model.md](data-model.md))

**Testing**: Vitest 5 with jsdom 27 (`src/tests/**/*.test.ts`), `vi.stubEnv` for `VITE_TENANT_CONFIG` and `DEV`, `vue-tsc --noEmit` type check

**Target Platform**: Evergreen browsers; the admin-portal SPA served with the gateway on one HTTPS origin. `Intl.Locale.prototype.getTextInfo` may be missing (Firefox, older engines): a script table is the fallback

**Project Type**: Web application (Vue SPA), workspace `@atlas/admin-portal` at `apps/admin-portal/`

**Performance Goals**: One conditional `GET /api/tenant/config` per tenant activation; a `304` reuses the cached body. Formatting builds `Intl` formatters per call (small, UI-bound volumes; no caching needed)

**Constraints**: Neutral on doubt (D-162-1, constitution G-3): any missing, stale, unverified or invalid input yields neutral presentation, never another tenant's. Sanitise every server value (D-162-2). Development-only flag (R-162-1). Checks run only on GitHub-hosted Actions (G-1). No new runtime dependency

**Scale/Scope**: About 300 lines of feature source across three delivered files plus the presentation parts of `stores/tenant.ts` and `App.vue`; seven branding tokens; one config document per tenant

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Assessment                                                                                                                                                                                                                                                                                                                                          | Status                         |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| G-1 Hosted CI only         | Acceptance is `npm test` / `npm run typecheck` / `npm run build` for `@atlas/admin-portal` through the hosted `quality` job in `.github/workflows/ci.yml` (root `nx run-many`). Nothing runs on agent compute, a VM or GKE                                                                                                                          | PASS                           |
| G-2 No secrets in Git      | No credentials or env files; `VITE_TENANT_CONFIG` is a non-secret flag set at dev-server start, not committed in a `.env`                                                                                                                                                                                                                           | PASS                           |
| G-3 Fail closed            | Neutral presentation on any doubt; malformed config is rejected, not partly used; a failure evicts the cache entry (after GAP-1); 401 ends the session only for the current read; 403 for the displayed tenant retires the verified account. Neutral defaults (`en`, `USD`, `UTC`, no tokens, no logo) are cosmetic and grant no access             | PASS (after GAP-1)             |
| G-4 Additive cloud IAM     | No cloud resources                                                                                                                                                                                                                                                                                                                                  | N/A                            |
| G-5 Approval gates         | Code change only; no deploy. The flag is development-only                                                                                                                                                                                                                                                                                           | N/A                            |
| G-6 One owner per contract | The config document and asset path are owned by the gateway/config service and consumed through `GET /api/tenant/config`; branding rules are consumed from `@atlas/pure-utils/branding`, not re-implemented. The session store (`verified`, `version`, `selectTenant`) and tenant switching (`setTenant` commit) are consumed through their exports | PASS                           |
| G-7 Reproducible builds    | No dependency change; lockfile untouched                                                                                                                                                                                                                                                                                                            | PASS                           |
| G-8 One spec, one concern  | Touches only tenant presentation: reader, sanitiser, formatter, and the presentation gate/error handling. The presentation gate lives in `stores/tenant.ts`, a file shared with tenant switching (see Complexity Tracking)                                                                                                                          | PASS (see Complexity Tracking) |
| Execution & merge          | Merge needs explicit owner authorisation and all gates. This plan grants no merge authority                                                                                                                                                                                                                                                         | PASS                           |

**Gate result (pre-research)**: PASS with GAP-1 to close.

**Gate result (post-design)**: PASS. The design changes one branch in the
reader's error path, adds tests and updates README wording. No new runtime
dependency, no new entry point, no new file outside the existing layout except
one test file.

### Spec issues found (spec not edited)

1. **Delivers** and **AC-162-1** name `apps/atlas-monorepo/admin-portal/`. The
   workspace is `apps/admin-portal/` (`@atlas/admin-portal`). The plan uses the
   real path; the spec owner should fix it (open item O-1).
2. **R-162-3** "a failure MUST evict only that tenant's entry" can be read as
   "on failure, evict that tenant's entry" or "a failure may not evict other
   tenants". The plan applies both: any failure of the latest read evicts that
   tenant's entry and nothing else (GAP-1, open item O-2).
3. **R-162-4** "a 403 for another target MUST leave the current one intact":
   the session store's `selectTenant` already clears `verified` before it calls
   `setTenant`, so on the UI path the source is neutral during every switch
   (allowed by R-162-2's "MAY") and a target 403 cannot restore it. The plan
   reads "the current one" as the tenant store's current tenant and committed
   config, plus the verified account when the switch did not start through
   `selectTenant` (as the existing `target-403` test does). Owner to confirm
   (open item O-3); session behaviour is not changed here (G-6).
4. **Delivers** lists three files, but the R-162-2 gate and the R-162-4 error
   handling live in `src/stores/tenant.ts` and token application in
   `src/App.vue`. The plan verifies them in place (open item O-5).

## Project Structure

### Documentation (this feature)

```text
.specify/features/162-admin-portal-tenant-presentation/
├── spec.md              # symlink → specs/162-admin-portal-tenant-presentation.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0: findings, decisions, gaps, open items
├── data-model.md        # Phase 1: config, cache, presentation, gate, transitions
├── quickstart.md        # Phase 1: hosted-CI validation guide
├── contracts/
│   ├── tenant-config-reader.md   # createTenantConfigReader / read / clear, HTTP contract consumed
│   ├── tenant-presentation.md    # tenantPresentation(config) sanitising rules
│   ├── use-tenant-format.md      # useTenantFormat()
│   └── presentation-gate.md      # store presentation surface, error fencing, App application
└── tasks.md             # Phase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
apps/admin-portal/
├── README.md                          # GAP-1: accurate eviction wording
└── src/
    ├── api/
    │   ├── client.ts                  # exists; tenantConfig(id, etag) with If-None-Match, abortOn, X-Tenant-ID
    │   └── tenant-config.ts           # exists (R-162-3); GAP-1: evict on any latest-read failure
    ├── tenants/
    │   ├── presentation.ts            # exists (R-162-5)
    │   └── useTenantFormat.ts         # exists (R-162-6)
    ├── stores/tenant.ts               # exists; flag, R-162-2 gate, R-162-4 fencing (verify only)
    ├── App.vue                        # exists; applies tokens, lang, dir, logo; header controls (R-162-7)
    └── tests/
        ├── api/tenant-config.test.ts          # GAP-1: eviction cases
        ├── tenant-presentation.test.ts        # GAP-4: fallback table
        ├── tenant-format.test.ts              # GAP-2: new
        └── tenant-config-activation.test.ts   # GAP-3 flag cases, GAP-5 outage case; AC-162-3 exists
```

**Structure Decision**: Keep the existing layout. The spec's Design tree maps
one to one onto `apps/admin-portal/src/api/tenant-config.ts`,
`src/tenants/presentation.ts` and `src/tenants/useTenantFormat.ts`. Tests stay
in the existing flat `src/tests/` files; one new file for the formatter.

## Complexity Tracking

| Violation                                                                                                                                                       | Why Needed                                                                                                                                             | Simpler Alternative Rejected Because                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The R-162-2 gate, the config read inside `setTenant` and the R-162-4 fencing live in `stores/tenant.ts`, a store shared with tenant switching (G-6/G-8 tension) | The config read must be fenced by the same supersession, session-generation and membership checks as the switch commit, and committed in the same step | Moving presentation into its own store would duplicate the switch fencing or change the switching store's contract; out of scope, recorded for a follow-up split |
