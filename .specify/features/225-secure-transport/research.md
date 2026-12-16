# Research: Secure transport (gateway side)

**Feature**: 225-secure-transport | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

Technical context comes from the spec's Stack field and Design section. The
browser client already exists, so the gateway must accept exactly what it
sends. Each decision below was checked against
`packages/utils/pure-utils/src/request/secure.ts` and
`packages/utils/pure-utils/docs/request.md` (read-only; nothing was run).

---

## R1. What "full external URL" means for the proof's `htu`

- **Decision**: The gateway checks `htu` against `<external origin><request path>`,
  with no query and no fragment. The external origin must be one of the
  configured allowed origins (`AUTH_ALLOWED_ORIGINS`). The path is the raw
  request path with the query string removed. The gateway never derives the
  origin from `Host` or `X-Forwarded-*`.
- **Rationale**: The client signs `htu: url.origin + url.pathname`, and its
  docs say "absolute URL without query or fragment". RFC 9449 §4.2 defines
  `htu` the same way. If the gateway required the query in `htu`, every
  client request with a query string would fail. Taking the origin from
  configuration instead of forwarded headers fails closed (G-3) behind a
  TLS-terminating proxy or CDN (D-225-1).
- **Alternatives considered**: Including the query, which breaks the shipped
  client. Rebuilding the URL from `Host` or `X-Forwarded-Host`, which an
  attacker can spoof behind a misconfigured proxy. A separate
  `ATLAS_PUBLIC_ORIGIN` variable, which duplicates `AUTH_ALLOWED_ORIGINS`
  because the gateway is same-origin.
- **Consequence**: The query string is not covered by the proof. Sensitive
  data must not go in query strings (the client docs already say so).
  ⚠ **Spec-owner note**: R-225-2's wording "full external URL" should be read
  as RFC 9449 `htu`. This plan does not change the spec.

## R2. Proof format and verification (jose 6)

- **Decision**: Parse the `DPoP` header with `jose.jwtVerify(proof, EmbeddedJWK, { typ: "dpop+jwt", algorithms: ["ES256"] })`.
  Require the header `jwk` to be `kty: "EC"`, `crv: "P-256"`, with `x` and
  `y` and no `d`. Require the claims `htm`, `htu`, `iat` (integer) and `jti`
  (UUID string). `bh` must be present exactly when the request has a body.
  `jkt` = `jose.calculateJwkThumbprint(jwk, "sha256")` (RFC 7638).
- **Freshness**: Accept `iat` within ±60 s of gateway time. Anything else is
  `proof_expired`.
- **Body hash**: `bh` = base64url(SHA-256(raw UTF-8 request body)), where the
  raw body is the exact serialized envelope string. Compare in constant time.
- **Rationale**: This matches `proof()` in the client: `typ`, `alg`, the
  embedded public JWK with only `kty/crv/x/y`, and `bh` over the envelope. It
  uses jose 6 from the Stack field.
- **Alternatives considered**: Hand-rolled JWS verification (more code and
  more risk). A ±300 s window (a longer replay window and a larger replay
  cache with no client need).

## R3. Replay protection storage

- **Decision**: A small `ReplayStore` interface with `claim(jkt, jti, ttlMs): Promise<boolean>`
  and two implementations: Memory, and Redis using `SET key 1 NX PX ttl` under
  the prefix `atlas:dpop:`. The gateway uses the same backend as the
  configured session store (`ATLAS_SESSION_STORE`) and reuses that Redis
  connection. TTL = 120 s, twice the freshness window. If the store is
  unavailable, the request is rejected with `transport_unavailable` (503) and
  never allowed through (G-3).
- **Rationale**: The gateway can run several replicas. A per-process cache
  would let a proof be replayed against a different replica. The shell already
  ships Redis and its connection policy, so there is no new dependency.
- **Alternatives considered**: An in-memory LRU only, which is wrong with
  more than one replica. Storing jti in the session store, which mixes
  concerns, and that store's interface is session-shaped.
- **Ordering**: The jti is claimed after the signature, `htm`, `htu`, `iat`
  and `bh` checks pass, so forged or mismatched proofs can't fill the store.
  It is claimed before the envelope is unwrapped.

## R4. Envelope format (must match the client)

- **Decision**: Content type `application/atlas-envelope+json`. The body is
  JSON `{ v: 1, kid, B, iv, A }` with base64url fields:
  - `B`: the AES-256 key wrapped with RSA-OAEP (SHA-256 / MGF1-SHA-256).
  - `iv`: 12 bytes.
  - `A`: AES-256-GCM ciphertext with a 128-bit tag appended.
  - AAD: `` `${htm} ${pathname} ${kid}` ``.
  - The plaintext is a JSON object that includes `ts` and `nonce`.
- **Binding check**: The plaintext's `ts` must equal the proof's `iat`, and
  `nonce` must equal its `jti`. Then both fields are removed, and only the
  remaining object goes to routes (R-225-5).
- **Bodies**: Only POST, PUT and PATCH may carry a body. Any other method
  with a body, a body with a different content type, or a malformed envelope
  is rejected. A bodyless POST, PUT or PATCH (no `bh`, no content) is allowed,
  because the client sends those.
- **Implementation**: `node:crypto` WebCrypto (`crypto.subtle.unwrapKey` / `decrypt`).
  jose's JWE helpers don't fit this compact, non-JWE format.
