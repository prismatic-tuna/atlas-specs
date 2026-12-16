# Data Model: utils, `@atlas/pure-utils`

Phase 1 output for [plan.md](./plan.md). This package is a library: its "entities" are
the public value types, the one persisted record (the device key), and the wire
structures the client emits. Validation rules cite the requirement they enforce.

## 1. RequestError (R-120-3)

| Field      | Type                          | Notes                                                                               |
| ---------- | ----------------------------- | ----------------------------------------------------------------------------------- |
| `name`     | `"RequestError"`              |                                                                                     |
| `kind`     | `RequestErrorKind`            | **Closed set:** `network`, `timeout`, `http`, `parse`, `aborted`, `protocol`        |
| `engine`   | `string`                      | Engine kind (`rest`, `graphql`, `mock`, custom), or `""` before an engine is chosen |
| `status?`  | `number`                      | `http` only                                                                         |
| `headers?` | `Headers`                     | `http`; used by retry for `Retry-After`                                             |
| `data?`    | `unknown`                     | `http` response body (may be a `Response`/`Blob`)                                   |
| `errors?`  | `readonly GraphQLErrorLike[]` | `protocol` from a GraphQL errors response                                           |
| `cause?`   | `unknown`                     | Underlying error; may be a `SecureTransportUnsupportedError`                        |

**Kind semantics and producers** (research R1):

| Kind       | Raised when                                                                                                                                                                                                                                                                  | Retryable by `retry()`  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| `network`  | `fetch` rejects, response body read fails, or an unknown non-`RequestError` escapes the chain                                                                                                                                                                                | Yes                     |
| `timeout`  | `timeout()` deadline fires                                                                                                                                                                                                                                                   | Yes                     |
| `http`     | Non-2xx response (REST, GraphQL, key discovery)                                                                                                                                                                                                                              | Only 429, 502, 503, 504 |
| `parse`    | Body or decoder can't produce the expected value (was `decode`)                                                                                                                                                                                                              | No                      |
| `aborted`  | Caller signal or `abortOn()` source aborted, including during retry wait                                                                                                                                                                                                     | No                      |
| `protocol` | Contract violation or protocol-level failure: no engine, bad params, unserialisable body, bearer token over non-HTTPS, `next()` reused, GraphQL `errors`, invalid gateway key, unsealable secure body, missing Web Crypto/IndexedDB mid-request (was `config` and `graphql`) | No                      |

**Invariant**: `client.send()` rejects only with `RequestError`. Every non-`RequestError`
is wrapped, as `aborted` if the context signal has aborted, otherwise as `network`.

## 2. Request pipeline

| Entity            | Shape                                                                             | Rules                                                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Middleware`      | `(ctx: RequestContext, next: Next) => Promise<EngineResult>`                      | Runs in `use()` order; `{ for: kind }` limits it to one engine kind. A given context may be passed to `next` only once (a second time → `protocol`). |
| `Engine<Kind>`    | `{ kind, accepts(target), idempotent?(target), send(ctx) }`                       | First engine whose `accepts` is true wins; `{ default: true }` prepends.                                                                             |
| `EngineResult<T>` | `{ data, status?, headers?, errors? }`                                            | `send()` resolves with `data`.                                                                                                                       |
| `RequestContext`  | `{ target, options, engine, idempotent, headers, signal, attempt, meta, fork() }` | `fork()` copies headers/meta and combines signals with `AbortSignal.any`. Contexts are per attempt.                                                  |
| `RequestClient`   | Immutable; `use`/`useEngine` return a new client                                  | Retry budget per client instance: `retries < 3 + floor(requests / 10)`.                                                                              |

## 3. DeviceKey (persisted; R-120-4)

| Field        | Type                    | Rules                                                             |
| ------------ | ----------------------- | ----------------------------------------------------------------- |
| `publicJwk`  | `JsonWebKey` (EC P-256) | Exported once at creation; only `kty, crv, x, y` go into proofs   |
| `privateKey` | `CryptoKey`             | ECDSA P-256, **`extractable: false`**, usages `["sign","verify"]` |

**Storage**: IndexedDB database `atlas-device-key` (version 1), object store `keys`,
record key `"device"`. Stored by structured clone, so the `CryptoKey` stays
non-extractable.

**Lifecycle**:

```text
(absent) ──deviceKey()──▶ generate ──add() in readwrite tx──▶ persisted
                                       └─ race: another caller added first ─▶ return stored record
