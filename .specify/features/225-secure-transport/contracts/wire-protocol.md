# Contract: Atlas secure transport v1 wire protocol

These rules describe what `packages/utils/pure-utils/src/request/secure.ts`
already sends. The gateway must accept exactly this format.

## Proof

`DPoP: <base64url(header)>.<base64url(payload)>.<base64url(sig)>`

```json
// header
{ "typ": "dpop+jwt", "alg": "ES256", "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
// payload
{ "htm": "POST", "htu": "https://portal.example/api/auth/login", "iat": 1765700000, "jti": "<uuid>", "bh": "<b64url sha256(raw body)>" }
```

- `htu` = origin + path. No query, no fragment (RFC 9449 §4.2).
- `bh` is omitted when there is no body.
- The signature is ES256 (P-256 / SHA-256, raw r‖s, 64 bytes).

## Envelope

`Content-Type: application/atlas-envelope+json`

```json
{
  "v": 1,
  "kid": "<kid from keys[0]>",
  "B": "<b64url wrapped key>",
  "iv": "<b64url 12 bytes>",
  "A": "<b64url ciphertext+tag>"
}
```

1. The 32-byte AES key is unwrapped from `B` with RSA-OAEP, SHA-256, using
   the private key for `kid`.
2. `A` is decrypted with AES-256-GCM: `iv`, a 128-bit tag, and AAD =
   UTF-8 of `"<htm> <pathname> <kid>"`.
3. The plaintext is UTF-8 JSON: an object with `ts` (= proof `iat`) and
   `nonce` (= proof `jti`).
4. `ts` and `nonce` are checked and then removed. The rest is
   `request.secure.body`.

`bh` is computed over the envelope's exact bytes as received, so the gateway
hashes the raw body before parsing it.

## Rotation

The client uses `keys[0]` and caches it for up to 300 s. The gateway accepts
both the current and the previous kid. Any other kid gets 409 `unknown_kid`,
before any payload processing. See research R6 for the open shape mismatch
with the client's retry check.
