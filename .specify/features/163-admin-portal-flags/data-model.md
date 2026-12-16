# Data model: admin-portal flag reader

**Feature**: `163-admin-portal-flags` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

No server data is owned here. The entities are the consumed wire body, the
parsed snapshot, the owner a snapshot belongs to and the reader's in-memory
state. Public signatures are in [contracts/](contracts/).

## Entities

### Flags response body (consumed, owned by the gateway)

| Field      | Type    | Constraint                                                        |
| ---------- | ------- | ----------------------------------------------------------------- |
| `flags`    | object  | Required; plain object, not array or `null`; at most 256 own keys |
| `degraded` | boolean | Required                                                          |
| (other)    | —       | None allowed: the body has exactly these two keys                 |

### Flag key

| Field | Type   | Constraint                                                |
| ----- | ------ | --------------------------------------------------------- |
| `key` | string | 1–128 Unicode code points (O-3); not blank after `trim()` |

### FlagSnapshot (atlas-vue type, produced by `parseFlags`)

| Field     | Type    | Constraint                                                                                                        |
| --------- | ------- | ----------------------------------------------------------------------------------------------------------------- |
| `enabled` | boolean | Required                                                                                                          |
| `variant` | string? | Optional; if present a string, not blank after `trim()`, 1–128 code points; omitted from the snapshot when absent |
| (other)   | —       | None allowed in the wire value (`value` and any other field reject the body)                                      |

Rule: any violation rejects the **whole** body (D-163-2); the reader treats it
as an availability failure.

### Parsed response (`FlagsResponse`)

| Field      | Type                        | Notes                                         |
| ---------- | --------------------------- | --------------------------------------------- |
| `flags`    | `Map<string, FlagSnapshot>` | A `Map`, so keys such as `__proto__` are data |
| `degraded` | boolean                     | Copied                                        |

### FlagOwner

| Field        | Type              | Notes                                                                                                                    |
| ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `key`        | string            | JSON of `[sessionKey, sorted roles, sorted permissions]`; any change is a new owner                                      |
| `sessionKey` | string            | JSON of `[session version, session generation, tenantEpoch(), user id, tenant id]`; portal only, fences session rechecks |
| `tenantId`   | string            | Confirmed tenant: equals `currentTenantId`, `account.tenantId` and `descriptor.tenantId`, and is a session membership    |
| `expiresAt`  | number (epoch ms) | Session expiry; no snapshot is readable at or after it                                                                   |

Rule: no owner exists while the session is unauthenticated, busy, uncertain,
logging out, unconfirmed, in access error, or the tenant store is switching or
in error (`committedOwner` in `portal.ts`).

### Reader state (`createFlagsReader`, per mount)

| Field          | Type                                         | Notes                                                                                     |
| -------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `active`       | `FlagOwner?`                                 | Owner the state belongs to                                                                |
| `visible`      | `Map<string, FlagSnapshot>`                  | What `read` serves; empty after retire                                                    |
| `healthy`      | `{ flags, received }?`                       | Last non-degraded snapshot of `active`; `received` in monotonic ms                        |
| `pending`      | `AbortController?`                           | Latest in-flight read; only it may publish                                                |
| `degraded`     | boolean                                      | True after a degraded 200 or an availability failure; false after a healthy 200 or retire |
| `failures`     | 0–3                                          | Consecutive availability failures, capped at 3                                            |
| `nextAttempt`  | number (monotonic ms)                        | `failure time + failures × 20 000`; no read before it, focus included                     |
| `fallback`     | boolean                                      | Serving retained values after a failure                                                   |
| `denied`       | boolean                                      | A 401/403 was seen for `active`; no reads until confirmed                                 |
| `revalidation` | `symbol \| "waiting" \| "done" \| undefined` | The single recheck for this owner: running, waiting for a session check, or spent         |

### Retention classification

| Field      | Type                   | Notes                                                                                                                     |
| ---------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `eligible` | `ReadonlySet<string>?` | Keys allowed last-good retention, ≤ 60 s after `healthy.received` and ≤ `expiresAt`. **Empty in v1** (portal passes none) |

### Portal state (`portal.ts`, per session object)

| Field               | Type                                    | Notes                                                                                     |
| ------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------- |
| `degraded`          | `WeakMap<Session, ShallowRef<boolean>>` | Exposed read-only by `portalFlagsDegraded`; false on start and when the last reader stops |
| `activeReaders`     | `WeakMap<Session, stop>`                | One live reader per session; a new mount stops the old one                                |
| `unresolvedDenials` | `WeakMap<Session, ownerKey>`            | Unresolved denial latch; survives remount for the same owner key (O-2)                    |

## State transitions (reader)

| From     | Event                                                        | To                                                                                                                                        |
| -------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| any      | owner key changes, sign-out, session replaced, tenant switch | retire: abort `pending`, clear `visible`/`healthy`, `degraded` false; new key resets `failures`, `nextAttempt`, `denied` (unless latched) |
| any      | `expiresAt` reached                                          | retire                                                                                                                                    |
| reading  | 200, `degraded: false`                                       | `visible` = body, `healthy` set, `degraded` false, `failures` 0                                                                           |
| reading  | 200, `degraded: true`                                        | `visible` = body, `healthy` cleared, `degraded` true, `failures` 0                                                                        |
| reading  | network, timeout, non-200, malformed body                    | `failures`+1 (≤3), `nextAttempt` set, `degraded` true, `visible` = eligible keys of `healthy` within limits (none in v1)                  |
| reading  | 401/403                                                      | retire, `denied` true, latch set, one recheck                                                                                             |
| reading  | aborted (hidden before dispatch, superseded)                 | no change; no failure counted                                                                                                             |
| denied   | recheck `confirmed` for same owner                           | latch cleared, `denied` false, read resumes                                                                                               |
| denied   | recheck `denied` or spent                                    | stays denied until a new owner                                                                                                            |
| retained | 60 s after `healthy.received` or expiry                      | `visible` cleared                                                                                                                         |
