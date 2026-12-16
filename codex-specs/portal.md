# Using the account portal

[Atlas](README.md) / Portal

A signed-in person can have access to several tenants, one tenant or none. At any time a tab displays at most one verified tenant. A saved choice, a visible link or a feature flag cannot grant access.

## Opening the portal

Before choosing the first route, call `GET /api/auth/session`. A missing session or failed restore leads to Login. After successful sign-in, return to the requested page if it is safe. An authenticated visitor who opens Login goes back into the portal.

A safe `next` starts with a single slash, stays on the same origin, contains no backslash or control character and cannot resolve to Login. Otherwise use `/dashboard`. Expiry preserves the intended destination. Deliberate sign-out clears it.

Use the [protected request client](contracts/identity.md) with a ten-second timeout and same-origin `/api`. Clearing the device key requires a new sign-in. Never send plain credentials as a fallback.

| Membership result | What the person sees |
| --- | --- |
| No eligible tenant | An authenticated empty state with sign-out. Do not fetch a tenant account. |
| One eligible tenant | Load its account and show the verified identity, roles and permissions. |
| Multiple tenants | Try this tab’s saved choice if still eligible. A new tab can start with the last used ID. Otherwise try the server’s admitted default, then the remaining memberships in order. |

Check the session on focus and every minute. Warn two minutes before expiry. At expiry clear the account, selections in progress and private data, then show Login. On sign-in and sign-out send a message over `atlas-portal-session` using BroadcastChannel. Other tabs clear their displayed account and can restore the current session. Never send credentials through this channel.

## Switching tenants

Show each membership by label, falling back to its ID, with an optional logo. Mark the current choice and support keyboard selection. Keep the router behind an injected adapter so the tenant store can be tested without navigation.

1. Reject choices outside the current membership list. For every valid choice, increment a selection counter and cancel earlier requests.
2. Load routes from a fixed registry of lazy imports keyed by tenant ID. Only own keys count. Use default routes when a module is absent. Configuration cannot supply executable routes.
3. Verify the account with `GET /api/me` and the selected `X-Tenant-ID`. After **every** asynchronous step, check both the session version and the selection counter.
4. Commit the tenant, routes, navigation and saved choice together. Drop the old tenant’s data. Stay on the current path if available, otherwise open `/dashboard`. A failed or superseded switch leaves the previous verified tenant in place.

Keep `active-tenant` in session storage per tab. Local storage may remember only the last-used tenant ID as a preference. Keep account data, current presentation, its validator and feature values in memory. Clear them on session replacement.

**Example.** Maya selects North, South and North again. The first North request finishes last with a 401. The two North selections have different counters, so the error cannot end the new session. The same check protects against an old success arriving after sign-out.

## Appearance

The development option `VITE_TENANT_CONFIG=true` enables configuration reads. Otherwise make no request. Keep pages neutral until membership and the displayed account are verified. During a switch the prior theme may remain only while its account is still current and verified.

Cache the representation and its ETag together for the current session version and tenant. Send `If-None-Match` only when that exact representation exists. A 304 can reuse only that entry. Only the latest eligible request may update it. Drop a failed entry, the prior tenant’s entry at switch and all entries on session change.

| Input | Display rule |
| --- | --- |
| Locale and direction | Validate through `Intl.Locale`, default to `en` and apply the script’s direction, including `dir="rtl"`. |
| Currency and time zone | Accept three uppercase letters and a zone supported by `Intl`. Fall back independently to `USD` and `UTC`. |
| Dates, numbers and money | Use the sanitized settings in `useTenantFormat()`. |
| Branding and logo | Apply only [validated tokens and published logo URLs](contracts/settings.md#reading-appearance). Never render arbitrary CSS or remote image URLs. |

An availability failure removes the theme. Keep the verified account and sign-out usable. A current account or configuration 401 ends the session. A 403 keeps the person signed in but clears the displayed account and theme if that tenant lost access. A denial for a different target preserves the current view.

## Feature updates

Install the reader only in development with `VITE_PORTAL_FLAGS=true`. Exclude it from production builds. Each installation starts neutral, even for a previously selected account. Expose the degraded state as read-only through `portalFlagsDegraded(session)`.

- Poll every 20 seconds while visible and revalidate on focus. Cancel unsent reads when hidden. Use the verified tenant and device proof without redirects or HTTP caching.
- Accept exactly `{ flags, degraded }` with a boolean degraded marker, at most 256 keys and no extra fields. Keys and optional variants are nonblank strings of 1–128 characters. Each value requires a boolean `enabled`. Reject malformed responses as a whole.
- A degraded success replaces the displayed flags with the returned defaults. An outage clears values and delays the next read by 20, then 40, then at most 60 seconds. Focus cannot bypass that delay. No v1 flag may retain an old value during an outage.
- A flag-only 401 or 403 clears values and pauses polling. Allow one session and account recheck for that owner because the reader uses a separate token. End access if the session is invalid. Resume only after eligibility is confirmed. Normal polls do not refresh the account.
- Switching, expiry, logout and session replacement discard pending results and stored flags. Remounting cannot revive an earlier denial or snapshot.

**Check in a browser.** Hide the tab just before a poll, advance time and show it again. No hidden request should count as an outage. Repeat while a retry delay is active and verify focus causes no early read.
