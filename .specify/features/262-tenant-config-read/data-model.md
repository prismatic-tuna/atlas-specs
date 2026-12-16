# Data Model: feature-flag-service tenant config read

Phase 1 output for [plan.md](plan.md). This feature **reads only**. Collection
ownership and privileges are in
[contracts/stored-documents.md](contracts/stored-documents.md); the RPC surface
is in [contracts/tenant-config-rpc.md](contracts/tenant-config-rpc.md). Every
validation failure below maps to gRPC `UNAVAILABLE` unless the row says
otherwise.

## Identity (from the verified token; not stored)

| Field      | Type     | Rule                                                                                |
| ---------- | -------- | ----------------------------------------------------------------------------------- |
| `TenantId` | string   | `tenantId` claim; passes `TenantId.Validate`. The only tenant this read can return. |
| `UserId`   | string   | `sub` claim; 1–128 chars, not blank.                                                |
| `Roles`    | string[] | `roles` claim; array of non-blank strings. Compared as an ordinal set.              |

Produced by the host's `AccessTokens.VerifyAsync`; issuer `atlas-auth`, audience exactly `atlas-feature-flag-service`, RS256, lifetime ≤ 10 min (D-262-1).

## MembershipDoc (`memberships`, platform)

| Field                    | Type                 | Rule                                                                                                           |
| ------------------------ | -------------------- | -------------------------------------------------------------------------------------------------------------- |
| `Id`                     | string               | Must equal `Identity.UserId`, else `UNAVAILABLE`.                                                              |
| `Memberships`            | `TenantMembership[]` | Must be non-null, else `UNAVAILABLE`.                                                                          |
| `Memberships[].TenantId` | string               | Exactly one entry must equal `Identity.TenantId`; zero or ≥ 2 → `PERMISSION_DENIED`. Null entries are skipped. |
| `Memberships[].Roles`    | string[]             | Non-null, and as an ordinal set equal to `Identity.Roles`; else `PERMISSION_DENIED`.                           |

Read status `NotFound` → `PERMISSION_DENIED`; any other non-`Ok` → `UNAVAILABLE`.

## AdmittedTenant (`ResolvedTenantScope`, from `TenantAdmission`)

| Field             | Type   | Rule                                                         |
| ----------------- | ------ | ------------------------------------------------------------ |
| `TenantId`        | string | The bound `VerifiedTenant.TenantId`.                         |
| `RegistryVersion` | long   | Registry row version seen by admission; compared in R-262-3. |

Admission non-`Ok` (unknown, suspended, migrating, unprobed, plan mismatch, read failure) → `UNAVAILABLE` (research R-3, O-3).

## TenantSettingsDocument `appearance` (`tenant_settings`, tenant scope)

| Field              | Type               | Rule                       |
| ------------------ | ------------------ | -------------------------- |
| `Id`               | string             | `"appearance"` (read key). |
| `SchemaVersion`    | int                | Must be `1`.               |
| `Overrides`        | map?               | Must be `null`.            |
| `Appearance`       | `TenantAppearance` | Must be present.           |
| `AdditionalFields` | extension data     | Ignored.                   |

## TenantAppearance (embedded)

| Field              | Type               | Rule                                                                          |
| ------------------ | ------------------ | ----------------------------------------------------------------------------- |
| `Locale`           | string             | Non-null, non-empty. Copied as is; format not checked (writer's job).         |
| `Currency`         | string             | Non-null, non-empty. Copied as is.                                            |
| `Branding`         | map<string,string> | Present; every key non-empty and every value non-null. Copied entry by entry. |
| `TimeZone`         | string?            | Optional; copied to `time_zone` only when not null.                           |
| `Logo`             | `TenantLogo?`      | Optional; when present, validated against the logo index (below).             |
| `AdditionalFields` | extension data     | Ignored (an extra `label` here never becomes the response label).             |

## TenantLogo (embedded)

| Field | Type   | Rule                                                                        |
| ----- | ------ | --------------------------------------------------------------------------- |
| `Url` | string | Must equal `"/api/tenant/assets/" + PublishedTenantLogo.AssetId` (ordinal). |
| `Alt` | string | 1–160 UTF-16 code units; no `char.IsControl` character.                     |

## TenantRegistration (`tenants`, platform)

| Field                            | Type    | Rule                                                                            |
| -------------------------------- | ------- | ------------------------------------------------------------------------------- |
| `Id`                             | string  | Must equal `Identity.TenantId`.                                                 |
| version (`Versioned<T>.Version`) | long    | Must equal `AdmittedTenant.RegistryVersion`.                                    |
| `Label`                          | string? | Response `label` when not null/empty/whitespace; otherwise `Identity.TenantId`. |

Read non-`Ok` (including `NotFound`) → `UNAVAILABLE`.

## PublishedTenantLogo (`published_tenant_logos`, platform)

| Field     | Type   | Rule                                                      |
| --------- | ------ | --------------------------------------------------------- |
| `Id`      | string | Must equal `Identity.TenantId`.                           |
| `AssetId` | string | `PublishedLogoAsset.MediaType(AssetId)` must be non-null. |

Read only when `TenantAppearance.Logo` is present. Read non-`Ok` (including `NotFound`) → `UNAVAILABLE`.

## PublishedLogoAsset (`published_logo_assets`, platform)

| Field        | Type   | Rule                                                                 |
| ------------ | ------ | -------------------------------------------------------------------- |
| `Id`         | string | Asset id: 64 lower-case hex chars, `.`, `png`/`webp`/`svg`.          |
| `Content`    | byte[] | 1 byte to 256 KiB; SHA-256 (lower-case hex) + extension equals `Id`. |
| `References` | int    | `0` → treated as not published (`NOT_FOUND`); must be > 0 to serve.  |

Used only by `GetPublishedLogo`. Malformed id → `NOT_FOUND` without a read; `NotFound` or `References == 0` → `NOT_FOUND`; other non-`Ok` or `IsValidFor` false → `UNAVAILABLE`.

## GetConfigResponse (projection; proto `atlas.featureflag.v1`)

| Field                   | Source                                                      |
| ----------------------- | ----------------------------------------------------------- |
| `schema_version`        | constant `1`                                                |
| `tenant_id`             | `Identity.TenantId`                                         |
| `label`                 | `TenantRegistration.Label`, else `Identity.TenantId`        |
| `locale`                | `TenantAppearance.Locale`                                   |
| `currency`              | `TenantAppearance.Currency`                                 |
| `time_zone`             | `TenantAppearance.TimeZone` (unset when null)               |
| `branding`              | `TenantAppearance.Branding`                                 |
| `logo_url` / `logo_alt` | `TenantLogo.Url` / `TenantLogo.Alt`, both set or both unset |

## Read sequence (state flow of one `GetConfig`)

```text
Start → TokenVerified → MemberConfirmed → TenantAdmitted → AppearanceValid
      → RegistryConsistent → (no logo | LogoConsistent) → Responded
Any failed step → terminal error (UNAUTHENTICATED | PERMISSION_DENIED | UNAVAILABLE); no partial response.
```

No tenant-scoped repository is resolved or read before `TenantAdmitted`.
