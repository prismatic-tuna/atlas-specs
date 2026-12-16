# Data model: admin-portal tenant presentation

**Feature**: `162-admin-portal-tenant-presentation` | **Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

No server data is owned here. The config document is consumed from
`GET /api/tenant/config`; everything else is client memory. Public signatures
are in [contracts/](contracts/).

## Entities

### TenantConfig (consumed wire document, `src/api/tenant-config.ts`)

| Field           | Type                                     | Validation (reader, `validConfig`)                                 |
| --------------- | ---------------------------------------- | ------------------------------------------------------------------ |
| `schemaVersion` | `1`                                      | Must equal `1`; else the whole document is rejected                |
| `tenantId`      | `string`                                 | Must equal the requested tenant id                                 |
| `label`         | `string`                                 | Must be a string (not displayed by this feature)                   |
| `locale`        | `string`                                 | Must be a string; meaning checked by `TenantPresentation.locale`   |
| `currency`      | `string`                                 | Must be a string; meaning checked by `TenantPresentation.currency` |
| `timeZone`      | `string?`                                | Absent or string                                                   |
| `branding`      | `Partial<Record<BrandingToken, string>>` | Non-null, non-array object whose values are all strings            |
| `logo`          | `{ url: string; alt: string }?`          | Absent, or an object with string `url` and `alt`                   |

Rule: a document that fails any check is rejected (`Error("Invalid or stale
tenant config")`) and never cached or shown.

### Cache entry (reader, private)

| Field    | Type               | Notes                                                  |
| -------- | ------------------ | ------------------------------------------------------ |
| key      | `tenantId: string` | One entry per tenant                                   |
| `etag`   | `string`           | From the response `ETag`; a 200 without it is rejected |
| `config` | `TenantConfig`     | Last valid body                                        |

Rules: written only by the latest request for that tenant (pending token)
in the current generation; read for `If-None-Match` and on `304`; deleted on
any failure of the latest request for that tenant (after GAP-1); the whole map
is cleared on session change or `clear()`.

### Reader state (private)

| Field        | Type                    | Notes                                                             |
| ------------ | ----------------------- | ----------------------------------------------------------------- |
| `pending`    | `Map<tenantId, symbol>` | Token of the latest request per tenant                            |
| `session`    | `string?`               | Session version the cache belongs to                              |
| `generation` | `number`                | +1 on every `clear()`; late results of an older generation reject |

### TenantPresentation (`tenantPresentation(config?)`, `src/tenants/presentation.ts`)

| Field      | Type                                     | Rule (fallback)                                                                                                  |
| ---------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `locale`   | `string`                                 | Canonical `Intl.Locale(config.locale).toString()` (`"en"`)                                                       |
| `dir`      | `"ltr" \| "rtl"`                         | `getTextInfo().direction`, else `rtl` for scripts Adlm, Arab, Hebr, Mand, Nkoo, Rohg, Samr, Syrc, Thaa (`"ltr"`) |
| `currency` | `string`                                 | `/^[A-Z]{3}$/` (`"USD"`)                                                                                         |
| `timeZone` | `string`                                 | Zone resolved by `Intl.DateTimeFormat` (`"UTC"`)                                                                 |
| `logo`     | `{ url; alt }?`                          | Only if `url` matches `^/api/tenant/assets/[a-f0-9]{64}\.(png\|webp\|svg)$` (`undefined`)                        |
| `tokens`   | `Partial<Record<BrandingToken, string>>` | `sanitizeBranding(config.branding).tokens` (`{}`)                                                                |

Neutral presentation = `tenantPresentation(undefined)`:
`{ locale: "en", dir: "ltr", currency: "USD", timeZone: "UTC", logo: undefined, tokens: {} }`.

### Presentation gate (tenant store, `src/stores/tenant.ts`)

| Field             | Type                                    | Notes                                                                                                                                                                        |
| ----------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`         | `boolean` (private, per store)          | `import.meta.env.DEV && VITE_TENANT_CONFIG === "true"`                                                                                                                       |
| `committedConfig` | `ShallowRef<TenantConfig \| undefined>` | Set only in the switch commit; cleared on session change, sign-out, lost membership, displayed-tenant 403                                                                    |
| `presentation`    | `Computed<TenantPresentation>`          | Committed config only if `enabled`, authenticated, `verified.tenantId === currentTenantId`, membership present, `committedConfig.tenantId === currentTenantId`; else neutral |

### Formatter (`useTenantFormat()`, `src/tenants/useTenantFormat.ts`)

| Field      | Type                        | Uses                                                       |
| ---------- | --------------------------- | ---------------------------------------------------------- |
| `number`   | `(value: number) => string` | `TenantPresentation.locale`                                |
| `currency` | `(value: number) => string` | `TenantPresentation.locale`, `TenantPresentation.currency` |
| `date`     | `(value: Date) => string`   | `TenantPresentation.locale`, `TenantPresentation.timeZone` |

Each call reads the current `presentation`; no formatter is cached.

## State transitions

### `read(tenantId, sessionVersion)`

```text
tenantId or sessionVersion empty ─────────────► throw "confirmed session" (no request)
sessionVersion ≠ session ──► clear(); session = sessionVersion
token = new; pending[tenantId] = token; send GET with If-None-Match: cache[tenantId]?.etag
  200 ─► token still latest && validConfig && ETag ? cache[tenantId] = {etag, config}; return config
                                                   : throw "Invalid or stale"  ─┐
  304 ─► token still latest && cached ? return cached.config                  │
         else ────────────────────────────────────────────────────────────────┤
  other error ────────────────────────────────────────────────────────────────┤
                                                                              ▼
  failure: generation unchanged && token still latest ? delete cache[tenantId]   (GAP-1: any error)
           rethrow
finally: pending[tenantId] = token ? delete
```

### Config errors in `setTenant` (flag on)

```text
read fails ── allowed()? (latest call, same session generation and version, still member)
  no  ─► ignored (stale): no session or presentation change
  yes ─► 401                          ─► session.clear(true)            (local sign-out)
         403 && id = currentTenantId  ─► epoch++, verified = undefined, accessError = "forbidden",
                                         descriptor = undefined, committedConfig = undefined
         otherwise (403 target, 5xx…) ─► error = cause, failedTenantId = id; source unchanged
```

### Presentation gate

```text
neutral ──(enabled ∧ authenticated ∧ verified = current ∧ member ∧ config = current)──► tenant presentation
tenant presentation ──(any condition false: session change, sign-out, verified cleared,
                       membership lost, 403 displayed, switch commits another tenant)──► neutral or new tenant
```

`App.vue` applies the result: removes every `brandingTokens` key from the root
element then sets `tokens`; sets `<html lang dir>`; resets to `en`/`ltr` on
cleanup.
