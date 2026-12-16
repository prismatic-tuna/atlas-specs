# Spec Delta

## MODIFIED Requirements

### Requirement: App shell and session

The portal MUST bind session changes to the active account and protect login credentials in transit.

The local rules R-160-1 through R-160-11 apply.

#### Scenario: AC-160-1 — A guard processes a return URL

- **WHEN** a guard processes a return URL
- **THEN** Guard redirects and `next` validation cover every case in R-160-4 and R-160-5.

_Verification_ — `npm run test` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: AC-160-2 — Session expiry approaches

- **WHEN** session expiry approaches
- **THEN** Expiry warning shows two minutes before expiry; expiry signs out.

_Verification_ — session tests with fake timers

#### Scenario: AC-160-3 — A request returns unauthorized

- **WHEN** a request returns unauthorized
- **THEN** A 401 clears the session; a stale 401 does not; a 403 keeps the user signed in.

_Verification_ — API client tests

#### Scenario: AC-160-4 — Another tab signs out

- **WHEN** another tab signs out
- **THEN** A sign-out message on the channel clears another tab's account.

_Verification_ — channel tests

#### Scenario: AC-160-5 — A user submits credentials

- **WHEN** a user submits credentials
- **THEN** Login never sends a plaintext body; every call carries a device proof.

_Verification_ — API client tests

#### Scenario: AC-160-6 — The portal is packaged

- **WHEN** the portal is packaged
- **THEN** The project type-checks and builds.

_Verification_ — `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/admin-portal/`

#### Scenario: Old session expires

- **WHEN** a delayed unauthorized response arrives after a new login
- **THEN** the newer session stays active.

### Requirement: Tenant switching and tenant routes

Tenant switching MUST admit members only and discard work from superseded tenant epochs.

The local rules R-161-1 through R-161-8 apply.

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

#### Scenario: Return to the same tenant

- **WHEN** a user switches from A to B and back to A before the original request completes
- **THEN** the portal rejects the first A response even though the tenant ID matches again.

### Requirement: Tenant presentation

Tenant presentation MUST remain bound to verified membership and the current read.

The local rules R-162-1 through R-162-7 apply.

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

#### Scenario: Stale presentation denial

- **WHEN** a delayed denial for a different tenant arrives after the destination is verified
- **THEN** the displayed account and branding remain unchanged.

### Requirement: Flag reader

The portal flag reader MUST run only with explicit development opt-in and isolate values across sessions.

The local rules R-163-1 through R-163-10 apply.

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

#### Scenario: Production override

- **WHEN** a production build receives VITE_PORTAL_FLAGS=true
- **THEN** the reader remains absent and no polling starts.
