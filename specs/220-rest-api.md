# SPEC-220: Public REST API

| Field    | Value                                                                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                        |
| Phase    | Services                                                                                                                                                                     |
| Assumes  | The api-gateway shell with its session store; a request pipeline that verifies device proofs and decrypts bodies, exposing the device `jkt`; an AuthService client interface |
| Delivers | `api-gateway/src/auth/`, `api-gateway/openapi.yaml`                                                                                                                          |

## Context

The portal reaches Atlas only through the gateway's REST API on the same
public origin. Every request has already passed the gateway's request
security pipeline (device proof, origin, body decryption) before it reaches
these routes, and the session is an opaque, HttpOnly cookie. This spec
defines the account endpoints and the session lifecycle. Routes call
AuthService through an interface; tests use an in-process double that
implements it.

## Goals

- A versioned OpenAPI description of every public endpoint.
- Session lifecycle: login, restore, refresh, tenant selection, logout.

## Out of scope

- Device proofs, origin checks and body encryption.
- The wire protocol to AuthService.
- Tenant config, assets and flags endpoints.

## Requirements

| ID      | Requirement                                                                                                                                                                                                             |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-220-1 | The API MUST be described in `openapi.yaml` (OpenAPI 3.1) and the implementation MUST be tested against it.                                                                                                             |
| R-220-2 | Endpoints: `POST /api/auth/login`, `GET /api/auth/session`, `GET /api/me`, `POST /api/auth/logout`. Every one MUST run behind the request security pipeline.                                                            |
| R-220-3 | Login MUST set `atlas_sid` (random, opaque, `HttpOnly; Secure; SameSite=Lax; Path=/`) and return `{ user, memberships, defaultTenantId }`. Tokens never leave the gateway.                                              |
| R-220-4 | Sessions MUST expire at the earliest of 30 minutes idle, seven days absolute, or refresh-token expiry. Only `GET /api/me` extends idle time, persisted at most once a minute.                                           |
| R-220-5 | `GET /api/me` MUST require `X-Tenant-ID` and check it against the user's live memberships; missing session → 401, missing or unauthorised tenant → 403.                                                                 |
| R-220-6 | Refresh and token exchange MUST be serialised per session under one lock, re-reading the current token under the lock. An ambiguous refresh failure (unavailable, deadline, internal, unknown) MUST delete the session. |
| R-220-7 | Logout MUST delete the session before revoking upstream; failed upstream revocations retry every 15 seconds while the refresh token is valid (bounded queue).                                                           |
| R-220-8 | Errors MUST use one JSON shape `{ error: { code, message } }` with fixed codes; upstream unavailable → 503, deadline → 504, internal → 502. Responses carrying account data MUST be `Cache-Control: no-store`.          |

## Design

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Gateway
  participant A as AuthService
  B->>G: POST /api/auth/login
  G->>G: Request security pipeline (proof, origin, envelope)
  G->>A: Login (credentials, device JWK, proof)
  A-->>G: User, memberships, refresh token
  G->>G: Create device-bound session
  G-->>B: User and memberships, Set-Cookie atlas_sid
```

> **D-220-1** Server-held sessions behind an opaque cookie. _Reason:_ tokens
> never reach the browser, so script injection can't steal them, and the
> gateway can end a session centrally.

> **D-220-2** The API stays at `/api` and the OpenAPI document carries the
> version. A path prefix such as `/api/v2` is added only for a breaking
> change. _Reason:_ one browser client ships with the gateway, so a version
> prefix adds nothing until two versions must coexist.

## Acceptance criteria

| ID       | Check                                                                                                                                  | How it runs                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| AC-220-1 | Contract tests validate every response against `openapi.yaml`                                                                          | `npm test` in `apps/atlas-services/api-gateway/`       |
| AC-220-2 | Session tests: idle, absolute and refresh expiry; refresh rotation under concurrency (no reuse); ambiguous refresh deletes the session | tests on Memory and Redis                              |
| AC-220-3 | End to end: the real `@atlas/pure-utils/request/secure` client logs in, reads `/api/me` and logs out against the running gateway       | integration test in `apps/atlas-services/api-gateway/` |
| AC-220-4 | No account response is cacheable; cookie attributes match R-220-3                                                                      | route tests                                            |

## Risks

| Risk                                      | Mitigation                                                                        |
| ----------------------------------------- | --------------------------------------------------------------------------------- |
| Portal and gateway session handling drift | AC-220-3 runs the real client against the real gateway on every change to either. |
