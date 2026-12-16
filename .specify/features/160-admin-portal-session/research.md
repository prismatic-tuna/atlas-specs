# Research: admin-portal app shell and session

**Feature**: `160-admin-portal-session` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

Phase 0 settles the open points in the Technical Context. All research came from
reading the repository. Nothing was built, tested or fetched.

## Finding 0: the shell already exists

`apps/admin-portal/` (npm workspace `@atlas/admin-portal`, Nx project `admin-portal`)
already contains every file the spec's Delivers field names:

| Spec deliverable                                               | Existing source                                                                | Notes                                                                                                             |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `package.json`, `project.json`, `vite.config.ts`, `index.html` | present                                                                        | Scripts `dev`, `build`, `typecheck` (`vue-tsc --noEmit`), `test` (`vitest run`); Vite `8.3.8`                     |
| `src/main.ts`, `src/App.vue`                                   | present                                                                        | Also wires tenant and flag work (out of scope)                                                                    |
| `src/api/client.ts`, `src/api/auth-deadline.ts`                | present (206 / 37 lines)                                                       | `createPortalRequest`, `getAccountApi`, `authDeadline`                                                            |
| `src/stores/session.ts`                                        | present (1,093 lines)                                                          | Session, generations, restore, login, logout, poll, expire, plus tenant recovery logic                            |
| `src/router/index.ts`, `src/router/session.ts`                 | present                                                                        | `router`, `installSessionGuard`, `nextPath`                                                                       |
| `src/modules/account/`                                         | `LoginView.vue`, `AccountView.vue`, `useSessionExpiry.ts`, `sessionChannel.ts` |                                                                                                                   |
| tests                                                          | `src/tests/**`                                                                 | `api/client.test.ts`, `router/session.test.ts`, `stores/session.test.ts`, `modules/account/*.test.ts`, and others |

The workspace also holds later work: tenant switching (`stores/tenant.ts`,
`api/tenant-epoch.ts`, `tenants/`, `TenantSwitcher.vue`), tenant presentation
(`api/tenant-config.ts`, `tenants/presentation.ts`) and portal flag reads
(`api/flags.ts`, `modules/flags/`). They are outside this spec. The plan does not
change them, except that GAP-2 adds a header to request chains they share.

So the plan checks the existing code against each requirement and closes gaps
GAP-1 … GAP-10. It does not rebuild the feature.

## R-1 Delivery path: **GAP-1, owner item O-1**

- **Decision**: Use `apps/admin-portal/`.
- **Rationale**: The root `package.json` workspaces are `apps/*` and `packages/*/*`.
  `apps/atlas-monorepo/admin-portal/` would not be a workspace, so `npm run test -w`
  and Nx would not find it, and it would duplicate the `@atlas/admin-portal` name.
  The finished docs-portal feature made the same choice for the same reason.
- **Conflict found**: the spec's Delivers, Design tree and AC "How it runs" column
  say `apps/atlas-monorepo/admin-portal/` (the target layout in the spec index).
  The spec owner should amend them; `spec.md` is not edited here.
- **Alternatives considered**: Moving the app now. Rejected: it is a repository
  layout change owned elsewhere and would move every sibling app at once.

## R-2 The protection headers on every call (R-160-1): **GAP-2**

- **Current state**: `createPortalRequest` builds `base = createRequest().useEngine(rest({ baseUrl: "/api" })).use(timeout(10_000))`.
  `X-Atlas-Request: 1` (`csrf`) is passed only to `login` and `logout`. `session`,
  `me`, `tenantConfig` and the separate `flagsRequest` chain send no such header.
  The gateway enforces it only on its CSRF-guarded routes (`apps/api-gateway/src/auth/routes.ts`, `csrf()`), so today's calls work, but R-160-1 says **all** calls.
- **Decision**: Add the header through the `headers()` middleware from
  `@atlas/pure-utils/request` to `base`, to the `write()` chain and to
  `flagsRequest`. Keep the explicit `headers: csrf` on login and logout harmless or
  drop it once the chain sets it. Same-origin requests with a custom header need no
  CORS preflight, so nothing changes on the gateway.
- **Verification**: GAP-3's table test (R-9).

## R-3 Key discovery is not a portal call (owner item O-4)

- `encryptBody()` fetches `GET /api/crypto/keys` itself with `credentials: "omit"`
  and `redirect: "error"`. It is public, unauthenticated and owned by
  `@atlas/pure-utils` (G-6). The portal cannot add headers to it without editing that
  package.
- **Decision**: Treat R-160-1 as covering the portal's own calls (`/auth/login`,
  `/auth/session`, `/auth/logout`, `/me`, and the tenant calls). Record O-4 for the
  owner. If the owner wants it covered, the change belongs in `@atlas/pure-utils`.

