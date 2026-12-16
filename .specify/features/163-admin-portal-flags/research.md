# Research: admin-portal flag reader

**Feature**: `163-admin-portal-flags` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

Phase 0 settles the open points in the Technical Context. All research came from
reading the repository. Nothing was built, tested, installed or fetched.

## Finding 0: the feature exists, at a different path

The spec delivers into `apps/atlas-monorepo/admin-portal/`. That directory does
not exist; the workspace is `apps/admin-portal/` (`@atlas/admin-portal`). Every
delivered file is already there:

| Spec deliverable              | Existing source                                                                                                                                                                                          | State                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `src/api/flags.ts`            | `parseFlags(body): { flags: Map<string, FlagSnapshot>, degraded }`, throws on any deviation                                                                                                              | Meets R-163-2 except length counting (GAP-2)                     |
| `src/modules/flags/reader.ts` | `createFlagsReader({ owner, fetch, denied, denialLatch, recovered, eligible, now, elapsed })` with `sync`, `refresh`, `read`, `subscribe`, `degraded`, `pollDelay`, `stop`                               | Meets R-163-5 … R-163-8 at unit level                            |
| `src/modules/flags/portal.ts` | `portalFlags = defineFlagAdapter(...)` (adapter name `portal-bff`), `portalFlagsDegraded(session)`                                                                                                       | Meets R-163-4, R-163-9, R-163-10 with gaps GAP-1, GAP-3 … GAP-5  |
| Request                       | `flagsRequest` in `src/api/client.ts`: `cache: "no-store"`, `redirect: "error"`, DPoP, `X-Tenant-ID`, `abortOn(tenantSignal)`, 10 s timeout, hidden-tab abort at the transport boundary, non-200 → error | Meets R-163-3                                                    |
| Wiring                        | `src/main.ts` uses exactly the spec's Usage block                                                                                                                                                        | Meets R-163-1 in source; production exclusion not tested (GAP-1) |
| Tests                         | `tests/modules/flags/reader.test.ts` (7 cases), `tests/modules/flags/portal.test.ts` (~25 cases), `tests/api/client.test.ts` (flags request, hidden during signing)                                      | Gaps GAP-1 … GAP-5                                               |
| Docs                          | `README.md` "Portal flag reads" states every rule, including "Neither the adapter nor its snapshots grant authorization" (Risk row)                                                                      | Meets Risk mitigation                                            |

The plan therefore verifies and closes gaps; it does not rebuild the feature.

## R-1 Off by default, excluded from production (R-163-1, AC-163-5): GAP-1

- **Current state**: `main.ts` gates on `import.meta.env.DEV && import.meta.env.VITE_PORTAL_FLAGS === "true"`. In a production build Vite replaces `import.meta.env.DEV` with `false`, so the branch is dead. But `portal.ts` is still imported statically and runs `export const portalFlags = defineFlagAdapter(...)` at module scope. Whether the bundler drops the module depends on it proving that call side-effect free. atlas-vue's `unleash` adapter marks the same call `/* @__PURE__ */`; `portal.ts` does not. No test checks the output.
- **Decision**: Add `/* @__PURE__ */` before `defineFlagAdapter(` in `portal.ts`. Add `src/tests/build/portal-flags-build.test.ts` (`@vitest-environment node`) that calls Vite's `build()` with the app's `vite.config.ts`, `write: false`, `logLevel: "silent"`, `process.env.VITE_PORTAL_FLAGS = "true"`:
  1. `mode: "production"`: no output chunk contains `portal-bff` (the adapter name literal survives minification). The string `/flags` is not used as a marker, because `client.flags` stays in the bundle for other reasons.
  2. Positive control, `mode: "development"` (Vite sets `DEV` true for a non-production mode): some chunk contains `portal-bff`. Without the control, a broken marker would pass step 1 vacuously.
     Timeout 120 s per case. Restore `process.env` in `afterEach`.
- **Rationale**: AC-163-5 asks for a build test; checking the real Vite output is the only proof that the reader is absent.
- **Alternatives considered**: (a) Dynamic `import()` of `portal.ts` inside the dev branch: makes `createAtlas` wait on an async import and changes `main.ts` start-up order; rejected. (b) A CI shell step grepping `dist/`: works, but lives outside `npm test` and the AC's "build test" wording; rejected. (c) Vite `define` of a custom constant: redundant with `DEV`.

## R-2 Strict parsing (R-163-2, AC-163-1, D-163-2): GAP-2

- **Current state**: `parseFlags` rejects non-objects, arrays, extra/missing top-level keys, non-boolean `degraded`, >256 flags, blank or >128 keys, non-object values, extra value fields, non-boolean `enabled`, and non-string, blank or >128 variants. Errors are plain `Error`; the reader treats any non-401/403 error as an availability failure, so a malformed body clears values (D-163-2). Tests cover two malformed shapes.
- **Length counting**: `key.length` counts UTF-16 code units. A 100-character key with astral characters could exceed 128 units and make the **whole** snapshot fail, which is an outage caused by a valid key.
- **Decision**: Count code points: `[...key].length` and `[...variant].length` (O-3). Add a table-driven test covering, each in its own row: `null`, array, string, number; missing `flags`; missing `degraded`; extra top-level key; `flags` as array or `null`; `degraded` as string; 257 flags (256 accepted); key `""`, `"   "`; key of 129 code points (128 accepted, including astral characters); value `null`, array, `true`; missing `enabled`; `enabled: "true"`; extra field (`value`); `variant: ""`, `"  "`, `1`, `null`, 129 code points (128 accepted). Accepted cases check the returned `Map` and that `variant` is omitted when absent.
- **Alternatives considered**: Keep UTF-16 units to match a possible gateway-side check: the gateway spec states no length rule, so the spec's "chars" governs.

