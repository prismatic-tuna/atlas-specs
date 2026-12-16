# SPEC-225: Secure transport

| Field    | Value                                                                                                                             |
| -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                             |
| Phase    | Services                                                                                                                          |
| Assumes  | The api-gateway shell and its key provider (current and previous RSA keys); the browser client `@atlas/pure-utils/request/secure` |
| Delivers | `api-gateway/src/transport/` (proof verification, origin and CSRF checks, envelope decryption), `GET /api/crypto/keys`            |

## Context

Every browser request to the gateway is bound to the browser's device key
with a fresh DPoP proof, and request bodies are encrypted end to end to the
gateway. This spec defines that protocol on the gateway side, as a pipeline
that runs before any API route. The browser side is the
`@atlas/pure-utils/request/secure` client. The routes behind the pipeline
are out of scope.

## Goals

- A request pipeline that rejects anything not bound to a device key, not
  from an allowed origin, or not encrypted.
- A public endpoint for the gateway's encryption keys.

## Out of scope

- The account endpoints and sessions.
- The gateway's key storage (the key provider).
- Service-to-service encryption.

## Requirements

| ID      | Requirement                                                                                                                                                                    |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-225-1 | `GET /api/crypto/keys` MUST return the gateway's current and previous public encryption keys as JWKs, and is the only `/api` route exempt from R-225-2 to R-225-4.             |
| R-225-2 | Every other `/api` request MUST carry a fresh DPoP proof bound to the method, the full external URL and the body hash; replays MUST be rejected.                               |
| R-225-3 | State-changing requests MUST carry an allowed exact `Origin` and `X-Atlas-Request: 1`.                                                                                         |
| R-225-4 | Request bodies MUST be envelopes: an AES-256-GCM content key wrapped with RSA-OAEP-256 to the gateway's current or previous public key. The gateway MUST reject anything else. |
| R-225-5 | The pipeline MUST expose the verified device key thumbprint (`jkt`) and the decrypted body to routes, and nothing else.                                                        |
| R-225-6 | Rejections MUST use the JSON shape `{ error: { code, message } }` with a fixed code per failure, and MUST NOT reveal which check failed beyond that code.                      |

## Design

```mermaid
flowchart LR
  R[request] --> O{origin and CSRF}
  O --> P{DPoP proof: signature, method, URL, body hash, replay}
  P --> E{envelope: unwrap key, decrypt}
  E --> H[route handler gets jkt and body]
```

> **D-225-1** Application-layer encryption for request bodies on top of TLS.
> _Reason:_ credentials stay protected if TLS terminates at a proxy or CDN
> before the gateway.

> **D-225-2** Every request carries a fresh device proof. _Reason:_ a stolen
> cookie alone can't be replayed from another device.

## Acceptance criteria

| ID       | Check                                                                                                                                                    | How it runs                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| AC-225-1 | Negative tests: missing or reused proof, wrong URL or body hash, bad origin, missing CSRF header, plaintext body, wrong key, each rejected with its code | `npm test` in `apps/atlas-services/api-gateway/`       |
| AC-225-2 | Cross-test: the real `@atlas/pure-utils/request/secure` client completes an encrypted, proof-bound request against the running gateway                   | integration test in `apps/atlas-services/api-gateway/` |
| AC-225-3 | After key rotation, envelopes to the previous key are still accepted until it retires                                                                    | unit test                                              |

## Risks

| Risk                     | Mitigation                                                                        |
| ------------------------ | --------------------------------------------------------------------------------- |
| Client and gateway drift | AC-225-2 runs the real client against the real gateway on every change to either. |
