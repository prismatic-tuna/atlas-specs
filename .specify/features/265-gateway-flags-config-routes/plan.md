# Implementation Plan: api-gateway flags and tenant config routes

**Branch**: `265-gateway-flags-config-routes` | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/265-gateway-flags-config-routes/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

This feature adds three read-only routes to the api-gateway.

- **`GET /api/flags`**: Exchanges the browser session for a short-lived
  flag-service token through `ExchangeFlagsToken`. It calls `Evaluate` and
  returns `{ flags, degraded }` with `private, no-store`. Each session and
  tenant can have a result cached for up to 15 s. A cached result is served
  only after a matching `GetRevision` probe and a session-version recheck.
- **`GET /api/tenant/config`**: Calls `GetConfig`, validates the reply and
  projects it into a body of at most 4 KiB gzipped. It sends a strong SHA-256
  `ETag` and returns 304 for a matching ETag once the session is confirmed
  active.
- **`GET /api/tenant/assets/:assetId`**: Serves content-addressed logos
  without a session, with immutable caching and a sandbox CSP.

The projection and the appearance validator are published as
`@atlas/api-gateway/tenant-config`. Design choices are settled in
[research.md](./research.md).

## Technical Context

**Language/Version**: Node 24, TypeScript 7

**Primary Dependencies**: Fastify 5, @grpc/grpc-js 1.14 (AuthService and
feature-flag-service clients), jose 6 (reads `exp` from the token only, does
not verify), node-redis 6, `@atlas/pure-utils/branding`

**Storage**: Redis holds the flag result cache, with a TTL of
`min(15 s, token exp, session exp)`. Flags tokens are kept in a separate
in-process bounded LRU. Nothing is stored durably.

**Testing**: Vitest 5 using Fastify `inject()`, fake gRPC clients and a Redis
fake. OpenAPI contract tests run against `openapi.yaml`. Everything runs on
GitHub-hosted Actions.

**Target Platform**: Linux containers running the existing api-gateway
service.

**Project Type**: Web service. The routes are a module inside the existing
gateway, which also gains one library export.

**Performance Goals**: Portal polling is served mostly from the cache. A cache
hit costs one `GetRevision`, plus one `ExchangeFlagsToken` only when the token
cache misses. Each request makes at most one RPC of each kind and never
retries.

**Constraints**: Tenant config ≤ 4096 bytes gzipped. Label ≤ 4096 chars.
Assets are 1 B to 256 KiB. The cache revision and flags token never leave the
gateway. All failures fail closed.

**Scale/Scope**: 3 routes, 4 source files, an `openapi.yaml` update, 1 package
export and the matching tests.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                                   | Status | How the plan complies                                                                                                                                                                               |
| -------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only                     | PASS   | All tests and the build run with `npm test` / `npm run build` on GitHub-hosted Actions ([quickstart](./quickstart.md)). Nothing runs on agent compute or the shared GKE cluster.                    |
| G-2 No secrets in Git                  | PASS   | Tests use fakes. Tokens are never logged or persisted. Config comes from deploy-time configuration, not committed files.                                                                            |
| G-3 Fail closed                        | PASS   | Missing config fails startup. Unknown statuses → 503. A failed probe never serves the cache. Projection failures → 503. Bad asset ids → 404.                                                        |
| G-4 Additive cloud IAM                 | N/A    | No infrastructure or IAM change. Redis access uses the gateway's existing connectivity. If tasks find that a GCP change is needed, they must follow `infra/atlas-terraform/AGENTS.md`.              |
| G-5 Approval gates                     | PASS   | Rollout order (R-265-10) runs only through the approval-gated deploy. Merging grants no deploy.                                                                                                     |
| G-6 One owner per contract             | PASS   | The gateway owns `openapi.yaml` entries and `./tenant-config`. The `EvaluationStatus` enum and the appearance validator are consumed from their owners. The gateway has no flag catalog of its own. |
| G-7 Reproducible builds                | PASS   | No new dependencies beyond the spec's Stack. The lockfile is committed. The deploy uses the image digest.                                                                                           |
| G-8 One spec, one concern              | PASS   | The plan names concrete artifacts only and does not relate this feature to other specs.                                                                                                             |
| Atlas Execution and Merge Requirements | PASS   | Checks run on hosted runners only. The plan grants no merge authority.                                                                                                                              |

**Post-design re-check (after Phase 1)**: PASS. The contracts and data model add
no dependency, infrastructure or cross-project import beyond those above.
Nothing needs a Complexity Tracking entry.

## Project Structure

### Documentation (this feature)

```text
.specify/features/265-gateway-flags-config-routes/
├── spec.md              # symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── openapi-routes.yaml        # fragment to merge into openapi.yaml
│   └── tenant-config-export.md    # @atlas/api-gateway/tenant-config surface
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/api-gateway/
├── package.json                    # + exports["./tenant-config"]
├── openapi.yaml                    # + /api/flags, /api/tenant/config, /api/tenant/assets/{assetId}
└── src/
    ├── flags/
    │   ├── route.ts                # GET /api/flags: exchange, revision-checked cache, status mapping
    │   └── route.test.ts
    └── tenant-config/
        ├── index.ts                # package export entry (projection + validateAppearance)
        ├── route.ts                # GET /api/tenant/config: GetConfig, ETag/304
        ├── route.test.ts
        ├── projection.ts           # validation, projection, 4 KiB gzip budget, ETag
        ├── projection.test.ts
        ├── assets.ts               # GET /api/tenant/assets/:assetId
        └── assets.test.ts
```

**Structure Decision**: Use the Design section's layout inside the existing
api-gateway. Two files are added that the Design does not list:

- `src/tenant-config/index.ts`, so the package export has a framework-free
  entry point (R-265-11).
- The co-located `*.test.ts` files.

The OpenAPI contract tests go in the gateway's existing contract-test suite.

## Implementation outline (input to `/speckit-tasks`)

1. **Contracts first**: merge [contracts/openapi-routes.yaml](./contracts/openapi-routes.yaml)
   into `openapi.yaml` and add failing contract tests (AC-265-6).
2. **Projection** (pure): `projection.ts` and `index.ts`, the export map and
   unit tests (R-265-7, R-265-11).
3. **Config route**: `GetConfig`, projection, ETag, `If-None-Match` and the
   session recheck before 304 (R-265-1, R-265-8).
4. **Asset route**: id regex, `GetPublishedLogo`, size, type and hash checks,
   headers. Registered outside the session pipeline (R-265-9).
5. **Flags route**: the dedicated token cache, the exchange mapping, the
   `Evaluate` mapping, the Redis result cache with the probe protocol and the
   flags device-proof bucket (R-265-2 to R-265-6).
6. **Config validation** at startup for deadlines, TTL ceiling, capacity and
   Redis URL (G-3).
7. **Rollout notes** for the approval-gated deploy in the order AuthService →
   flag service → gateway, with rollback in reverse (R-265-10).

## Complexity Tracking

No constitution violations, so no entries.
