# Implementation Plan: Public REST API (account endpoints and sessions)

**Branch**: `220-rest-api` (feature name reported by `setup-plan.sh`; git not run) | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/220-rest-api/spec.md` (symlink to the approved spec; not edited)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add the account REST API to the api-gateway at
`apps/atlas-services/api-gateway/`: four routes (`POST /api/auth/login`,
`GET /api/auth/session`, `GET /api/me`, `POST /api/auth/logout`) registered as
one Fastify plugin behind the request security pipeline, a server-held
session lifecycle on the gateway's existing session store (opaque `atlas_sid`
cookie, 30-minute idle / 7-day absolute / refresh-expiry deadlines,
once-a-minute activity writes), per-session locked refresh and token
exchange with delete-on-ambiguous-failure, delete-then-revoke logout with a
bounded 15-second retry queue, one error shape with fixed codes and upstream
status mapping, and an OpenAPI 3.1 document (`openapi.yaml`) that every
route response is validated against. AuthService is reached only through a
TypeScript interface; tests use an in-process double.

## Technical Context

Source: the spec's **Stack** field and **Design** section (user input: "Use
the Stack field and Design section of spec.md as the technical context").
Resolutions are in [research.md](./research.md).

**Language/Version**: TypeScript 7 (strict, ESM) on Node 24

**Primary Dependencies**: Fastify 5 (existing). Contract-test tooling not
named by the Stack, added as exact-pinned dev dependencies: `yaml`,
`ajv` (2020-12 build) + `ajv-formats`, `@seriousme/openapi-schema-validator`,
`fake-indexeddb` (research R-10, R-13; open item O-6). `@atlas/pure-utils`
tarball (already a gateway dependency) supplies `./request/secure` for the
end-to-end test. No gRPC packages (wire protocol out of scope).

**Storage**: The gateway's `SessionStore` (Memory or Redis) — records hold an
`AccountSession` ([data-model.md](./data-model.md)); per-session locks from
the same store

**Testing**: Vitest 5 — route tests via `fastify.inject` with OpenAPI
response validation (AC-220-1, AC-220-4); a session suite run on Memory and on
Redis when `ATLAS_TEST_REDIS_URL` is set (AC-220-2); a loopback integration
test with the real secure client (AC-220-3)

**Target Platform**: Linux server, Node 24; checks on GitHub-hosted Actions
with a Redis service container

**Project Type**: web-service (routes added to an existing standalone npm project)

**Performance Goals**: None stated. Lock wait bounded at 3 s (research R-15)

**Constraints**: Tokens never leave the gateway; every account response
`Cache-Control: no-store`; fail closed when the pipeline context, session,
tenant header or store is missing; activity persisted at most once a minute;
no automatic retry of login/refresh/logout calls except the logout
revocation queue

**Scale/Scope**: 4 routes, 1 OpenAPI document, ~12 source files in
`src/auth/`, 1 AuthService interface + test double

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Gate       | Rule                                         | Pre-research       | Post-design        | Notes                                                                                                                                                                                                                                                            |
| ---------- | -------------------------------------------- | ------------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1        | Hosted CI only                               | PASS (conditional) | PASS (conditional) | All AC run in the gateway's GitHub-hosted job (`npm test`). Redis half of AC-220-2 and AC-220-3 depend on that job setting `ATLAS_TEST_REDIS_URL` and providing the `@atlas/pure-utils` tarball — open item O-9. No agent compute, retired VM or shared cluster. |
| G-2        | No secrets in Git                            | PASS               | PASS               | No credentials. Test passwords are generated per run inside the double; tokens are opaque random strings from the double; logs redact tokens/cookies.                                                                                                            |
| G-3        | Fail closed                                  | PASS               | PASS               | No pipeline context → 500; no/expired/foreign-device session → 401; missing/unknown tenant → 403; store or lock unavailable → 503; ambiguous refresh → session deleted; unknown AuthService errors → 502.                                                        |
| G-4        | Additive cloud IAM                           | N/A                | N/A                | No infrastructure change.                                                                                                                                                                                                                                        |
| G-5        | Approval gates                               | PASS               | PASS               | No deploy in scope.                                                                                                                                                                                                                                              |
| G-6        | One owner per contract                       | PASS (open item)   | PASS (open item)   | The gateway owns `openapi.yaml`, the error codes and the session record. The `AuthServiceClient` interface is placed in `src/auth/` because nothing else delivers it — ownership confirmation is O-1.                                                            |
| G-7        | Reproducible builds                          | PASS               | PASS               | New dev dependencies exact-pinned; lockfile regenerated on hosted CI and committed.                                                                                                                                                                              |
| G-8        | One spec, one concern                        | PASS               | PASS               | Plan names artifacts, not other specs.                                                                                                                                                                                                                           |
| Exec/Merge | Hosted runners; explicit merge authorisation | PASS               | PASS               | Grants no merge authority.                                                                                                                                                                                                                                       |

No unjustified violations. Complexity Tracking is empty.

### Open items for the spec owner (do not block planning)

- **O-1 (G-6)**: The spec _assumes_ an AuthService client interface but no
  artifact delivers it. This plan defines it in `src/auth/auth-service.ts`
  ([contract](./contracts/auth-service-client.md)). Confirm ownership.
- **O-2**: The sequence diagram sends "device JWK, proof" to AuthService at
  login; the assumed pipeline exposes only `jkt` and the body. The interface
  takes `jkt` only (research R-1). Decide whether the pipeline must expose
  more.
- **O-3**: No requirement says later requests must present the session's
  `jkt`. This plan enforces it (401 on mismatch, research R-7). Confirm.
- **O-4**: Response bodies for `GET /api/auth/session` and `GET /api/me` are
  not specified; this plan chooses them (research R-8).
- **O-5**: Cookie carries `Max-Age` = time to absolute expiry in addition to
  the R-220-3 attributes (research R-6).
- **O-6**: Dev dependencies not in the Stack (`yaml`, `ajv`, `ajv-formats`,
  `@seriousme/openapi-schema-validator`, `fake-indexeddb`), and the edits to
  `package.json`, `src/server.ts`/`src/main.ts` (plugin registration and
  AuthService client injection) lie outside **Delivers**.
- **O-7**: "Every public endpoint" (Goals) vs. four documented endpoints;
  health and key endpoints are not described here (research R-10).
- **O-8**: The revocation retry queue is in-memory per replica (capacity 128)
  and lost on restart (research R-11).
- **O-9 (G-1)**: The hosted job must set `ATLAS_TEST_REDIS_URL` and stage the
  `@atlas/pure-utils` tarball, otherwise parts of AC-220-2/3 skip.
- **O-10**: Error codes (R-220-8 says "fixed codes") are defined in
  [contracts/errors.md](./contracts/errors.md); AuthService lockout maps to
  429 and `resource_exhausted` to 503 — neither status is named by the spec.

## Project Structure

### Documentation (this feature)

```text
.specify/features/220-rest-api/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
│   ├── http-api.md
│   ├── errors.md
│   ├── auth-service-client.md
│   └── pipeline-context.md
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
apps/atlas-services/api-gateway/
├── openapi.yaml                     # OpenAPI 3.1, info.version 1.0.0 (D-220-2)
├── package.json                     # (outside Delivers, O-6) + exact-pinned dev deps
├── src/server.ts, src/main.ts       # (outside Delivers, O-6) register auth plugin behind the pipeline
└── src/auth/
    ├── index.ts                     # registerAuthRoutes(app, deps): Fastify plugin, no-store hook, error handler
    ├── context.ts                   # verifiedContext(request) → { jkt, body }; fails closed
    ├── cookie.ts                    # parse/serialize/clear atlas_sid
    ├── errors.ts                    # ApiError, codes, AuthServiceError → status mapping, error handler
    ├── auth-service.ts              # AuthServiceClient interface, AuthServiceError, DTO types
    ├── session-model.ts             # AccountSession type, constants, expiryOf(), isExpired()
    ├── sessions.ts                  # SessionManager: create, resolve (expiry + jkt), touch, remove
    ├── session-lock.ts              # withSessionLock(store, id, fn): acquire/poll/release
    ├── tokens.ts                    # TokenBroker: accessToken(session, scope) — refresh/exchange under lock
    ├── revocations.ts               # RevocationQueue: 15 s retries, capacity 128
    ├── schemas.ts                   # runtime request schemas (login body, X-Tenant-ID)
    ├── routes/
    │   ├── login.ts
    │   ├── session.ts
    │   ├── me.ts
    │   └── logout.ts
    ├── testing/                     # test-only; excluded from the build
    │   ├── auth-service-double.ts   # in-process AuthServiceClient with token families + fault injection
    │   ├── pipeline-stub.ts         # sets request.atlas for inject tests; records it ran
    │   ├── openapi.ts               # load + validate document; assertResponse(); coverage tracker
    │   ├── harness.ts               # buildTestApp({ store, clock, double })
    │   └── session-suite.ts         # shared lifecycle suite (AC-220-2)
    ├── *.test.ts                    # unit tests next to each module
    ├── routes.contract.test.ts      # AC-220-1, AC-220-4
    ├── sessions.memory.test.ts      # session-suite on Memory
    ├── sessions.redis.test.ts       # session-suite on Redis (ATLAS_TEST_REDIS_URL)
    └── e2e.integration.test.ts      # AC-220-3 with @atlas/pure-utils/request/secure
```

**Structure Decision**: Everything new lives under `src/auth/` and
`openapi.yaml`, matching **Delivers**. Routes are one plugin so the gateway
can register it inside the pipeline's encapsulation context (R-220-2) with
one call. Tests are co-located as in the rest of the gateway; test helpers sit
in `src/auth/testing/` and are excluded from `tsconfig.build.json`. Existing
code in `apps/api-gateway/src/auth/` may be ported but its error shape
(`{ error: "<code>" }`) and session-response body differ from this plan.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

None.
