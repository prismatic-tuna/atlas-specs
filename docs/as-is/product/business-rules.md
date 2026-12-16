# Business rule index

The [matrix](../validation/traceability-matrix.md) maps every BR identifier to the requirement holding its full rule, conditions, examples and evidence. The following groups identify which decision takes precedence when domains interact.

| Decision | Rule owners | Boundary |
|---|---|---|
| Is an account sufficient for access? | [BR-AUTH-001–002](../domains/auth/spec.md), [BR-ACCESS-001](../domains/access/spec.md) | Registration creates identity. A membership read separately controls available tenants. |
| Can an earlier tenant switch win? | [BR-ACCESS-002](../domains/access/spec.md), [BR-TENANT-002](../domains/tenant/spec.md) | Freshness of a UI request and authority to receive a cached projection are independent checks. |
| Can a session continue? | [BR-AUTH-003–006](../domains/auth/spec.md) | Session state, device activity and rotation outcomes matter. Revocation timing can cross process boundaries. |
| Which appearance is delivered? | [BR-TENANT-001–004](../domains/tenant/spec.md), [BR-UI-006](../domains/ui/spec.md) | Storage readiness, version checks, media publication and palette validation precede presentation. |
| Which flag decision applies? | [BR-FLAGS-001–002](../domains/flags/spec.md) | Evaluation precedence differs from edit permission. A client-visible result never grants write access. |
| Which checks belong to the caller? | [BR-WIRE-001–004](../domains/wire/spec.md), [BR-AUTH-007–008](../domains/auth/spec.md) | Key discovery, token verification and liveness have separate meanings. |
| How is state presented? | [BR-UI-001–005](../domains/ui/spec.md), [BR-DOCS-001](../domains/docs/spec.md) | Rendering and navigation decisions operate within the client. |
