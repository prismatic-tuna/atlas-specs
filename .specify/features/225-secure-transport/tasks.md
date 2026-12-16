---
description: "Task list for 225-secure-transport (gateway side)"
---

# Tasks: Secure transport

**Input**: Design documents from `.specify/features/225-secure-transport/`
(`spec.md` is a read-only symlink to the approved spec; do not edit it)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (http-api.md, wire-protocol.md, errors.md), quickstart.md

**Tests**: Included. The spec's acceptance criteria require them:
AC-225-1 (negative tests), AC-225-2 (client cross-test) and AC-225-3 (rotation unit test).

**Execution rule (G-1, repository policy)**: `npm ci`, `npm test` and any other build, test or check
run **only** in the GitHub-hosted Actions job for `apps/atlas-services/api-gateway/`.
They never run on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted
Actions is unavailable, queue or escalate.

**Organization**: The spec has no user stories. The three stories below come from its
requirements and acceptance criteria, in delivery order:

| Story                                                      | Priority | Covers                                                       |
| ---------------------------------------------------------- | -------- | ------------------------------------------------------------ |
| US1: Device-bound, origin-checked requests                 | P1       | R-225-2, R-225-3, R-225-5 (`jkt`), R-225-6, part of AC-225-1 |
| US2: End-to-end encrypted request bodies with key rotation | P2       | R-225-4, R-225-5 (`body`), rest of AC-225-1, AC-225-3        |
| US3: Key discovery and real-client interoperability        | P3       | R-225-1, AC-225-2                                            |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- Constrained fields are cited as `data-model.md` `Entity.field`. That table is the canonical rule. Tasks state a rule only when they add to or narrow it.

## Path Conventions

- Gateway root: `apps/atlas-services/api-gateway/` (abbreviated `GW/` below)
- Source: `GW/src/transport/`; tests: `GW/test/transport/` (Vitest)
- Consumed, not changed: `GW/src/crypto/` (key provider/keyring), `GW/src/config.ts` (`AUTH_ALLOWED_ORIGINS`)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Directory layout and dependencies

- [ ] T001 Create `apps/atlas-services/api-gateway/src/transport/` and `apps/atlas-services/api-gateway/test/transport/` per the plan's Project Structure. Confirm that the gateway's Vitest config picks up `test/transport/**/*.test.ts`.
- [ ] T002 In `apps/atlas-services/api-gateway/package.json`, confirm that `fastify` 5 and `jose` 6 are declared at pinned versions. Add `jose` 6 only if it is missing. Add the packed `@atlas/pure-utils` tarball as a devDependency for the AC-225-2 cross-test. Commit the matching `apps/atlas-services/api-gateway/package-lock.json` change (G-7). Do not regenerate the lockfile by running builds or tests outside hosted CI.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The error contract, replay store, startup key validation, fail-closed plugin scope and test harness that every story uses

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 [P] Implement `apps/atlas-services/api-gateway/src/transport/errors.ts` with these parts:
  - the 14 codes from `contracts/errors.md`, each with its status and one constant message;
  - a `TransportError(code)` class;
  - `sendRejection(reply, code)`, which always sends `{ error: { code, message } }`.

  Messages never include input values, kids, claims or crypto error text. Never set `WWW-Authenticate` (R-225-6).

- [ ] T004 [P] Implement `apps/atlas-services/api-gateway/src/transport/replay.ts`. Add a `ReplayStore` interface with `claim(jkt, jti, ttlMs): Promise<boolean>`. Build its key per `data-model.md` `ReplayEntry.key` and its TTL per `data-model.md` `ReplayEntry.ttl`. Provide two implementations:
  - `MemoryReplayStore`, with expiring entries;
  - `RedisReplayStore`, using `SET key 1 NX PX ttl` on the existing session-store Redis connection.

  Add `createReplayStore(config)`, which chooses the backend from `ATLAS_SESSION_STORE` (research R3). Any store error throws `TransportError("transport_unavailable")`. It never resolves `true` on error (G-3).

