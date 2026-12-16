# Data model: Secure transport

**Feature**: 225-secure-transport | **Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md)

No persistent data. Every entity is either per request or a short-lived cache
entry. Wire formats are in [contracts/](contracts/).

## DpopProof (per request, parsed from the `DPoP` header)

| Field        | Source     | Rule                                                                 |
| ------------ | ---------- | -------------------------------------------------------------------- |
| `header.typ` | JWS header | `"dpop+jwt"`                                                         |
| `header.alg` | JWS header | `"ES256"` only                                                       |
| `header.jwk` | JWS header | EC P-256 public key: `kty`, `crv`, `x`, `y`; MUST NOT contain `d`    |
| `htm`        | claim      | equals the request method                                            |
| `htu`        | claim      | equals `<allowed origin><path without query>` (research R1)          |
| `iat`        | claim      | integer seconds, within ±60 s of gateway time                        |
| `jti`        | claim      | non-empty string, ≤ 64 chars; unique per `jkt` for 120 s             |
| `bh`         | claim      | present only when there is a body; base64url SHA-256 of the raw body |

Derived: `jkt` = RFC 7638 SHA-256 thumbprint of `header.jwk`.

## Envelope (per request, the raw body of POST/PUT/PATCH)

| Field | Rule                                                           |
| ----- | -------------------------------------------------------------- |
| `v`   | `1`                                                            |
| `kid` | the keyring's current or previous kid; otherwise `unknown_kid` |
| `B`   | base64url; RSA-OAEP-256 wrapped 32-byte AES key                |
| `iv`  | base64url; 12 bytes                                            |
| `A`   | base64url; ciphertext with a 16-byte GCM tag appended          |

AAD = `` `${htm} ${pathname} ${kid}` ``. No other fields are allowed. The raw
body is at most 64 KiB.

## DecryptedPayload

A JSON object (not an array, not null) with `ts === proof.iat` and
`nonce === proof.jti`. Both fields are removed before the payload is exposed.

## SecureContext (handed to routes, R-225-5)

| Field  | Type                                             | Notes                                                                     |
| ------ | ------------------------------------------------ | ------------------------------------------------------------------------- |
| `jkt`  | `string`                                         | verified device key thumbprint                                            |
| `body` | `Readonly<Record<string, unknown>> \| undefined` | decrypted payload without `ts`/`nonce`; `undefined` for bodyless requests |

It is frozen and set as `request.secure`. `request.body` is cleared. The
proof, envelope, kid and raw body are not exposed.

## GatewayKeyring (consumed from the existing key provider)

| Field       | Notes                                                    |
| ----------- | -------------------------------------------------------- |
| `current`   | `{ kid, publicJwk, privateKey }`, RSA 3072, RSA-OAEP-256 |
| `previous?` | same shape; accepted until retired                       |

State transitions on rotation:

`previous ← current`, then `current ← new`, then the old `previous` is
retired. Envelopes to a retired kid get `unknown_kid` (409).

Validation: at startup, any key that isn't RSA 3072 stops the gateway.

## ReplayEntry (ReplayStore)

| Field | Rule                                                    |
| ----- | ------------------------------------------------------- |
| key   | `atlas:dpop:<jkt>:<jti>` (Redis) / same string (Memory) |
| ttl   | 120 s                                                   |

`claim()` returns `false` if the key already exists, which gives
`proof_replayed`. A store error gives `transport_unavailable`.

## Request state machine

```
received
  → origin_checked      (state-changing only; else skip)
  → proof_verified      (signature, htm, htu, iat, bh)
  → jti_claimed
  → envelope_opened     (body requests only; kid → unwrap → decrypt → ts/nonce bind)
  → handed_to_route     (request.secure set)
any step → rejected     (fixed code, see contracts/errors.md)
```
