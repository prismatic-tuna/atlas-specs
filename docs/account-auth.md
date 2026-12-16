# Phase 1 account and authentication

This describes the implementation at main commit `b2f0550a604498db742a847dfa08fd97598e9f2d`, not a production deployment. The [wire contract](../apps/api-gateway/docs/secure-transport.md) defines the precise envelope and proof formats; the [request guide](../packages/utils/pure-utils/docs/request.md) describes the client middleware.

## Architecture

```mermaid
flowchart LR
  B[Portal browser] -->|same public origin: REST and secure transport| G[API gateway]
  G -->|gRPC h2c on loopback in Development| A[AuthService]
  B --> I[IndexedDB: non-extractable device private key]
  B --> P[Session and local storage: active tenant preference]
  G --> S[Memory or Redis sessions and replay state]
  G --> E[Gateway RSA encryption private key provider]
  A --> U[In-memory users, memberships, devices and refresh tokens]
  A --> K[AuthService RSA signing private key provider]
```

The gateway requires mTLS credentials except for literal loopback outside production, but AuthService currently refuses to start outside Development and has no production mTLS listener. HTTPS remains mandatory outside loopback development; the portal and API must share one public origin. The Vite development proxy forwards `/api` to the gateway. Sources: [gateway client](../apps/api-gateway/src/clients/auth.ts), [service startup](../apps/auth-service/src/auth-service/Program.cs), [portal proxy](../apps/admin-portal/vite.config.ts).

## Registration and login

There is no public gateway registration endpoint or portal registration flow. AuthService implements a development `Register` RPC, but it creates no memberships; the local stack instead optionally seeds `demo@example.test` using `DevSeed__Password`. See [service startup](../apps/auth-service/src/auth-service/Program.cs) and [RPC implementation](../apps/auth-service/src/auth-service/AuthServiceImpl.cs).

Login, active `GET /api/auth/session`, and `GET /api/me` include membership summaries. The gateway reads `ListMyMemberships` anew on each request, using a dedicated user-only token with the sole `auth-service` audience. It never logs the list, and no client selector can change its contents. Revoked memberships and inactive tenants drop out on the next read. The optional registry label defaults to the tenant id. Summaries may include a same-origin `logoUrl` from the platform published-logo index; Auth requires collection-scoped `find` access to that index only. An empty list is valid on login and active session restore. `/api/me` still requires an admitted selected tenant. An unavailable Auth read returns 503 with no membership list. See [Auth service notes](../apps/auth-service/README.md).

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Gateway
  participant A as AuthService
  B->>G: GET /api/crypto/keys
  G-->>B: Current public encryption JWK
  B->>B: Encrypt credentials and sign DPoP with device key
  B->>G: POST /api/auth/login, envelope, DPoP, Origin and X-Atlas-Request
  G->>G: Verify proof and decrypt envelope
  G->>A: Login credentials, device.publicJwk and original proof
  A->>A: Verify password and proof, bind device and issue refresh token
  A-->>G: User, memberships and refresh token
  G->>G: Create device-bound server session
  G->>A: Exchange for a user-only token and list admitted memberships
  G-->>B: User, membership summaries and Set-Cookie atlas_sid
```

The public JWK is carried in the signed DPoP header, not the encrypted credentials. The gateway forwards it and the original proof to AuthService. Login sets a random opaque `atlas_sid` cookie with `HttpOnly`, `Secure`, `SameSite=Lax` and `Path=/`; tokens stay on the gateway. Sources: [portal client](../apps/admin-portal/src/api/client.ts), [routes](../apps/api-gateway/src/auth/routes.ts), [device verification](../apps/auth-service/src/auth-service/Devices.cs).

## Authenticated request and refresh

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Gateway
  participant A as AuthService
  B->>G: GET /api/me, cookie, X-Tenant-ID, fresh DPoP
  G->>G: Resolve session and verify proof
  G->>A: ListMyMemberships with user-only JWT
  G->>G: Check X-Tenant-ID against the current list
  opt No unexpired cached tenant token
    G->>A: ExchangeToken with refresh token, tenant and device thumbprint
    A-->>G: Tenant-scoped access JWT
    G->>G: Verify JWT against AuthService JWKS
  end
  G->>A: GetPermissions and GetMe with bearer JWT
  A-->>G: Account and permissions
  G-->>B: Account, membership summaries and tenant roles over HTTPS
```

