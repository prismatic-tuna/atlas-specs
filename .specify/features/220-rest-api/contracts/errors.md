# Error contract

Owned by the gateway (`src/auth/errors.ts`), R-220-8. Every error from the
four account routes uses one body:

```json
{
  "error": {
    "code": "tenant_forbidden",
    "message": "The selected tenant is not available to this account."
  }
}
```

`code` and `message` are fixed per row; messages never contain ids, tokens,
emails, upstream detail or which internal check failed. Every error response
carries `Cache-Control: no-store`. Pipeline rejections (before the routes run)
use the same shape with the pipeline's own codes.

| Code                   | Status | When                                                                                                                                             | Session effect                                              |
| ---------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| `invalid_request`      | 400    | Login body fails `LoginRequest` validation; AuthService `invalid_argument`                                                                       | none                                                        |
| `unauthenticated`      | 401    | No / malformed / unknown / expired `atlas_sid`; `jkt` mismatch; refresh or exchange rejected (`unauthenticated`, `permission_denied` on refresh) | expired or rejected-refresh session deleted; cookie cleared |
| `invalid_credentials`  | 401    | Login rejected by AuthService (`invalid_credentials`, `unauthenticated` on login)                                                                | none                                                        |
| `tenant_required`      | 403    | `GET /api/me` without a single well-formed `X-Tenant-ID`                                                                                         | none                                                        |
| `tenant_forbidden`     | 403    | `X-Tenant-ID` not in live memberships; `permission_denied` on exchange or account read                                                           | none                                                        |
| `too_many_attempts`    | 429    | AuthService `locked` on login                                                                                                                    | none                                                        |
| `internal_error`       | 500    | Unexpected gateway error, including missing pipeline context                                                                                     | none                                                        |
| `upstream_error`       | 502    | AuthService `internal` or `unknown`; malformed upstream data                                                                                     | deleted if raised by refresh                                |
| `upstream_unavailable` | 503    | AuthService `unavailable` or `resource_exhausted`                                                                                                | deleted if raised by refresh                                |
| `session_unavailable`  | 503    | Session store unreachable; lock not acquired within 3 s                                                                                          | none                                                        |
| `upstream_timeout`     | 504    | AuthService `deadline`                                                                                                                           | deleted if raised by refresh                                |

## Mapping from `AuthServiceError.kind`

| kind                  | login                      | refresh                       | exchange / memberships / account | logout (revocation) |
| --------------------- | -------------------------- | ----------------------------- | -------------------------------- | ------------------- |
| `invalid_credentials` | 401 `invalid_credentials`  | —                             | —                                | —                   |
| `unauthenticated`     | 401 `invalid_credentials`  | delete, 401 `unauthenticated` | 401 `unauthenticated`            | treated as done     |
| `permission_denied`   | 401 `invalid_credentials`  | delete, 401 `unauthenticated` | 403 `tenant_forbidden`           | queued              |
| `locked`              | 429 `too_many_attempts`    | 502 `upstream_error` + delete | 502                              | queued              |
| `invalid_argument`    | 400 `invalid_request`      | 502 + delete                  | 502                              | queued              |
| `resource_exhausted`  | 503 `upstream_unavailable` | 503 + delete                  | 503                              | queued              |
| `unavailable`         | 503 `upstream_unavailable` | **503 + delete**              | 503                              | queued              |
| `deadline`            | 504 `upstream_timeout`     | **504 + delete**              | 504                              | queued              |
| `internal`            | 502 `upstream_error`       | **502 + delete**              | 502                              | queued              |
| `unknown`             | 502 `upstream_error`       | **502 + delete**              | 502                              | queued              |

Bold cells are the "ambiguous refresh" rule of R-220-6. Logout itself always
returns 204 once the local delete succeeded.