## R-4 Timeouts on auth writes (R-160-1): **owner item O-2**

- **Current state**: `session`, `me`, `tenantConfig` and `flags` use `timeout(10_000)`.
  `login` and `logout` use `authDeadline()`: a 10 s deadline that runs while the
  device key, proof and envelope are prepared, **pauses** when the write is handed
  to `fetch`, and re-arms once response headers arrive (`receive`), so the body
  read is bounded too.
- **Why**: Aborting a dispatched login or logout cannot stop the gateway from
  setting or clearing the cookie, so the portal would not know whether it is signed
  in. The store instead reports `uncertain-login` / `uncertain-logout`, shows
  "taking longer than expected" after 3 s and pauses sign-in.
- **Decision**: Keep this behaviour. Add a test that preparation and body stalls
  time out at 10 s (one exists for logout preparation; add login). Ask the owner
  to confirm the exception to R-160-1 (O-2).
- **Alternatives considered**: A hard 10 s abort of the write. Rejected because it
  makes the cookie state ambiguous, which the session model is built to avoid.

## R-5 Device key (R-160-2)

- `deviceKey()` creates a non-extractable ECDSA P-256 key and stores it in IndexedDB
  database `atlas-device-key`, store `keys`, key `device`. Only the public JWK is
  sent, inside each DPoP proof header. `getAccountApi()` memoises the key and retries
  after a failed initialisation (`tests/api/device-retry.test.ts`).
- The gateway binds the session to the key thumbprint (`session.device.jkt`) and
  rejects a proof from another key. After the key is cleared, the next load creates
  a new key, the gateway answers 401 and the portal signs out. So "clearing it
  requires signing in again" is enforced by the server; the portal's part is to treat
  that 401 as sign-out (R-160-7).
- **Decision**: No code change. Document the behaviour in the README (already
  there) and cover the 401 path in GAP-7.

## R-6 Restore before the first route (R-160-3): **GAP-6**

- **Current state**: `main.ts` starts `session.restore()`, then calls
  `installSessionGuard` and `app.use(router)` and awaits `router.isReady()`. The
  first navigation is decided while `session.authenticated` is still `false`, so a
  signed-in reload of `/account` goes to `/login?next=/account`, loads the Login
  chunk, and is only moved back after `restoring` settles.
- **Decision**: Follow the spec's Usage order: `installSessionGuard(router, session)`,
  `watchSessionChanges(...)`, `await session.restore()`, then `app.use(router)`,
  `await router.isReady()` and `app.mount("#app")`. The restore is bounded by the
  10 s session-call timeout. A failed or unreachable restore leaves
  `authenticated === false`, so the guard sends the first route to Login (fail
  closed). Keep the existing `nextPath` follow-up only for the case where the user
  lands on Login with a `next`.
- **Trade-off**: The page stays blank until the session answer arrives (at most 10 s).
  `index.html` may show a static "Loading…" text inside `#app`, which Vue replaces on
  mount.
- **Verification**: a new `src/tests/startup.test.ts` that runs the start-up with a
  mocked API: a restored session opens the requested route with no Login visit, and a
  rejected restore lands on Login with `next`. To make this testable, move the body of
  `main.ts` into an exported `start()` in the same file, or test through module mocks;
  the task picks the smaller change.

## R-7 Guard and `next` (R-160-4, R-160-5): **GAP-4, GAP-5**

- **Current state**: `installSessionGuard` redirects in `beforeEach` and again in
  `beforeResolve` (so lazy chunks are not loaded for a signed-out user), handles
  `onError`, and watches `session.authenticated`: on sign-out it replaces the current
  page with Login, with `next` only when `session.expired`. `clear(true)` is used for
  expiry and 401, `clear(false)` for logout, login and other-tab messages.
- `nextPath` rejects non-strings, paths not starting with `/`, `//` and `/\`, any
  backslash, and characters below U+0020. It resolves the path against
  `window.location.origin` and returns `/dashboard` when the result starts with `//`
  or resolves to the `Login` route.
- **GAP-4**: U+007F (DEL) and the C1 range U+0080–U+009F are also control characters
  and are accepted today. Decision: reject any code point in U+0000–U+001F or
  U+007F–U+009F.
- **GAP-5**: tests cover `next` validation and lazy-route redirects, but not every
  R-160-4 case (see contracts/router-session.md, Test matrix). Add the missing ones.

## R-8 Expiry and polling (R-160-6)

- `useSessionExpiry()` (mounted from `App.vue`) polls on window `focus` and every
  60 s, shows the warning at `expiresAt − 120 000 ms` and calls `session.expire()` at
  `expiresAt`, which runs `clear(true)`. A poll that sees `authenticated: false`, a
  past or unparseable `expiresAt` or a changed `version` clears the session too.
