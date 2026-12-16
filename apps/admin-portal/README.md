# Admin portal

See the [Phase 1 account and authentication guide](../../docs/account-auth.md) for the end-to-end flow.
See the [data layer guide](../../docs/data-layer.md) for backend configuration; the portal does not load the root `.env`.

Install workspace dependencies and build `@atlas/pure-utils` and `atlas-vue`
before running `npm run dev -w @atlas/admin-portal`. Open
`http://localhost:5173`: the Vite server proxies `/api` to the local gateway
on port 3000 without rewriting the path. The gateway's development origin
allowlist uses that exact portal origin. Start AuthService with
`DevSeed__Password` set to a local-only password to sign in as
`demo@example.test`; that account can switch between Atlas Demo and Atlas Sandbox.

Serve the portal and gateway on one HTTPS origin outside loopback development.
Deploy the secure portal and gateway together; the portal sends an encrypted login
and device proofs, with no plaintext fallback. The device key is kept in
IndexedDB and the gateway owns the HttpOnly session cookie. Clearing the device
key requires signing in again. The account view reads verified identity and roles
from `/api/me`. The server still enforces every tenant request.

`setTenant` validates the selection against session memberships, advances the
tenant epoch and aborts in-flight API requests before loading routes. A stale
response is rejected even if its transport ignores cancellation. Once the routes
load, the store commits them with the tenant, navigation and saved preference,
then forces a navigation to the current path or `/dashboard` if it is absent.
Failed or superseded route loads leave the previous tenant in place.

The active tenant is saved in `sessionStorage` for each tab. `localStorage`
holds the last-used tenant only as the starting preference for a new tab.
The switcher shows session memberships using their labels and optional logos,
falling back to the tenant ID when a label is missing. Routes use a tenant-specific
override when present and the default module otherwise. On restore, the portal
tries the saved tenant only if it is still a member, then tries the remaining
session memberships. The portal checks the session on focus
and every minute, and warns two minutes before expiry. A 401 ends the local
session; a 403 shows a tenant access error without signing the user out.
Signing in or out in another open portal tab clears that tab's account display.
Reload the tab to use the current browser session without signing in again.

The portal has no tenant data cache yet. Any future client cache must prefix
keys with the tenant ID and evict the previous tenant's entries on switch;
the `active-tenant` preference is not a tenant data cache.

# Tenant presentation (local development)

Tenant configuration is disabled by default. For a local development opt-in,
set `VITE_TENANT_CONFIG=true` when starting the portal. This enables the
tenant's sanitized presentation on the checked-in fixed route map; it does not
enable production behavior or provide route activation/configuration.

Presentation is neutral until the current account and membership are verified.
When a target configuration fails after the source account has been retired,
the portal stays neutral rather than restoring branding from an unverified
identity. A source presentation is retained only while that source remains
current and verified. A 401 from the current read clears local authentication;
a stale 401 cannot clear a newer session. A 403 for the displayed tenant retires
the verified account and presentation, while a 403 for another target leaves
the verified source intact. Config cache entries are evicted only for the
failing tenant.

The local UI's account and sign-out controls remain available during endpoint
outage. Restore the endpoint to recover config reads. Turning the opt-in off
and restarting can restore default presentation only when doing so cannot
violate the browser auth-cookie write ordering; do not use a restart as a way to
resolve an ambiguous in-flight sign-in or sign-out.

Auth membership summaries may include a same-origin logo URL derived from the
published-logo index; Auth requires collection-scoped `find` access to that
index, not write access, logo bytes, or tenant appearance databases. A missing
published reference omits the logo. See the [Auth service notes](../auth-service/README.md).

Auth ordering guarantees apply within one document only. They do not establish
that a remote refresh family was revoked, nor guarantee safe cookie ordering
across tabs or reloads. See [account authentication](../../docs/account-auth.md)
for the same-document fence and its limits.

## Portal flag reads

Portal flag reads are off by default. `VITE_PORTAL_FLAGS=true` is honored only in Vite Development mode; production builds do not activate the adapter. The adapter reads `/api/flags` with the existing device proof and confirmed tenant, without HTTP caching or redirects. It polls every 20 seconds while visible and revalidates on focus. A tenant switch, logout, session replacement, or expiry retires the old snapshot; pending results cannot republish it.

Degraded responses replace current values. On an availability failure, only explicitly classified flags may retain the same owner's last healthy values for up to 60 seconds, never past session expiry. No flags are currently classified for last-good retention. Neither the adapter nor its snapshots grant authorization. Two-root browser/real Mongo propagation and rollout are separate from this default-off reader.

The portal exposes a read-only degraded status via `portalFlagsDegraded(session)`. Availability failures retry 20, 40, then at most 60 seconds after each observed failure; focus cannot bypass that delay, and hidden tabs do not dispatch flag reads. A live 401/403 clears values and permits one session and account revalidation per owner; only verified eligibility can resume reads. If the session probe is temporarily unavailable, only a later successful routine session check can resume the unused account recheck. Hiding before native dispatch cancels the flags request without recording an outage. Normal flag polling never revalidates the account.

Remounting the reader for the same committed account and permission key does not recover an unresolved denial. The replacement starts neutral and inherits no snapshot or account retry. A still-current successful account recheck can release its own denial; otherwise a new committed authority boundary is required.
