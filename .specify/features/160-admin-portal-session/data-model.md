# Data model: admin-portal app shell and session

**Feature**: `160-admin-portal-session` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

The portal stores no token and no tenant data. The "entities" are the wire shapes
the portal reads from the gateway, the in-memory session state in the Pinia store
`session`, the device key held in IndexedDB, and the values that cross tabs or the
router. Public behaviour is in [contracts/](contracts/).

## Wire shapes (owned by the gateway, consumed here)

### SessionSummary (`GET /api/auth/session`)

| Field           | Type               | Rule                                                                                                                 |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `authenticated` | `boolean`          | `false` → the local session is cleared                                                                               |
| `expiresAt`     | `string \| null`   | ISO date. Unparseable, `null` or not in the future → cleared                                                         |
| `version`       | `string`, optional | Required for a usable session. A change from the stored `SessionState.version` means a replacement session → cleared |
| `memberships`   | `Membership[]`     | May be empty                                                                                                         |

### LoginResponse (`POST /api/auth/login`)

| Field             | Type           | Rule                                                                                                                 |
| ----------------- | -------------- | -------------------------------------------------------------------------------------------------------------------- |
| `user.id`         | `string`       | Required. Missing → login fails. The account read must return the same id                                            |
| `defaultTenantId` | `string`       | A candidate tenant for the first `GET /api/me`                                                                       |
| `memberships`     | `Membership[]` | Sent by the gateway (spec Assumes) but not read by the portal: memberships come from the confirming `SessionSummary` |

### Membership

| Field      | Type                       | Rule                                 |
| ---------- | -------------------------- | ------------------------------------ |
| `tenantId` | `string`                   | Required                             |
| `label`    | `string`, optional         | Display only; fallback is `tenantId` |
| `logoUrl`  | `string \| null`, optional | Same-origin URL; display only        |

### Account (`GET /api/me`, a tenant call)

| Field                                       | Type           | Rule                                                       |
| ------------------------------------------- | -------------- | ---------------------------------------------------------- |
| `user.id`, `user.email`, `user.displayName` | `string`       | Verified identity shown in `AccountView`                   |
| `memberships`                               | `Membership[]` |                                                            |
| `tenantId`                                  | `string`       | The tenant the account was verified for                    |
| `roles`                                     | `string[]`     | Shown in `AccountView`; never used for enforcement         |
| `permissions`                               | `string[]`     | Shown in `AccountView` (GAP-9); never used for enforcement |

## Client state

### SessionState (Pinia store `session`, memory only)

Only the fields this feature owns are listed. Other fields serve tenant recovery and
flag reads and are out of scope.

| Field            | Type                                                                                                                      | Rule                                                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `authenticated`  | `boolean`                                                                                                                 | `true` only after a confirmed `SessionSummary`. Drives the guard                                                                               |
| `expired`        | `boolean`                                                                                                                 | Set by `clear(true)` (expiry or 401). Decides whether `next` is kept on sign-out                                                               |
| `expiresAt`      | `number \| undefined`                                                                                                     | Epoch ms from the last confirmed `SessionSummary.expiresAt`                                                                                    |
| `version`        | `string \| undefined`                                                                                                     | From `SessionSummary.version`                                                                                                                  |
| `generation`     | `number`                                                                                                                  | Starts at 0. Incremented by every `clear()` and every tenant selection. Async work captures it and discards its result if it changed (D-160-3) |
| `verified`       | `Account \| undefined`                                                                                                    | The last verified account. `account` getter exposes it only for the current tenant                                                             |
| `memberships`    | `Membership[]`                                                                                                            | From the last confirmed `SessionSummary`                                                                                                       |
| `accessError`    | `"forbidden" \| "unavailable" \| undefined`                                                                               | `forbidden` after a 403 (D-160-2); the user stays signed in                                                                                    |
| `authPhase`      | `"login-prepare" \| "login-write" \| "login-confirm" \| "logout" \| "uncertain-login" \| "uncertain-logout" \| undefined` | Sign-in is blocked while set                                                                                                                   |
| `restoring`      | `boolean`                                                                                                                 | `true` while `restore()` runs                                                                                                                  |
| `restoreBlocked` | `boolean`                                                                                                                 | Set by login and logout so a late restore cannot resurrect a session                                                                           |

