# Candidate domain boundaries for review

The [feature inventory](../discovery/feature-inventory.md) supplies evidence for each grouping. Actors describe observed usage or likely consumers, without assigning formal privileges. These boundaries are inferred from behavior and remain subject to Gate 1 approval.

| Candidate | Actor and purpose | Key records or decisions | Feature references |
|---|---|---|---|
| DOM-AUTH · Identity and sessions | Account holder signs in, maintains a session and signs out. Registration also exists at the RPC boundary. | User, device, refresh session | FEAT-AUTH-001–003 |
| DOM-ACCESS · Membership and access | Member selects a tenant and retrieves effective account access. | Membership, tenant selection, role, permission | FEAT-ACCESS-001–002 |
| DOM-TENANT · Tenant operations and presentation | Operator provisions storage and maintains appearance. Portal consumes tenant settings. | Registration, migration, settings version, logo | FEAT-TENANT-001–003 |
| DOM-FLAGS · Feature delivery | Client requests decisions for a tenant and user. Settings writer checks changes. | Definition, override, revision, variant | FEAT-FLAGS-001–002 |

## Supporting capabilities

| Candidate | Consumer and contribution | Feature references |
|---|---|---|
| DOM-UI · Component toolkit | Vue application authors assemble forms and guard navigation. Storybook exercises components. | FEAT-UI-001–003 |
| DOM-DOCS · Product history | Readers browse indexed stories by section. This is a separate surface from interactive component examples. | FEAT-DOCS-001 |
| DOM-WIRE · Protected requests | Application developers attach proofs and encrypt request bodies. | FEAT-WIRE-001 |

## Boundaries to confirm

- Identity returns memberships that drive tenant selection. Tenant selection affects configuration and flag requests. Distinguish a user's membership from the tenant's operational registration.
- Settings and flag evaluation share a service. Keep appearance and rollout decisions separate during tracing. Confirm whether tenant lifecycle and branding have different owners.
- Client-side gates can affect visibility. Verify server authorization independently in later analysis.
- Confirm whether the reusable toolkit should be treated as a primary product alongside account services. Keep deployment, data providers and developer tooling in technical scope regardless of business ownership.
- Existing OpenSpec capability descriptions need reconciliation with code after review. No completeness, production reachability or requirement approval is implied.

## Gate 2 scope

The four business domains and three supporting groups were approved at Gate 1. The [matrix](../validation/traceability-matrix.md) expands the original 15 observations to 27 scoped feature records. Device management and signing keys remain under Auth. Tenant branding includes public logo delivery. Operational tooling, delivery infrastructure and developer checks are documented as dependencies and constraints. No ownership hierarchy was inferred from service names.
