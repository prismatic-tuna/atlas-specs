# Data Model: auth-service skeleton and identity model

Phase 1 output for [plan.md](plan.md). Collection-level storage details are in
[contracts/stored-documents.md](contracts/stored-documents.md). The token
format is in [contracts/access-token.md](contracts/access-token.md). This file
describes the entities, their fields, validation rules and state transitions.
All stored entities are `Scope.Platform` and versioned by `Atlas.Data`
(`Versioned<T>`), which provides optimistic concurrency.

## Account (`users`)

| Field         | Type           | Rule                                                                  |
| ------------- | -------------- | --------------------------------------------------------------------- |
| `Id`          | string         | Opaque and stable. The seed uses `atlas-dev-demo`.                    |
| `Email`       | string         | As supplied. Must be non-empty and contain `@`.                       |
| `EmailKey`    | string         | `Email.ToLowerInvariant()`, with a `[Unique]` index. Used for lookup. |
| `DisplayName` | string         | Non-empty.                                                            |
| `Password`    | `PasswordHash` | Required.                                                             |

## PasswordHash (value, embedded in Account)

| Field         | Type     | Rule                       |
| ------------- | -------- | -------------------------- |
| `Salt`        | byte[16] | Random per hash (R-210-2). |
| `Digest`      | byte[32] | Argon2id output.           |
| `MemoryKiB`   | int      | `65536` for new hashes.    |
| `Iterations`  | int      | `3` for new hashes.        |
| `Parallelism` | int      | `4` for new hashes.        |

**Rules**: Verification uses the stored parameters and `FixedTimeEquals`. An
empty password, or one longer than 1 024 characters, never verifies. A dummy
hash with the same parameters stands in for unknown accounts.

## LockoutCounter (in-process only, not stored)

| Field       | Type           | Rule                                                  |
| ----------- | -------------- | ----------------------------------------------------- |
| key         | string         | `email:<lower-case email>` or `ip:<source address>`   |
| `Failures`  | int            | ≥ 1                                                   |
| `ExpiresAt` | DateTimeOffset | `last failure + 5 min`                                |
| order node  | list node      | Position in the last-updated order, used for eviction |

**Table rules**: Capacity is 10 000. When the table is full, a new key evicts
the entry with the oldest update. Expired entries are dropped lazily on read.

**State transitions**

```text
(absent) --failure--> Counting(1, now+5m)
Counting(n<4) --failure--> Counting(n+1, now+5m)
Counting(4) --failure--> Locked(5, now+5m)
Locked --failure--> Locked(n+1, now+5m)        (lock window restarts)
any --time ≥ ExpiresAt--> (absent)
email counter --success--> (absent)             (ip counter unaffected)
any --evicted (table full, oldest)--> (absent)
```

Per-process scope: each replica counts on its own (research R-3).

## DeviceKey (value)

| Field         | Type      | Rule                                                                               |
| ------------- | --------- | ---------------------------------------------------------------------------------- |
| `Kty` / `Crv` | string    | Exactly `EC` / `P-256`                                                             |
| `X`, `Y`      | base64url | Each decodes to exactly 32 bytes and re-encodes to the same canonical string       |
| `d`           | —         | Must be absent (public key only)                                                   |
| `Jkt`         | string    | base64url SHA-256 of the RFC 7638 canonical JSON `{"crv","kty","x","y"}` (R-210-4) |

## DeviceProof (value, verified then discarded)

| Field        | Source     | Rule                                                                                             |
| ------------ | ---------- | ------------------------------------------------------------------------------------------------ |
| header `typ` | JWS header | `dpop+jwt`                                                                                       |
| header `alg` | JWS header | `ES256` only. A `crit` or `b64` header is rejected.                                              |
| header `jwk` | JWS header | Must equal the supplied `DeviceKey` (key match)                                                  |
| signature    | JWS        | 64-byte IEEE P1363. Verifies against the key.                                                    |
| `jti`        | payload    | 1–128 characters, non-blank (replay key)                                                         |
| `iat`        | payload    | Within ±30 s of `now` (freshness)                                                                |
| `htm`, `htu` | payload    | Equal the caller-supplied `ProofTarget` (method; absolute http(s) URI with no query or fragment) |
| size limits  | input      | JWK ≤ 1 024 characters, proof ≤ 4 096 characters                                                 |

Verification yields a `VerifiedDevice(Jkt, ProofId = jti, ExpiresAt = iat + 31 s)`.

## DeviceDoc (`devices`)

| Field                     | Type           | Rule                                        |
| ------------------------- | -------------- | ------------------------------------------- |
| `Id`                      | string         | `<userId>:<jkt>`                            |
| `UserId`                  | string         | Owning account                              |
| `Registration.Jkt`        | string         | Bound device thumbprint                     |
| `Registration.Revoked`    | bool           | Once `true`, it never becomes `false` again |
| `Registration.CreatedAt`  | DateTimeOffset | Set at first registration                   |
| `Registration.LastSeenAt` | DateTimeOffset | Updated on each accepted proof              |

