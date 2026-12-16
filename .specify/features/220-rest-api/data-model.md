# Data Model: Public REST API

Phase 1 output for [plan.md](./plan.md). Interface signatures live in
[contracts/](./contracts/); this file describes entities, fields, validation
rules and state transitions. Times are epoch milliseconds from the injected
clock.

## Constants

| Name                                            | Value                | Source        |
| ----------------------------------------------- | -------------------- | ------------- |
| `IDLE_TIMEOUT_MS`                               | 1 800 000 (30 min)   | R-220-4       |
| `ABSOLUTE_TIMEOUT_MS`                           | 604 800 000 (7 days) | R-220-4       |
| `ACTIVITY_WRITE_INTERVAL_MS`                    | 60 000               | R-220-4       |
| `TOKEN_MIN_REMAINING_MS`                        | 30 000               | research R-4  |
| `LOCK_TTL_MS` / `LOCK_WAIT_MS` / `LOCK_POLL_MS` | 5 000 / 3 000 / 25   | research R-4  |
| `REVOCATION_RETRY_MS`                           | 15 000               | R-220-7       |
| `REVOCATION_QUEUE_CAPACITY`                     | 128                  | research R-11 |

## AccountSession

Stored as the `data` of a gateway `SessionRecord` (id = cookie value). Never
returned whole; never logged.

| Field              | Type                                 | Rule                                                                                                              |
| ------------------ | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `userId`           | string                               | non-empty; from login result                                                                                      |
| `jkt`              | string                               | base64url SHA-256 thumbprint (43 chars) from the pipeline at login; every later request must match (research R-7) |
| `user`             | `User`                               | snapshot from login                                                                                               |
| `memberships`      | `Membership[]`                       | snapshot from login, ≤ 100 entries; used only by `GET /api/auth/session`                                          |
| `defaultTenantId`  | string \| null                       | one of `memberships[].tenantId`, or `null` when `memberships` is empty                                            |
| `createdAt`        | epoch ms                             | set at login; immutable                                                                                           |
| `lastActivityAt`   | epoch ms                             | set at login; advanced only by `GET /api/me`, only when `now - lastActivityAt ≥ ACTIVITY_WRITE_INTERVAL_MS`       |
| `refreshToken`     | string                               | opaque; replaced on every rotation; never leaves the gateway except to AuthService                                |
| `refreshExpiresAt` | epoch ms                             | from AuthService; rotation does not extend it beyond the family's expiry                                          |
| `accessTokens`     | `Record<TokenScopeKey, CachedToken>` | cache; key format `"<audience>:<kind>:<tenantId or ->"`                                                           |

**Derived**: `expiresAt = min(lastActivityAt + IDLE_TIMEOUT_MS, createdAt +
ABSOLUTE_TIMEOUT_MS, refreshExpiresAt)`. A session with `now ≥ expiresAt` is
expired. Every store write sets `ttlMs = expiresAt - now`.

## CachedToken

| Field       | Type     | Rule                                                         |
| ----------- | -------- | ------------------------------------------------------------ |
| `token`     | string   | opaque access token                                          |
| `expiresAt` | epoch ms | usable only while `expiresAt - now ≥ TOKEN_MIN_REMAINING_MS` |

## TokenScope

| Field      | Type                 | Rule                                        |
| ---------- | -------------------- | ------------------------------------------- |
| `audience` | `'auth-service'`     | only audience used by these routes          |
| `kind`     | `'user' \| 'tenant'` | `user` from refresh; `tenant` from exchange |
| `tenantId` | string \| undefined  | required iff `kind = 'tenant'`              |

## User

| Field         | Type   | Rule         |
| ------------- | ------ | ------------ |
| `id`          | string | non-empty    |
| `email`       | string | email format |
| `displayName` | string | may be empty |

## Membership

| Field      | Type   | Rule                            |
| ---------- | ------ | ------------------------------- |
| `tenantId` | string | non-empty; unique within a list |
| `label`    | string | display label                   |

## Account

Returned by `GET /api/me` together with live memberships and `tenantId`.

| Field         | Type     | Rule                                                                    |
| ------------- | -------- | ----------------------------------------------------------------------- |
| `user`        | `User`   | `user.id` must equal `AccountSession.userId`, else 502 `upstream_error` |
| `roles`       | string[] | for the selected tenant                                                 |
| `permissions` | string[] | for the selected tenant                                                 |

## LoginRequest (decrypted body)

| Field      | Type   | Rule         |
| ---------- | ------ | ------------ |
| `email`    | string | 1–254 chars  |
| `password` | string | 1–1024 chars |

No other properties allowed (`additionalProperties: false`). Invalid → 400
`invalid_request`.

## TenantSelector

| Field                | Type   | Rule                                                                                                                                              |
| -------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `X-Tenant-ID` header | string | exactly one value, 1–128 chars of `[A-Za-z0-9_-]`; missing or malformed → 403 `tenant_required`; not in live memberships → 403 `tenant_forbidden` |

## RevocationEntry

| Field          | Type        | Rule                                                      |
| -------------- | ----------- | --------------------------------------------------------- |
| `refreshToken` | string      | dedup key                                                 |
| `deadline`     | epoch ms    | = `refreshExpiresAt`; entry dropped when `now ≥ deadline` |
| `attempts`     | integer ≥ 0 | for logging only                                          |

Queue holds at most `REVOCATION_QUEUE_CAPACITY` entries; when full, new
entries are dropped with a redacted warning.

## Session state transitions

```text
(none) --login ok--> Active(v1)             [cookie set; old session (if any) deleted + revoked]
Active --GET /api/auth/session--> Active    [no write]
Active --GET /api/me, activity ≥ 60 s old--> Active(v+1, lastActivityAt = now)
Active --GET /api/me, activity < 60 s old--> Active [no write]
Active --token refresh/exchange under lock--> Active(v+1, tokens rotated)
Active --refresh rejected (unauthenticated/permission_denied)--> (deleted) → 401
Active --refresh ambiguous (unavailable/deadline/internal/unknown)--> (deleted) → 503/504/502
Active --now ≥ expiresAt (on any read)--> (deleted) → 401
Active --request jkt ≠ session jkt--> Active [unchanged] → 401
Active --logout--> (deleted) → revoke upstream (queued on failure) → 204
```
