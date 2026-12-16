# Implementation Plan: Secure transport

**Branch**: `225-secure-transport` (feature id; not checked with git) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/225-secure-transport/spec.md`.
That file is a symlink to the approved spec and must not be edited.

## Summary

A Fastify plugin in `apps/atlas-services/api-gateway/src/transport/` runs
before every `/api` route except `GET /api/crypto/keys`. It checks, in order:

1. origin and CSRF;
2. the DPoP proof (ES256 P-256 signature, `htm`, `htu`, `iat`, `bh`), then
   the replay claim;
3. the envelope: the RSA-OAEP-256 wrapped AES-256-GCM key is unwrapped and
   the body is decrypted, bound to the proof's `iat` and `jti`.

Routes get only `{ jkt, body }`. `GET /api/crypto/keys` publishes the current
and previous RSA public JWKs. The wire format matches the browser client in
`@atlas/pure-utils/request/secure` as it ships today
([wire-protocol.md](contracts/wire-protocol.md)).

## Technical Context

**Language/Version**: TypeScript (strict, ESM) on Node 24

**Primary Dependencies**:

- Fastify 5
- jose 6 (DPoP JWS verification, RFC 7638 thumbprint)
- `node:crypto` WebCrypto (RSA-OAEP-256 unwrap, AES-256-GCM)

**Storage**: No persistent data. The replay cache uses a `ReplayStore` with
Memory and Redis implementations, the same backend as the session store
(research R3).

**Testing**: Vitest via `npm test` in `apps/atlas-services/api-gateway/`.
There is also an integration cross-test with the packed `@atlas/pure-utils`
client. Everything runs on GitHub-hosted Actions only.

**Target Platform**: Linux container (the gateway), behind a TLS-terminating
proxy or CDN.

**Project Type**: Web service, as a module of the existing api-gateway.

**Performance Goals**: None set by the spec. Per request there is one ECDSA
verify, one Redis `SET NX`, and on body requests one RSA-3072 unwrap. The
body limit is 64 KiB to bound that work.

**Constraints**:

- fail closed (G-3);
- no proof, body or key data in logs;
- error messages fixed per code (R-225-6);
- must accept the shipped client's exact format.

**Scale/Scope**: 4 source files plus a plugin entry, a replay store, tests,
and one public route.

No NEEDS CLARIFICATION items remain. Research R1–R10 resolve all of them.
One cross-project contract conflict remains, and the gateway can't resolve it
alone. See **Open issues**.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design._

| Rule                       | Pre-design | Post-design | Evidence                                                                                                                                                                            |
| -------------------------- | ---------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ✅         | ✅          | All validation runs in the hosted CI job from the spec's Assumes ([quickstart](quickstart.md)). The plan ran no builds or tests.                                                    |
| G-2 No secrets in Git      | ✅         | ✅          | Test keys are generated in memory. Production keys come from the existing key provider (secret mount). Logs exclude proofs and bodies.                                              |
| G-3 Fail closed            | ✅         | ✅          | An empty origin list rejects everything. A replay store outage gives 503. Keys that aren't 3072-bit stop startup. Unknown kids are rejected. Parser removal keeps plaintext out.    |
| G-4 Additive cloud IAM     | N/A        | N/A         | No infrastructure or GCP changes. The infra instructions are not triggered.                                                                                                         |
| G-5 Approval gates         | N/A        | N/A         | No deploys. Merge and deploy gates are unchanged.                                                                                                                                   |
| G-6 One owner per contract | ✅         | ⚠           | The gateway owns the wire and error contract ([contracts/](contracts/)). The shipped client's `unknown_kid` check disagrees with R-225-6 (Open issue 1). The owner needs to decide. |
| G-7 Reproducible builds    | ✅         | ✅          | jose is pinned via the committed `package-lock.json`. No new runtime dependency beyond the spec's Stack.                                                                            |
| G-8 One spec, one concern  | ✅         | ✅          | The work stays inside the transport concern. Account routes, key storage and service-to-service encryption are untouched.                                                           |

**Gate result**: PASS. The G-6 warning is a documented conflict between two
existing artifacts, not a violation added by this design. It doesn't block
any requirement or AC as written (AC-225-1, AC-225-2 and AC-225-3 all pass).
It does block the client's rotation retry path in production.

## Project Structure

### Documentation (this feature)

```text
.specify/features/225-secure-transport/
├── spec.md              # symlink → specs/225-secure-transport.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── http-api.md      # GET /api/crypto/keys, required headers, route-facing type
│   ├── wire-protocol.md # proof + envelope v1
│   └── errors.md        # fixed codes and statuses
└── tasks.md             # Phase 2 (/speckit-tasks — not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/api-gateway/
├── src/
│   ├── server.ts              # (existing) register keys route + transport plugin under /api
│   ├── config.ts              # (existing) AUTH_ALLOWED_ORIGINS already validated
│   ├── crypto/                # (existing) key provider / keyring: consumed, not changed
│   └── transport/
│       ├── index.ts           # Fastify plugin: parser scoping, hook order, request.secure, error mapping
│       ├── errors.ts          # code → status + fixed message (contracts/errors.md)
│       ├── proof.ts           # DPoP verification, jkt, bh, freshness
│       ├── replay.ts          # ReplayStore interface, Memory + Redis (SET NX PX)
│       ├── origin.ts          # Origin + X-Atlas-Request checks
│       ├── envelope.ts        # kid lookup, unwrap, decrypt, ts/nonce bind, strip
│       └── keys.ts            # GET /api/crypto/keys + startup key validation
└── test/transport/
    ├── proof.test.ts  origin.test.ts  envelope.test.ts  keys.test.ts
    ├── negative-matrix.test.ts     # AC-225-1
    ├── rotation.test.ts            # AC-225-3
    └── client-cross.test.ts        # AC-225-2 (real @atlas/pure-utils client)
```

**Structure Decision**: The spec's Design lists four files. This plan adds
`index.ts`, `errors.ts` and `replay.ts` as private helpers inside the same
`src/transport/` directory. The plugin entry, the shared error table and the
replay store are needed so routes see a single pipeline (R-225-5) with fixed
codes (R-225-6) and replica-safe replay checks (R-225-2). Tests follow the
gateway's Vitest layout.

## Open issues (for the spec or contract owner)

1. **`unknown_kid` response shape**:
   - R-225-6 requires `{ error: { code, message } }`.
   - The shipped client retries a rotated key only on `{ error: "unknown_kid" }`.

   The plan follows the spec. To restore the client's retry, the client
   should also accept `error.code`. That change belongs to `@atlas/pure-utils`
   and is outside this feature's directory. Details are in research R6.

2. **"Full external URL" in R-225-2**: The plan reads it as RFC 9449 `htu`
   (origin + path, no query), which is what the client signs. The query
   string is not bound by the proof. Details are in research R1.
3. **Client docs link**: `packages/utils/pure-utils/docs/request.md` links to
   `apps/api-gateway/docs/secure-transport.md`. That path doesn't match the
   gateway location (`apps/atlas-services/api-gateway/`). This is
   informational only; it is outside this feature's directory.

## Complexity Tracking

No constitution violations need justification.
