# Implementation Plan: admin-portal flag reader

**Branch**: `163-admin-portal-flags` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/163-admin-portal-flags/spec.md` (symlink to `specs/163-admin-portal-flags.md`, read-only)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow. Technical context comes from the spec's **Stack** field and **Design** section, as the planning input asked.

## Summary

Feed gateway feature flags (`GET /api/flags`) into atlas-vue's flag store
through an atlas-vue `FlagAdapter`, so pages can use `useFlags()` and flag route
rules. `parseFlags` accepts only the exact `{ flags, degraded }` shape. A reader
polls every 20 seconds while the page is visible, revalidates on focus, backs
off 20/40/60 seconds after availability failures, and binds every snapshot to
one **owner** (session plus confirmed tenant): a switch, sign-out, session
replacement or expiry retires the snapshot and drops pending results. A 401/403
clears values and allows one session-and-account recheck per owner.
`portalFlagsDegraded(session)` exposes a read-only degraded state. The reader is
off by default and only installs in Vite development mode with
`VITE_PORTAL_FLAGS=true`.

Research ([research.md](research.md), Finding 0) showed that the three delivered
files and their tests **already exist** in `apps/admin-portal/` (not
`apps/atlas-monorepo/admin-portal/` as the spec says), wired in `src/main.ts`
exactly as the spec's Usage block shows. The approach is to verify the code
against R-163-1 … R-163-10 and close five gaps:

| Gap   | Requirement       | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GAP-1 | R-163-1, AC-163-5 | No build test exists, and `portalFlags = defineFlagAdapter(...)` in `portal.ts` lacks the `/* @__PURE__ */` annotation that atlas-vue's own `unleash` adapter uses, so tree-shaking of the reader in production depends on bundler inference. Add the annotation and a Vitest build test that runs Vite `build()` and checks the adapter marker `portal-bff` is absent from a production build (even with `VITE_PORTAL_FLAGS=true`) and present in a development-mode build with the flag on |
| GAP-2 | R-163-2, AC-163-1 | Only two malformed bodies are tested. Add a table-driven `src/tests/api/flags.test.ts` covering every rejected shape and the limits at and past each boundary; count key and variant length in Unicode code points ("chars"), not UTF-16 units (research R-2)                                                                                                                                                                                                                                |
| GAP-3 | R-163-10          | The cross-mount denial latch (`unresolvedDenials`) carries an unresolved denial into a same-owner remount, which reads against "inherit no … pending denial". Keep the latch (it enforces R-163-8 "one recheck per owner" and fails closed) but add a remount test proving the new reader starts neutral: no values, `degraded` false, no in-flight read or probe carried; record the interpretation as open item O-2                                                                        |
| GAP-4 | R-163-8           | No test proves that normal polling never rechecks the account. Add a portal test: several 20-second healthy polls make zero `me` and `session` calls                                                                                                                                                                                                                                                                                                                                         |
| GAP-5 | R-163-4           | Cadence is tested at reader level with manual `refresh()`. Add portal-level fake-timer tests: a read every 20 s while visible, focus reads at once, a hidden page sends nothing for 60 s and reads again when visible                                                                                                                                                                                                                                                                        |

## Technical Context

**Language/Version**: TypeScript 7 (`strict`), Vue 3.5

**Primary Dependencies**: Vue 3.5, Vue Router 5, Pinia 3 (session and tenant stores), `atlas-vue/flags` (`defineFlagAdapter`, `FlagAdapter`, `FlagSnapshot`, `useFlags`), `@atlas/pure-utils/request` (`createRequest`, `rest`, `timeout`, `abortOn`, `tenant`, `dpop`, `RequestError`, `isRequestError`). No new dependency

**Storage**: None. Snapshots live in memory inside one reader; the degraded state is a per-session `shallowRef` (see [data-model.md](data-model.md))

**Testing**: Vitest 5 with jsdom 27 (`src/tests/**/*.test.ts`), fake timers for cadence and back-off; one Node-environment build test that calls Vite 8 `build()` (GAP-1); `vue-tsc --noEmit`

**Target Platform**: Evergreen browsers; the admin-portal SPA behind the gateway on one HTTPS origin. Reader active only in Vite development mode

**Project Type**: Web application (Vue SPA), workspace `@atlas/admin-portal` at `apps/admin-portal/`

**Performance Goals**: At most one flags read per 20 s per visible tab in steady state, plus one per focus; none while hidden; after failures 20 → 40 → 60 s (R-163-4, R-163-7)

**Constraints**: Fail closed (constitution G-3): unknown, malformed or unavailable means flags cleared, never last values (D-163-1, D-163-2); flags grant nothing (out of scope: access control). No HTTP cache, no redirects. Snapshot never outlives owner or session expiry. Production bundles exclude the reader. Checks run only on GitHub-hosted Actions (G-1)

**Scale/Scope**: ~610 lines of feature source in three files (`api/flags.ts` 64, `modules/flags/reader.ts` 269, `modules/flags/portal.ts` 277) plus the flags request in `api/client.ts` and the recheck hooks in `stores/session.ts`; ≤256 flags per response

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Assessment                                                                                                                                                                                                                                                                 | Status                         |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| G-1 Hosted CI only         | Acceptance is `npm test`, `npm run typecheck`, `npm run build` for `@atlas/admin-portal`, run by the hosted `quality` job in `.github/workflows/ci.yml` (it builds workspace packages before `npm test`, which the build test needs). Nothing runs on agent compute or GKE | PASS                           |
| G-2 No secrets in Git      | `VITE_PORTAL_FLAGS` is a non-secret toggle. No env files added                                                                                                                                                                                                             | PASS                           |
| G-3 Fail closed            | Malformed body = outage (D-163-2); outage clears values (D-163-1, retention list empty in v1); 401/403 clears and blocks reads until verified; reader off unless explicitly enabled in dev; flags are never an access check                                                | PASS                           |
| G-4 Additive cloud IAM     | No cloud resources                                                                                                                                                                                                                                                         | N/A                            |
| G-5 Approval gates         | Code and tests only; no deploy                                                                                                                                                                                                                                             | N/A                            |
| G-6 One owner per contract | `/api/flags` is the gateway's contract and is consumed as published; the adapter shape is atlas-vue's (`FlagAdapter`). The reader consumes session and tenant stores through their state and `revalidateFlagAccount`                                                       | PASS (see Complexity Tracking) |
| G-7 Reproducible builds    | No dependency changes; lockfile untouched                                                                                                                                                                                                                                  | PASS                           |
| G-8 One spec, one concern  | The plan changes only the flag reader, its parser and their tests                                                                                                                                                                                                          | PASS                           |
| Execution & merge          | Merge needs explicit owner authorisation and all gates. This plan grants no merge authority                                                                                                                                                                                | PASS                           |

**Gate result (pre-research)**: PASS.

**Gate result (post-design)**: PASS. The design adds one pure annotation and a
code-point length check, plus tests. No new runtime dependency, entry point or
public API.

### Spec issues found (spec not edited)

1. **Delivers** and **AC-163-1** name `apps/atlas-monorepo/admin-portal/`. The
   workspace is `apps/admin-portal/`. The plan uses the real path (open item O-1).
2. **R-163-10** ("inherit no … pending denial") versus **R-163-8** ("one … recheck
   per owner"): if a remount dropped an unresolved denial, remounting would buy a
   second recheck for the same owner. The plan reads "pending denial" as in-flight
   denial work (probe, recovery, queued refresh), which is never carried, and keeps
   the per-owner latch (open item O-2).
3. **R-163-2** "1–128 non-blank chars" does not say how length is counted. The
   plan counts Unicode code points (open item O-3).
4. atlas-vue's adapter contract says `start` resolves when values are loaded;
   the portal adapter resolves after scheduling its first read, so the store is
   "ready" with no values (every flag reads as unknown, so off). That is fail
   closed and kept; recorded as open item O-4.

## Project Structure

### Documentation (this feature)

```text
.specify/features/163-admin-portal-flags/
├── spec.md              # symlink → specs/163-admin-portal-flags.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0: findings, decisions, gaps
├── data-model.md        # Phase 1: wire body, snapshot, owner, reader state, transitions
├── quickstart.md        # Phase 1: hosted-CI validation guide
├── contracts/
│   ├── flags-response.md  # GET /api/flags as consumed + parseFlags
│   ├── flags-reader.md    # createFlagsReader options and guarantees
│   └── portal-flags.md    # portalFlags adapter, portalFlagsDegraded, enabling rule
└── tasks.md             # Phase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
apps/admin-portal/
├── README.md                          # exists; "Portal flag reads" section (verify)
└── src/
    ├── main.ts                        # exists; DEV && VITE_PORTAL_FLAGS gate (R-163-1)
    ├── api/
    │   ├── flags.ts                   # exists; GAP-2: code-point length
    │   └── client.ts                  # exists; flagsRequest: no-store, redirect error, DPoP, X-Tenant-ID, hidden abort
    ├── modules/flags/
    │   ├── reader.ts                  # exists; polling delay, back-off, retention, owner checks
    │   └── portal.ts                  # exists; GAP-1: /* @__PURE__ */ on portalFlags
    ├── stores/session.ts              # exists; revalidateFlagAccount (consumed, not changed)
    └── tests/
        ├── api/flags.test.ts                  # GAP-2: new, table-driven
        ├── api/client.test.ts                 # exists; R-163-3, hidden-before-dispatch
        ├── modules/flags/reader.test.ts       # exists; retention, retire, back-off
        ├── modules/flags/portal.test.ts       # exists; GAP-3/4/5 cases added
        └── build/portal-flags-build.test.ts   # GAP-1: new, Node environment
```

**Structure Decision**: Keep the existing layout, which matches the spec's
Design tree under `apps/admin-portal/src/`. The build test lives under
`src/tests/build/` so the existing `vitest run` picks it up; it opts into the
Node environment with a file-level `@vitest-environment node` comment.

## Complexity Tracking

| Violation                                                                                                                                                                                      | Why Needed                                                                                                                                   | Simpler Alternative Rejected Because                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Flag-specific recheck machinery (`revalidateFlagAccount`, `flagProbePublication`, `sessionCheckFailed` interplay) lives in `stores/session.ts`, owned by the session concern (G-6/G-8 tension) | One session and account recheck per owner (R-163-8) must share the session store's probe sequencing so it cannot race routine session checks | Moving it into `modules/flags/` would duplicate probe sequencing or change the session store's contract; out of scope, recorded for a follow-up |
| `portal.ts` keeps per-session module state (`degraded`, `activeReaders`, `unresolvedDenials` WeakMaps)                                                                                         | `portalFlagsDegraded(session)` must work before and across mounts, and the denial latch enforces one recheck per owner across remounts       | A store-local field would leak flag state into the session store; WeakMaps die with the session object                                          |
