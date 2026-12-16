# Identity and sessions

[Interfaces](README.md) / Identity

A browser keeps a non-extractable device key and an opaque cookie. The gateway stores the refresh credential. Auth owns passwords, devices and signing keys. No access or refresh token reaches portal JavaScript.

## Protecting a request

1. Generate a P-256 signing key with Web Crypto. Keep the non-extractable private key in IndexedDB. Identify the public JWK by its RFC 7638 SHA-256 thumbprint (`jkt`).
2. For login, fetch `GET /api/crypto/keys` without authentication. Publish current and previous public encryption keys during rotation with public caching, the configured maximum age and `must-revalidate`. A bodyless GET needs no encryption key.
3. For a body, prepare the envelope below. Sign a fresh proof over the request after serializing its body. Send it in `DPoP`. Require an exact allowed `Origin` and `X-Atlas-Request: 1` on state changes.
4. At the gateway verify the proof signature, device binding, method, target, freshness and replay state. Validate the envelope and pass only verified identity and decoded input to the handler. Recheck the session ID and version before using a result.

### Proof fields

| Field | Check |
| --- | --- |
| Header | `typ=dpop+jwt`, `alg=ES256`, public P-256 JWK. Limit the proof to 4096 characters. |
| `htm`, `htu` | Uppercase method and trusted external origin plus pathname. Exclude query and fragment. Use the allowed login origin and then the stored origin. Never trust a forwarded host. |
| `iat`, `jti` | Integer Unix seconds, strictly less than 30 seconds from the verifier’s clock for a bound request. Nonblank unique ID up to 128 characters. Atomically consume once per session for 60 seconds. Auth separately rejects replayed login proofs. |
| `bh` | Unpadded base64url SHA-256 of the transmitted body bytes. Reject this claim and body framing on a bodyless bound request. |

### Login envelope

Use `application/atlas-envelope+json`. Permit sealing only on POST, PUT and PATCH. The plaintext contains only email (1–254 characters), password (1–1024), Unix-seconds `ts` within 30 seconds and `nonce` equal to the proof ID.

| Field | Encoding |
| --- | --- |
| `v`, `kid` | Version 1 and the nonempty key identifier from discovery |
| `B` | A fresh 32-byte AES key wrapped with RSA-3072 OAEP and SHA-256, yielding 384 bytes |
| `iv` | 12 fresh random bytes |
| `A` | AES-256-GCM ciphertext followed by the 16-byte tag. Additional data is UTF-8 `<METHOD> <pathname> <kid>`. |

Use unpadded base64url for the three binary fields. Limit concurrent key unwraps to four per gateway process. Reject malformed envelopes with 400, saturation with 429 and unavailable keys with 503. For 409 `unknown_kid`, bypass the discovery cache and retry once with a new proof and envelope. Share one active refresh per client options object. Never retry with plaintext.

**Test.** Change one transmitted byte, reuse a proof on another route, send a stale timestamp and substitute a second device’s key. Each attempt fails. During rotation the previous key works only until retirement. An encryption key cannot verify an Auth token.

## Sign-in and account access

Hash passwords with Argon2id, a unique salt, 64 MiB memory, three iterations and parallelism four. Compare in constant time. After five failed credentials lock the account or source IP for five minutes. Bound counters at 10,000 entries and evict the oldest. Development registration creates a user without tenant membership. Optional development seeding of `demo@example.test` requires a configured password of at least 12 characters. Disable both paths elsewhere.

After successful login persist the session and resolve fresh membership summaries before setting the cookie. Use one random, opaque 43-character base64url `atlas_sid` with `HttpOnly; Secure; SameSite=Lax; Path=/`. Reject ambiguous cookies. Return an admitted default tenant or an empty ID. With no memberships return an empty list and allow logout.

- With no candidate cookie, session status returns 200 with `{"authenticated":false,"expiresAt":null}`. A bound session adds ISO expiry, version and fresh summaries without a tenant selector.
- Use a user-only token from `MintMembershipToken` valid for at most 60 seconds for `ListMyMemberships`. Read membership fresh each time. Omit missing registry entries. Fail the entire read on unavailable data or more than 100 memberships. Report resource exhaustion for overflow.
- For `/api/me`, require fresh admitted membership **before** exchanging a tenant token. Bind the response to the verified user and tenant. Reuse permissions for at most 60 seconds and never past token expiry. Confirm session activity again before returning.
- Sign tenant tokens with RSA-3072 and RS256. Require `cnf.jkt`, a ten-minute lifetime and exactly one audience. Account methods use bearer metadata for `auth-service`. Only `ExchangeFlagsToken` supplies `atlas-feature-flag-service`. Keep separate cache capacity for reader tokens. Failure of that exchange cannot rotate or invalidate the browser session.
- `GetJwks` returns only public signing keys as JSON. Support current and previous keys until retirement, at most ten minutes after startup for the previous key. Restrict device listing and revocation to the caller’s account. Keep revoked registrations visible with status and reject subsequent refreshes for them.

## Refresh and logout

A session expires at the earliest of 30 minutes idle, seven days absolute or refresh expiry. Only `GET /api/me` extends idle time. Persist that extension at most once per minute.

Memory and Redis stores must pass the same tests for reads, conditional creation, versioned replacement, deletion and expiring session locks. Use a configurable Redis key prefix, default `atlas:sess:`. Serialize refresh and token exchange per session. Reread the credential under lock. Auth confirms the write, logout status and version before returning a rotated token. Rotation never extends the family’s seven-day expiry. Reuse revokes the entire family. An ambiguous refresh deletes the local session.

Logout requires no tenant selection or membership lookup. With no candidate cookie and valid origin and request marker, clear the cookie and return 204. For a bound session verify the proof and remove access before contacting Auth.

**Persistent logout.** Commit session removal and protected, expiry-bounded revocation work atomically before acknowledging success. A full queue or failed handoff must report failure. A worker claims each item with expiring ownership and retries every 15 seconds while the credential is valid. Already revoked is a terminal success. Never restore a session when retrying.

**Test.** Race two refreshes, lose a refresh response, revoke a device and restart the worker during an Auth outage. Verify each outcome independently. Reusing a rotated credential must invalidate its replacement without affecting another family.