- [ ] T005 [P] In `apps/atlas-services/api-gateway/src/transport/keys.ts`, implement these functions:
  - `validateKeyring(keyring)`, which runs at startup. It enforces `data-model.md` `GatewayKeyring.current` and `GatewayKeyring.previous` and throws a startup error that names the slot (`current`/`previous`) but contains no key material.
  - `toPublicJwk(entry)`, which returns only `kid`, `kty`, `alg: "RSA-OAEP-256"`, `use: "enc"`, `n` and `e`, and never `d`/`p`/`q`/`dp`/`dq`/`qi` (`contracts/http-api.md`).
  - `findKey(keyring, kid)`, which returns current or previous, or `undefined`.
- [ ] T006 Create the Fastify plugin in `apps/atlas-services/api-gateway/src/transport/index.ts` (depends on T003):
  - Keep it encapsulated: do not wrap it in `fastify-plugin`.
  - Inside the scope, remove all default content-type parsers. Add a catch-all parser that raises `envelope_required`, so a plaintext body never reaches a route.
  - Add the `declare module "fastify"` augmentation for `request.secure` exactly as in `contracts/http-api.md`. `request.decorateRequest("secure", null)`.
  - Add a scoped error handler that maps `TransportError` through `sendRejection` and maps any other error raised in the pipeline to a fixed code, never a pass-through.
  - Log only the code and request id, never proofs, envelopes, bodies or keys.
- [ ] T007 Wire `apps/atlas-services/api-gateway/src/server.ts` (depends on T004, T005, T006):
  - Run `validateKeyring` on the key provider's keyring before `listen`, and abort startup on failure.
  - Build the `ReplayStore` with `createReplayStore`.
  - Register the transport plugin with prefix `/api`, and register all existing `/api` routes inside its scope.
- [ ] T008 [P] Create the shared test harness `apps/atlas-services/api-gateway/test/transport/helpers.ts`. Generate all keys in memory at test start and never commit them (G-2). It contains:
  - an RSA-3072 keyring double with `rotate()` and `retire()`, following the state transitions in `data-model.md` (GatewayKeyring);
  - a P-256 device key generator;
  - `makeProof({ htm, htu, iat, jti, bh, overrides })`, following `contracts/wire-protocol.md` (Proof);
  - `makeEnvelope({ kid, htm, pathname, payload })`, following `contracts/wire-protocol.md` (Envelope);
  - `buildApp({ allowedOrigins, replayStore })`, which registers a test route that echoes `request.secure` and counts calls.
- [ ] T009 Write `apps/atlas-services/api-gateway/test/transport/replay.test.ts` (quickstart scenario 6):
  - Memory and Redis stores (Redis via `ATLAS_TEST_REDIS_URL`) both return `true` for the first claim and `false` for a repeat within the TTL.
  - The key format matches `data-model.md` `ReplayEntry.key`.
  - A simulated outage throws `transport_unavailable`.
- [ ] T010 Write the startup-validation cases in `apps/atlas-services/api-gateway/test/transport/keys.test.ts` (quickstart scenario 7):
  - A 2048-bit `current` or `previous` key makes `validateKeyring` throw, and the message names the slot and contains no key material.
  - `toPublicJwk` output has no private members.

**Checkpoint**: The `/api` scope rejects every body as `envelope_required`, startup is fail-closed and the replay store works. User stories can begin.

---

## Phase 3: User Story 1 - Device-bound, origin-checked requests (Priority: P1) 🎯 MVP

**Goal**: Every `/api` request except `GET /api/crypto/keys` must carry a fresh DPoP proof that is not a replay. State-changing requests must also carry an allowed `Origin` and `X-Atlas-Request: 1`. Routes receive the verified `jkt`. Bodies stay rejected (fail closed) until US2.

**Independent Test**: In `buildApp`, a bodyless `GET` and a bodyless `DELETE` with a valid proof (and valid `Origin` and CSRF header for the `DELETE`) reach the test route with `request.secure = { jkt, body: undefined }`. These cases are each rejected with their `contracts/errors.md` code and status, and the route never runs: missing proof, reused proof, wrong `htu`, `bh` sent with no body, bad origin, missing CSRF header and plaintext body.

### Tests for User Story 1 ⚠️

> Write these first. They must fail before implementation.

- [ ] T011 [P] [US1] Write `apps/atlas-services/api-gateway/test/transport/origin.test.ts`. It must cover:
  - POST, PUT, PATCH and DELETE with a missing, `null`, wildcard-like or non-listed `Origin` get `origin_not_allowed`.
  - A missing `X-Atlas-Request` header, or any value other than `1`, gets `csrf_header_missing`.
  - GET, HEAD and OPTIONS skip both checks.
  - An empty allowed list rejects every state-changing request (research R7).