Every request gets a fresh DPoP proof. Body-bearing secure requests use a fresh AES-256-GCM key wrapped with the gateway's RSA-OAEP-256 public key; the gateway decrypts and validates the envelope. Current account reads and logout have no body, and responses are protected by HTTPS, not application-layer encryption. See [secure transport](../apps/api-gateway/docs/secure-transport.md) and [routes](../apps/api-gateway/src/auth/routes.ts).

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Gateway
  participant A as AuthService
  B->>G: GET /api/me with fresh proof
  alt Session expired by idle, absolute or refresh deadline
    G-->>B: 401 unauthenticated
  else A token exchange is needed and refresh threshold reached
    G->>A: Refresh current refresh token
    A-->>G: Rotated refresh token, original absolute expiry
    G->>A: ExchangeToken for tenant JWT
    A-->>G: Access JWT
    G-->>B: Account response
  end
```

The gateway schedules refresh ten minutes after creation or rotation, but checks that threshold only when a new access-token exchange is needed; a cached valid access token bypasses it. Each exchange attempt takes the same per-session lock as refresh and re-reads the current token under that lock, so a concurrent rotation doesn't send the previous token to AuthService. If the locked read finds no usable session record, the gateway rejects the exchange locally. AuthService detects revocation that isn't yet reflected in the gateway store. An unauthenticated exchange triggers one serialized refresh and retry. Refresh preserves the seven-day absolute refresh expiry; reuse revokes the token family. The session expires at the earliest of 30 minutes idle, seven days absolute, or refresh expiry. Only successful `/api/me` extends idle time, with writes coalesced to once per minute; session polling does not. An authenticated `/api/auth/session` response includes an independent random `version`; the portal compares it on each poll and focus check and clears the previous account when it changes. A failed device-key initialization is retried on the next request. A resolve-time route guard redirects to sign-in if the session expires during lazy navigation. Access JWTs last ten minutes. Sources: [session store](../apps/api-gateway/src/auth/sessions.ts), [token handler](../apps/api-gateway/src/auth/tokens.ts), [refresh store](../apps/auth-service/src/auth-service/RefreshTokens.cs), [signing](../apps/auth-service/src/auth-service/SigningKeys.cs).

## Tenant switch

```mermaid
sequenceDiagram
  participant B as Portal
  participant G as Gateway
  participant A as AuthService
  B->>B: Validate selection, abort old tenant work, load routes
  B->>G: GET /api/me with X-Tenant-ID and fresh DPoP
  G->>A: Read admitted memberships for the verified user
  G->>A: Exchange or use cached tenant-scoped JWT and read account
  A-->>G: Memberships and permissions
  G-->>B: Verified tenant account or 403
```

Only `/api/me` sends `X-Tenant-ID` in this client. The portal saves an active-tenant preference, not an authorization grant; the gateway and AuthService check membership. Route loading commits the selected tenant before the account read completes, so the verified account is withheld until the read succeeds. See [tenant store](../apps/admin-portal/src/stores/tenant.ts), [session store](../apps/admin-portal/src/stores/session.ts), and [gateway routes](../apps/api-gateway/src/auth/routes.ts).

## Logout and revoke

The portal serializes authentication writes within one document. Sign-in and
sign-out wait for each dispatched Fetch attempt to settle; an unresolved
dispatched attempt remains ambiguous and blocks subsequent authentication
writes rather than timing out into a retry. A retry is offered only after
non-dispatch is known. Local sign-out retires account and tenant UI immediately,
but a received HTTP response only settles browser ordering: it does not prove
that the remote refresh family was revoked. This fence does not guarantee safe
cookie ordering across tabs or reloads.

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Gateway
  participant A as AuthService
  B->>G: POST /api/auth/logout, cookie, fresh DPoP, CSRF headers, no body
  G->>G: Verify proof, clear cookie and delete session from configured store
  G->>A: Logout refresh token
  A->>A: Revoke refresh family
  A-->>G: Result
  G-->>B: 204 or upstream error after local sign-out
```

With no active session logout still clears the cookie. After the CSRF gate, a rejected logout proof also clears the cookie, attempts session deletion and revocation, and returns 401. The gateway calls AuthService after it confirms deletion or absence. Unconfirmed store deletes are retried conditionally before the revocation handoff; failed upstream revocations also retry every 15 seconds while the token remains valid. Each gateway process has a 128-entry retry queue. A process restart loses its pending work, even when Redis is configured. See [routes](../apps/api-gateway/src/auth/routes.ts) and [revocations](../apps/api-gateway/src/auth/revocations.ts).

