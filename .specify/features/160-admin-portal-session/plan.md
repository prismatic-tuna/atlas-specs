# Implementation Plan: admin-portal app shell and session

**Branch**: `160-admin-portal-session` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/160-admin-portal-session/spec.md` (symlink to `specs/160-admin-portal-session.md`, read-only)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the admin portal's shell: sign-in, sign-out and restore on reload with no
token in JavaScript (D-160-1), a router guard with a safe `next` redirect, an expiry
warning two minutes before the gateway session ends, cross-tab sign-out over the
`atlas-portal-session` `BroadcastChannel`, and one API client that sends every call
to same-origin `/api` with a 10-second timeout, `X-Atlas-Request: 1`, a DPoP device
proof and, for tenant calls, `X-Tenant-ID`. Login bodies are always encrypted.

Research ([research.md](research.md), Finding 0) showed that the workspace
**already exists** at `apps/admin-portal/` (npm workspace `@atlas/admin-portal`)
and holds every file in the spec's Delivers list, plus later tenant, presentation
and flag work that is out of scope here. This plan is a **conformance pass**: verify
the existing code against R-160-1 … R-160-11 and close these gaps:

| Gap    | Requirement / AC             | Change                                                                                                                                                                                                                                   |
| ------ | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GAP-1  | Delivers, AC-160-1, AC-160-6 | Use `apps/admin-portal/`, not `apps/atlas-monorepo/admin-portal/` (only `apps/*` is a workspace). Spec-owner follow-up                                                                                                                   |
| GAP-2  | R-160-1                      | `X-Atlas-Request: 1` is sent only on login and logout. Add it to every portal request in `src/api/client.ts`                                                                                                                             |
| GAP-3  | AC-160-5                     | Add one table-driven client test: every call carries a device proof, `X-Atlas-Request: 1`, a same-origin `/api` URL, and `X-Tenant-ID` only on tenant calls; login never sends plaintext                                                 |
| GAP-4  | R-160-5                      | `nextPath` rejects only C0 controls (< U+0020). Also reject U+007F and U+0080–U+009F                                                                                                                                                     |
| GAP-5  | R-160-4, AC-160-1            | Add guard tests for each R-160-4 case: signed-out → Login with `next`; signed-in away from Login; session end keeps `next` only on expiry                                                                                                |
| GAP-6  | R-160-3                      | `main.ts` installs the router and resolves the first route while `restore()` is still pending, so a signed-in reload first lands on Login. Await `restore()` before `app.use(router)`, as the spec's Usage shows, and add a startup test |
| GAP-7  | R-160-7, AC-160-3            | Add shell-level tests: a 401 clears the session, a 401 from an older generation does not clear a newer session, and a 403 keeps the user signed in                                                                                       |
| GAP-8  | R-160-8, AC-160-4            | The channel test covers only the module. Add a test that a channel message clears another tab's account and sends that tab to Login without `next`                                                                                       |
| GAP-9  | R-160-9                      | `AccountView` shows identity and roles but not permissions, and does not say the UI is not enforcement. Add both and a test                                                                                                              |
| GAP-10 | R-160-10                     | Root `.env` isolation relies on Vite's default `envDir` (the current working directory). Set `envDir` to the app directory explicitly and add a config test for the proxy (no rewrite) and `envDir`                                      |

## Technical Context

**Language/Version**: TypeScript 7 (`strict`), Vue 3.5 single-file components

**Primary Dependencies**: Vue 3.5, Vue Router 5 (`^5.5.3`), Pinia 3 (`^3.0.4`), `atlas-vue` (`createAtlas`, `AtlasButton`, `AtlasCardRoot`, form components, `style.css`), `@atlas/pure-utils/request` (`createRequest`, `rest`, `timeout`, `tenant`, `abortOn`, `isRequestError`) and `@atlas/pure-utils/request/secure` (`deviceKey`, `dpop`, `encryptBody`). No new dependencies

**Storage**: No tokens in JavaScript. The session is the gateway's `HttpOnly` cookie. The device key is a non-extractable P-256 key in IndexedDB (`atlas-device-key` / `keys` / `device`), owned by `@atlas/pure-utils`. Session state is in-memory Pinia only. No tenant data cache (R-160-11); see [data-model.md](data-model.md)

**Testing**: Vitest 5 with jsdom 27 (`src/tests/**`), `vue-tsc --noEmit` type check, `vite build`

**Target Platform**: Evergreen browsers. Loopback HTTP in development (Vite on `localhost:5173`, gateway on port 3000); one HTTPS origin for portal and gateway everywhere else (R-160-10)

**Project Type**: Web application (Vue SPA) in the npm-workspaces + Nx monorepo; Nx project `admin-portal`

**Performance Goals**: Every API call is bounded by 10 s (R-160-1). Session check on focus and every 60 s; warning at `expiresAt − 120 s` (R-160-6). No numeric bundle budget is set

**Constraints**: No token in JavaScript (D-160-1); no plaintext login fallback (R-160-1); fail closed on a failed restore, a 401 and an unverified identity (G-3); 403 is not a sign-out (D-160-2); stale answers never clear a newer session (D-160-3); checks run only on hosted Actions (G-1)

**Scale/Scope**: About 1,600 lines of in-scope source (`api/client.ts`, `api/auth-deadline.ts`, `stores/session.ts` session parts, `router/*`, `modules/account/*`, `main.ts`, `App.vue` shell parts) and the matching tests. One SPA, a handful of routes

No `NEEDS CLARIFICATION` items remain. Owner follow-ups are listed below.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Assessment                                                                                                                                                                                                                                                                                                                                                                                | Status                    |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| G-1 Hosted CI only         | `npm run typecheck`, `npm run build` and `npm test` run in the `quality` job of `.github/workflows/ci.yml` on `ubuntu-latest`; Nx picks up `apps/admin-portal/project.json`. The quickstart runs only there. If Actions is unavailable, queue or escalate                                                                                                                                 | PASS                      |
| G-2 No secrets in Git      | No credentials, keys or `.env` files. The README's `DevSeed__Password` stays an instruction, never a value. GAP-10 makes the portal ignore the root `.env` explicitly                                                                                                                                                                                                                     | PASS                      |
| G-3 Fail closed            | A failed or unreachable restore → Login; a 401 → local sign-out; an unparseable or past `expiresAt`, a version change or `authenticated: false` → clear; a key-discovery failure blocks login (no plaintext fallback); an unsafe `next` → `/dashboard`. GAP-4 closes the remaining control-character path; GAP-6 stops a reload from deciding its first route before the session is known | PASS (after GAP-4, GAP-6) |
| G-4 Additive cloud IAM     | No cloud resources                                                                                                                                                                                                                                                                                                                                                                        | N/A                       |
| G-5 Approval gates         | No deploy step. The one-origin HTTPS rule is documented, not deployed here                                                                                                                                                                                                                                                                                                                | PASS                      |
| G-6 One owner per contract | The gateway owns the session, cookie and `/api` contract; `@atlas/pure-utils` owns the device key, proof and envelope formats. The portal consumes both through their published APIs and edits neither. The key-discovery request (`GET /api/crypto/keys`) is made by `encryptBody` in `@atlas/pure-utils`, so the portal does not change it (owner item O-4)                             | PASS                      |
| G-7 Reproducible builds    | Root `package-lock.json` committed; Vite pinned at `8.3.8`; no new dependencies                                                                                                                                                                                                                                                                                                           | PASS                      |
| G-8 One spec, one concern  | Only shell and session code is changed. Tenant switching, presentation and flag code in the same workspace is left alone, apart from GAP-2's header in shared request chains                                                                                                                                                                                                              | PASS                      |
| Execution & merge          | The plan runs nothing locally and grants no merge authority. Merge needs explicit owner authorisation and all gates                                                                                                                                                                                                                                                                       | PASS                      |

**Gate result (pre-research)**: PASS. No violations, so Complexity Tracking stays empty.

**Gate result (post-design)**: PASS. The design adds one header to existing request
chains, a stricter `nextPath`, a reordered start-up, a permissions list, an explicit
`envDir` and tests. It adds no dependency, no storage and no new public module.

## Project Structure

### Documentation (this feature)

```text
.specify/features/160-admin-portal-session/
├── spec.md              # symlink → specs/160-admin-portal-session.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0: Finding 0, decisions R-1…R-11, gaps GAP-1…GAP-10
├── data-model.md        # Phase 1: session state, wire shapes, device key, transitions
├── quickstart.md        # Phase 1: hosted-CI validation guide
├── contracts/
│   ├── api-client.md     # every /api call: headers, proof, encryption, timeout, errors
│   ├── router-session.md # guard, nextPath, start-up order
│   ├── session-channel.md# BroadcastChannel atlas-portal-session
│   └── dev-server.md     # Vite proxy and env isolation
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
apps/admin-portal/                     # existing npm workspace @atlas/admin-portal (Nx project admin-portal)
├── package.json  project.json  index.html  tsconfig.json   # unchanged
├── vite.config.ts                     # GAP-10: explicit envDir; proxy unchanged
├── README.md                          # update: header on every call, permissions, start-up order
└── src/
    ├── main.ts                        # GAP-6: await session.restore() before app.use(router)
    ├── App.vue                        # shell; verify only (tenant parts out of scope)
    ├── api/client.ts                  # GAP-2: X-Atlas-Request on every chain
    ├── api/auth-deadline.ts           # verify only (O-2)
    ├── stores/session.ts              # verify generations, 401/403, expire, restore
    ├── router/index.ts                # verify Login/Account/Dashboard routes
    ├── router/session.ts              # GAP-4: nextPath control characters
    ├── modules/account/
    │   ├── LoginView.vue              # verify only
    │   ├── AccountView.vue            # GAP-9: permissions + non-enforcement note
    │   ├── useSessionExpiry.ts        # verify only
    │   └── sessionChannel.ts          # verify only
    └── tests/
        ├── api/client.test.ts         # GAP-2/3: per-call header and proof table
        ├── router/session.test.ts     # GAP-4/5: next cases and guard cases
        ├── startup.test.ts            # GAP-6: new
        ├── stores/session.test.ts     # GAP-7: stale 401, 403
        ├── modules/account/sessionChannel.test.ts  # GAP-8: cross-tab clear
        ├── modules/account/AccountView.test.ts     # GAP-9: new
        └── vite-config.test.ts        # GAP-10: new
```

**Structure Decision**: Use the existing workspace `apps/admin-portal/`. The spec's
`apps/atlas-monorepo/admin-portal/` is not matched by the root `workspaces` globs
(`apps/*`, `packages/*/*`) and would clash with the existing `@atlas/admin-portal`
package (research R-1). Files that belong to tenant switching, presentation and flag
reads (`stores/tenant.ts`, `api/tenant-*.ts`, `api/flags.ts`, `modules/flags/`,
`tenants/`, `components/TenantSwitcher.vue`) stay as they are.

## Follow-ups for the spec owner

These do not block planning, but each needs a reviewed spec change or an owner
decision. `spec.md` is not edited here.

- **O-1 Delivers path**: change `apps/atlas-monorepo/admin-portal/` to `apps/admin-portal/` in Delivers, Design and the AC "How it runs" column (R-1).
- **O-2 Auth-write timeout**: login and logout bound preparation and response-body reading by 10 s, but deliberately do not abort while waiting for the response headers of a dispatched write, because aborting would leave the cookie state unknowable. R-160-1 says every call has a 10-second timeout. Confirm this exception or give the required behaviour (R-4).
- **O-3 R-160-11 vs the per-tenant config cache**: `src/api/tenant-config.ts` caches tenant configuration with `If-None-Match`, as the tenant-presentation feature requires. Confirm that presentation config is not "tenant data" under R-160-11, or reconcile the two specs (R-10).
- **O-4 Key discovery**: `GET /api/crypto/keys`, made inside `encryptBody` (`@atlas/pure-utils`), carries no proof or `X-Atlas-Request` and omits credentials. Confirm that R-160-1's "all API calls" means the portal's own `/api` calls (R-3).
- **O-5 Status**: the spec header says `Draft`; this run treats it as approved.

## Complexity Tracking

No constitution violations to justify.