- [ ] T012 [P] [US1] Write `apps/atlas-services/api-gateway/test/transport/proof.test.ts`. Include one passing and at least one failing case for each of these fields in `data-model.md`: `DpopProof.header.typ`, `DpopProof.header.alg`, `DpopProof.header.jwk` (including a `jwk` that contains `d`), `DpopProof.htm`, `DpopProof.htu` (including a query string, a non-allowed origin, and an `htu` built from a spoofed `Host`/`X-Forwarded-Host`), `DpopProof.iat` (including the ±60 s edges and a non-integer value), `DpopProof.jti` (empty, and 65 characters) and `DpopProof.bh` (present without a body). Also check:
  - Zero or two `DPoP` headers give `proof_missing`.
  - `jkt` equals jose `calculateJwkThumbprint(jwk, "sha256")`.
  - Each failure maps to the code in `contracts/errors.md`.

### Implementation for User Story 1

- [ ] T013 [P] [US1] Implement `checkOrigin(method, headers, allowedOrigins)` in `apps/atlas-services/api-gateway/src/transport/origin.ts`:
  - State-changing means POST, PUT, PATCH or DELETE.
  - Compare `Origin` as an exact string against `AUTH_ALLOWED_ORIGINS` from `src/config.ts`, with no wildcard and never accepting `null`.
  - Require `X-Atlas-Request` to be exactly `1`.
  - Throw `TransportError` with `origin_not_allowed` or `csrf_header_missing`, in that order (research R7).
- [ ] T014 [P] [US1] Implement `verifyProof({ headers, method, path, rawBody, allowedOrigins, now })` in `apps/atlas-services/api-gateway/src/transport/proof.ts`:
  - Use `jose.jwtVerify(proof, EmbeddedJWK, { typ: "dpop+jwt", algorithms: ["ES256"] })` (research R2).
  - Enforce `data-model.md` `DpopProof.header.typ`, `DpopProof.header.alg`, `DpopProof.header.jwk`, `DpopProof.htm`, `DpopProof.htu`, `DpopProof.iat`, `DpopProof.jti` and `DpopProof.bh`.
  - Task-specific additions: build the expected `htu` only from a configured allowed origin plus the raw request path with the query removed, never from `Host` or `X-Forwarded-*`. Compute `bh` over the exact raw body bytes and compare it in constant time.
  - Return the derived `jkt` (RFC 7638) and the `iat` and `jti` claims.
  - Map failures to `proof_missing`, `proof_invalid`, `proof_method_mismatch`, `proof_url_mismatch`, `proof_expired` and `proof_body_mismatch`. jose error text must never reach the response.
- [ ] T015 [US1] Wire the US1 pipeline into `apps/atlas-services/api-gateway/src/transport/index.ts` (depends on T004, T013, T014):
  - An `onRequest` hook runs `checkOrigin`.
  - A `preValidation` hook runs `verifyProof`, then `replayStore.claim(jkt, jti, ttl)` per `data-model.md` `ReplayEntry.ttl`. A `false` claim raises `proof_replayed`.
  - Set `request.secure = Object.freeze({ jkt, body: undefined })`, citing `data-model.md` `SecureContext.jkt` and `SecureContext.body`, and set `request.body = undefined`.
  - Expose nothing else to routes (R-225-5).
- [ ] T016 [US1] Write the US1 cases of `apps/atlas-services/api-gateway/test/transport/negative-matrix.test.ts` (AC-225-1), each run through `buildApp`:
  - missing proof → 401 `proof_missing`;
  - reused proof → 401 `proof_replayed`;
  - wrong URL → 401 `proof_url_mismatch`;
  - `bh` on a bodyless request → 401 `proof_body_mismatch`;
  - bad origin → 403 `origin_not_allowed`;
  - missing CSRF header → 403 `csrf_header_missing`;
  - plaintext JSON body → 415 `envelope_required`.

  For each case, assert the exact `{ error: { code, message } }` body, that `WWW-Authenticate` is absent, and that the route call count is 0. Add the positive bodyless GET/DELETE case (quickstart scenario 3 without a body).

**Checkpoint**: US1 is fully functional and testable on its own. No request body can reach a route.

---

