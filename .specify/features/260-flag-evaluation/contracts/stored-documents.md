# Stored documents contract

Field rules are canonical in [../data-model.md](../data-model.md). This file
states ownership, access and the document shape operators write.

## Collections

| Collection        | Scope    | Owner                                           | Access by this feature                                      | Document id |
| ----------------- | -------- | ----------------------------------------------- | ----------------------------------------------------------- | ----------- |
| `feature_flags`   | platform | feature-flag-service (this feature)             | read only (`GetAsync`)                                      | `snapshot`  |
| `tenants`         | platform | `Atlas.Data` tenant registry                    | none directly; the admitted row is passed in by the caller  | tenant id   |
| `tenant_settings` | tenant   | `Atlas.TenantSettings.Contracts` (transitional) | read only (`GetAsync`) after the caller admitted the tenant | `flags`     |

No write, index or migration is added by this feature. The service never
authors flags (spec Out of scope).

## `feature_flags/snapshot` (schema version 1)

```json
{
  "id": "snapshot",
  "schemaVersion": 1,
  "revision": "2026-12-09.1",
  "definitions": [
    {
      "key": "new-billing",
      "type": "boolean",
      "globalDefault": { "value": false },
      "plans": { "pro": { "value": true } },
      "tenantEditable": true,
      "clientVisible": true,
      "safeDefault": false
    },
    {
      "key": "checkout",
      "type": "variant",
      "variants": ["control", "b"],
      "tenantEditable": false,
      "clientVisible": true,
      "safeDefault": "control",
      "globalDefault": {
        "rollout": {
          "version": 1,
          "subjectKind": "user",
          "weights": [
            { "variant": "control", "weight": 9000 },
            { "variant": "b", "weight": 1000 }
          ]
        }
      }
    }
  ]
}
```

Note: the spec's Usage example omits `tenantEditable` on `checkout`. That
member is required (R-260-1), so the example as printed is rejected. The
fixture above adds `"tenantEditable": false` (analysis item; see plan O-7).

### Operator replace procedure

1. Read `feature_flags/snapshot` and note its storage version.
2. Write the complete new document with a new `revision` through
   `IRepository<PlatformFlags>.ReplaceAsync(doc, observedVersion)` from the
   trusted operator process (not this service).
3. A `ConcurrencyConflict` means someone else replaced it: re-read and retry.

Readers see the new snapshot within 15 seconds.

### What readers do with a bad document

| Condition                                                | Result                                           |
| -------------------------------------------------------- | ------------------------------------------------ |
| Unknown member, missing required member, wrong JSON type | Read fails → unavailable                         |
| Any rule in data-model.md broken                         | Rejected by `Validate` → unavailable, not cached |
| Document absent                                          | Unavailable                                      |

## `tenant_settings/flags` (read)

`{ "id": "flags", "schemaVersion": 1, "overrides": { "<flag key>": <value> } }`
with no `appearance`. A missing document means "no overrides". Any other
shape, or an invalid value for an editable flag, makes the evaluation
unavailable (R-260-8).

## `tenants/<tenantId>.commercialPlan` (read)

Optional JSON string. Set by operators with the registry storage version.
Not validated on write by this feature; validated on every read (R-260-7).
