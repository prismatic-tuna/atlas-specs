# Admin Portal Specification

## Purpose

Protect session and tenant state across navigation, presentation changes and flag polling.

## Contract

### Rules 160

**App shell and session** · [Acceptance](#requirement-160-app-shell-and-session)

**Scope** — `apps/atlas-monorepo/admin-portal/`: `package.json`, `project.json`, `vite.config.ts`, `index.html`, `src/main.ts`, `src/App.vue`, `src/api/client.ts`, `src/api/auth-deadline.ts`, `src/stores/session.ts`, `src/router/index.ts`, `src/router/session.ts`, `src/modules/account/` (`LoginView`, `AccountView`, `useSessionExpiry`, `sessionChannel`), and tests

**Prerequisites** — A Vue 3 + Vite workspace project `@atlas/admin-portal` with Pinia and Vue Router; `atlas-vue` (`createAtlas`, components, `style.css`); `@atlas/pure-utils/request` (request builder, `rest` engine, `timeout`, `tenant`, `abortOn`) and `@atlas/pure-utils/request/secure` (`deviceKey` in IndexedDB, `dpop` device proofs, `encryptBody`); gateway endpoints `POST /api/auth/login`, `GET /api/auth/session`, `GET /api/me`, `POST /api/auth/logout` on the same origin, with session cookie and `{ user, memberships, defaultTenantId }` login response

- **R-160-1** The portal MUST use same-origin `/api` with a 10-second timeout. Protected account, config and flag calls require `X-Atlas-Request: 1` and a device proof. Tenant calls also require `X-Tenant-ID`. Login MUST encrypt credentials. Plaintext fallback is forbidden.
- **R-160-2** The device key MUST live in IndexedDB and never leave the browser. Clearing it MUST require signing in again.
- **R-160-3** On start the portal MUST restore the session from `GET /api/auth/session` before deciding the first route; a failed restore MUST land on Login.
- **R-160-4** The router guard MUST send signed-out users to `Login` with `next` set to the requested path, and signed-in users away from `Login`. When a session ends, the current page MUST go to Login, keeping `next` only if the session expired.
- **R-160-5** `next` MUST be accepted only as a same-origin path that starts with a single `/`, contains no backslash or control character, and does not resolve to Login; otherwise `/dashboard`.
- **R-160-6** The portal MUST check the session on window focus and every minute, warn two minutes before expiry, and treat expiry as sign-out.
- **R-160-7** A current account or config 401 MUST end the local session. A 403 MUST signal access denial without signing out. A stale response MUST have no effect. Flag polling has its own single recheck because its token is audience-specific.
- **R-160-8** Sign-in and sign-out MUST be announced on the `BroadcastChannel` `atlas-portal-session`; other tabs MUST clear their account display on the message. A tab MAY reload to pick up the current browser session.
- **R-160-9** The account view MUST show verified identity, roles and permissions from `GET /api/me`; the UI MUST NOT be treated as enforcement, because the server checks every call.
- **R-160-10** In development, Vite MUST proxy `/api` to the gateway on port 3000 without rewriting the path, and the portal MUST NOT read the repository's root `.env`. Outside loopback development, portal and gateway MUST be served on one HTTPS origin.
- **R-160-11** Tenant business data MUST NOT survive in a client cache. The portal MAY hold the active, verified presentation and its validator and a current flag snapshot in memory. Only tenant preference IDs may persist across sessions.

### Rules 161

**Tenant switching and tenant routes** · [Acceptance](#requirement-161-tenant-switching-and-tenant-routes)

**Scope** — `src/stores/tenant.ts`, `src/api/tenant-epoch.ts`, `src/tenants/registry.ts`, `src/tenants/default.routes.ts`, `src/tenants/<tenant>/<tenant>.routes.ts`, `src/tenants/TenantDashboard.vue`, `src/components/TenantSwitcher.vue`, and tests, in `apps/atlas-monorepo/admin-portal/`

**Prerequisites** — The admin-portal shell with a Pinia session store exposing the signed-in user's `memberships` (`{ tenantId, label?, logoUrl? }`) and an API client that sends `X-Tenant-ID`; Vue Router; `atlas-vue` components

- **R-161-1** `setTenant(id)` MUST accept only a tenant in the session's memberships.
- **R-161-2** Switching MUST advance a **tenant epoch** and abort in-flight API requests of the old epoch. A response from an older epoch MUST be rejected even if its transport ignored the abort.
- **R-161-3** Route modules MUST be listed in `src/tenants/registry.ts` as lazy imports keyed by tenant id (own keys only); a tenant without one MUST use `default.routes.ts`. Each module exports `routes: RouteRecordRaw[]`.
- **R-161-4** Only when its routes have loaded MUST a switch commit, at once, the tenant, its routes, navigation and the saved preference, then navigate to the current path, or `/dashboard` if that path no longer exists. A failed or superseded load MUST leave the previous tenant in place.
- **R-161-5** The active tenant MUST be saved in `sessionStorage` (`active-tenant`) per tab. `localStorage` MUST hold the last-used tenant only as the starting choice for a new tab.
- **R-161-6** On restore, the portal MUST try the saved tenant only if it is still a membership, then the remaining memberships in order.
- **R-161-7** The switcher MUST list memberships by label (falling back to tenant id) with an optional logo, and be operable by keyboard with the current tenant marked.
- **R-161-8** Any future tenant data cache MUST key entries by tenant id and evict the previous tenant's entries on switch.
- **R-161-9** The portal MUST inject a route adapter at composition. The tenant store must not import the router. Check session generation and selection epoch after each await, including repeated choices of the same tenant.
- **REQ-ACCESS-002** The portal SHALL discard a pending tenant selection when a newer selection supersedes it or the session generation changes.

### Rules 162

**Tenant presentation** · [Acceptance](#requirement-162-tenant-presentation)

**Scope** — `src/api/tenant-config.ts`, `src/tenants/presentation.ts`, `src/tenants/useTenantFormat.ts` and tests, in `apps/atlas-monorepo/admin-portal/`

**Prerequisites** — The admin-portal shell with a verified session and an active tenant; `GET /api/tenant/config` returning `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo?: { url, alt } }` with an `ETag`; tenant logos at `/api/tenant/assets/<sha256>.<png|webp|svg>`; `sanitizeBranding` from `@atlas/pure-utils/branding`; `atlas-vue` theme tokens

- **R-162-1** Tenant presentation MUST be off by default and on only with `VITE_TENANT_CONFIG=true` in development.
- **R-162-2** Presentation MUST stay neutral until the current account and membership are verified. A source tenant's presentation MAY be kept during a switch only while that source is still current and verified.
- **R-162-3** Keep config and ETag in memory keyed by session generation and tenant. Send `If-None-Match` only with a matching representation. Only the latest eligible request MAY update it. A current failure MUST evict that entry. Evict the old tenant at switch commit and clear all entries at session change.
- **R-162-4** A 401 from the current read MUST end the local session; a 401 from a stale read MUST NOT. A 403 for the displayed tenant MUST retire the verified account and presentation; a 403 for another target MUST leave the current one intact.
- **R-162-5** `tenantPresentation(config)` MUST sanitise every field: locale through `Intl.Locale` (default `en`), text direction from the locale (right-to-left scripts included), currency only as three capital letters (default `USD`), time zone only if `Intl` accepts it (default `UTC`), branding through `sanitizeBranding` into theme tokens, and a logo only when its URL matches the tenant asset path.
- **R-162-6** `useTenantFormat()` MUST format dates, numbers and money with the sanitised locale, currency and time zone.
- **R-162-7** During a config outage the account and sign-out controls MUST stay usable.

### Rules 163

**Flag reader** · [Acceptance](#requirement-163-flag-reader)

**Scope** — `src/api/flags.ts`, `src/modules/flags/reader.ts`, `src/modules/flags/portal.ts` (`portalFlags`, `portalFlagsDegraded`) and tests, in `apps/atlas-monorepo/admin-portal/`

**Prerequisites** — The admin-portal shell with a session store (generation, expiry, account recheck) and a tenant store (confirmed active tenant); `GET /api/flags` returning exactly `{ flags: { [key]: { enabled, variant? } }, degraded }` with device proof and `X-Tenant-ID`; the `atlas-vue/flags` adapter contract (`FlagAdapter`, `FlagSnapshot`) installed through `createAtlas({ flags })`

- **R-163-1** The reader MUST be off by default and installed only when `VITE_PORTAL_FLAGS=true` in Vite development mode; production builds MUST NOT activate it.
- **R-163-2** `parseFlags` MUST accept only an object with exactly `flags` and `degraded`, at most 256 flags, keys of 1–128 non-blank chars, and values with `enabled` (boolean) and an optional non-blank `variant` of at most 128 chars, and reject anything else.
- **R-163-3** Reads MUST use the device proof and the confirmed tenant, without HTTP caching or redirects.
- **R-163-4** The reader MUST poll every 20 seconds while the page is visible and revalidate on focus. A hidden page MUST NOT send reads; hiding before a read is sent MUST cancel it without counting an outage.
- **R-163-5** A tenant switch, sign-out, session replacement or expiry MUST retire the current snapshot; pending results for the old owner MUST NOT publish.
- **R-163-6** A degraded response MUST replace current values. On an availability failure, values MUST be cleared, except flags explicitly classified for last-good retention, which MAY keep the same owner's last healthy value for up to 60 seconds and never past session expiry. No flags are classified in v1.
- **R-163-7** After availability failures the reader MUST wait 20, then 40, then at most 60 seconds before the next read; focus MUST NOT bypass the wait.
- **R-163-8** A flag 401 or 403 MUST clear values, pause reads and allow one session and account recheck per owner. An invalid session ends local access. Resume only on verified eligibility. Normal polling MUST NOT recheck the account.
- **R-163-9** `portalFlagsDegraded(session)` MUST expose a read-only degraded state.
- **R-163-10** A remounted reader for the same owner MUST start neutral and inherit no snapshot or pending denial.

## Requirements

### Requirement: 160 App shell and session

The portal MUST bind session changes to the active account and protect login credentials in transit.

Apply [the App shell and session rules](#rules-160).

#### Scenario: AC-160-1 — A guard processes a return URL

- **WHEN** a guard processes a return URL
- **THEN** Guard redirects and `next` validation cover every case in R-160-4 and R-160-5.

_Verification_ — `npm run test` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: AC-160-2 — Session expiry approaches

- **WHEN** session expiry approaches
- **THEN** Expiry warning shows two minutes before expiry; expiry signs out.

_Verification_ — session tests with fake timers

#### Scenario: AC-160-3 — A request returns unauthorized

- **WHEN** an account request returns unauthorized
- **THEN** An account 401 clears the session; a stale 401 does not; a 403 keeps the user signed in.

_Verification_ — API client tests

#### Scenario: AC-160-4 — Another tab signs out

- **WHEN** another tab signs out
- **THEN** A sign-out message on the channel clears another tab's account.

_Verification_ — channel tests

#### Scenario: AC-160-5 — A user submits credentials

- **WHEN** a user submits credentials
- **THEN** Login never sends a plaintext body; every protected call carries a device proof.

_Verification_ — API client tests

#### Scenario: AC-160-6 — The portal is packaged

- **WHEN** the portal is packaged
- **THEN** The project type-checks and builds.

_Verification_ — `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: EX-160-1 — Old session expires

- **WHEN** a delayed unauthorized response arrives after a new login
- **THEN** the newer session stays active.

### Requirement: 161 Tenant switching and tenant routes

Tenant switching MUST admit members only and discard work from superseded tenant epochs.

Apply [the Tenant switching and tenant routes rules](#rules-161).

#### Scenario: AC-161-1 — A tenant switch interrupts requests

- **WHEN** a tenant switch interrupts requests
- **THEN** A switch aborts old requests and rejects a late old-epoch response.

_Verification_ — `npm run test` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: AC-161-2 — Two switches overlap

- **WHEN** two switches overlap
- **THEN** Two quick switches commit only the last; a failed route load keeps the old tenant.

_Verification_ — tenant store tests

#### Scenario: AC-161-3 — The tenant has no route module

- **WHEN** the tenant has no route module
- **THEN** A tenant without a module gets the default routes; unknown ids never resolve inherited keys.

_Verification_ — registry tests

#### Scenario: AC-161-4 — A session restores a tenant

- **WHEN** a session restores a tenant
- **THEN** The portal tries the saved tenant only if membership still exists, then tries the other memberships in order.

_Verification_ — tenant store tests

#### Scenario: AC-161-5 — The switcher undergoes accessibility review

- **WHEN** the switcher undergoes accessibility review
- **THEN** The switcher passes an automated accessibility check.

_Verification_ — component tests

#### Scenario: EX-161-1 — Return to the same tenant

- **WHEN** a user switches from A to B and back to A before the original request completes
- **THEN** the portal rejects the first A response even though the tenant ID matches again.

#### Scenario: REQ-ACCESS-002 — Switch tenant context

- **GIVEN** two eligible overlapping tenant switches
- **WHEN** the older configuration completes after the newer selection commits
- **THEN** the newer tenant and configuration remain selected.

### Requirement: 162 Tenant presentation

Tenant presentation MUST remain bound to verified membership and the current read.

Apply [the Tenant presentation rules](#rules-162).

#### Scenario: AC-162-1 — Presentation is disabled

- **WHEN** presentation is disabled
- **THEN** The portal sends no configuration request.

_Verification_ — `npm run test` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: AC-162-2 — Configuration contains invalid values

- **WHEN** configuration contains invalid values
- **THEN** Invalid locale, currency and zone become `en`, `USD` and `UTC` respectively. Only sanitized tokens and a tenant asset URL survive.

_Verification_ — presentation tests

#### Scenario: AC-162-3 — An obsolete request returns an authorization error

- **WHEN** an obsolete request returns an authorization error
- **THEN** A stale 401 leaves the active session intact and a 403 for another tenant preserves the displayed account and presentation.

_Verification_ — tenant config tests

#### Scenario: AC-162-4 — A right-to-left locale is applied

- **WHEN** a right-to-left locale is applied
- **THEN** A right-to-left locale sets `dir="rtl"`.

_Verification_ — presentation tests

#### Scenario: EX-162-1 — Stale presentation denial

- **WHEN** a delayed denial for a different tenant arrives after the destination is verified
- **THEN** the displayed account and branding remain unchanged.

### Requirement: 163 Flag reader

The portal flag reader MUST run only with explicit development opt-in and isolate values across sessions.

Apply [the Flag reader rules](#rules-163).

#### Scenario: AC-163-1 — The flag response is malformed

- **WHEN** the flag response is malformed
- **THEN** Every malformed body shape is rejected.

_Verification_ — `npm run test` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: AC-163-2 — Visibility and focus change

- **WHEN** visibility and focus change
- **THEN** Polling, focus revalidation, hidden-tab pause and back-off follow R-163-4 and R-163-7.

_Verification_ — reader tests with fake timers

#### Scenario: AC-163-3 — The session changes during polling

- **WHEN** the session changes during polling
- **THEN** A switch or sign-out during a pending read never publishes the old result.

_Verification_ — reader tests

#### Scenario: AC-163-4 — The endpoint denies access

- **WHEN** the endpoint denies access
- **THEN** A 401/403 clears values and allows one recheck.

_Verification_ — reader tests

#### Scenario: AC-163-5 — Production assets are built

- **WHEN** production assets are built
- **THEN** A production build does not include the reader.

_Verification_ — build test

#### Scenario: EX-163-1 — Production override

- **WHEN** a production build receives VITE_PORTAL_FLAGS=true
- **THEN** the reader remains absent and no polling starts.

#### Scenario: AC-FLAG-AUTH — Audience-specific denial

- **WHEN** a current flags request returns 401 but the session and account recheck succeeds
- **THEN** the session remains active and no old flags reappear before a successful read.
