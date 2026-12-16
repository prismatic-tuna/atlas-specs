# Secure transport v1

This is the secure transport contract (D120–D125) for the portal account REST routes. HTTPS remains mandatory and protects responses. Keep sensitive data out of URLs and query strings, including on GET. Device binding protects against reuse of a stolen session on another device, not scripts executing in the live page: CSP and XSS defenses still apply.

## Wire format

```text
DPoP: <JWS ES256, header { typ: "dpop+jwt", alg: "ES256", jwk }>
  claims { htm, htu, iat, jti, bh? }
Content-Type: application/atlas-envelope+json
{ "v": 1, "kid": "enc-2026-12", "B": RSA-OAEP-3072-SHA256(aesKey), "iv": 12 random bytes, "A": AES-256-GCM(plaintext, aesKey, iv, aad) }
  aad = UTF-8 of "<METHOD> <path> <kid>"
  plaintext = JSON { ...payload, "ts": unix seconds, "nonce": <the DPoP jti> }
```

For a body-bearing POST, PUT or PATCH, encode the binary fields `B`, `iv` and `A` as unpadded base64url strings. The AES key is fresh per request and 32 bytes long. Use OAEP/SHA-256 with no label, and AES-GCM with a 128-bit tag appended to the ciphertext in `A`; the tag replaces v11's separate digest C. Use the uppercase HTTP method, the request pathname (not the query or fragment) and the exact opaque `kid` from discovery for AAD. The example `kid` is illustrative, not a naming requirement.

The ES256 proof embeds the public P-256 JWK. The browser holds the non-extractable private key in IndexedDB; the gateway binds its RFC 7638 SHA-256 thumbprint (`jkt`) to the session at login. The proof's `bh` is the unpadded base64url SHA-256 of the exact transmitted body bytes, required when there is a body. Do not hash reserialized JSON. The JWS proof is signed after the body is serialized. Device keys, encryption keys and JWT signing keys have distinct purposes and are never reused across them.

Serve the portal and the account routes on the same public origin, including when a reverse proxy forwards the API traffic. The gateway verifies `htu` as that origin plus the pathname, without the query. Login takes the public JWK from the signed proof header and establishes the origin from the allowlisted CSRF `Origin`; subsequent requests use the stored origin, not a forwarded host or scheme. The login envelope carries only the credentials and the transport's `ts` and `nonce`. The gateway forwards the original proof and its public JWK to AuthService.

## Gateway pipeline (S8)

1. Resolve the session from the cookie or return 401. Login establishes the session using a device proof rather than an existing session.
2. Parse the DPoP proof, verify the ES256 signature with the embedded JWK, and require its thumbprint to match the session `jkt`. Match `htm` and `htu` against the request, check proof freshness, and atomically accept each session-bound `jti` only once in 60 seconds. The store applies a strict `|now − iat| < 30 s` check for session-bound proofs so the replay TTL covers their full acceptance window. Fail with 401 before any decryption.
3. Check tenant access (D82); return 403 on failure.
4. For envelopes, an unknown or expired `kid` returns 409 `unknown_kid`; the client refetches keys without reusing the cached response and retries once with a new envelope and proof (`jti`). Unwrap the AES key with RSA-OAEP, decrypt with AES-GCM using the AAD, compare the proof's `bh` to the received body hash, require plaintext `nonce` equal to `jti`, and check `|now − ts| ≤ 30 s`. Any failure in these checks returns a generic 400.
5. Validate the plaintext schema, then run the handler. Take identity from the session or JWT, never the payload (D96). Forward validated plaintext over gRPC with mTLS.

Login has no session or tenant selector; AuthService rejects reused login proofs. After login, `GET /api/auth/session`, `GET /api/me`, and bodyless `POST /api/auth/logout` use fresh proofs without `bh`. Only `/api/me` selects a tenant. An authenticated session probe returns a random, non-credential `version`, independent of the cookie and tokens and freshly minted at each login; clients can compare it to detect a replaced session without extending idle expiry. When there is no active session, polling still reports `authenticated: false` and logout still clears the cookie. After the CSRF gate, a rejected logout proof also clears the cookie and revokes the local session, with best-effort upstream revocation, while returning 401. The public discovery and health endpoints do not require a proof.

## Shared session state

