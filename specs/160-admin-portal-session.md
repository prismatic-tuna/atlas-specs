# SPEC-160: admin-portal app shell and session

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Assumes  | A Vue 3 + Vite workspace project `@atlas/admin-portal` with Pinia and Vue Router; `atlas-vue` (`createAtlas`, components, `style.css`); `@atlas/pure-utils/request` (request builder, `rest` engine, `timeout`, `tenant`, `abortOn`) and `@atlas/pure-utils/request/secure` (`deviceKey` in IndexedDB, `dpop` device proofs, `encryptBody`); gateway endpoints `POST /api/auth/login`, `GET /api/auth/session`, `GET /api/me`, `POST /api/auth/logout` on the same origin, with session cookie and `{ user, memberships, defaultTenantId }` login response |
| Delivers | `apps/atlas-monorepo/admin-portal/`: `package.json`, `project.json`, `vite.config.ts`, `index.html`, `src/main.ts`, `src/App.vue`, `src/api/client.ts`, `src/api/auth-deadline.ts`, `src/stores/session.ts`, `src/router/index.ts`, `src/router/session.ts`, `src/modules/account/` (`LoginView`, `AccountView`, `useSessionExpiry`, `sessionChannel`), and tests                                                                                                                                                                                          |

## Context

The admin portal is the web app tenant members sign in to. This spec covers
the shell every page sits in: signing in and out, keeping the session
alive, and sending every API call with the right protections. The gateway
owns the real session (an `HttpOnly` cookie); the portal only mirrors
whether the user is signed in and who they are.

Every call that changes state is signed with a **device proof** from a key
kept in the browser, and the login body is encrypted to the gateway's
public key. There is no plain fallback.

## Goals

- Sign-in, sign-out and restore on reload, with no token in JavaScript.
- Warn before the session expires, and end it cleanly when it does.
- Tabs agree: signing out in one tab clears the others.
- A safe `next` redirect after sign-in.

## Out of scope

- Choosing and switching tenants.
- Tenant branding and feature flags.
- Any tenant data screens beyond the dashboard placeholder.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                    |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-160-1  | All API calls MUST go to `/api` on the same origin with a 10-second timeout, the header `X-Atlas-Request: 1`, a device proof, and `X-Tenant-ID` for tenant calls. The login body MUST be encrypted; there MUST be no plaintext fallback.       |
| R-160-2  | The device key MUST live in IndexedDB and never leave the browser. Clearing it MUST require signing in again.                                                                                                                                  |
| R-160-3  | On start the portal MUST restore the session from `GET /api/auth/session` before deciding the first route; a failed restore MUST land on Login.                                                                                                |
| R-160-4  | The router guard MUST send signed-out users to `Login` with `next` set to the requested path, and signed-in users away from `Login`. When a session ends, the current page MUST go to Login, keeping `next` only if the session expired.       |
| R-160-5  | `next` MUST be accepted only as a same-origin path that starts with a single `/`, contains no backslash or control character, and does not resolve to Login; otherwise `/dashboard`.                                                           |
| R-160-6  | The portal MUST check the session on window focus and every minute, warn two minutes before expiry, and treat expiry as sign-out.                                                                                                              |
| R-160-7  | A 401 from any call MUST end the local session. A 403 MUST show a tenant access error and MUST NOT sign the user out. A 401 from a request started under an older session MUST NOT clear a newer one.                                          |
| R-160-8  | Sign-in and sign-out MUST be announced on the `BroadcastChannel` `atlas-portal-session`; other tabs MUST clear their account display on the message. A tab MAY reload to pick up the current browser session.                                  |
| R-160-9  | The account view MUST show verified identity, roles and permissions from `GET /api/me`; the UI MUST NOT be treated as enforcement, because the server checks every call.                                                                       |
| R-160-10 | In development, Vite MUST proxy `/api` to the gateway on port 3000 without rewriting the path, and the portal MUST NOT read the repository's root `.env`. Outside loopback development, portal and gateway MUST be served on one HTTPS origin. |
| R-160-11 | The portal MUST NOT keep any tenant data in a client cache.                                                                                                                                                                                    |

## Design

```mermaid
stateDiagram-v2
  [*] --> restoring
  restoring --> signedOut: no session
  restoring --> signedIn: session found
  signedOut --> signedIn: login
  signedIn --> signedOut: logout / 401 / expiry / other tab
```

> **D-160-1** The gateway holds the session; the portal holds no token.
> _Reason:_ an `HttpOnly` cookie cannot be stolen by script. Rejected:
> tokens in `localStorage`.

> **D-160-2** A 403 is a tenant error, not a sign-out. _Reason:_ the user
> is still signed in; they lack access to one tenant.

> **D-160-3** Session generations. _Reason:_ late answers from an old
> session must not sign out a user who has signed in again since.

## Acceptance criteria

| ID       | Check                                                                          | How it runs                                                                    |
| -------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| AC-160-1 | Guard redirects and `next` validation cover every case in R-160-4 and R-160-5  | `npm run test` in `apps/atlas-monorepo/admin-portal/`                          |
| AC-160-2 | Expiry warning shows two minutes before expiry; expiry signs out               | session tests with fake timers                                                 |
| AC-160-3 | A 401 clears the session; a stale 401 does not; a 403 keeps the user signed in | API client tests                                                               |
| AC-160-4 | A sign-out message on the channel clears another tab's account                 | channel tests                                                                  |
| AC-160-5 | Login never sends a plaintext body; every call carries a device proof          | API client tests                                                               |
| AC-160-6 | The project type-checks and builds                                             | `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/admin-portal/` |

## Risks

| Risk                                                                 | Mitigation                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Cookie ordering across tabs during simultaneous sign-in and sign-out | Ordering is guaranteed within one tab only; other tabs clear their display and reload to resync. |