**State transitions**: `(absent) --accepted proof--> Active`;
`Active --accepted proof--> Active (LastSeenAt)`; `Active --revoke--> Revoked`;
`Revoked --any proof--> Revoked (rejected)`. Revoking a device also revokes the
refresh families bound to it (`RefreshTokenStore.RevokeDeviceAsync`).

## DeviceProofDoc (`device_proofs`, replay window)

| Field       | Type                   | Rule                                                 |
| ----------- | ---------------------- | ---------------------------------------------------- |
| `Id`        | string                 | `jkt`                                                |
| `Entries[]` | `{ProofId, ExpiresAt}` | Unexpired `jti`s seen for this key. Pruned on write. |
| `ExpiresAt` | DateTimeOffset?        | `[DueIndex]`. The maximum entry expiry.              |

**Rule**: A proof is a replay if its `jti` is already in an unexpired entry.
The reservation is written with optimistic concurrency **before** the device is
registered. A conflict means a concurrent use and is rejected (fail closed).

## RefreshFamilyDoc (`refresh_families`)

| Field               | Type                                | Rule                                                                      |
| ------------------- | ----------------------------------- | ------------------------------------------------------------------------- |
| `Id`                | string                              | Hex SHA-256 of token bytes 0–15 (stable across rotation)                  |
| `Session.UserId`    | string                              | Owning account                                                            |
| `Session.DeviceJkt` | string                              | Bound device (R-210-4)                                                    |
| `Session.IssuedAt`  | DateTimeOffset                      | Set at issue                                                              |
| `ExpiresAt`         | DateTimeOffset                      | `[DueIndex]`. Equals `IssuedAt + 7 days` and **never changes** (R-210-5). |
| `ActiveHash`        | string?                             | Hex SHA-256 of the current 32-byte token. `null` once revoked.            |
| `UsedHashes[]`      | string[]                            | Every rotated-out token hash                                              |
| `State`             | `Active \| Revoked`                 | —                                                                         |
| `RevokedReason`     | `Reuse \| Logout \| DeviceRevoked`? | Set with `Revoked`                                                        |

**State transitions**

```text
(absent) --issue(user, jkt)--> Active(ActiveHash=h0, Used=[])
Active(h_n) --rotate(token h_n) [device active, now < ExpiresAt]--> Active(h_{n+1}, Used+=h_n)
Active --rotate(token h_n) [version conflict]--> unchanged                      [Conflict]
Active --rotate(token ∈ Used)--> Revoked(Reuse)                                [Rejected]
Active --rotate [device revoked]--> Revoked(DeviceRevoked)                     [Rejected]
Active --revoke / logout--> Revoked(Logout)
Active --time ≥ ExpiresAt--> treated as absent                                 [Rejected]
Revoked --any token of the family--> Revoked                                   [Rejected]
```

The token wire form is 43 base64url characters (32 bytes). Any other length
or encoding is `Rejected` without a storage read.

## AccessToken (issued, not stored)

Defined in [contracts/access-token.md](contracts/access-token.md). Lifetime is
600 s, the audience is exactly one of `auth-service` or
`atlas-feature-flag-service`, `cnf.jkt` is the bound device, and tokens are
signed RS256 with the current key.

## SigningKey / KeySet (in memory only)

| Entity       | Field           | Type            | Rule                                                                                       |
| ------------ | --------------- | --------------- | ------------------------------------------------------------------------------------------ |
| `SigningKey` | `Kid`           | string          | RFC 7638 thumbprint, base64url                                                             |
|              | `Rsa`           | RSA             | 3072-bit. The current key must hold the private part. The previous key may be public only. |
| `KeySet`     | `Current`       | `SigningKey`    | Required. Generated at startup if no PEM path is set.                                      |
|              | `Previous`      | `SigningKey?`   | Optional. Its `kid` must differ from `Current`.                                            |
|              | `PreviousUntil` | DateTimeOffset? | Required with `Previous`. At most `startup + 10 min`.                                      |

**JWKS rule**: `[Current]`, plus `[Previous]` while `now < PreviousUntil`.
Tokens validate only against keys in the JWKS at validation time.

## MembershipDoc (`memberships`, shared, read-only to the domain except the seed)

| Field           | Type                                 | Rule                                                                    |
| --------------- | ------------------------------------ | ----------------------------------------------------------------------- |
| `Id`            | string                               | Account id                                                              |
| `Memberships[]` | `{TenantId, Roles[], Permissions[]}` | 0–100 entries readable. More than 100 is `ResourceExhausted` (R-210-8). |

Shape owned by `Atlas.Auth.Contracts` (transitional) and unchanged:
`{"Id":"…","Memberships":[{"TenantId":"…","Roles":[…],"Permissions":[…]}]}`.

## AuthStoreVersion (`auth_store_version`)

| Field     | Type   | Rule                                                                          |
| --------- | ------ | ----------------------------------------------------------------------------- |
| `Id`      | string | Always `auth`                                                                 |
| `Version` | int    | `1` (`AuthStoreVersion.Current`). A mismatch fails startup and fenced writes. |

## AuthStatus (domain result)

`Ok`, `Rejected`, `Locked`, `NotFound`, `Conflict`, `ResourceExhausted`,
`Unavailable`. The mapping from `DataStatus` is in research R-4. No non-`Ok`
status carries a value.