With the Redis provider, all replicas share the durable session record and replay entries. The record uses a prefixed SHA-256 digest of the cookie as its key; the raw cookie value is not written to Redis. The record expires at the earliest of idle, absolute, and refresh expiry. Redis stores the device-bound refresh token as issued; a token alone cannot establish a new device session. Treat the Redis instance and its backups as sensitive, require TLS outside loopback, and use Redis with `maxmemory-policy noeviction`. Eviction could remove replay or session state before its deadline.

Exchange and refresh take the same per-session lock: in process for memory, across replicas for Redis. Exchange reads the current token only after acquiring the lock. If the record is missing or has an interrupted rotation, the gateway denies exchange without an AuthService call. If the lease has expired but the rotation marker is still live, exchange returns a retryable 503 because the refresh owner may still publish. An expired marker with no committed rotation fails closed with 401.

During rollout, do not let old and new gateway replicas serve the same sessions: old replicas exchange without taking the lock. Deploy the whole gateway pool at once or drain the old replicas first.

The gateway writes a rotation marker only while it still owns the lease. Before sending refresh, it checks that both the lease and the marker have enough time left for the AuthService deadline plus a 500 ms margin. An unbounded process pause after the final check but before sending can still let a refresh overlap an exchange and cause family revocation. That fails closed: the user has to sign in again, and no token is exposed. Eliminating that race would require AuthService fencing tokens.

Redis uses its own clock for the freshness check and stores each replay marker with `SET NX PX 60000`. Synchronize gateway and Redis clocks for proof validation and session expiry. Both providers enforce a limit of 1,024 live proofs per session without evicting fresh markers. Keep ingress rate limits in place for session-bound routes because valid requests allocate entries for the duration of the replay window.

Only one replica can claim rotation with `SET NX PX 5000`. It re-reads the record before calling AuthService and publishes the new token only for the active claim. If the owner disappears after marking a rotation, the session fails closed instead of letting a replica resend a token that AuthService may already have rotated. Logout and login replacement can still remove the interrupted record and revoke its known token family. Failed store operations do not fall back to a local session. Verified access tokens, permissions, coalesced requests, and revocation retries stay per replica; they do not replace a durable session check.

## Encryption keys

`GET /api/crypto/keys` needs no session or DPoP proof. It returns a JWK Set, `{ "keys": [...] }`, current first, then the previous key during the 24-hour overlap. Each JWK has `kid`, `kty: "RSA"`, `n`, `e`, `alg: "RSA-OAEP-256"` and `use: "enc"`. Cache by `kid` and use the first key for new envelopes. The response is publicly cacheable for up to five minutes, shortened at rotation and overlap boundaries. If no current key is available, the endpoint returns 503 `keys_unavailable` without caching.

The gateway rotates its RSA-3072 encryption key every 90 days. Exactly one previous key is accepted from activation of the current key until 24 hours later (exclusive). In Development (`NODE_ENV=development` or unset), with no encryption configuration, the gateway generates a random key at startup and refreshes it on first use once rotation is due. Those keys do not survive restart.

Phase 1 supports random test keys only, behind `KeyProvider`. For persistence, run `scripts/gen-dev-keys.sh` and configure the gateway with the PEM paths:

- `ATLAS_ENCRYPTION_KEY`: path to the current RSA-3072 private PEM (for example, the absolute path to `.keys/gateway-encryption.pem`).
- `ATLAS_ENCRYPTION_ACTIVATED_AT`: activation time of that key as an ISO 8601 timestamp with a time zone; retain this value across restarts.
- `ATLAS_ENCRYPTION_PREVIOUS_KEY`: optional path to the previous RSA-3072 private PEM when restarting during the overlap.

For PEM-backed deployments, stage a fresh key and restart with the new paths and activation time at each 90-day boundary. An overdue unchanged PEM fails closed: both discovery and login return 503 `keys_unavailable`. This needs operator action; a fresh-key retry is only for 409. No KMS or HSM ships in phase 1; do not commit any key material, including test keys. Tests generate keys in-process. AuthService owns JWT signing keys (D116); neither service holds the other's private keys.

Deploy the secure portal client and gateway together when enabling account traffic; there is no plaintext fallback. Reverting the gateway alone won't restore account traffic with the device-binding AuthService. If the browser loses its local device key, it must sign in again with a new key. Logout with the old cookie can revoke that session even without its device key; a successful login carrying the old cookie also replaces and revokes it.

Login proofs are public and do not authenticate an account. RSA unwrapping runs off the request loop, with at most four concurrent unwraps per gateway process. Excess requests get 429 `try_again_later`; keep ingress rate limits in place for login and logout because this protects concurrent crypto work, not the whole public endpoint.
