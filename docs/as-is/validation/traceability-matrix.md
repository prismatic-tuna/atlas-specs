# Traceability matrix

Snapshot a5450f3. The linked domain sections own the descriptions, numbered business rules, acceptance criteria and open questions. VERIFIED means static evidence for the stated scope. Test links are candidates. See [reverse file index](../validation/evidence.csv), [RPC mappings](../contracts/api.md) and [entity ownership](../contracts/entity-inventory.csv).

|Domain|Feature|Requirement|Rule|Source spans|Test links|Gateway methods|
|---|---|---|---|---:|---:|---|
|DOM-ACCESS|FEAT-ACCESS-001|[REQ-ACCESS-001](../domains/access/spec.md)|BR-ACCESS-001|5|2|GET /api/me|
|DOM-ACCESS|FEAT-ACCESS-002|[REQ-ACCESS-002](../domains/access/spec.md)|BR-ACCESS-002|2|1||
|DOM-AUTH|FEAT-AUTH-001|[REQ-AUTH-001](../domains/auth/spec.md)|BR-AUTH-001|3|1||
|DOM-AUTH|FEAT-AUTH-002|[REQ-AUTH-002](../domains/auth/spec.md)|BR-AUTH-002|3|1|POST /api/auth/login|
|DOM-AUTH|FEAT-AUTH-003|[REQ-AUTH-003](../domains/auth/spec.md)|BR-AUTH-003|3|1|POST /api/auth/logout, GET /api/auth/session|
|DOM-AUTH|FEAT-AUTH-004|[REQ-AUTH-004](../domains/auth/spec.md)|BR-AUTH-004|5|2||
|DOM-AUTH|FEAT-AUTH-005|[REQ-AUTH-005](../domains/auth/spec.md)|BR-AUTH-005|2|1||
|DOM-AUTH|FEAT-AUTH-006|[REQ-AUTH-006](../domains/auth/spec.md)|BR-AUTH-006|2|1||
|DOM-AUTH|FEAT-AUTH-007|[REQ-AUTH-007](../domains/auth/spec.md)|BR-AUTH-007|2|1||
|DOM-AUTH|FEAT-AUTH-008|[REQ-AUTH-008](../domains/auth/spec.md)|BR-AUTH-008|2|1||
|DOM-DOCS|FEAT-DOCS-001|[REQ-DOCS-001](../domains/docs/spec.md)|BR-DOCS-001|2|1||
|DOM-FLAGS|FEAT-FLAGS-001|[REQ-FLAGS-001](../domains/flags/spec.md)|BR-FLAGS-001|3|2|GET /api/flags|
|DOM-FLAGS|FEAT-FLAGS-002|[REQ-FLAGS-002](../domains/flags/spec.md)|BR-FLAGS-002|3|1||
|DOM-TENANT|FEAT-TENANT-001|[REQ-TENANT-001](../domains/tenant/spec.md)|BR-TENANT-001|1|1||
|DOM-TENANT|FEAT-TENANT-002|[REQ-TENANT-002](../domains/tenant/spec.md)|BR-TENANT-002|2|1|GET /api/tenant/config|
|DOM-TENANT|FEAT-TENANT-003|[REQ-TENANT-003](../domains/tenant/spec.md)|BR-TENANT-003|2|1||
|DOM-TENANT|FEAT-TENANT-004|[REQ-TENANT-004](../domains/tenant/spec.md)|BR-TENANT-004|3|1|GET /api/tenant/assets/{assetId}|
|DOM-UI|FEAT-UI-001|[REQ-UI-001](../domains/ui/spec.md)|BR-UI-001|1|1||
|DOM-UI|FEAT-UI-002|[REQ-UI-002](../domains/ui/spec.md)|BR-UI-002|1|1||
|DOM-UI|FEAT-UI-003|[REQ-UI-003](../domains/ui/spec.md)|BR-UI-003|2|1||
|DOM-UI|FEAT-UI-004|[REQ-UI-004](../domains/ui/spec.md)|BR-UI-004|1|1||
|DOM-UI|FEAT-UI-005|[REQ-UI-005](../domains/ui/spec.md)|BR-UI-005|1|1||
|DOM-UI|FEAT-UI-006|[REQ-UI-006](../domains/ui/spec.md)|BR-UI-006|3|1||
|DOM-WIRE|FEAT-WIRE-001|[REQ-WIRE-001](../domains/wire/spec.md)|BR-WIRE-001|4|1||
|DOM-WIRE|FEAT-WIRE-002|[REQ-WIRE-002](../domains/wire/spec.md)|BR-WIRE-002|1|1|GET /api/crypto/keys|
|DOM-WIRE|FEAT-WIRE-003|[REQ-WIRE-003](../domains/wire/spec.md)|BR-WIRE-003|1|1|GET /healthz, GET /graphql, POST /graphql, OPTIONS /graphql|
|DOM-WIRE|FEAT-WIRE-004|[REQ-WIRE-004](../domains/wire/spec.md)|BR-WIRE-004|1|1||
