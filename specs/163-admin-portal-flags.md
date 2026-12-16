# SPEC-163: admin-portal flag reader

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                             |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                             |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                          |
| Assumes  | The admin-portal shell with a session store (generation, expiry, account recheck) and a tenant store (confirmed active tenant); `GET /api/flags` returning exactly `{ flags: { [key]: { enabled, variant? } }, degraded }` with device proof and `X-Tenant-ID`; the `atlas-vue/flags` adapter contract (`FlagAdapter`, `FlagSnapshot`) installed through `createAtlas({ flags })` |
| Delivers | `src/api/flags.ts`, `src/modules/flags/reader.ts`, `src/modules/flags/portal.ts` (`portalFlags`, `portalFlagsDegraded`) and tests, in `apps/atlas-monorepo/admin-portal/`                                                                                                                                                                                                         |

## Context

The portal reads feature flags from the gateway and feeds them to
atlas-vue's flag store, so pages can use `useFlags()` and flag route rules.
The reader is an atlas-vue flag adapter: it fetches, polls and hands over
snapshots. Flags are tied to one user in one tenant; a snapshot from
another session or tenant must never be shown.

## Goals

- Fresh flags without hammering the gateway.
- Snapshots that never outlive their owner (session plus tenant).
- A visible "degraded" state when the gateway serves defaults.

## Out of scope

- Using flags for access control.
- Writing flags.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-163-1  | The reader MUST be off by default and installed only when `VITE_PORTAL_FLAGS=true` in Vite development mode; production builds MUST NOT activate it.                                                                                                                                                   |
| R-163-2  | `parseFlags` MUST accept only an object with exactly `flags` and `degraded`, at most 256 flags, keys of 1–128 non-blank chars, and values with `enabled` (boolean) and an optional non-blank `variant` of at most 128 chars, and reject anything else.                                                 |
| R-163-3  | Reads MUST use the device proof and the confirmed tenant, without HTTP caching or redirects.                                                                                                                                                                                                           |
| R-163-4  | The reader MUST poll every 20 seconds while the page is visible and revalidate on focus. A hidden page MUST NOT send reads; hiding before a read is sent MUST cancel it without counting an outage.                                                                                                    |
| R-163-5  | A tenant switch, sign-out, session replacement or expiry MUST retire the current snapshot; pending results for the old owner MUST NOT publish.                                                                                                                                                         |
| R-163-6  | A degraded response MUST replace current values. On an availability failure, values MUST be cleared, except flags explicitly classified for last-good retention, which MAY keep the same owner's last healthy value for up to 60 seconds and never past session expiry. No flags are classified in v1. |
| R-163-7  | After availability failures the reader MUST wait 20, then 40, then at most 60 seconds before the next read; focus MUST NOT bypass the wait.                                                                                                                                                            |
| R-163-8  | A 401 or 403 MUST clear values and allow one session and account recheck per owner; reads MUST resume only after verified eligibility. Normal polling MUST NOT recheck the account.                                                                                                                    |
| R-163-9  | `portalFlagsDegraded(session)` MUST expose a read-only degraded state.                                                                                                                                                                                                                                 |
| R-163-10 | A remounted reader for the same owner MUST start neutral and inherit no snapshot or pending denial.                                                                                                                                                                                                    |

## Design

```ts
const flags =
  import.meta.env.DEV && import.meta.env.VITE_PORTAL_FLAGS === "true"
    ? portalFlags({ session, tenant })
    : undefined;
app.use(createAtlas(flags ? { flags } : undefined));
```

> **D-163-1** Clear on outage by default. _Reason:_ values from an
> unverified past are not evidence for now; retention is an explicit,
> per-flag opt-in with a short limit.

> **D-163-2** Strict response parsing. _Reason:_ a malformed body is
> treated as an outage rather than half-applied.

## Acceptance criteria

| ID       | Check                                                                                 | How it runs                                           |
| -------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| AC-163-1 | Every malformed body shape is rejected                                                | `npm run test` in `apps/atlas-monorepo/admin-portal/` |
| AC-163-2 | Polling, focus revalidation, hidden-tab pause and back-off follow R-163-4 and R-163-7 | reader tests with fake timers                         |
| AC-163-3 | A switch or sign-out during a pending read never publishes the old result             | reader tests                                          |
| AC-163-4 | A 401/403 clears values and allows one recheck                                        | reader tests                                          |
| AC-163-5 | A production build does not include the reader                                        | build test                                            |

## Risks

| Risk                                                       | Mitigation                                                  |
| ---------------------------------------------------------- | ----------------------------------------------------------- |
| Teams hide admin screens behind flags and call it security | Docs state flags grant nothing; the server enforces access. |
