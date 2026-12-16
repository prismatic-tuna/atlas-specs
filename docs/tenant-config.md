# Tenant configuration and presentation

This documents the shipped default-off local-development presentation path on
the fixed route map. It is not production activation or a tenant configuration
management interface. For account and session behavior, see
[account authentication](account-auth.md).

## Scope and opt-in

The portal does not request or apply tenant configuration by default. To try
the local development path, start the portal with
`VITE_TENANT_CONFIG=true`. This build-time opt-in is intended for local
development and does not activate the feature in production.

The current route set is a fixed, checked-in map. Tenant configuration can
select the supported tenant's route module/appearance within that map; it
cannot add arbitrary routes, change route matching, or activate new tenants.
Membership and route authorization remain server-checked and do not derive
from the saved active-tenant preference.

## Presentation and errors

Presentation is neutral until the session, account and tenant membership are
confirmed. Configuration reads use the confirmed session version, revalidate
through the gateway, and only reuse a 304 for the same session and tenant.
The in-memory reader cache is not proof of membership.

The portal applies a configuration only for the verified displayed tenant. A
401 from the current configuration read clears local authentication; an
obsolete 401 cannot clear a newer session. A 403 for the displayed tenant
retires its verified account, route descriptor and presentation. A 403 for a
different target does not retire the verified source. The reader evicts only
the failing tenant's cache entry.

If a target configuration fails after the source account has been retired, the
portal remains neutral; it does not restore branding using stale identity.
During a development endpoint outage, Account and Sign out remain available.
Restore the endpoint to recover reads. Turning off the opt-in and restarting
can recover default presentation only when browser cookie ordering is
unambiguous; a restart does not resolve an ambiguous in-flight auth write.

## Published logos

Membership summaries may include a same-origin logo URL from the platform
`published_tenant_logos` index. Auth needs collection-scoped `find` on this
index only: it does not need write access, asset bytes, or tenant appearance
databases. Missing references omit the logo; malformed or unavailable index
reads fail the membership list rather than returning a partial list.

The gateway serves only published asset digests. Successful asset responses
are immutable for one year. Removing the final published reference prevents
new origin reads but cannot retract public bytes already cached by clients.
See the [Auth service](../apps/auth-service/README.md) and
[gateway notes](../apps/api-gateway/README.md).

If the appearance verifier stalls during publication, that is not evidence
that the appearance was rejected. Terminate the publish process, reconcile the
persisted appearance and its published-logo references, and only then decide
whether a retry is needed. Do not retry against unreconciled persisted state.

## Authentication boundary

The auth write fence orders sign-in and sign-out within one document. It does
not prove remote refresh-family revocation, and it does not guarantee safe
cookie ordering across tabs or reloads. A received response settles the
browser write ordering, not whether upstream revocation succeeded. A
headerless interrupted request can remain ambiguous; do not retry or restart
into another auth write unless non-dispatch is established. See
[account authentication](account-auth.md#logout-and-revoke).
