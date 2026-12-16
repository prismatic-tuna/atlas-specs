# Contract: `atlas.featureflag.v1.TenantConfigService`

The message shapes are fixed by `proto/atlas/featureflag/v1/featureflag.proto`
and are not changed here. This file defines the behaviour the
feature-flag-service implements behind them. Field rules are in
[../data-model.md](../data-model.md).

## `GetConfig(GetConfigRequest) → GetConfigResponse`

**Request**: empty message. All identity comes from metadata.

**Metadata**: exactly one `authorization: Bearer <JWT>` header. The token must
be issued by `atlas-auth` for the single audience `atlas-feature-flag-service`
(the same audience as flag reads), RS256, lifetime ≤ 10 minutes, with `sub`,
`tenantId` and `roles`. No other metadata is consulted.

**Gate order** (first failure wins; no tenant data is read before step 4
succeeds):

| Step                                | Failure                                                                                                                      | Status              |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1 Verify token                      | missing/duplicate header, bad signature, wrong issuer, wrong or extra audience, expired, bad claims                          | `UNAUTHENTICATED`   |
| 1 Verify token                      | signing keys unreachable (transport) or unusable (empty/invalid JWKS)                                                        | `UNAVAILABLE`       |
| 2 Membership document               | not found                                                                                                                    | `PERMISSION_DENIED` |
| 2 Membership document               | read failed, entries `null`, id mismatch                                                                                     | `UNAVAILABLE`       |
| 3 Membership entry                  | not exactly one entry for the tenant, or role set differs                                                                    | `PERMISSION_DENIED` |
| 4 Admission                         | tenant not admitted or admission read failed                                                                                 | `UNAVAILABLE`       |
| 5 Appearance                        | missing, read failed, schema ≠ 1, overrides present, appearance/branding missing, blank locale/currency, null branding entry | `UNAVAILABLE`       |
| 6 Registry row                      | missing, read failed, id mismatch, version ≠ admitted version                                                                | `UNAVAILABLE`       |
| 7 Logo (only if appearance has one) | index row missing/failed/id mismatch, unknown media type, URL mismatch, alt empty/> 160/control chars                        | `UNAVAILABLE`       |

**Success response**:

| Field                  | Value                                                         |
| ---------------------- | ------------------------------------------------------------- |
| `schema_version`       | `1`                                                           |
| `tenant_id`            | the token's tenant                                            |
| `label`                | registry label, or the tenant id when the label is null/blank |
| `locale`, `currency`   | from appearance                                               |
| `time_zone`            | set only when appearance has one                              |
| `branding`             | appearance branding tokens, unchanged                         |
| `logo_url`, `logo_alt` | both set when a consistent logo is published, else both unset |

**Error detail**: every error carries the fixed detail `Tenant config unavailable.`; no error reveals which check failed beyond its status code.

## `GetPublishedLogo(GetPublishedLogoRequest) → GetPublishedLogoResponse`

**Request**: `asset_id` = `<64 lower-case hex>.<png|webp|svg>`.

**Metadata**: none required; `authorization` is ignored. No tenant is bound and no tenant database is opened.

| Case                                                                                  | Status / result               |
| ------------------------------------------------------------------------------------- | ----------------------------- |
| id not matching the pattern (empty, upper-case hex, other extension, path-like)       | `NOT_FOUND` (no storage read) |
| no asset row, or `References == 0`                                                    | `NOT_FOUND`                   |
| read failed, or the row fails integrity (id, size 1 B–256 KiB, SHA-256 of bytes ≠ id) | `UNAVAILABLE`                 |
| otherwise                                                                             | `content` = stored bytes      |

The bytes are immutable for a given id, so callers may cache a success indefinitely. Media type is implied by the extension.

## Side effects

None. Both RPCs perform reads only and keep no cache.
