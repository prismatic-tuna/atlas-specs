# Quickstart: validate admin-portal tenant presentation

**Feature**: `162-admin-portal-tenant-presentation` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

This guide proves the feature works end to end. The APIs are in
[contracts/](contracts/); field rules and transitions are in
[data-model.md](data-model.md).

## Where it runs

Every command runs on the **GitHub-hosted `quality` job** in
`.github/workflows/ci.yml` on the pull request (constitution G-1). Do not run
them on local compute, a VM or the shared GKE cluster. If hosted Actions is
unavailable, queue the run or escalate. The PR body records the head SHA tested.

## Prerequisites

- Node and the committed `package-lock.json` (`npm ci`), as the workflow sets them up.
- Workspace builds of `@atlas/pure-utils` and `atlas-vue` (the job builds them first).
- No new dependency and no env file; tests set `VITE_TENANT_CONFIG` and `DEV` with `vi.stubEnv`.

## Steps and expected results

| #   | Command (repo root)                        | Proves                                                       | Expected  |
| --- | ------------------------------------------ | ------------------------------------------------------------ | --------- |
| 1   | `npm run lint`                             | Style and `@/` import rules                                  | No errors |
| 2   | `npm run typecheck -w @atlas/admin-portal` | Contracts type-check (`TenantConfig`, `BrandingToken` keys)  | Exit 0    |
| 3   | `npm test -w @atlas/admin-portal`          | AC-162-1 … AC-162-4, R-162-3, R-162-6, R-162-7 (table below) | All pass  |
| 4   | `npm run build -w @atlas/admin-portal`     | Production build has the flag off (`DEV` false)              | Exit 0    |

### What each test proves

| Requirement        | Test file                                    | Scenario                                                                                                | Expected                                                                                                     |
| ------------------ | -------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| AC-162-1 / R-162-1 | `src/tests/tenant-config-activation.test.ts` | Flag `"false"`, unset, `"1"`; flag `"true"` with `DEV=false`                                            | `getAccountApi` not called; `presentation.locale === "en"`                                                   |
| R-162-2            | `src/tests/tenant-config-activation.test.ts` | Config committed before `verified`; session cleared; failed target after source retired                 | Neutral until verified; neutral after loss                                                                   |
| R-162-3            | `src/tests/api/tenant-config.test.ts`        | 304 reuse per tenant; delayed older 200/304; 503 / malformed body on `a` with `b` cached; stale failure | Only latest writes; `a` evicted, `b` kept; stale failure evicts nothing                                      |
| AC-162-3 / R-162-4 | `src/tests/tenant-config-activation.test.ts` | current-401, stale-401, displayed-403, target-403                                                       | Local sign-out only for current 401; displayed 403 retires account and presentation; target 403 keeps source |
| AC-162-2 / R-162-5 | `src/tests/tenant-presentation.test.ts`      | Invalid locale, currency, time zone, branding, logo tables                                              | Each falls back as in `data-model.md` TenantPresentation                                                     |
| AC-162-4           | `src/tests/tenant-presentation.test.ts`      | `ar-EG` natively; `az-Arab`, `ar` without `getTextInfo`                                                 | `dir === "rtl"`                                                                                              |
| R-162-6            | `src/tests/tenant-format.test.ts`            | Neutral vs verified `ar-EG`/`EGP`/`Africa/Cairo`; tenant change                                         | Output equals direct `Intl` calls with sanitised values                                                      |
| R-162-7            | `src/tests/tenant-config-activation.test.ts` | Flag on, `tenantConfig` fails 503 / network                                                             | `Account` link navigates; `Sign out` calls `logout`; neutral presentation                                    |

## Manual check (optional, local dev against a dev gateway)

1. Start the portal with `VITE_TENANT_CONFIG=true npm run dev -w @atlas/admin-portal`.
2. Sign in with a tenant whose config has an RTL locale: `<html dir="rtl">`, brand tokens on the root element, logo in the header.
3. Switch tenant: presentation is neutral until the target account verifies, then shows the target's.
4. Stop the config endpoint and switch: account link and sign-out still work; presentation stays neutral.
5. Restart without the flag: no `/api/tenant/config` request in the network panel.

The server still validates branding contrast and enforces tenant access on
every call; presentation is cosmetic.