## Key discovery and rotation

```mermaid
sequenceDiagram
  participant B as Secure client
  participant G as Gateway
  B->>G: GET /api/crypto/keys
  G-->>B: Current RSA JWK, then previous during overlap
  B->>G: Encrypted login and fresh proof
  alt Key no longer accepted
    G-->>B: 409 unknown_kid
    B->>G: Refetch keys without cached response
    G-->>B: Current JWK
    B->>G: Retry once with new envelope and proof
  end
```

Gateway encryption keys rotate every 90 days with a 24-hour previous-key overlap. Discovery is public and cacheable for at most five minutes, shortened at rotation boundaries. An overdue unchanged PEM fails closed with `keys_unavailable`. AuthService signing keys are separate: its JWKS may publish a previous signing key for at most ten minutes. Development providers can generate random RSA-3072 keys at startup; optional PEM paths persist keys across restarts. The [key generation script](../scripts/gen-dev-keys.sh) generates local keys; never commit key material. There is no KMS or HSM. Sources: [gateway keyring](../apps/api-gateway/src/crypto/keyring.ts), [provider](../apps/api-gateway/src/crypto/provider.ts), [signing keys](../apps/auth-service/src/auth-service/SigningKeys.cs), [secure client](../packages/utils/pure-utils/src/request/secure.ts).

## Security model