## R-3 Request properties (R-163-3)

- **Current state**: `client.test.ts` "sends a no-store bodyless flags request with fresh device proofs" asserts URL `/api/flags`, `cache: "no-store"`, `redirect: "error"`, `credentials: "same-origin"`, `X-Tenant-ID`, a fresh `DPoP` per call, no body. The tenant id comes from the reader's owner (`committedOwner` requires `descriptor.tenantId === currentTenantId` and membership), i.e. the confirmed tenant.
- **Decision**: Keep; verify only.

## R-4 Cadence, focus and hidden pages (R-163-4): GAP-5

- **Current state**: `portal.ts` `refresh()` returns early unless `document.visibilityState === "visible"` and an owner exists, then schedules the next call at `reader.pollDelay()` (20 000 ms healthy). `visibilitychange` and `focus` call `refresh()`. `flagsRequest` aborts at the transport boundary if the page hid after the read started but before `fetch` (tested in `client.test.ts`); the reader ignores `RequestError` kind `aborted`, so no outage counts (tested in `reader.test.ts`). Portal-level cadence is not tested with fake timers.
- **Decision**: Add portal tests (GAP-5). No code change expected.
- **Note**: A focus during an in-flight read aborts it and sends a new one (`pending?.abort()`). That is one extra request per focus, acceptable for "without hammering".

## R-5 Owner and retirement (R-163-5, AC-163-3)

- **Current state**: `committedOwner` builds `key` from session `version`, `generation`, `tenantEpoch()`, user id, tenant id, roles and permissions, and returns nothing while the session or tenant store is suspended (switching, busy, logout pending, access error …). A changed key calls `reader.sync()`, which retires (aborts pending, clears values, resets degraded). `refresh` checks `owns()` after the await, so late results never publish. An expiry timer retires at `expiresAt`. Covered by `reader.test.ts` "retires on switch/logout …" and portal "publishes only the committed owner and masks flag reads during switch and logout".
- **Decision**: Keep; verify.

## R-6 Degraded and outage (R-163-6, R-163-9)

- **Current state**: A 200 with `degraded: true` replaces values and sets `degraded`. An availability failure sets `degraded`, `fallback`, and keeps only keys in `eligible` from the last healthy snapshot, limited by `healthy.received + 60 000` and session expiry. `portal.ts` passes no `eligible`, so nothing is retained in v1. `portalFlagsDegraded` returns `readonly(shallowRef)`.
- **Decision**: Keep. The retention classification stays a reader option with no portal list (v1 has none).

## R-7 Back-off (R-163-7)

- **Current state**: `failures = min(failures + 1, 3)`, `nextAttempt = elapsed() + failures × 20 000` → 20, 40, 60, 60 … s. `refresh` returns early while `elapsed() < nextAttempt`, so focus cannot bypass. Success resets. Covered by reader and portal tests.
- **Decision**: Keep.

## R-8 Denial and recheck (R-163-8): GAP-4

- **Current state**: 401/403 → `handleDenial`: retire, set denied, latch the owner key, call `denied(owner, false)` once (`revalidation` guards repeats). `session.revalidateFlagAccount` runs one session probe and, if confirmed, one account fetch, fenced by abort signals and ownership checks. Reads resume only on `"confirmed"` (via `recovered`). Polling (`refresh`) never calls the session store. About ten portal tests cover races. No test asserts that healthy polling calls neither `me` nor `session`.
- **Decision**: Add the GAP-4 test. No code change expected.

## R-9 Remount (R-163-10): GAP-3, open item O-2

- **Current state**: A new mount stops the previous reader for the same session (`activeReaders`), sets `degraded` false and starts with empty values. Queued recovery from the old mount is not dispatched (portal test "does not dispatch or schedule queued recovery after unmount"). A denial the old reader already resolved is not carried (portal test at "does not carry a denial … before same-key remount"). An **unresolved** denial is carried through `unresolvedDenials`, so the new reader does not read until the recheck confirms.
- **Decision**: Keep the latch: dropping it would grant a second recheck per owner (R-163-8) and resume reads without verified eligibility (G-3). Read "pending denial" as in-flight denial work, which is not carried. Add a test: remount with the same owner → no values, `portalFlagsDegraded` false, the old reader's pending read aborted and never published. Record O-2.

## R-10 Adapter contract

- **Current state**: `start` resolves after the first read is scheduled, not when values arrive; `setContext` is a no-op (owner changes come from the stores, not atlas-vue context). Until values arrive every flag is unknown, so off. That is fail closed.
- **Decision**: Keep; record O-4. No `runFlagAdapterContract` test is added: the kit needs `start` to reach a loaded state through a fake client, which the store-driven owner model does not fit without a large fixture.

## Open items

| ID  | Item                                                       | Default taken                                                            |
| --- | ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| O-1 | Spec paths `apps/atlas-monorepo/admin-portal/`             | Use `apps/admin-portal/`                                                 |
| O-2 | R-163-10 "pending denial" vs R-163-8 one recheck per owner | Unresolved denial latch persists across remount; in-flight work does not |
| O-3 | "chars" in R-163-2                                         | Unicode code points                                                      |
| O-4 | `start` resolves before values load                        | Keep; flags read as unknown (off) until the first snapshot               |
