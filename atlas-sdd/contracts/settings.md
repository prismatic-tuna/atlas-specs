# Tenant settings and features

[Interfaces](README.md) / Tenant settings

A tenant can choose its presentation and override selected features. Private reads depend on current membership. Only deliberately published images are accessible without a session.

## Authorizing a read

The gateway exchanges a credential for the reader audience. The reader accepts exactly one bearer header, fetches Auth’s public keys on each protected call with a two-second deadline and keeps only RSA signing keys for RS256. A failed lookup is a transport failure. An empty usable key set is a dependency failure.

Verify issuer `atlas-auth`, sole audience `atlas-feature-flag-service`, RS256, no clock skew, issue time no later than now, lifetime at most ten minutes, subject length 1–128, valid tenant ID and an array of nonempty role names. Any request tenant, tenant header or user header must match the signed identity. Reject a supplied roles header.

Require exactly one live membership for the signed tenant with exactly the same roles. Then apply [tenant admission](data.md#opening-a-tenant-database). A signed token cannot keep access alive after membership removal. Never use a cached result to bypass these steps.

## Reading appearance

`GetConfig` reads the schema 1 `appearance` record. Require branding, no flag overrides and a registry row with the same tenant and version as admission. Map invalid tokens to `UNAUTHENTICATED`, membership failures to `PERMISSION_DENIED` and dependency or consistency failures to `UNAVAILABLE`.

| Field in the HTTP response | Validation |
| --- | --- |
| `schemaVersion`, `tenantId` | Version 1 and the exact requested tenant |
| `label` | Registry label or tenant ID, up to 4096 characters |
| `locale`, `currency`, optional `timeZone` | Apply [portal formatting rules](../portal.md#appearance) before display. |
| `branding` | Use the shared allowlist. Reject unknown keys, script URLs and values over 64 characters. Require contrast of at least 3 for borders and 4.5 for other supported tokens. Report rejected keys separately. |
| Optional `logo` | A published record matching `/api/tenant/assets/<assetId>` and alt text of 1–160 characters without control characters. A mismatch fails the read. |

Reject a projected response over 4 KiB gzipped. Return `Cache-Control: private, no-cache` and a strong ETag computed with SHA-256 over the body. Before honoring `If-None-Match`, reauthorize and confirm the session is active. A matching strong or weak validator, or a wildcard for an existing representation, returns 304 with the current ETag and no body.

**Test.** Fetch North’s configuration, remove membership and repeat with the same ETag. Access must be denied before comparing the validator. A request from another tenant cannot use North’s cached response.

### Public images

`GetPublishedLogo` looks up a referenced asset directly by 64 lowercase hexadecimal SHA-256 digits and a `.png`, `.webp` or `.svg` extension. A browser image request needs no custom headers. Serve only 1 byte to 256 KiB of validated image content with the correct media type and these headers.

```http
Cache-Control: public, max-age=31536000, immutable
X-Content-Type-Options: nosniff
Content-Security-Policy: sandbox; default-src 'none'
```

Malformed, unknown and unreferenced IDs return 404. Service failure returns 503. Both use `no-store`. Unpublishing removes origin availability when the last reference disappears. Copies already cached may remain visible.

## Evaluating features

A version 1 snapshot contains a revision and up to 256 unique definitions. Each has a key of 1–128 characters, type `boolean` or `variant`, a global default, `tenantEditable` and `clientVisible`. Optional fields include plan rules, an emergency switch and unique variant names of 1–128 characters. Accept a typed constant or, for variants, a weighted rollout. Reject a malformed snapshot as a whole.

For each client-visible definition, take the first applicable result.

1. An active `killSwitch` uses the safe default registered in code. Ignore a stored `safeDefault`.
2. A missing or unrecognized plan disables the feature. Recognized plan keys use 1–64 lowercase ASCII letters, digits or hyphens and appear in a definition’s plan rules.
3. A valid tenant override wins if the definition is editable.
4. Otherwise use the matching plan rule, then the global default.

**Example.** South’s plan disables the dashboard. An authorized override enables it. An emergency switch with a disabled safe default immediately takes precedence when evaluated. None of these values changes server permissions.

Cache a validated snapshot for at most 15 seconds. Never extend it after a failed read. Read tenant overrides on every evaluation. Invalid override types or a malformed settings document make evaluation unavailable. Return only registered public defaults without revisions. Unregistered flags default to disabled with no variant.

### Stable rollout assignment

Version 1 takes the flag key, tenant ID, subject kind and subject ID in order. For `tenant` use the tenant ID. For `user` use the verified user ID. Prefix each UTF-8 byte string with its unsigned four-byte big-endian length, concatenate and hash with SHA-256. Interpret the first four digest bytes as an unsigned big-endian integer `v`.

Compute `floor(v × 10000 / 2^32)`. Assign consecutive half-open intervals in the stored order. Each variant appears once at most, weights are positive integers and total 10,000.

| Flag | Tenant | Subject kind | Subject ID | Bucket |
| --- | --- | --- | --- | --- |
| weighted | active | user | fixture-user | 2238 |
| weighted | active | tenant | active | 6125 |
| é | a | user | bc | 1826 |
| é | ab | user | c | 8203 |

### Response and cache behavior

`Evaluate` returns client-visible values and internal revisions on success. The cache revision hashes the snapshot revision and storage versions of the snapshot, registry and tenant flags record with SHA-256. Changing any input invalidates a hit. `GetRevision` applies the same security checks and returns only the cache revision.

A gateway may cache by session and tenant for 15 seconds at most, bounded by both session and token expiry. Require a matching authorized revision probe and recheck the session version before a hit. Never serve a denied, failed or timed-out probe from cache. Do not retry the RPC.

| Reader result | Gateway response |
| --- | --- |
| `OK` | 200 with `{"flags":{"dashboard":{"enabled":true}},"degraded":false}` for the example |
| `EVALUATION_UNAVAILABLE` | 200 with registered public defaults and `degraded: true`, never cached |
| Invalid, expired or wrong-audience token | 401 |
| Identity mismatch or denied membership | 403 |
| Other evaluation failures | 503 `flags_unavailable` |

Flag responses use `private, no-store`. Return only `flags` and `degraded`. Each flag has `enabled` and an optional `variant`. No revision crosses HTTP. If proof storage is full, return retryable 503 for a new proof while still denying duplicates.

## Changing settings

The operator records a stable operation ID before dispatch. Verify the actor, exact current roles, tenant and permission. Reject cross-tenant selectors. Disable tenant lifecycle work in the writer process. Neither the reader nor the public gateway may mutate settings.

| Namespace | Permission | Allowed changes |
| --- | --- | --- |
| `flags` | `settings.flags.write` | Validate against a current valid snapshot. Allow only editable keys and typed values. An absent value removes the override. |
| `appearance` | `settings.appearance.write` | Accept locale, currency, branding and optional time zone. Validate fields and branding before opening storage. Preserve an existing logo on replacement. |

Each audited edit carries the namespace, nonempty path, optional value, nonempty reason up to 512 characters and positive expected version. Register exactly one validator per namespace. Only initial appearance creation accepts `new`, which fails if a record exists.

1. Commit the version-checked replacement, audit event and restricted receipt together under the tenant guard. The receipt binds operation ID, actor, tenant and resulting version.
2. Return `Committed` with the audit ID, `Invalid`, `Denied`, `Conflict` or `Unavailable`. A version conflict changes nothing and creates no success receipt.
3. If confirmation is lost, make one bounded audit lookup even after cancellation. If unresolved, return `Unavailable` with the audit ID. Reconcile the original operation before retrying. Only the same authorized actor in the same tenant may retrieve the receipt.
4. After confirmation notify readers within a two-second deadline. Log failure without reversing success. Readers still honor cache limits.

### Appearance commands

The operator tool supports the following inputs. Resolve the actor and operation ID before issuing each command. Use a version returned by the latest read. Return the resulting version on success.

| Intent | Command |
| --- | --- |
| Create appearance | `ops -- <tenant> new appearance.json` |
| Replace appearance | `ops -- <tenant> <version> appearance.json` |
| Publish an image | `ops -- logo publish <tenant> <version> <file> <alt>` |
| Remove the image | `ops -- logo unpublish <tenant> <version>` |

On a conflict, reread the current state before preparing a new edit. If the outcome is unknown, look up the original operation first.

### Publishing a logo

Verify the actual media type and limit input to 256 KiB. Re-encode PNG or WebP as a single frame at most 1024 × 1024 without source metadata. Permit only passive SVG shapes. Reject scripts, external resources, styles, embedded images, links and animation.

Hash the bytes to be served. Update appearance, the tenant publication row, reference counts and receipt in one transaction. Delete the previous asset only at zero references. Check the final configuration size before committing. **Unpublish remains possible for an oversized configuration** with all authorization, version and audit checks intact.

**Test.** Publish one file for two tenants, replace one reference, then remove the other. Verify counts and origin availability after each step. A stale version, active SVG or excessive response size must leave the old publication intact.