- **Alternatives considered**: Switching to JWE. That would be a protocol
  change requiring a client release, and it's out of scope.

## R5. Key discovery: `GET /api/crypto/keys`

- **Decision**: Return `200 { keys: [current, previous?] }` with current
  first. Each key is a public RSA JWK with `kid`, `kty: "RSA"`,
  `alg: "RSA-OAEP-256"`, `use: "enc"`, `n` and `e`, and nothing private.
  Headers: `Cache-Control: public, max-age=300` and `Content-Type: application/json`.
  No credentials are needed, and the route sets no CORS headers (same-origin
  only).
- **Startup validation**: If the key provider's current or previous key is
  not RSA 3072-bit, startup fails (G-3). The client rejects any other modulus
  length, so publishing such a key would break every encrypted request.
- **Rationale**: The client reads only `keys[0]`, checks `kid/kty/alg/use`
  and 3072 bits, and caps its cache at 300 s.
- **Alternatives considered**: A longer max-age, which the client caps at
  300 s anyway and which slows rotation.

## R6. Rotation and `unknown_kid`

- **Decision**: An envelope whose `kid` is the current or previous key is
  decrypted. Any other `kid` gets **409** with code `unknown_kid`, before any
  decryption, as the client docs require. AC-225-3 is a unit test on the
  keyring double: rotate, then decrypt to the old kid, then retire it and get
  `unknown_kid`.
- ⚠ **Blocking contract drift (needs an owner decision; not resolved by this plan)**:
  R-225-6 requires the body to be `{ error: { code, message } }`. The shipped
  client (`unknownKid()` in `secure.ts`, and its tests) retries only when
  `data.error === "unknown_kid"`, a flat string. The two can't both be met.
  This plan follows the approved spec (R-225-6). The effect is that after a
  retired key, the client gets a 409 and does **not** refresh and retry.
  Requests to current or previous keys, which covers AC-225-2 and AC-225-3,
  are unaffected.
  Ways to resolve it (pick one before implementing the rotation retry path):
  1. Change the client to also accept `error.code === "unknown_kid"`. This
     belongs to `@atlas/pure-utils`, which owns the client contract (G-6),
     and is outside this feature's directory.
  2. Amend R-225-6 to allow a flat shape for this one code. Rejected here:
     the spec is approved and must not be edited by this workflow.
- **Alternatives considered**: Sending the flat shape anyway, which breaks
  the approved R-225-6. Sending both shapes, which is impossible for the
  same `error` key.

## R7. Origin and CSRF checks

- **Decision**: State-changing means POST, PUT, PATCH and DELETE. These
  require:
  - `Origin` that exactly equals one entry of `AUTH_ALLOWED_ORIGINS`
    (string compare, no wildcard, no `null`);
  - `X-Atlas-Request: 1`, exactly.

  GET, HEAD and OPTIONS skip these two checks but still need a proof. An
  empty or missing `AUTH_ALLOWED_ORIGINS` already stops the gateway at
  startup in production. Outside production, an empty list rejects every
  state-changing request (fail closed).

- **Note**: The secure client middleware does not set `X-Atlas-Request`.
  The portal app adds it. The AC-225-2 cross-test must add it explicitly.
- **Alternatives considered**: Checking `Referer` as a fallback (weaker; not
  in the spec). Using `Sec-Fetch-Site` (useful but not required; can be added
  later).

## R8. Pipeline placement in Fastify 5

- **Decision**: A single Fastify plugin `transport` registered under the
  `/api` prefix:
  - It adds a content-type parser for `application/atlas-envelope+json` that
    keeps the raw string (`parseAs: "string"`, `bodyLimit` 64 KiB).
  - It removes the default JSON and text parsers inside the `/api` scope.
    Any other content type is then rejected as `envelope_required`, not
    parsed.
  - Order follows the spec diagram. `onRequest` runs the origin + CSRF
    check, then `preValidation` runs the proof check (it needs the raw body
    for `bh`), then the replay claim, then decryption. After that it sets
    `request.secure = { jkt, body }` and clears `request.body`.
  - `GET /api/crypto/keys` is registered outside the transport scope.
- **Rationale**: Hooks run before any route. Scoping the parser removal keeps
  plaintext JSON from ever reaching a route.
- **Alternatives considered**: A global `preHandler`, which runs after body
  parsing by default parsers and so can leak plaintext. Per-route opt-in,
  which can be forgotten.
- **Body limit**: The spec doesn't set one. 64 KiB is plenty for JSON API
  objects and keeps RSA and decrypt work bounded. Larger requests get
  `envelope_too_large` (413).

## R9. Error responses (R-225-6)

- **Decision**: One fixed code per failure, a fixed generic message per
  code, no internal detail, and no echo of input. See
  [contracts/errors.md](contracts/errors.md). Logs record the code and
  request id only, never proofs, envelopes or bodies (gateway logging rule).

## R10. Testing approach

- **Decision**: Vitest (the gateway's runner).
  - Unit tests: `proof`, `origin`, `envelope`, `keys`.
  - Negative matrix test: AC-225-1.
  - Rotation unit test: AC-225-3.
  - Integration test: the real `@atlas/pure-utils/request/secure` client,
    from the packed tarball, against a Fastify instance listening on a
    loopback port, using an in-memory P-256 `DeviceKey` (AC-225-2).
- Everything runs only in the GitHub-hosted CI job named in the spec's
  Assumes (G-1). Nothing runs on local compute.
