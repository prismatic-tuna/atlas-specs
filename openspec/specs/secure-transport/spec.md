# Secure Transport Specification

## Purpose

Bind protected requests to the device, origin and encrypted payload.

## Normative rules

### Secure transport

**Scope** — `api-gateway/src/transport/` (proof verification, origin and CSRF checks, envelope decryption), `GET /api/crypto/keys`

**Prerequisites** — The api-gateway shell and its key provider (current and previous RSA keys); the browser client `@atlas/pure-utils/request/secure`

- **R-225-1** `GET /api/crypto/keys` MUST return the gateway's current and previous public encryption keys as JWKs, and is the only `/api` route exempt from R-225-2 to R-225-4.
- **R-225-2** Every other `/api` request MUST carry a fresh DPoP proof bound to the method, the full external URL and the body hash; replays MUST be rejected.
- **R-225-3** State-changing requests MUST carry an allowed exact `Origin` and `X-Atlas-Request: 1`.
- **R-225-4** Request bodies MUST be envelopes: an AES-256-GCM content key wrapped with RSA-OAEP-256 to the gateway's current or previous public key. The gateway MUST reject anything else.
- **R-225-5** The pipeline MUST expose the verified device key thumbprint (`jkt`) and the decrypted body to routes, and nothing else.
- **R-225-6** Rejections MUST use the JSON shape `{ error: { code, message } }` with a fixed code per failure, and MUST NOT reveal which check failed beyond that code.

## Requirements

### Requirement: Secure transport

The gateway MUST verify a fresh device proof for protected requests and enforce origin, request header and encryption rules for applicable writes. Session-free access alone MUST NOT exempt a request from device proof.

The local rules R-225-1 through R-225-6 apply.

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

#### Scenario: Reused proof on a different route

- **WHEN** a caller reuses an otherwise valid proof for a different URL
- **THEN** the request fails before any downstream mutation.
