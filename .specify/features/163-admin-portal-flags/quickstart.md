# Quickstart: validate the admin-portal flag reader

**Feature**: `163-admin-portal-flags` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

This guide proves the feature works end to end. The APIs are in
[contracts/](contracts/); state rules are in [data-model.md](data-model.md).

## Where it runs

Every command runs on the **GitHub-hosted `quality` job** in
`.github/workflows/ci.yml` on the pull request (constitution G-1). Do not run
them on agent compute, a VM or the shared GKE cluster. If hosted Actions is
unavailable, queue the run or escalate. The PR body records the head SHA tested.

## Prerequisites

- Node and the committed `package-lock.json` (`npm ci`), as the workflow sets them up.
- Workspace builds of `@atlas/pure-utils` and `atlas-vue` (the job runs `npm run build` before `npm test`; the build test needs them).
- No env file. The build test sets `VITE_PORTAL_FLAGS` in `process.env` itself.

## Steps and expected results

| #   | Command (repo root)                        | Proves                            | Expected                                                          |
| --- | ------------------------------------------ | --------------------------------- | ----------------------------------------------------------------- |
| 1   | `npm run typecheck -w @atlas/admin-portal` | Contracts type-check              | Exit 0                                                            |
| 2   | `npm test -w @atlas/admin-portal`          | AC-163-1 … AC-163-5 (table below) | All pass, none skipped                                            |
| 3   | `npm run build -w @atlas/admin-portal`     | Production build succeeds         | Exit 0; `grep -r portal-bff apps/admin-portal/dist` finds nothing |

### What each test proves

| AC / R            | Test file                                                                | Scenario                                                                            | Expected                                                                          |
| ----------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| AC-163-1, R-163-2 | `src/tests/api/flags.test.ts`                                            | Every malformed shape in research R-2, plus limits at 256 flags and 128 code points | Each malformed row throws; boundary rows parse                                    |
| R-163-3           | `src/tests/api/client.test.ts`                                           | Flags request                                                                       | `no-store`, `redirect: "error"`, `X-Tenant-ID`, fresh `DPoP`, no body             |
| AC-163-2, R-163-4 | `src/tests/modules/flags/portal.test.ts`                                 | Fake timers: visible 60 s; focus; hidden 60 s; visible again                        | Reads at 0/20/40/60 s; focus reads once at once; hidden sends none; visible reads |
| R-163-4           | `src/tests/api/client.test.ts`, `src/tests/modules/flags/reader.test.ts` | Hide during signing; aborted dispatch                                               | `fetch` not called; no degraded, no back-off                                      |
| AC-163-2, R-163-7 | `reader.test.ts`, `portal.test.ts`                                       | Repeated failures; focus during wait                                                | Next reads at +20, +40, +60, +60 s; focus does not read early                     |
| AC-163-3, R-163-5 | `reader.test.ts`, `portal.test.ts`                                       | Switch or sign-out with a read pending, then the old read resolves                  | Old result never visible                                                          |
| R-163-6           | `reader.test.ts`                                                         | Degraded 200; failure after healthy                                                 | Values replaced; values cleared (no `eligible` in portal)                         |
| AC-163-4, R-163-8 | `portal.test.ts`                                                         | 403 then recheck; healthy polls                                                     | Values cleared, one `session`+`me` recheck; healthy polling calls neither         |
| R-163-9           | `portal.test.ts`                                                         | Degraded response                                                                   | `portalFlagsDegraded(session).value` true; assigning to it has no effect          |
| R-163-10          | `portal.test.ts`                                                         | Remount same owner with a read pending                                              | New reader neutral; old read never publishes                                      |
| AC-163-5, R-163-1 | `src/tests/build/portal-flags-build.test.ts`                             | Vite `build()` production and development, flag on                                  | `portal-bff` absent in production, present in development                         |

## Manual check (optional, local dev against a dev gateway)

1. `VITE_PORTAL_FLAGS=true npm run dev -w @atlas/admin-portal`, sign in, open the browser network panel.
2. `/api/flags` is requested about every 20 s and on window focus; switching to another tab stops requests.
3. Switch tenant: the next request carries the new `X-Tenant-ID`; flag-gated UI resets first.
4. Without the variable, no `/api/flags` request appears.

Flags only shape the UI. The server enforces access on every call.