- The browser stores the opaque HttpOnly cookie and a non-extractable P-256 private device key in IndexedDB. Session and local storage contain only the active-tenant preference from this flow; the latter seeds new tabs. Tokens and credentials are not stored there. Device binding does not defend against scripts executing in the live page; CSP and XSS defenses remain necessary. [Client](../packages/utils/pure-utils/src/request/secure.ts), [tenant store](../apps/admin-portal/src/stores/tenant.ts).
- The DPoP proof binds method, public origin plus path, time and unique `jti`; body requests also bind the exact body hash. The gateway permits 30 seconds of clock skew and rejects replay in a 60-second window held in the configured session store. Redis shares that window across replicas. Envelope timestamp and nonce must match the proof. [Proof](../apps/api-gateway/src/crypto/proof.ts), [envelope](../apps/api-gateway/src/crypto/envelope.ts).
- Login and logout require `X-Atlas-Request: 1` and an exact allowlisted `Origin`. AuthService uses Argon2id with 19 MiB, two iterations, parallelism one, a 16-byte random salt and 32-byte digest. Five failed credentials lock an email or transport-peer IP for five minutes; a shared Development gateway means its clients share the peer IP counter. [Routes](../apps/api-gateway/src/auth/routes.ts), [passwords](../apps/auth-service/src/auth-service/Passwords.cs), [login](../apps/auth-service/src/auth-service/AuthServiceImpl.cs).
- Gateway sessions and replay state use memory by default outside production. Set `ATLAS_SESSION_STORE=redis` and `REDIS_URL` to share them across replicas; production requires an explicit provider. Redis uses the `ATLAS_SESSION_KEY_PREFIX` namespace (default `atlas:sess:`) and requires TLS outside loopback. Access-token and permission caches and the revocation retry queue remain process-local. This does not change where AuthService stores its accounts, refresh families or devices. Gateway JWT verification checks issuer, audience, tenant, user and device binding. [Stores](../apps/auth-service/src/auth-service/Stores.cs), [sessions](../apps/api-gateway/src/auth/sessions.ts), [tokens](../apps/api-gateway/src/auth/tokens.ts).
- AuthService defaults to Memory and can use Mongo for durable accounts, devices, proof reservations and refresh families in Development. The startup version and expiry checks protect shared-store rollout; see the [data layer guide](data-layer.md#auth-maintenance-rollout) for the migration order and the limits of local failover verification. Signing keys and login throttles remain separate from the data provider. The gateway session store is unchanged.

## Configuration and local run

With `DevSeed__Password` set and the Development Memory provider, AuthService seeds two in-memory registry fixtures without labels so `npm run dev:account` still works. Mongo never seeds registry rows; provision those separately before exercising the demo memberships.

Follow the [root account-stack runbook](../README.md#run-the-account-stack-locally), including the optional smoke test. Configuration below is read by the implementation; paths are local PEM files, not key contents.

| Variable                                                                                 | Default and purpose                                                                                                                                    |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PORT`                                                                                   | `3000`; gateway listen port.                                                                                                                           |
| `NODE_ENV`                                                                               | Unset is Development for gateway key generation and permits loopback h2c; `production` requires explicit origins and mTLS.                             |
| `AUTH_ALLOWED_ORIGINS`                                                                   | `http://localhost:5173` outside production; comma-separated exact origins, required in production.                                                     |
| `AUTH_GRPC_ADDRESS`                                                                      | `127.0.0.1:5001`.                                                                                                                                      |
| `AUTH_TLS_CA`, `AUTH_TLS_CERT`, `AUTH_TLS_KEY`                                           | Unset; all three PEM paths required except literal loopback outside production.                                                                        |
| `ATLAS_ENCRYPTION_KEY`, `ATLAS_ENCRYPTION_ACTIVATED_AT`, `ATLAS_ENCRYPTION_PREVIOUS_KEY` | Unset; Development generates a random key when all are absent. PEM configuration requires current path and activation time; previous path is optional. |
| `ASPNETCORE_ENVIRONMENT`                                                                 | Must select `Development` for AuthService startup.                                                                                                     |
| `DevSeed__Password`                                                                      | Unset: no seeded account; otherwise 12–1024 characters.                                                                                                |
| `Signing__CurrentPemPath`                                                                | Unset: random signing key at startup.                                                                                                                  |
| `Signing__PreviousPemPath`, `Signing__PreviousUntil`                                     | Unset; configure together for signing-key overlap.                                                                                                     |

Sources: [gateway startup](../apps/api-gateway/src/main.ts), [gateway TLS client](../apps/api-gateway/src/clients/auth.ts), [gateway provider](../apps/api-gateway/src/crypto/provider.ts), [service startup](../apps/auth-service/src/auth-service/Program.cs), [signing configuration](../apps/auth-service/src/auth-service/SigningKeys.cs).

## Membership rollout runbook

1. Deploy the Auth version with `MintMembershipToken` ([atlas-monorepo#276](https://github.com/ltuan246/atlas-monorepo/pull/276)) to **every** instance the gateway can reach. The gateway uses only that dedicated mint RPC; an older instance rejects it before accessing the refresh family. It never falls back to the legacy `ExchangeToken` selector. Verify versions before cutting over to avoid failed account reads during a mixed rollout.
2. Verify demo or real tenant registry rows are admitted, then deploy the gateway. Check login, session restore without `X-Tenant-ID` (`Cache-Control: no-store`), and `/api/me`; the list should match across successful calls. Treat a 503 as a dependency failure, not an empty list.
3. If rolling back Auth, roll back the gateway first. This Development Auth wiring does not support admission based on historical plan compatibility; do not use it to list those tenants.

`MintMembershipToken` uses the original Auth v1 `ExchangeTokenResponse` descriptor. This passes Buf `FILE` against `77e1645` (the merge parent of #272). A comparison against the transient #272 descriptor reports the inverse response-type change: one RPC cannot declare both response types. `MintMembershipTokenResponse` remains defined, and both messages use the same field numbers and wire types, so clients generated during that interval can still decode the response. Buf `FILE` policy is unchanged.

## Failure modes

| Status | Error                   | Cause and action                                                                                                 |
| ------ | ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 400    | `invalid_request`       | Invalid envelope, body or schema; correct the request and generate a fresh proof.                                |
| 401    | `unauthenticated`       | Missing or expired session, invalid credentials or device proof; sign in again and check device state.           |
| 403    | `forbidden`             | Origin or CSRF check failed, or tenant membership is absent; use the allowed origin and an authorized tenant.    |
| 409    | `unknown_kid`           | Encryption key rotated; the secure client refetches and retries once. If it still fails, inspect key deployment. |
| 429    | `try_again_later`       | Login throttle or crypto capacity reached; stop retries, allow the lockout to expire, and check capacity.        |
| 502    | `invalid_auth_response` | AuthService returned an invalid token or login response; inspect service and signing configuration.              |
| 502    | `auth_failed`           | Other upstream failure; inspect gateway and AuthService.                                                         |
| 503    | `auth_unavailable`      | AuthService unavailable or gateway bulkhead/circuit open; restore connectivity and capacity.                     |
| 503    | `keys_unavailable`      | Encryption keys unavailable or overdue; repair key configuration and rotation.                                   |
| 504    | `auth_timeout`          | AuthService deadline exceeded; inspect service latency and connectivity.                                         |

Gateway error mapping is in [routes](../apps/api-gateway/src/auth/routes.ts); discovery has its own [503 response](../apps/api-gateway/src/server.ts). Framework-level malformed requests can also return other 4xx statuses with `invalid_request`.

## Known limits

- A cookie replaced between login and the first session probe is adopted as the baseline; later changes are detected. If confirmation fails, the portal can show a signed-in shell without account data or an expiry deadline until a later probe succeeds; account reads and tenant selection remain gated.
- The portal auth write fence applies within one document only. It does not establish remote revocation or safe cross-tab/reload cookie ordering; see [tenant configuration and presentation](tenant-config.md#authentication-boundary).
- Production AuthService mTLS, persistent stores and KMS are planned, not implemented. Secure transport differs from the earlier v11 envelope: AES-GCM's tag replaces a separate digest; the [wire contract](../apps/api-gateway/docs/secure-transport.md) is authoritative. Tenant configuration and presentation are default-off and local-development opt-in only; see [tenant configuration](tenant-config.md).
- The GraphQL endpoint exposes health only, not the planned account facade or D97 hardening. Tenant config, public logos and flag evaluation are separate from the account membership list. See [gateway routes](../apps/api-gateway/src/auth/routes.ts), [service stores](../apps/auth-service/src/auth-service/Stores.cs), and [gateway server](../apps/api-gateway/src/server.ts).

## Decisions

These records describe design intent; the implementation and known limits above take precedence.

| Decision | Summary                                                                                                   |
| -------- | --------------------------------------------------------------------------------------------------------- |
| D82      | A tenant selector is not authority; the server verifies membership.                                       |
| D83      | Abort stale tenant work and isolate and evict any tenant data cache.                                      |
| D84      | Evaluate flags in the BFF; permissions remain server-enforced.                                            |
| D85      | Flag precedence runs from kill switch through user, tenant, plan and default.                             |
| D86      | Flag changes require rights and audit.                                                                    |
| D87      | Tenant configuration is data, with static tenant code and a default module.                               |
| D88      | Tenant branding uses allowlisted tokens, locale and direction.                                            |
| D89      | Tenant switching follows the specified ordered transition.                                                |
| D90      | Resolve Flagsmith multi-tenant identity in the BFF.                                                       |
| D91      | Backend guidance uses a database per tenant and a shared platform database.                               |
| D92      | The portal consumes BFF flags through an app-side adapter.                                                |
| D93      | Place the Fastify and GraphQL Yoga BFF in the monorepo; D112 amends service and proto placement.          |
| D94      | Keep refresh tokens server-side and exchange them for tenant-scoped JWTs behind an opaque cookie.         |
| D95      | Verify JWTs locally using JWKS and cache permissions briefly.                                             |
| D96      | Services derive identity from verified tokens and use mTLS for service trust.                             |
| D97      | Harden GraphQL with persisted operations, limits and tenant-aware isolation.                              |
| D98      | The portal receives verified account and flag context, not JWT claims.                                    |
| D99      | Use the session cookie, origin checks and per-tab tenant selection.                                       |
| D100     | Apply gateway resilience and compatible versioned contracts.                                              |
| D112     | Place AuthService and root proto contracts in this monorepo.                                              |
| D113     | Define AuthService RPC and gateway contracts.                                                             |
| D114     | Use .NET 10 and in-memory stores for Phase 1.                                                             |
| D115     | Use Argon2id and protect login against guessing.                                                          |
| D116     | Use RS256 access JWTs and rotating refresh tokens.                                                        |
| D117     | Use the gateway cookie and CSRF protections.                                                              |
| D118     | Permit h2c only on development loopback; use mTLS elsewhere.                                              |
| D119     | Implement the portal account module.                                                                      |
| D120     | Include hybrid encryption and device binding in Phase 1.                                                  |
| D121     | Bind a non-extractable device key and DPoP proof to the session and JWT.                                  |
| D122     | Use a per-request hybrid encryption envelope bound to the proof.                                          |
| D123     | Separate gateway encryption and AuthService signing keys; Phase 1 uses development keys behind providers. |
| D124     | Verify session, proof and tenant before decryption and validation.                                        |
| D125     | Ship secure request middleware as its own size-capped subpath.                                            |
