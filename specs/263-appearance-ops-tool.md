# SPEC-263: tenant appearance and logo operator tool

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                     |
| Phase    | Services                                                                                                                                                                                                                                                                                                                                                                                                  |
| Assumes  | A .NET 10 console project at `apps/atlas-services/feature-flag-service/ops/`; `Atlas.Data` with operator write credentials and a tenant activation plan; per-tenant `tenant_settings`; platform collections `published_tenant_logos` and `published_logo_assets`; the `@atlas/pure-utils` branding validator and the tenant config projection (JSON with a 4 KiB gzip budget), built before the tool runs |
| Delivers | `ops/Program.cs`, `ops/LogoPublication.cs`, `ops/LogoMedia.cs`, `ops/ConfigBudget.cs`, `ops/validate-seed.ts`, `ops/check-config-budget.ts`, `ops/normalize-raster.mjs`, and their tests                                                                                                                                                                                                                  |

## Context

Tenant appearance and logos are written by operators, not by the running
services, which only read. This command-line tool is the one supported way
to seed a tenant's appearance and to publish or unpublish its logo. It
checks everything before it opens the database, and every write uses the
document version the operator saw, so two operators cannot overwrite each
other.

## Goals

- Seed or replace appearance safely, with validation first.
- Publish logos that are safe to serve publicly and forever.
- Never let a write push the tenant config over its size budget.

## Out of scope

- Provisioning tenants or changing registry labels.
- Feature flag definitions.
- Any service endpoint; this is an operator tool.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-263-1 | `ops -- <TENANT_ID> new\|<version> appearance.json` MUST accept only `locale`, `currency`, `branding` and optional `timeZone`, run the shared branding validator before opening the database, and reject any other field.                                                                                                                              |
| R-263-2 | `new` MUST insert only if absent; a version MUST replace only the document at exactly that version. The tool MUST print the new version, and on conflict or an ambiguous outcome tell the operator to reread before retrying.                                                                                                                          |
| R-263-3 | Replacing appearance MUST keep a previously published logo.                                                                                                                                                                                                                                                                                            |
| R-263-4 | `ops -- logo publish <TENANT_ID> <APPEARANCE_VERSION> <file> <alt>` MUST check the actual media type, limit input to 256 KiB, re-encode PNG and WebP as a single frame of at most 1024×1024 without source metadata, and accept SVG only in a passive shape-only subset (no external resources, styles, scripts, embedded images, links or animation). |
| R-263-5 | The asset id MUST be the SHA-256 of the bytes that will be served, plus the media extension.                                                                                                                                                                                                                                                           |
| R-263-6 | Publish MUST, in one fenced transaction, update the appearance logo, the tenant's `published_tenant_logos` row and the reference count in `published_logo_assets`; replacing or removing the last reference MUST delete the old asset.                                                                                                                 |
| R-263-7 | Before writing, the tool MUST build the candidate tenant config with the gateway's projection and fail, changing nothing, if it exceeds the 4 KiB gzip budget.                                                                                                                                                                                         |
| R-263-8 | `ops -- logo unpublish <TENANT_ID> <APPEARANCE_VERSION>` MUST always be available, even when a config is over budget.                                                                                                                                                                                                                                  |
| R-263-9 | The tool MUST use operator credentials and never the services' read-only credentials, and MUST NOT start tenant migration work.                                                                                                                                                                                                                        |

## Design

```bash
dotnet run --project apps/atlas-services/feature-flag-service/ops -- orca new appearance.json
dotnet run --project apps/atlas-services/feature-flag-service/ops -- logo publish orca 3 logo.png "Orca"
```

> **D-263-1** Re-encode rasters. _Reason:_ the served file then carries no
> hidden metadata or extra frames, and its hash is stable.

> **D-263-2** Content-addressed, immutable assets. _Reason:_ browsers cache
> them for a year; a new logo gets a new address. The cost: a published
> file cannot be recalled from caches, so operators must never publish
> sensitive material.

## Acceptance criteria

| ID       | Check                                                                                                | How it runs                                                  |
| -------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-263-1 | Unknown fields and invalid branding are rejected before any database access                          | `dotnet test` in `apps/atlas-services/feature-flag-service/` |
| AC-263-2 | A stale version fails with a conflict and changes nothing                                            | ops tests against a disposable Mongo replica set             |
| AC-263-3 | Oversized, animated, metadata-carrying and active-SVG inputs are rejected or normalised as specified | `node --test` for `normalize-raster` and ops tests           |
| AC-263-4 | An over-budget candidate leaves appearance and the logo index unchanged                              | ops tests                                                    |
| AC-263-5 | Replacing the last reference deletes the old asset                                                   | ops tests                                                    |

## Risks

| Risk                                                  | Mitigation                                            |
| ----------------------------------------------------- | ----------------------------------------------------- |
| An operator replays a write after an ambiguous result | The tool prints the version and says to reread first. |
