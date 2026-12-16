# Quickstart: validating the flags and tenant config routes

**Where it runs**: GitHub-hosted Actions only (G-1). Do not run these checks on
local compute, on a developer VM, or against the shared GKE cluster.

## Prerequisites

- The workflow pins Node 24 and installs with `npm ci` from the committed
  lockfile (G-7).
- Tests use only fakes: fake gRPC clients for AuthService and
  feature-flag-service, and an in-memory Redis fake. They need no secrets and
  no network.

## Run

In `apps/atlas-services/api-gateway/`:

```bash
npm ci
npm test          # Vitest 5: route, projection and OpenAPI contract tests
npm run build     # must emit dist/tenant-config/index.{js,d.ts}
```

## Scenarios and expected outcomes

| #   | Scenario                                                                                                                                       | Expected                                                                                                                 | AC       |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------- |
| 1   | Each `EvaluationStatus` (see [research R4](./research.md#r4-evaluationstatus--http-mapping-and-degraded-defaults)), including an unknown value | 200, 200 + `degraded: true`, 401, 403, 503 `flags_unavailable`. Exactly one `Evaluate` call per request.                 | AC-265-1 |
| 2   | Cached entry, `GetRevision` returns the same revision, same session version                                                                    | Cached flags served. No `Evaluate`.                                                                                      | AC-265-2 |
| 3   | Cached entry, probe returns a different revision                                                                                               | Entry deleted, `Evaluate` called once.                                                                                   | AC-265-2 |
| 4   | Cached entry, probe denied, times out or returns garbage                                                                                       | Cached flags never served (401/403/503). Entry deleted.                                                                  | AC-265-2 |
| 5   | Cached entry, session version bumped after the probe                                                                                           | Not served from cache.                                                                                                   | AC-265-2 |
| 6   | Every `/api/flags` outcome                                                                                                                     | `Cache-Control: private, no-store`. No body or header contains the revision or the flags token.                          | AC-265-3 |
| 7   | Exchange fails                                                                                                                                 | 401/403/503. No second exchange. Session cookie not changed.                                                             | AC-265-3 |
| 8   | Flags device-proof bucket full / duplicate proof                                                                                               | 503 + `Retry-After` / existing denial.                                                                                   | R-265-6  |
| 9   | Config fetched, then repeated with `If-None-Match: <etag>`                                                                                     | 200 + strong ETag, then 304 with no body.                                                                                | AC-265-4 |
| 10  | Config with `If-None-Match` but the session was revoked in between                                                                             | 401, never 304.                                                                                                          | AC-265-4 |
| 11  | Config over 4 KiB gzipped, schema ≠ 1, tenant mismatch, label > 4096, bad appearance                                                           | 503 `tenant_config_unavailable`.                                                                                         | AC-265-4 |
| 12  | `/api/tenant/assets/` with uppercase hex, 63 hex, `.gif`, a path traversal                                                                     | 404 `no-store`, no RPC.                                                                                                  | AC-265-5 |
| 13  | Valid asset id, logo found                                                                                                                     | 200 with media type, `public, max-age=31536000, immutable`, `nosniff`, `sandbox; default-src 'none'`. No session needed. | AC-265-5 |
| 14  | Asset of 0 B, > 256 KiB, hash mismatch, RPC failure                                                                                            | 503 `no-store`.                                                                                                          | AC-265-5 |
| 15  | All responses above                                                                                                                            | Valid against [openapi-routes.yaml](./contracts/openapi-routes.yaml) once merged into `openapi.yaml`.                    | AC-265-6 |
| 16  | `import { projectTenantConfig } from '@atlas/api-gateway/tenant-config'` in a consumer test                                                    | Resolves JS and types. No Fastify or gRPC in the import graph.                                                           | R-265-11 |

## Rollout check (R-265-10)

Deploys go only through the approval-gated deploy (G-5). Order:

1. AuthService with `ExchangeFlagsToken`.
2. feature-flag-service with `GetRevision`.
3. api-gateway with these routes.

Before each step, confirm that the earlier step is live. Roll back in reverse
order: gateway, then flag service, then AuthService.