## Phase 4: User Story 2 - End-to-end encrypted request bodies with key rotation (Priority: P2)

**Goal**: POST, PUT and PATCH bodies are accepted only as envelopes. An envelope is decrypted with the gateway's current or previous key and bound to the proof. Routes get the decrypted object, with `ts` and `nonce` removed. Envelopes to a retired key get 409 `unknown_kid`.

**Independent Test**: A valid proof-bound envelope POST reaches the test route with `request.secure.body` equal to the payload minus `ts` and `nonce`, and `request.body` is `undefined` (quickstart scenario 3). After `rotate()`, an envelope to the old kid is accepted. After `retire()`, it gets 409 `unknown_kid` (quickstart scenario 4).

### Tests for User Story 2 ⚠️

- [ ] T017 [P] [US2] Write `apps/atlas-services/api-gateway/test/transport/envelope.test.ts`. Include passing and failing cases for these fields in `data-model.md`: `Envelope.v`, `Envelope.kid`, `Envelope.B`, `Envelope.iv`, `Envelope.A` and the Envelope AAD (a wrong method, path or kid fails), plus the extra-field and 64 KiB limits. Also check:
  - `DecryptedPayload` binding: a payload that isn't an object, an array, `null`, `ts !== iat` and `nonce !== jti` each give `envelope_invalid`.
  - An unknown kid gives `unknown_kid` before any unwrap is attempted (use a spy on the keyring double).
- [ ] T018 [P] [US2] Write `apps/atlas-services/api-gateway/test/transport/rotation.test.ts` (AC-225-3). Using the keyring double's transitions from `data-model.md` (GatewayKeyring):
  1. Encrypt to kid A.
  2. `rotate()`, so A becomes `previous`, and check that the envelope is accepted.
  3. `retire()` A and check that the envelope gets 409 `unknown_kid`.

  Then assert that the response shape follows R-225-6, `{ error: { code: "unknown_kid", message } }`. Do not test for the flat shape the client expects (see Open issues).

### Implementation for User Story 2

- [ ] T019 [US2] Implement `openEnvelope(raw, { htm, pathname, iat, jti }, keyring)` in `apps/atlas-services/api-gateway/src/transport/envelope.ts` (depends on T005):
  - Parse the JSON and enforce `data-model.md` `Envelope.v`, `Envelope.kid`, `Envelope.B`, `Envelope.iv`, `Envelope.A` and the Envelope AAD and extra-field rules.
  - Resolve `kid` with `findKey` before any crypto, and throw `unknown_kid` if it is not found.
  - Unwrap `B` with `crypto.subtle.unwrapKey` (RSA-OAEP, SHA-256) and decrypt `A` with AES-256-GCM using a 128-bit tag.
  - Enforce the `data-model.md` `DecryptedPayload` rules (`ts`/`nonce` binding, then removal).
  - Return a frozen copy of the payload. All other failures give `envelope_invalid` with no crypto error text.
- [ ] T020 [US2] Extend `apps/atlas-services/api-gateway/src/transport/index.ts` (depends on T015, T019):
  - Register a parser for `application/atlas-envelope+json` with `parseAs: "string"` and `bodyLimit` 65536. An over-limit body maps to 413 `envelope_too_large`.
  - A body on any method other than POST, PUT or PATCH gives `envelope_required`.
  - Pass the raw string to `verifyProof` as `rawBody` for `bh`.
  - After a successful replay claim, call `openEnvelope` and set `request.secure.body` per `data-model.md` `SecureContext.body`.
  - A bodyless POST, PUT or PATCH stays allowed, with `body: undefined` (research R4).
  - Keep the order from the `data-model.md` request state machine.
- [ ] T021 [US2] Add the US2 cases to `apps/atlas-services/api-gateway/test/transport/negative-matrix.test.ts` (AC-225-1, depends on T016):
  - wrong body hash on a real envelope → 401 `proof_body_mismatch`;
  - envelope to an unknown kid (wrong key) → 409 `unknown_kid`;
  - envelope with a tampered `A`, `iv` or AAD → 400 `envelope_invalid`;
  - body over 64 KiB → 413 `envelope_too_large`;
  - envelope on GET or DELETE → 415 `envelope_required`;
  - replay store outage → 503 `transport_unavailable`.

  Add the positive encrypted POST case (quickstart scenario 3). For every rejection, assert that the route call count is 0.

