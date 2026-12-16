# Functional requirements

Snapshot a5450f3. The [accepted OpenSpec baseline](../openspec/README.md) contains the normative statements for Gate 3. The linked domain records preserve the Gate 2 evidence, context and open questions. VERIFIED means static evidence for the stated scope. Test links are candidates. See [reverse file index](../validation/evidence.csv), [RPC mappings](../contracts/api.md) and [entity ownership](../contracts/entity-inventory.csv).

## DOM-ACCESS

- [REQ-ACCESS-001 · Resolve a member’s tenant access](../domains/access/spec.md) · VERIFIED
- [REQ-ACCESS-002 · Switch tenant context](../domains/access/spec.md) · VERIFIED

## DOM-AUTH

- [REQ-AUTH-001 · Register an account](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-002 · Establish a device-bound session](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-003 · Restore or end a session](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-004 · Rotate a refresh credential](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-005 · ListDevices](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-006 · RevokeDevice](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-007 · GetJwks](../domains/auth/spec.md) · VERIFIED
- [REQ-AUTH-008 · Auth service health](../domains/auth/spec.md) · VERIFIED

## DOM-DOCS

- [REQ-DOCS-001 · Browse the product history](../domains/docs/spec.md) · VERIFIED

## DOM-FLAGS

- [REQ-FLAGS-001 · Resolve client-visible flags within an admitted tenant](../domains/flags/spec.md) · VERIFIED
- [REQ-FLAGS-002 · Validate and audit internal tenant flag edits](../domains/flags/spec.md) · VERIFIED

## DOM-TENANT

- [REQ-TENANT-001 · Check tenant readiness and version before advancing work](../domains/tenant/spec.md) · VERIFIED
- [REQ-TENANT-002 · Reauthorize tenant configuration before conditional delivery](../domains/tenant/spec.md) · VERIFIED
- [REQ-TENANT-003 · Protect appearance and logo writes with expected versions](../domains/tenant/spec.md) · VERIFIED
- [REQ-TENANT-004 · Deliver valid referenced media by public asset ID](../domains/tenant/spec.md) · VERIFIED

## DOM-UI

- [REQ-UI-001 · Validate form fields](../domains/ui/spec.md) · VERIFIED
- [REQ-UI-002 · Decide guarded navigation](../domains/ui/spec.md) · VERIFIED
- [REQ-UI-003 · Display a button with an icon](../domains/ui/spec.md) · VERIFIED
- [REQ-UI-004 · Report busy state](../domains/ui/spec.md) · VERIFIED
- [REQ-UI-005 · Resolve localized messages](../domains/ui/spec.md) · VERIFIED
- [REQ-UI-006 · Filter tenant palette values](../domains/ui/spec.md) · VERIFIED

## DOM-WIRE

- [REQ-WIRE-001 · Prepare device-bound requests](../domains/wire/spec.md) · VERIFIED
- [REQ-WIRE-002 · Discover gateway encryption keys](../domains/wire/spec.md) · VERIFIED
- [REQ-WIRE-003 · Report gateway liveness](../domains/wire/spec.md) · VERIFIED
- [REQ-WIRE-004 · Interpret GraphQL partial responses](../domains/wire/spec.md) · VERIFIED

