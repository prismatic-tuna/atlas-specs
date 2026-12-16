# SPEC-265: api-gateway flags and tenant config routes

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Phase    | Services                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Assumes  | The api-gateway (Node 24, Fastify 5) with cookie sessions, device proofs, the request security pipeline and the JSON error shape; AuthService's `ExchangeFlagsToken` RPC returning a token for audience `atlas-feature-flag-service`; feature-flag-service RPCs `Evaluate`, `GetRevision`, `GetConfig` and `GetPublishedLogo` with the `EvaluationStatus` codes; the appearance validator from `@atlas/pure-utils/branding` |
| Delivers | `apps/atlas-services/api-gateway/src/flags/` (`GET /api/flags`) and `src/tenant-config/` (`GET /api/tenant/config`, `GET /api/tenant/assets/:assetId`), their `openapi.yaml` entries and tests                                                                                                                                                                                                                              |

## Context

Browsers never talk to the flag service. The gateway turns a signed-in
browser session into a short-lived flag-service token, calls the RPC, and
returns a small JSON body. It also serves tenant logos, which are public
files addressed by content hash.

Flag reads are frequent (the portal polls), so the gateway keeps a very
short per-session cache, but only after confirming with the flag service
that the cached answer is still current.

## Goals

- Three read-only routes with the same session and tenant checks as the
  rest of the API.
- Flag responses that are never cached by the browser or shared between
  users.
- A tenant config small enough to load on every tenant switch.

## Out of scope

- Login, sessions and device proofs themselves.
- Writing flags or appearance.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-265-1  | `GET /api/flags` and `GET /api/tenant/config` MUST require the session cookie, a valid device proof and `X-Tenant-ID` matching `^[a-z0-9-]{1,48}$`; no session → 401, a bad or unauthorised tenant → 403.                                                                                                                                                                                                                         |
| R-265-2  | The gateway MUST obtain flag-service tokens only through `ExchangeFlagsToken`, keep separate cache capacity for them, never fall back to another exchange, never rotate or invalidate the browser session because of a flags exchange, and never return the token to the client.                                                                                                                                                  |
| R-265-3  | `GET /api/flags` MUST return exactly `{ flags, degraded }`, where `flags` maps keys to `{ enabled, variant? }`, with `Cache-Control: private, no-store`. `EVALUATION_UNAVAILABLE` MUST return the defaults with `degraded: true`.                                                                                                                                                                                                 |
| R-265-4  | Flag statuses MUST map: invalid, wrong-audience or expired token → 401; identity mismatch or membership denied → 403; anything else → 503 `flags_unavailable`. The gateway MUST NOT retry RPCs.                                                                                                                                                                                                                                   |
| R-265-5  | Flag results MAY be cached per session and tenant for at most 15 seconds, never past the token or session expiry. Before serving a cached result the gateway MUST call `GetRevision` with the same checks and serve the hit only if the cache revision matches, then recheck the session version. A denied, timed-out or unverifiable probe MUST NOT serve the cached result. The cache revision MUST never be exposed over HTTP. |
| R-265-6  | A full device-proof bucket for flag reads MUST reject new proofs with a retryable 503; duplicate proofs MUST stay denied.                                                                                                                                                                                                                                                                                                         |
| R-265-7  | `GET /api/tenant/config` MUST call `GetConfig`, check that schema is 1, the tenant id matches and the label is at most 4096 chars, validate the appearance, and project `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo? }` where `logo` is `{ url, alt }`. A body over 4 KiB gzipped MUST be treated as unavailable.                                                                              |
| R-265-8  | The config response MUST carry `Cache-Control: private, no-cache` and a strong `ETag` (SHA-256 of the body) and answer a matching `If-None-Match` with 304, after confirming the session is still active.                                                                                                                                                                                                                         |
| R-265-9  | `GET /api/tenant/assets/:assetId` MUST accept only `<64 hex>.png\|webp\|svg`, need no session, return 404 for unknown ids and 503 on failure with `no-store`, and serve a found asset (1 byte to 256 KiB) with its media type, `Cache-Control: public, max-age=31536000, immutable`, `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox; default-src 'none'`.                                                |
| R-265-10 | Deploy order MUST be: AuthService with `ExchangeFlagsToken`, then the flag service with `GetRevision`, then the gateway routes. Rollback MUST go in reverse order.                                                                                                                                                                                                                                                                |

## Design

```mermaid
sequenceDiagram
  participant B as browser
  participant G as api-gateway
  participant A as auth-service
  participant F as feature-flag-service
  B->>G: GET /api/flags (cookie, proof, X-Tenant-ID)
  G->>A: ExchangeFlagsToken
  alt cached result under 15 s
    G->>F: GetRevision
    F-->>G: cache_revision
  else no usable cache
    G->>F: Evaluate
    F-->>G: flags, cache_revision
  end
  G-->>B: { flags, degraded } (private, no-store)
```

> **D-265-1** Probe before every cache hit. _Reason:_ a 15-second cache
> must not hide a removed membership or a kill switch; the revision probe
> is cheaper than a full evaluation.

> **D-265-2** Logos need no session. _Reason:_ they are public,
> content-addressed and immutable; the sandbox CSP and `nosniff` stop an
> SVG from running as a page.

## Acceptance criteria

| ID       | Check                                                                                                                        | How it runs                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| AC-265-1 | Each `EvaluationStatus` maps to its HTTP status and body                                                                     | `npm test` in `apps/atlas-services/api-gateway/` |
| AC-265-2 | A cached flag result is served only after a matching `GetRevision`; a denied or failed probe never serves it                 | route tests                                      |
| AC-265-3 | Flag responses always carry `private, no-store` and never contain a revision                                                 | route tests                                      |
| AC-265-4 | Config returns 304 for a matching ETag and rejects an over-budget body                                                       | route tests                                      |
| AC-265-5 | Asset ids that are not 64 hex plus a known extension return 404; served assets carry the immutable cache and sandbox headers | route tests                                      |
| AC-265-6 | The routes match `openapi.yaml`                                                                                              | OpenAPI contract tests                           |

## Risks

| Risk                                                         | Mitigation                                                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| A revoked device keeps reading flags until its token expires | Device revocation is checked when minting the token (at most ten minutes); flags grant no access. |
