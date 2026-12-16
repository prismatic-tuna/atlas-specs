# Spec Delta

## MODIFIED Requirements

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
