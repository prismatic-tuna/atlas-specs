# Quickstart: validating the account REST API

Validation guide for [plan.md](./plan.md). Per the Atlas constitution (G-1),
**every command below runs on a GitHub-hosted Actions runner** in the
gateway's job, not on local compute, the retired `atlas-sandbox` VM, or the
shared GKE cluster. The steps describe what the CI job runs and what it must
observe.

## Prerequisites (CI job)

- `ubuntu-latest` hosted runner, Node 24.
- The api-gateway shell with its session store and the request security
  pipeline already present in `apps/atlas-services/api-gateway/`.
- `@atlas/pure-utils` packed tarball at the `file:` path recorded in
  `package.json` (needed for Scenario 4).
- A `redis` service container on `localhost:6379` and
  `ATLAS_TEST_REDIS_URL=redis://localhost:6379` (open item O-9).
- No secrets: the AuthService double generates passwords and tokens per run.

## Scenario 1 — Install and run the suite

```bash
cd apps/atlas-services/api-gateway
npm ci
npm test
```

Expected: exit 0; the Redis session suite is reported as **run**, not
skipped.

## Scenario 2 — Contract tests against `openapi.yaml` (AC-220-1, AC-220-4)

Covered by `src/auth/routes.contract.test.ts`. Expected:

- the document validates as OpenAPI 3.1;
- every response from every case matches
  [contracts/http-api.md](./contracts/http-api.md) via the document, with
  `Cache-Control: no-store` on all of them;
- login's `Set-Cookie` has `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/` and
  a 43-character opaque value, and no token appears in any body;
- the coverage check reports every documented status exercised.

## Scenario 3 — Session lifecycle on Memory and Redis (AC-220-2)

Covered by `src/auth/testing/session-suite.ts`, run by
`sessions.memory.test.ts` and `sessions.redis.test.ts`. Expected outcomes:

| Case                                                              | Expected                                                              |
| ----------------------------------------------------------------- | --------------------------------------------------------------------- |
| 29 min idle after a `/api/me` call                                | session alive                                                         |
| 31 min with only `/api/auth/session` calls                        | 401, session deleted                                                  |
| `/api/me` twice within 60 s                                       | one store write                                                       |
| 7 days of activity every 10 min                                   | 401 at the absolute limit                                             |
| refresh token expires before idle/absolute                        | 401 at refresh expiry                                                 |
| 10 parallel `/api/me` with an expired access token                | exactly one `refresh` at the double; `reuseDetected = 0`; all succeed |
| refresh fails `unavailable` / `deadline` / `internal` / `unknown` | 503 / 504 / 502 and session deleted                                   |
| refresh fails `unauthenticated`                                   | 401 and session deleted                                               |
| request with a different `jkt`                                    | 401, session kept                                                     |

## Scenario 4 — End to end with the real client (AC-220-3)

Covered by `src/auth/e2e.integration.test.ts`: the gateway listens on
loopback with the pipeline, the Memory store and the AuthService double; the
real `@atlas/pure-utils/request/secure` client (IndexedDB via
`fake-indexeddb`) logs in, reads `/api/me` with `X-Tenant-ID`, and logs out.
Expected: 200, 200, 204, and `/api/auth/session` returns 401 afterwards.

## Scenario 5 — Logout and revocation retry (R-220-7)

Covered by `src/auth/revocations.test.ts` and the logout route tests with a
fake clock: AuthService `logout` failing → 204 returned, session already
gone, retry after 15 s, no retry after refresh expiry, queue capped at 128.