`clear(expired)` advances the tenant epoch (aborting in-flight tenant calls), resets
all session fields, increments `generation` and sets `expired`.

### DeviceKey (IndexedDB, owned by `@atlas/pure-utils`)

| Field        | Type                                                        | Rule                                |
| ------------ | ----------------------------------------------------------- | ----------------------------------- |
| location     | IndexedDB `atlas-device-key` v1, store `keys`, key `device` | One per origin                      |
| `privateKey` | `CryptoKey` (ECDSA P-256, `extractable: false`)             | Never leaves the browser (R-160-2)  |
| `publicJwk`  | `JsonWebKey`                                                | Sent only inside DPoP proof headers |

Deleting the record makes the next load create a new key; the gateway rejects the
new thumbprint with 401, which signs the user out.

### NextTarget (query `next` on `Login`)

Accepted only if all hold (R-160-5); otherwise `/dashboard`:

1. A string that starts with exactly one `/` (not `//`, not `/\`).
2. Contains no `\` and no code point in U+0000–U+001F or U+007F–U+009F (GAP-4 adds the second range).
3. Resolved against the current origin, its path does not start with `//` and the router does not resolve it to the `Login` route (case-insensitive, after `.`/`..` normalisation).

The result is `pathname + search + hash` of the resolved URL.

### ExpirySchedule (`useSessionExpiry`)

| Value   | Rule                                                                                                      |
| ------- | --------------------------------------------------------------------------------------------------------- |
| poll    | On window `focus` and every 60 000 ms while mounted; skipped when signed out, busy or already polling     |
| warning | Shown at `expiresAt − 120 000 ms` (at once if already inside the window); hidden when `expiresAt` changes |
| expiry  | At `expiresAt`, `expire()` runs `clear(true)` if still signed in and the deadline has passed              |

### SessionChannelMessage

| Field      | Rule                                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| channel    | `BroadcastChannel("atlas-portal-session")`                                                                 |
| payload    | `null`. No session, user or tenant data                                                                    |
| sent       | After a login write returns and after a logout write succeeds                                              |
| on receipt | `session.clear(false)`: the account display is cleared and the guard moves the tab to Login without `next` |

### AuthWriteAttempt

| Field            | Type               | Rule                                                                                                     |
| ---------------- | ------------------ | -------------------------------------------------------------------------------------------------------- |
| `responseStatus` | `number`, optional | Unset → the write was dispatched with no answer: the store enters `uncertain-login` / `uncertain-logout` |

## State transitions

```mermaid
stateDiagram-v2
  [*] --> restoring
  restoring --> signedOut: no session / restore failed
  restoring --> signedIn: SessionSummary confirmed
  signedOut --> signedIn: login + confirming SessionSummary
  signedIn --> signedOut: logout (expired=false)
  signedIn --> signedOut: 401 or expiry (expired=true)
  signedIn --> signedOut: channel message (expired=false)
  signedIn --> signedIn: 403 (accessError=forbidden)
```

| From      | Event                                                     | Guard / check                                 | To                                    | `next` on Login                      |
| --------- | --------------------------------------------------------- | --------------------------------------------- | ------------------------------------- | ------------------------------------ |
| restoring | `SessionSummary` confirmed                                | `authenticated && expiresAt > now && version` | signedIn                              | n/a (first route decided after this) |
| restoring | 401, network error, timeout, `authenticated: false`       |                                               | signedOut                             | requested path                       |
| signedIn  | logout                                                    |                                               | signedOut                             | none                                 |
| signedIn  | 401 for current `generation`                              |                                               | signedOut (`expired`)                 | current path                         |
| signedIn  | 401 for an older `generation`                             | ignored                                       | signedIn                              | n/a                                  |
| signedIn  | expiry timer or poll sees past deadline / changed version |                                               | signedOut (`expired`)                 | current path                         |
| signedIn  | channel message                                           |                                               | signedOut                             | none                                 |
| signedIn  | 403                                                       |                                               | signedIn, `accessError = "forbidden"` | n/a                                  |