- The gateway's idle timeout is 30 min and its absolute limit 7 days, both below the
  `setTimeout` limit (about 24.8 days), so the timers cannot overflow.
- **Decision**: No change. The existing fake-timer test covers AC-160-2; add a case
  for a deadline already inside the two-minute window (warning at once).

## R-9 401, 403 and generations (R-160-7, D-160-2, D-160-3): **GAP-7**

- Every session-changing action (`clear`, login, tenant select) increments
  `generation`. Each async path captures it and drops results when it changed.
  401 → `clear(true)` only when the request still owns the current generation;
  403 → `accessError = "forbidden"` with the user still signed in.
- Existing tests cover a current 401 on poll and a 403 on account read; a stale 401
  is covered only in tenant-config activation tests.
- **Decision**: add focused session-store tests: (a) a `me()` 401 from generation N
  resolving after logout + login (generation ≥ N+2) leaves the new session intact;
  (b) a stale `session()` 401 likewise; (c) a 403 keeps `authenticated` true and sets
  the access error.

## R-10 Tenant data cache (R-160-11): **owner item O-3**

- Pinia state is in memory and not persisted. `localStorage`/`sessionStorage` hold
  only the `active-tenant` preference. No HTTP cache: the gateway sends
  `cache-control: no-store`, and flag reads use `cache: "no-store"`.
- `src/api/tenant-config.ts` keeps an in-memory, per-tenant ETag cache of tenant
  configuration. It belongs to the tenant-presentation feature, whose requirement
  demands that cache. Under R-160-11 as written ("any tenant data") these conflict.
- **Decision**: Do not touch the config cache. Add a shell test that no portal code
  writes tenant data to Web Storage, IndexedDB (other than the device key) or Cache
  Storage, and raise O-3 with the owner.

## R-11 Dev server and env (R-160-10): **GAP-10**

- `vite.config.ts` proxies `"/api": "http://127.0.0.1:3000"` with no `rewrite`, so
  the path is kept. It sets no `envDir`, so Vite reads `.env*` from its root, which is
  the current working directory. `npm run dev -w @atlas/admin-portal` and Nx both run
  in the app directory, so today the root `.env` is not read, but only by convention.
- **Decision**: set `envDir: import.meta.dirname` (the app directory), and add
  `src/tests/vite-config.test.ts` that imports the config and checks the proxy target,
  the absence of `rewrite`, and that `envDir` is the app directory, not the repository
  root.
- **Production rule**: `dpop()` already refuses non-HTTPS URLs except loopback, so a
  non-loopback HTTP deployment fails closed. The one-origin rule stays a documented
  deployment requirement (README, `docs/account-auth.md`).

## R-12 Account view (R-160-9): **GAP-9**

- `AccountView.vue` shows name, email, current tenant, roles and memberships from
  the verified `GET /api/me` account. `Account.permissions` is typed and used by
  flag reads, but not displayed.
- **Decision**: add a "Permissions" entry (sorted, "None" when empty) and one line
  of text saying the list is informational and the server checks every request. Add
  `src/tests/modules/account/AccountView.test.ts`.

## R-13 Where checks run (constitution G-1)

- The hosted `quality` job (`ubuntu-latest`) runs `npm ci`, lint, format check,
  `npm run typecheck`, `npm run build`, then `npm test`. Nx includes the
  `admin-portal` project. No workflow change is needed. If Actions is unavailable,
  queue or escalate; never run on agent compute or the shared GKE cluster.

## Summary of gaps feeding tasks

| Gap    | Requirement / AC             | Change                                                   |
| ------ | ---------------------------- | -------------------------------------------------------- |
| GAP-1  | Delivers, AC-160-1, AC-160-6 | Use `apps/admin-portal/`; owner amends spec (O-1)        |
| GAP-2  | R-160-1                      | `X-Atlas-Request: 1` on every portal request chain       |
| GAP-3  | AC-160-5                     | Per-call proof/header/URL table test; no plaintext login |
| GAP-4  | R-160-5                      | Reject U+007F–U+009F in `next`                           |
| GAP-5  | R-160-4, AC-160-1            | Guard test matrix                                        |
| GAP-6  | R-160-3                      | Await restore before the router starts; start-up test    |
| GAP-7  | R-160-7, AC-160-3            | Stale-401, current-401 and 403 store tests               |
| GAP-8  | R-160-8, AC-160-4            | Cross-tab clear test                                     |
| GAP-9  | R-160-9                      | Permissions and non-enforcement note in `AccountView`    |
| GAP-10 | R-160-10                     | Explicit `envDir`; Vite config test                      |

All `NEEDS CLARIFICATION` items are resolved. Open owner items, not blocking the
design: O-1 path, O-2 auth-write timeout, O-3 config cache vs R-160-11, O-4 key
discovery, O-5 Draft status.
