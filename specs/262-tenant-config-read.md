# SPEC-262: feature-flag-service tenant config read

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Phase    | Services                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assumes  | The feature-flag-service gRPC host with verified access tokens (issuer `atlas-auth`, audience `atlas-feature-flag-service`) and live membership checks; the contract `proto/atlas/featureflag/v1/featureflag.proto` with `TenantConfigService.GetConfig` and `GetPublishedLogo`; `Atlas.Data` tenant admission; per-tenant `tenant_settings` with an `appearance` document; platform collections `tenants`, `published_tenant_logos` and `published_logo_assets` |
| Delivers | `TenantConfigRead.cs` in `apps/atlas-services/feature-flag-service/src/` and its tests                                                                                                                                                                                                                                                                                                                                                                           |

## Context

Each tenant has an **appearance**: locale, currency, optional time zone,
branding colour tokens and optionally a published logo. The admin portal
uses it to show the tenant's brand and to format dates and money. This RPC
returns the appearance of the caller's own tenant, and nothing else.

Logos are served separately as immutable files addressed by the hash of
their bytes, so a browser can cache them forever.

## Goals

- One read that returns the tenant's display settings for a verified
  member.
- Fail closed on any inconsistency, rather than show half a brand.
- Logos fetched by content hash only.

## Out of scope

- Writing appearance or publishing logos (an operator tool does that).
- Flag evaluation.
- Checking branding values for contrast (the branding validator does that
  before data is stored).

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                 |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-262-1 | `GetConfig` MUST verify the access token, then require exactly one membership entry for the token's tenant with the token's exact roles (`PERMISSION_DENIED` otherwise), then admit the tenant, before reading tenant data. Token failures MUST map to `UNAUTHENTICATED`, dependency failures to `UNAVAILABLE`.             |
| R-262-2 | The `appearance` settings document MUST be schema 1 with branding present and no overrides; anything else MUST return `UNAVAILABLE`.                                                                                                                                                                                        |
| R-262-3 | The registry row MUST exist, match the tenant id, and have the storage version that admission saw; otherwise `UNAVAILABLE`.                                                                                                                                                                                                 |
| R-262-4 | The response MUST carry `schema_version` 1, `tenant_id`, `label` (registry label, else the tenant id), `locale`, `currency`, optional `time_zone`, `branding` and, when a logo is published, `logo_url` and `logo_alt`.                                                                                                     |
| R-262-5 | A logo MUST be returned only when the tenant's published-logo row exists, its asset id has a known media type (`png`, `webp`, `svg`), the stored URL equals `/api/tenant/assets/<asset id>`, and `logo_alt` is 1–160 chars without control characters. A mismatch MUST return `UNAVAILABLE`, not a config without the logo. |
| R-262-6 | `GetPublishedLogo(asset_id)` MUST return the bytes of a published asset, `NOT_FOUND` for an unknown or malformed id, and need no tenant data.                                                                                                                                                                               |

## Design

```
GetConfig → { schema_version: 1, tenant_id: "orca", label: "Orca Ltd",
              locale: "en-GB", currency: "GBP", time_zone: "Europe/London",
              branding: { "brand-primary": "oklch(…)" },
              logo_url: "/api/tenant/assets/<sha256>.png", logo_alt: "Orca" }
```

> **D-262-1** Same audience as flag reads. _Reason:_ the audience names the
> workload, not one RPC; each RPC still checks membership and admission on
> its own.

> **D-262-2** A broken logo reference fails the whole read. _Reason:_
> silently dropping the logo hides data corruption; the portal already
> falls back to neutral presentation on failure.

## Acceptance criteria

| ID       | Check                                                                         | How it runs                                                  |
| -------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-262-1 | A non-member, wrong roles or a failed admission never reads appearance        | `dotnet test` in `apps/atlas-services/feature-flag-service/` |
| AC-262-2 | Each malformed appearance, registry or logo case returns `UNAVAILABLE`        | config read tests                                            |
| AC-262-3 | A missing label falls back to the tenant id                                   | config read tests                                            |
| AC-262-4 | `GetPublishedLogo` returns bytes for a published id and `NOT_FOUND` otherwise | config read tests                                            |

## Risks

| Risk                                   | Mitigation                                                                                |
| -------------------------------------- | ----------------------------------------------------------------------------------------- |
| Sensitive material published as a logo | Published assets are immutable and cached publicly; operator docs warn before publishing. |
