# Auth service

See the [Phase 1 account and authentication guide](../../docs/account-auth.md) for the end-to-end flow.

This .NET 10 service implements `atlas.auth.v1.AuthService` and `/healthz` on loopback port 5001 over plaintext HTTP/2. Phase 1 is Development-only: the service refuses to start in other environments because production mTLS is not configured.

Run `scripts/dotnet-install.sh` from the repository root and add `~/.dotnet` to `PATH`. Set `DevSeed__Password` to a locally generated password (at least 12 characters), then run `npx nx dev auth-service`. The seed is `demo@example.test` with memberships in `atlas-demo` (default, admin) and `atlas-sandbox` (member). Without a configured seed password there is no seeded account. Development `Register` creates accounts without memberships.

The dev target loads the root `.env` through the repository's [dev environment script](../../scripts/dev-env.sh). Memory is the default and loses data on restart. For persistent Development storage, set `ATLAS_DATA__PROVIDER=Mongo`, `MONGODB_URI` to an initialized replica set, and optionally `ATLAS_DATA__PLATFORM_DATABASE`. Follow the [data layer guide](../../docs/data-layer.md#auth-maintenance-rollout) for TLS, the stored version check, migration order and failover validation limits. Mongo does not enable production hosting.

Keep Mongo-backed AuthService local-only until the live worker fencing and logout durability fixes have merged and the live multi-node failover check (ATLAS-198) is complete.

## Gateway contract

Five failed credential attempts trigger a five-minute lockout for the account or IP. The table holds at most 10,000 counters; when it fills, new failures evict the oldest counter rather than blocking unrelated logins.

- `Login` requires the public P-256 `device_jwk` and matching ES256 `device_proof` for `POST /api/auth/login`; it checks the proof's signature, key, freshness and replay. The gateway must verify the full external URI and body binding. IP lockout uses the transport peer, so clients behind the same Development gateway share its IP counter; the unauthenticated `Client.ip` field does not affect throttling.
- `ExchangeToken` requires the same device thumbprint (`device_jkt`) and emits `cnf.jkt`. It checks membership without rotating the refresh token and returns an access token only after confirming the family update. Refresh rotates the token with the original seven-day absolute expiry. A request that claims the family with a used token records revocation. An `Unavailable` response during contention does not establish whether revocation was recorded. Serialize refresh and exchange per session and read the current token under the same guard.
- `GetMe`, `GetPermissions`, `ListDevices` and `RevokeDevice` take the access JWT in `authorization: Bearer <token>` gRPC metadata and require the sole audience `auth-service`. `ExchangeToken` mints only `auth-service` or `atlas-feature-flag-service`; a flag-service token cannot call Auth account RPCs. Revocation blocks new exchanges and logins for the device; cached access tokens expire within ten minutes.
- `ListMyMemberships` accepts only a short-lived (at most 60 seconds), user-only `auth-service` token from `MintMembershipToken`. The mint verifies the active refresh family and bound device without modifying the family. Tenant-scoped RPCs reject this token, and `ExchangeToken` rejects the legacy `for_memberships: true` selector before reading or modifying the family. Older servers do not implement `MintMembershipToken`; callers must not fall back to `ExchangeToken`. The list RPC reads the authenticated user's current assignments and returns `{ tenantId, label }` only for admitted tenants. Ops maintains the optional registry label; when absent, the label is the tenant id. An empty list is valid. Unavailable membership or registry data fails the entire read; more than 100 stored assignments returns `RESOURCE_EXHAUSTED` instead of a partial list. In no-plan Development Memory, `DevSeed__Password` also creates registry fixture rows with no labels. The seed never writes tenant registry rows on Mongo.

Deploy the gateway and AuthService together for the audience cutover. The legacy `api-gateway` audience and the `Auth__AccountAudience` override are no longer supported. Restart discards access tokens. An existing Redis-backed session can exchange again only if its refresh family and device survive in AuthService's Mongo store and remain valid. With Memory on either side, users must sign in again.

Before stopping the gateway, quiesce account traffic while AuthService is still reachable so in-flight logout handoffs and retries can finish. The gateway's in-process retry queue is not durable and has no drain confirmation. If a logout handoff is unconfirmed, do not treat the absent gateway session as upstream revocation; the refresh family may still be active.

## Development signing keys

The service generates an RSA-3072 signing key at startup by default. To keep the same signing key across restarts, run `scripts/gen-dev-keys.sh` and set `Signing__CurrentPemPath` to the absolute path to `.keys/auth-signing.pem`. This is separate from the data provider: Mongo persists records, not signing keys or login throttles.

To rotate, restart with a new current key and set `Signing__PreviousPemPath` to the old key's PEM (a public PEM is sufficient) and `Signing__PreviousUntil` to the UTC retirement time, at most ten minutes after startup. JWKS publishes both public keys until retirement. Never commit private keys.

Membership summaries may include an optional, same-origin `logoUrl` from the platform `published_tenant_logos` index. Auth needs collection-scoped `find` on that index, not write access, asset bytes, or tenant appearance databases. Missing references omit the field; malformed or unavailable index reads fail the list rather than returning partial results.

Run `dotnet test` from `apps/auth-service` for the core and gRPC contract tests. Set `ATLAS_TEST_MONGODB_URI` to a disposable replica set to run the Mongo half of the persistence matrix; without it, those tests skip. Never point contract tests at a shared store.
