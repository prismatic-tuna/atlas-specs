# Quickstart: validating secure transport

These checks run **only** in the GitHub-hosted CI job for
`apps/atlas-services/api-gateway/` (G-1). They don't run on agent compute,
the retired `atlas-sandbox` VM, or the shared GKE cluster. A developer can
mirror them locally for feedback, but acceptance comes from CI.

## Prerequisites

- The gateway shell is in place: config, the key provider/keyring in
  `src/crypto/`, and the session-store Redis connection.
- The `@atlas/pure-utils` packed tarball is a dev dependency, for the
  cross-test.
- CI provides a disposable Redis service (`ATLAS_TEST_REDIS_URL`) for the
  Redis replay-store case.
- Test RSA 3072 and P-256 keys are generated in memory at test start. Keys
  are never committed (G-2).

## Commands (as the CI job runs them)

```bash
cd apps/atlas-services/api-gateway
npm ci
npm test
```

## Scenarios and expected outcomes

| #   | Scenario                                                                                                                                                                     | Expected                                                                                                                                                          | Proves                                     |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| 1   | `GET /api/crypto/keys` with no headers                                                                                                                                       | 200. `keys[0]` is the current key, the previous key follows. Each is RSA-OAEP-256 / `enc` / 3072-bit with no private fields. `Cache-Control: public, max-age=300` | R-225-1, [http-api](contracts/http-api.md) |
| 2   | Negative matrix: missing proof, reused proof, wrong `htu`, wrong `bh`, bad `Origin`, missing `X-Atlas-Request`, plaintext JSON body, envelope to an unknown kid              | Each gets the status and code in [errors.md](contracts/errors.md), and nothing reaches a route                                                                    | AC-225-1, R-225-2 to R-225-4, R-225-6      |
| 3   | Valid proof-bound encrypted POST to a test route                                                                                                                             | The route sees `request.secure = { jkt, body }`. `body` has no `ts`/`nonce`, and `request.body` is undefined                                                      | R-225-5                                    |
| 4   | Rotate the keyring, then send an envelope to the old (now previous) kid; then retire it and send again                                                                       | First request accepted; second gets 409 `unknown_kid`                                                                                                             | AC-225-3                                   |
| 5   | Real `deviceKey`-shaped P-256 key + `createRequest().use(encryptBody()).use(dpop(key))` with `X-Atlas-Request: 1` against the gateway listening on `http://127.0.0.1:<port>` | Request completes. The route echoes `jkt` that matches the client key's thumbprint                                                                                | AC-225-2                                   |
| 6   | Replay store backed by Redis and Memory; a store outage is simulated                                                                                                         | The same jti is rejected on a second claim. The outage gives 503 `transport_unavailable`                                                                          | G-3, research R3                           |
| 7   | Startup with a 2048-bit key from the provider                                                                                                                                | Startup fails, and the message names the key slot, not key material                                                                                               | research R5                                |

## Known gap to watch

Scenario 5 does **not** cover the client's retry after a retired key. Under
R-225-6 the gateway sends `{ error: { code: "unknown_kid" } }`, but the
client retries only on `{ error: "unknown_kid" }`. See
[research R6](research.md#r6-rotation-and-unknown_kid).
