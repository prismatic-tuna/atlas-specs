# Data Model: api-gateway flags and tenant config routes

**Feature**: `265-gateway-flags-config-routes` | **Date**: 2026-12-14

The gateway stores no durable data. The entities below are request inputs, the
short-lived caches, and the response bodies.

## Request context (from the existing security pipeline)

| Field              | Type     | Rule                                                                                                                           |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `sessionId`        | string   | Comes from the session cookie. Missing or invalid → 401.                                                                       |
| `sessionVersion`   | integer  | Re-read before serving a cached flags hit and before a config 304.                                                             |
| `sessionExpiresAt` | epoch ms | Upper bound for every cache TTL.                                                                                               |
| `tenantId`         | string   | Taken from `X-Tenant-ID`. Must match `^[a-z0-9-]{1,48}$`, and the session must be authorised for that tenant. Otherwise → 403. |
| `deviceProof`      | opaque   | Valid and unused. Duplicate → denied. A full flags bucket → 503 retryable.                                                     |

Applies to `/api/flags` and `/api/tenant/config` only (R-265-1).

## FlagsToken (in-process only)

| Field       | Type                                                | Rule                                                                                        |
| ----------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| key         | `(sessionId, sessionVersion, tenantId)`             |                                                                                             |
| `token`     | string (JWT, audience `atlas-feature-flag-service`) | Obtained only from `ExchangeFlagsToken`. Never logged, persisted or returned to the client. |
| `expiresAt` | epoch ms                                            | `min(jwt exp, sessionExpiresAt) − skew`.                                                    |

It is held in a dedicated bounded LRU with its own capacity. The entry is
evicted when it expires or when the LRU needs room. Nothing in the flags path
changes the browser session.

## FlagCacheEntry (Redis)

| Field            | Type                                      | Rule                                                              |
| ---------------- | ----------------------------------------- | ----------------------------------------------------------------- |
| key              | `flags:v1:<sha256(sessionId)>:<tenantId>` |                                                                   |
| `flags`          | `Record<string, FlagValue>`               | Only from an `Evaluate` with status `OK`.                         |
| `cacheRevision`  | string                                    | Internal only. Never put in any HTTP response or header.          |
| `sessionVersion` | integer                                   | Must equal the current value for the entry to be served.          |
| `expiresAt`      | epoch ms                                  | TTL = `min(15 s, token exp, session expiry)`. Not written if ≤ 0. |

**Lifecycle**

```
absent ──Evaluate OK──▶ stored ──TTL──▶ absent
stored ──GetRevision OK + same revision + same sessionVersion──▶ served (stays stored)
stored ──revision differs / sessionVersion differs──▶ deleted ──▶ Evaluate
stored ──probe denied──▶ deleted ──▶ 401/403
stored ──probe timeout/error/unknown──▶ deleted ──▶ 503 flags_unavailable
```

## FlagValue / FlagsResponse (R-265-3)

| Field                    | Type                        | Rule                                             |
| ------------------------ | --------------------------- | ------------------------------------------------ |
| `FlagValue.enabled`      | boolean                     | Required.                                        |
| `FlagValue.variant`      | string                      | Optional. Left out when the flag has no variant. |
| `FlagsResponse.flags`    | `Record<string, FlagValue>` |                                                  |
| `FlagsResponse.degraded` | boolean                     | `true` only for `EVALUATION_UNAVAILABLE`.        |

No other keys are allowed (`additionalProperties: false`). The response header
is `Cache-Control: private, no-store`.

## TenantConfigReply (from `GetConfig`, input to projection)

Validation, in order. Any failure → 503 `tenant_config_unavailable`.

1. `schemaVersion === 1`
2. `tenantId === request tenantId`
3. `label.length ≤ 4096`
4. `validateAppearance(branding)` passes (`@atlas/pure-utils/branding`)
5. The projected body gzipped is ≤ 4096 bytes

## TenantConfig (projected body, R-265-7)

| Field           | Type            | Notes                                                                                             |
| --------------- | --------------- | ------------------------------------------------------------------------------------------------- |
| `schemaVersion` | `1`             |                                                                                                   |
| `tenantId`      | string          |                                                                                                   |
| `label`         | string          | ≤ 4096 chars                                                                                      |
| `locale`        | string          |                                                                                                   |
| `currency`      | string          |                                                                                                   |
| `timeZone`      | string?         | Left out when absent.                                                                             |
| `branding`      | Appearance      | Validated.                                                                                        |
| `logo`          | `{ url, alt }`? | `url` = `/api/tenant/assets/<64 hex>.<png\|webp\|svg>`. Left out when there is no published logo. |

Keys are written in a fixed order. The strong `ETag` is
`"<base64url sha256(body)>"`. The response header is
`Cache-Control: private, no-cache`.

## AssetId / Asset (R-265-9)

| Field       | Type   | Rule                                                                                           |
| ----------- | ------ | ---------------------------------------------------------------------------------------------- |
| `assetId`   | string | `^[0-9a-f]{64}\.(png\|webp\|svg)$`. Anything else → 404.                                       |
| `mediaType` | enum   | Comes from the extension: `image/png`, `image/webp`, `image/svg+xml`. Must agree with the RPC. |
| `bytes`     | Buffer | 1 B to 262 144 B, and `sha256(bytes)` must equal the id hash. Otherwise → 503.                 |