**Checkpoint**: US1 and US2 both work independently. Plaintext bodies are impossible inside `/api`.

---

## Phase 5: User Story 3 - Key discovery and real-client interoperability (Priority: P3)

**Goal**: `GET /api/crypto/keys` publishes the current and previous public keys without the transport pipeline. The shipped `@atlas/pure-utils/request/secure` client completes an encrypted, proof-bound request against the running gateway.

**Independent Test**: Quickstart scenario 1 (`GET /api/crypto/keys` with no headers returns 200 and the contract shape and headers) and scenario 5 (the real client against the gateway on `http://127.0.0.1:<port>`, with the echoed `jkt` equal to the client key's thumbprint).

### Tests for User Story 3 ⚠️

- [ ] T022 [P] [US3] Add route cases to `apps/atlas-services/api-gateway/test/transport/keys.test.ts` (depends on T010; R-225-1):
  - A request with no headers returns 200 with `keys[0]` as current and previous second only while it is unretired.
  - Each key has `kty: "RSA"`, `alg: "RSA-OAEP-256"`, `use: "enc"` and a 3072-bit `n`, and no private members.
  - The response has `Cache-Control: public, max-age=300` and `Content-Type: application/json`, and no CORS headers.
  - No `DPoP`, `Origin` or CSRF header is needed.
  - A non-GET method gets Fastify's default 404/405, not a transport code.
- [ ] T023 [P] [US3] Write `apps/atlas-services/api-gateway/test/transport/client-cross.test.ts` (AC-225-2):
  - Start the gateway with an in-memory keyring and `MemoryReplayStore` on a loopback ephemeral port, with `AUTH_ALLOWED_ORIGINS` set to `http://127.0.0.1:<port>`.
  - Use the real packed-tarball client: `createRequest().use(encryptBody()).use(dpop(key))` with an in-memory P-256 `DeviceKey`, and add `X-Atlas-Request: 1` explicitly (research R7).
  - Assert that an encrypted POST and a bodyless GET both complete, and that the echoed `jkt` equals the client key's RFC 7638 thumbprint.

### Implementation for User Story 3

- [ ] T024 [US3] Add `keysRoute(fastify, { keyring })` to `apps/atlas-services/api-gateway/src/transport/keys.ts`. It serves `GET /crypto/keys` with `{ keys: [toPublicJwk(current), toPublicJwk(previous)?] }`, with current first and the headers from `contracts/http-api.md`. It reads `data-model.md` `GatewayKeyring.current` and `GatewayKeyring.previous` on every request so that rotation is reflected.
- [ ] T025 [US3] Register `keysRoute` in `apps/atlas-services/api-gateway/src/server.ts` under prefix `/api` but **outside** the transport plugin's encapsulated scope. It is the only `/api` route exempt from R-225-2 to R-225-4 (depends on T007, T024).

**Checkpoint**: All three stories are independently functional, and the client and gateway interoperate.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Fail-closed review, logging hygiene and hosted-CI validation

- [ ] T026 [P] Review every module in `apps/atlas-services/api-gateway/src/transport/` (`index.ts`, `proof.ts`, `origin.ts`, `envelope.ts`, `replay.ts`, `keys.ts`, `errors.ts`) for fail-closed behavior (G-3):
  - Every `catch` maps to a fixed code, and no path defaults to allow.
  - Comparisons use constant time where secrets or hashes are compared.
  - No log line contains a proof, envelope, body, kid or key material (plan Constraints).
- [ ] T027 [P] Check the existing GitHub-hosted workflow for `apps/atlas-services/api-gateway/` under `.github/workflows/`:
  - It runs on changes to both `apps/atlas-services/api-gateway/` and `packages/utils/pure-utils/` (spec Risks).
  - It provides the disposable Redis service as `ATLAS_TEST_REDIS_URL` (quickstart prerequisites).

  Change only that job's triggers or services, and make no GCP or infrastructure changes. If GCP changes turn out to be needed, stop and follow repository policy.

- [ ] T028 Validate quickstart scenarios 1–7 from `.specify/features/225-secure-transport/quickstart.md` **only** through the hosted CI job (`npm ci` and `npm test` in `apps/atlas-services/api-gateway/`). If hosted Actions is unavailable, queue or escalate. Never run them on local compute, `atlas-sandbox` or the GKE cluster.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup and blocks all stories. T006 needs T003. T007 needs T004, T005 and T006.
- **US1 (Phase 3)**: Depends on Foundational.
- **US2 (Phase 4)**: Depends on Foundational and on US1's `index.ts` pipeline (T015), because the envelope runs after the proof and replay claim and is bound to `iat`/`jti`.
- **US3 (Phase 5)**: The keys route (T022, T024, T025) needs only Foundational. The cross-test T023 needs US1 and US2 complete.
- **Polish (Phase 6)**: After all stories.

### User Story Dependencies

```text
Setup → Foundational ─┬─→ US1 (P1) ──→ US2 (P2) ──┐
                      └─→ US3 keys route ─────────┴─→ US3 cross-test (T023) → Polish
```

### Within Each User Story

- Write the tests first and confirm they fail.
- Build the leaf modules (`origin.ts`, `proof.ts`, `envelope.ts`) before wiring them into `index.ts`.
- `negative-matrix.test.ts` is shared and edited in order: T016, then T021.
- `index.ts` is edited in order: T006, then T015, then T020.
- `keys.ts` is edited in order: T005, then T024.
- `keys.test.ts` is edited in order: T010, then T022.
- `server.ts` is edited in order: T007, then T025.

### Parallel Opportunities

- Phase 2: T003, T004, T005 and T008 can run in parallel. After that, T009 (needs T004 and T008) and T010 (needs T005) can run in parallel with each other.
- US1: T011 and T012 can run in parallel, then T013 and T014.
- US2: T017 and T018 can run in parallel.
- US3: T022 and T023 can run in parallel. T024 can start as soon as Phase 2 is done, in parallel with US1 and US2.
- Polish: T026 and T027 can run in parallel.

---

## Parallel Example: User Story 1

```bash
# Tests first, together:
Task: "T011 origin tests in apps/atlas-services/api-gateway/test/transport/origin.test.ts"
Task: "T012 proof tests in apps/atlas-services/api-gateway/test/transport/proof.test.ts"

# Then the two leaf modules, together:
Task: "T013 checkOrigin in apps/atlas-services/api-gateway/src/transport/origin.ts"
Task: "T014 verifyProof in apps/atlas-services/api-gateway/src/transport/proof.ts"
```

## Parallel Example: User Story 2

```bash
Task: "T017 envelope tests in apps/atlas-services/api-gateway/test/transport/envelope.test.ts"
Task: "T018 rotation test in apps/atlas-services/api-gateway/test/transport/rotation.test.ts"
```

## Parallel Example: User Story 3

```bash
Task: "T022 keys route tests in apps/atlas-services/api-gateway/test/transport/keys.test.ts"
Task: "T023 client cross-test in apps/atlas-services/api-gateway/test/transport/client-cross.test.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 and Phase 2. The `/api` scope is already fail-closed for bodies.
2. Phase 3 (US1). Every `/api` request is now device-bound, origin-checked and replay-protected.
3. **Stop and validate** in hosted CI: `origin.test.ts`, `proof.test.ts` and the US1 negative matrix.

### Incremental Delivery

1. Add US2 to get encrypted bodies and rotation (AC-225-1 complete, AC-225-3).
2. Add US3 to get key discovery and the real-client cross-test (R-225-1, AC-225-2).
3. Finish Polish and run the full quickstart in hosted CI.

Merging and deploying stay behind the existing gates (G-5, repository policy). This task list grants no merge authority.

---

## Open issues (carried from plan.md; not resolved by these tasks)

1. **`unknown_kid` shape**: The tasks follow R-225-6, `{ error: { code, message } }`. The shipped client retries only on `{ error: "unknown_kid" }`, so its retry after a retired key won't fire. The fix is owned by `@atlas/pure-utils` (G-6) and is outside this feature. It needs an owner decision. No task here changes the client or the spec.
2. **`htu` reading of "full external URL"**: T014 implements the RFC 9449 reading (origin + path, no query), per research R1.
3. **Client docs link**: `packages/utils/pure-utils/docs/request.md` links to the wrong gateway path. This is informational and outside this feature.

## Notes

- [P] tasks touch different files and have no dependencies on incomplete tasks.
- Field rules come from `data-model.md`. Tasks cite them instead of restating them.
- Never commit generated keys, `.env` files or test secrets (G-2).