persisted ──deviceKey()──▶ returned unchanged (same key across reloads)
unsupported env ──deviceKey()──▶ SecureTransportUnsupportedError { missing }
```

## 4. SecureTransportUnsupportedError (new; R-120-2)

| Field     | Type                                |
| --------- | ----------------------------------- |
| `name`    | `"SecureTransportUnsupportedError"` |
| `missing` | `"webcrypto" \| "indexeddb"`        |

Thrown by `deviceKey()`. Inside a request it appears only as the `cause` of a
`protocol` `RequestError`.

## 5. DPoP proof (one per request attempt)

JWS compact, `alg: ES256`.

| Part   | Content                                                                               | Binding                                   |
| ------ | ------------------------------------------------------------------------------------- | ----------------------------------------- |
| Header | `{ typ: "dpop+jwt", alg: "ES256", jwk: { kty, crv, x, y } }`                          | Device public key                         |
| `htm`  | Uppercase HTTP method                                                                 | Method                                    |
| `htu`  | `origin + pathname` (no query or fragment)                                            | Absolute URL (research R12)               |
| `iat`  | Unix seconds, taken after key discovery                                               | Freshness                                 |
| `jti`  | `crypto.randomUUID()`                                                                 | Uniqueness, so no two proofs are the same |
| `bh`   | base64url SHA-256 of the exact body sent (the envelope); absent when there is no body | Body hash                                 |

## 6. Encrypted body envelope

Sent with `Content-Type: application/atlas-envelope+json`, `redirect: "error"`.

| Field | Content                                                                       |
| ----- | ----------------------------------------------------------------------------- |
| `v`   | `1`                                                                           |
| `kid` | Gateway key id from discovery (opaque)                                        |
| `B`   | base64url of the fresh AES-256 key, wrapped with RSA-OAEP (SHA-256, no label) |
| `iv`  | base64url of the 12 random bytes                                              |
| `A`   | base64url of the AES-GCM ciphertext with a 128-bit tag                        |

Plaintext = the JSON object body plus `{ ts: iat, nonce: jti }`. AAD =
`"<METHOD> <pathname> <kid>"`. Only POST, PUT and PATCH bodies that are JSON objects
are encrypted. Anything else that carries a body → `protocol`, and nothing is sent.

## 7. GatewayKey cache (in memory, per `encryptBody` instance)

| Field     | Rule                                                                                  |
| --------- | ------------------------------------------------------------------------------------- |
| `kid`     | Non-empty string                                                                      |
| `key`     | RSA-OAEP-256 public key, `use: "enc"`, **modulus exactly 3072 bits**, usage `wrapKey` |
| `expires` | `now + min(max-age, 300) − Age` seconds; `0` if `no-cache`/`no-store`                 |

**Transitions**: empty → fetched (`GET {origin}/api/crypto/keys`, `credentials: "omit"`)
→ fresh → expired (refetch on next use). A `409 { error: "unknown_kid" }` after a
sealed attempt triggers **one** forced refresh (`cache: "no-store"`) and a single retry
per logical request.

## 8. Branding (R-120-5)

| Entity           | Shape                                                                    |
| ---------------- | ------------------------------------------------------------------------ |
| Input            | `unknown` (untrusted)                                                    |
| `brandingTokens` | Frozen allow-list of 7 `--atlas-color-*` tokens → `"color"`              |
| Output           | `{ tokens: Partial<Record<BrandingToken, string>>, rejected: string[] }` |

**Validation per entry**: own key in the allow-list; string value; ≤ 64 characters; no
control or non-ASCII whitespace; parses as strict hex/rgb/hsl/oklch (in sRGB gamut);
WCAG contrast ≥ 4.5 (≥ 3 for `-border-`) against every applicable reference colour.
Anything that fails goes into `rejected`. A non-object input gives empty output. The
function is pure (no I/O, no globals) and deterministic.

## 9. Size budget entry (R-120-7)

| Field         | Rule                                                                                                                    |
| ------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `entry`       | One of the 7 `dist/*.js` entry files                                                                                    |
| `raw`, `gzip` | Bytes of the entry plus the chunks only it uses, unminified, gzip level 9                                               |
| `status`      | `approved` (request, rest, graphql, testing) or `provisional` (root, secure, branding) until the package owner approves |
