# SPEC-162: admin-portal tenant presentation

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                   |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                |
| Assumes  | The admin-portal shell with a verified session and an active tenant; `GET /api/tenant/config` returning `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo?: { url, alt } }` with an `ETag`; tenant logos at `/api/tenant/assets/<sha256>.<png\|webp\|svg>`; `sanitizeBranding` from `@atlas/pure-utils/branding`; `atlas-vue` theme tokens |
| Delivers | `src/api/tenant-config.ts`, `src/tenants/presentation.ts`, `src/tenants/useTenantFormat.ts` and tests, in `apps/atlas-monorepo/admin-portal/`                                                                                                                                                                                                                           |

## Context

Each tenant can have its own **presentation**: brand colours, a logo, a
language, a currency and a time zone. The portal reads it when a tenant
becomes active, applies the colours as theme tokens and formats dates and
money with it.

Presentation is cosmetic, but it can mislead: showing tenant A's brand while
the user works in tenant B would be a real error. So the portal shows
**neutral** presentation whenever it is not sure.

## Goals

- Brand, logo and formatting for the active tenant.
- Neutral presentation until the account and membership are verified.
- Safe handling of every value from the server.

## Out of scope

- Editing appearance.
- Translating the portal's own text.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                                           |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-162-1 | Tenant presentation MUST be off by default and on only with `VITE_TENANT_CONFIG=true` in development.                                                                                                                                                                                                                                                                                                 |
| R-162-2 | Presentation MUST stay neutral until the current account and membership are verified. A source tenant's presentation MAY be kept during a switch only while that source is still current and verified.                                                                                                                                                                                                |
| R-162-3 | Config reads MUST be cached per tenant with `If-None-Match`; only the latest request per tenant MAY update the cache; a failure MUST evict only that tenant's entry.                                                                                                                                                                                                                                  |
| R-162-4 | A 401 from the current read MUST end the local session; a 401 from a stale read MUST NOT. A 403 for the displayed tenant MUST retire the verified account and presentation; a 403 for another target MUST leave the current one intact.                                                                                                                                                               |
| R-162-5 | `tenantPresentation(config)` MUST sanitise every field: locale through `Intl.Locale` (default `en`), text direction from the locale (right-to-left scripts included), currency only as three capital letters (default `USD`), time zone only if `Intl` accepts it (default `UTC`), branding through `sanitizeBranding` into theme tokens, and a logo only when its URL matches the tenant asset path. |
| R-162-6 | `useTenantFormat()` MUST format dates, numbers and money with the sanitised locale, currency and time zone.                                                                                                                                                                                                                                                                                           |
| R-162-7 | During a config outage the account and sign-out controls MUST stay usable.                                                                                                                                                                                                                                                                                                                            |

## Design

```ts
const p = tenantPresentation(config);
// { locale: "ar-EG", dir: "rtl", currency: "EGP", timeZone: "Africa/Cairo",
//   logo: { url: "/api/tenant/assets/…png", alt: "Orca" }, tokens: { "--atlas-…": "…" } }
```

> **D-162-1** Neutral on doubt. _Reason:_ a wrong brand is worse than no
> brand; it suggests the user is in another tenant.

> **D-162-2** Sanitise in the portal as well as the server. _Reason:_ the
> portal turns values into CSS and `Intl` calls; it must not trust their
> shape.

## Acceptance criteria

| ID       | Check                                                                                      | How it runs                                           |
| -------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| AC-162-1 | With the flag off, no config request is made                                               | `npm run test` in `apps/atlas-monorepo/admin-portal/` |
| AC-162-2 | Every invalid locale, currency, time zone, branding and logo value falls back as specified | presentation tests                                    |
| AC-162-3 | Stale 401 and cross-tenant 403 cases follow R-162-4                                        | tenant config tests                                   |
| AC-162-4 | A right-to-left locale sets `dir="rtl"`                                                    | presentation tests                                    |

## Risks

| Risk                             | Mitigation                                                |
| -------------------------------- | --------------------------------------------------------- |
| Brand colours with poor contrast | The server validates branding contrast before storing it. |
