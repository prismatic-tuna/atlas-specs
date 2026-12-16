# HTTP contract: account endpoints

The normative description is `apps/atlas-services/api-gateway/openapi.yaml`
(OpenAPI 3.1.0, `info.version: 1.0.0`, paths under `/api` per D-220-2). This
file summarises what that document must contain. Entities:
[data-model.md](../data-model.md); errors: [errors.md](./errors.md).

## Common to all four operations

- Run behind the request security pipeline (R-220-2). Documented request
  headers: `DPoP` (required), and for `POST`: `Origin`, `X-Atlas-Request: 1`.
  These are enforced by the pipeline, not by the routes.
- Security scheme `atlasSession`: `apiKey`, `in: cookie`, `name: atlas_sid`.
- Every response, success or error, has `Cache-Control: no-store` (documented
  as a required response header) (R-220-8, AC-220-4).
- `Content-Type: application/json; charset=utf-8` for every body.
- Error responses use `#/components/schemas/Error`.

## `POST /api/auth/login`

Request body (`application/json`, the plaintext the pipeline yields;
`x-atlas-envelope: true`): `LoginRequest`.

| Status          | Body                                                                         | Headers                                                                                 |
| --------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 200             | `{ user: User, memberships: Membership[], defaultTenantId: string \| null }` | `Set-Cookie: atlas_sid=<43 chars>; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=<n>` |
| 400             | `invalid_request`                                                            |                                                                                         |
| 401             | `invalid_credentials`                                                        |                                                                                         |
| 429             | `too_many_attempts`                                                          |                                                                                         |
| 502 / 503 / 504 | upstream codes                                                               |                                                                                         |
| 503             | `session_unavailable`                                                        |                                                                                         |

No token, refresh token or session id appears in the body (R-220-3). If the
request carried a valid previous session, it is deleted and revoked.

## `GET /api/auth/session`

Security: `atlasSession`. No body.

| Status | Body                                                                    | Notes                                                            |
| ------ | ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 200    | `{ user, memberships, defaultTenantId, expiresAt: string (date-time) }` | snapshot from login; does not extend idle time; no upstream call |
| 401    | `unauthenticated`                                                       | expired session also deleted and cookie cleared                  |
| 503    | `session_unavailable`                                                   |                                                                  |

## `GET /api/me`

Security: `atlasSession`. Header `X-Tenant-ID` (required).

| Status          | Body                                                                                                  | Notes                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 200             | `{ user: User, memberships: Membership[], tenantId: string, roles: string[], permissions: string[] }` | memberships are live; may persist activity (≤ once a minute) |
| 401             | `unauthenticated`                                                                                     | checked **before** the tenant header                         |
| 403             | `tenant_required` / `tenant_forbidden`                                                                |                                                              |
| 502 / 503 / 504 | upstream codes                                                                                        | refresh failures delete the session (R-220-6)                |
| 503             | `session_unavailable`                                                                                 |                                                              |

Order of checks: session (401) → `X-Tenant-ID` format (403) → user token
(refresh under lock if needed) → live memberships (403 if tenant absent) →
tenant token (exchange under lock if needed) → account → activity write.

## `POST /api/auth/logout`

Security: `atlasSession` (optional — idempotent). No body.

| Status | Body                  | Headers                                                                     |
| ------ | --------------------- | --------------------------------------------------------------------------- |
| 204    | —                     | `Set-Cookie: atlas_sid=; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=0` |
| 401    | `unauthenticated`     | only when the cookie names a live session bound to a different `jkt`        |
| 503    | `session_unavailable` | delete not confirmed; AuthService not called                                |

## Contract-test obligations (AC-220-1)

- The document validates as OpenAPI 3.1.
- Every response produced by `src/auth/routes.contract.test.ts` and the
  session suite matches the documented schema and headers for its path,
  method and status.
- A response with an undocumented status fails the test; a documented
  (path, method, status) never produced fails the coverage check.
- `src/auth/schemas.ts` request schemas equal the document's components.
