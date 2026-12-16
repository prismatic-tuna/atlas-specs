# Secure Transport Specification

## Purpose

Bind protected requests to the device, origin and encrypted payload.

## Contract

### Rules 225

**Secure transport** · [Acceptance](#requirement-225-secure-transport)

**Scope** — `api-gateway/src/transport/` (proof verification, origin and CSRF checks, envelope decryption), `GET /api/crypto/keys`

**Prerequisites** — The api-gateway shell and its key provider (current and previous RSA keys); the browser client `@atlas/pure-utils/request/secure`

- **R-225-1** With a configured keyring, `GET /api/crypto/keys` MUST serve the active public encryption JWK and the previous public key during its overlap. Key discovery requires neither session nor proof.
- **R-225-2** A protected request MUST carry a fresh ES256 device proof over method and canonical external origin plus path, excluding query and fragment. Bind the exact body bytes only when present. Reject replays. The v1 public logo endpoint serves only published content by digest without a session or device proof.
- **R-225-3** State-changing requests MUST carry an allowed exact `Origin` and `X-Atlas-Request: 1`.
- **R-225-4** Request bodies MUST be envelopes: an AES-256-GCM content key wrapped with RSA-OAEP-256 to the gateway's current or previous public key. The gateway MUST reject anything else.
- **R-225-5** The pipeline MUST expose the verified device key thumbprint (`jkt`) and the decrypted body to routes, and nothing else.
- **R-225-6** Rejections MUST use the JSON shape `{ error: { code, message } }` with a fixed code per failure, and MUST NOT reveal which check failed beyond that code.
- **R-225-7** A bound request MUST present one opaque 43-character base64url `atlas_sid` cookie. Verify `dpop+jwt`, ES256, public P-256 JWK, RFC 7638 thumbprint, uppercase method, trusted origin plus path, integer timestamp within 30 seconds and nonblank `jti` of at most 128 characters. Reject proofs longer than 4096 characters. Consume proof once and recheck session ID and version. Reject body framing and `bh` on bodyless bound requests.
- **R-225-8** Login MUST use HTTPS and `application/atlas-envelope+json` with `v=1`, nonempty `kid`, and unpadded base64url fields `B` (384-byte wrapped key), `iv` (12 bytes) and `A` (ciphertext followed by 16-byte tag). Use a fresh 32-byte key and UTF-8 additional data `<METHOD> <pathname> <kid>`. Proof `bh` hashes the serialized envelope with SHA-256. Require a fresh Unix-seconds `ts`, `nonce=jti`, email length 1–254 and password length 1–1024. Never trust a forwarded host as the proof origin.
- **REQ-WIRE-002** The gateway SHALL expose the public encryption key collection without session authentication when a keyring is configured. Successful responses SHALL use the ring’s maxAge with public caching and must-revalidate.

## Requirements

### Requirement: 225 Secure transport

The gateway MUST verify a fresh device proof for protected requests and enforce origin, request header and encryption rules for applicable writes. Only key discovery and published content-addressed logo reads are public under this API profile.

Apply [the Secure transport rules](#rules-225).

#### Scenario: AC-225-1 — Proof or envelope validation fails

- **WHEN** proof or envelope validation fails
- **THEN** Each missing or reused proof, incorrect URL or body hash, invalid origin, absent CSRF header, plaintext body or incorrect key is rejected with its designated error code.

_Verification_ — `npm test` in `apps/atlas-services/api-gateway/`

#### Scenario: AC-225-2 — The secure client exchanges encrypted payloads

- **WHEN** the secure client exchanges encrypted payloads
- **THEN** the real `@atlas/pure-utils/request/secure` client completes an encrypted, proof-bound request against the running gateway.

_Verification_ — integration test in `apps/atlas-services/api-gateway/`

#### Scenario: AC-225-3 — The encryption key rotates

- **WHEN** the encryption key rotates
- **THEN** After key rotation, envelopes to the previous key are still accepted until it retires.

_Verification_ — unit test

#### Scenario: EX-225-1 — Reused proof on a different route

- **WHEN** a caller reuses an otherwise valid proof for a different URL
- **THEN** the request fails before any downstream mutation.

#### Scenario: REQ-WIRE-002 — Discover gateway encryption keys

- **GIVEN** a working keyring returning keys and maxAge
- **WHEN** an anonymous GET requests the key collection
- **THEN** the response includes keys and a public max-age matching maxAge with must-revalidate.

#### Scenario: AC-WIRE-HASH — Serialization changes after signing

- **WHEN** the serialized login body changes by one byte
- **THEN** the gateway rejects it before authentication and sets no session.
