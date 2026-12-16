# SPEC-200: api-gateway skeleton

| Field    | Value                                                                |
| -------- | -------------------------------------------------------------------- |
| Status   | Draft                                                                |
| Phase    | Services                                                             |
| Assumes  | `@atlas/pure-utils` available as a packed tarball (for `./branding`) |
| Delivers | `apps/atlas-services/api-gateway/` (standalone npm project)          |

## Context

The gateway is the portal's backend-for-frontend (BFF): the only service the
browser talks to. It holds sessions server-side, so tokens never reach the
browser, and it calls internal services on the user's behalf. This spec builds
the runnable shell (configuration, health, session storage, key management)
with no account routes and no AuthService client yet.

## Goals

- A Fastify server that starts, reports health and refuses unsafe
  configuration.
- A session store contract with Memory and Redis implementations.

## Out of scope

- Account REST routes and the request security pipeline.
- The container image.
- gRPC clients and generated code.
- Tenant config and flag routes.

## Requirements

| ID      | Requirement                                                                                                                                                                                                             |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-200-1 | The gateway MUST be a standalone npm project (own `package.json` and `package-lock.json`) on Node 24 with Fastify 5, TypeScript strict mode and ESM.                                                                    |
| R-200-2 | Configuration MUST come from environment variables, validated at startup into a typed object. Invalid or missing required values MUST stop startup with a message naming the variable, never the value.                 |
| R-200-3 | In production (`NODE_ENV=production`) the gateway MUST require explicit `ATLAS_SESSION_STORE`, `AUTH_ALLOWED_ORIGINS` and TLS settings for every non-loopback upstream; defaults apply only outside production.         |
| R-200-4 | `GET /healthz` MUST return `{ "status": "ok" }` without touching dependencies. A separate readiness check MUST fail while the session store is unreachable.                                                             |
| R-200-5 | The session store interface MUST support get, conditional create, compare-and-set update, delete, and per-session locks with expiry. Memory and Redis MUST pass one shared contract test suite.                         |
| R-200-6 | Redis MUST use `rediss://` except on loopback and a configurable key prefix (default `atlas:sess:`). The gateway MUST NOT start if Redis is configured but unavailable.                                                 |
| R-200-7 | The gateway MUST hold an RSA-OAEP-256 encryption key pair through a key-provider interface (development: generated or loaded from a PEM path; production: a secret mount), with current and previous keys for rotation. |
| R-200-8 | Logs MUST be structured JSON and MUST NOT contain cookies, tokens, proofs, request bodies or membership lists.                                                                                                          |

## Design

```
api-gateway/
├── package.json  package-lock.json  tsconfig.json  vitest.config.ts
└── src/
    ├── main.ts            # read config, build server, listen
    ├── server.ts          # Fastify instance, plugins, /healthz, /readyz
    ├── config.ts          # env → typed config, fail fast
    ├── sessions/          # store interface, memory, redis, contract tests
    └── crypto/            # key provider, keyring
```

> **D-200-1** Server-side sessions with an opaque cookie (BFF pattern).
> _Reason:_ tokens stay out of the browser, so XSS can't steal them; the
> gateway can revoke centrally. Rejected: tokens in browser storage.

> **D-200-2** Redis for multi-replica sessions; Memory only for one replica.
> _Reason:_ Memory loses sessions on restart and can't be shared.

> **D-200-3** No GraphQL endpoint. Health is `/healthz` and readiness is
> `/readyz`. _Reason:_ GraphQL would serve no product feature. Rejected: a
> GraphQL health query.

## Acceptance criteria

| ID       | Check                                                                                       | How it runs                                                      |
| -------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| AC-200-1 | Typecheck, lint and unit tests pass                                                         | `npm ci && npm test` in `apps/atlas-services/api-gateway/`       |
| AC-200-2 | The session store contract passes on Memory, and on Redis using a Redis service container   | `npm test` with `ATLAS_TEST_REDIS_URL` set to a disposable Redis |
| AC-200-3 | Startup fails with a clear message for each missing production variable (table-driven test) | unit tests                                                       |
| AC-200-4 | A log-redaction test confirms no secret field appears in logs                               | unit tests                                                       |

## Risks

| Risk                                                    | Mitigation                                      |
| ------------------------------------------------------- | ----------------------------------------------- |
| Session store semantics differ between Memory and Redis | One contract suite runs against both (R-200-5). |
