# OpenSpec baseline review · Gate 3

The [current-state project](../as-is/openspec/README.md) covers the 27 verified records at a5450f3765ec9b7ad77e46a852a12a47a42aa769. It was initialized with OpenSpec 2.4.1 using `openspec init docs/as-is --tools none --no-animation`. Its seven capability files contain the normative statements for review. The domain notes remain supporting evidence. Gate 3 approval established this project as the reference for these current behaviors.

The [root configuration](../../openspec/config.yaml) explicitly treats root specs as target architecture. Its [conversion review](../../openspec/conversion-review.md) leaves the numbered design pending owner review. The [refinement proposal](../../openspec/changes/refine-atlas-domains/proposal.md) revises that design. Its completed checklist does not establish implementation parity or approval. All three inputs remain intact. The current-state project has no change proposals.

## Decisions on overlap

| Topic | Comparison and disposition |
|---|---|
| Production startup | Root authentication scenario “Verified production startup” permits startup after mesh checks. Both actual .NET hosts reject non-Development startup. The target scenario is excluded. AUTH-008 covers the healthy Auth host only. See [GAP-06](../as-is/validation/open-questions.md). |
| Gateway checks | Root R-200-4 includes dependency-sensitive readiness. The gateway exposes local liveness and a GraphQL health query. WIRE-003 covers these handlers only. No readiness contract was inferred. |
| Documentation | R-170-2 and DOCS-001 agree on the unmatched-path redirect. The target's precise scroll offset remains outside the accepted example. |
| Tenant access | R-262-1 and R-262-3 address reader admission. TENANT-002 records the gateway’s separate authorization and ETag decision. A cached representation does not grant access. |
| Settings | FLAGS-002 describes the internal writer. TENANT-003 describes the operator CLI. There is no assumption of a mounted mutation endpoint or identical audit coverage. |
| UI and toolkit | Component and utility clauses are broader than the observed examples. See [inventory-only surfaces](../as-is/discovery/library-surfaces.md). No blanket compliance claim is made. |

## Requirement crosswalk

Each row links a current requirement to relevant design topics by document number and root capability. These links indicate subject overlap. Only the scoped observations above address agreement. No target-only clauses or unresolved interpretations were imported.

| Current requirement | Numbered design and related root capability |
|---|---|
| [REQ-AUTH-001](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-AUTH-002](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) / [160](../../specs/160-admin-portal-session.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) / [220](../../specs/220-rest-api.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-AUTH-003](../as-is/openspec/specs/account-sessions/spec.md) | [160](../../specs/160-admin-portal-session.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) / [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) / [220](../../specs/220-rest-api.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-AUTH-004](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-AUTH-005](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-AUTH-006](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-AUTH-007](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-AUTH-008](../as-is/openspec/specs/account-sessions/spec.md) | [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) |
| [REQ-ACCESS-001](../as-is/openspec/specs/tenant-access/spec.md) | [161](../../specs/161-admin-portal-tenants.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) / [210](../../specs/210-auth-service.md) · [authentication](../../openspec/specs/authentication/spec.md) / [220](../../specs/220-rest-api.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-ACCESS-002](../as-is/openspec/specs/tenant-access/spec.md) | [161](../../specs/161-admin-portal-tenants.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) / [162](../../specs/162-admin-portal-tenant-presentation.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) |
| [REQ-FLAGS-001](../as-is/openspec/specs/feature-delivery/spec.md) | [260](../../specs/260-flag-evaluation.md) · [feature-flags](../../openspec/specs/feature-flags/spec.md) / [261](../../specs/261-flag-evaluation-rpc.md) · [feature-flags](../../openspec/specs/feature-flags/spec.md) / [265](../../specs/265-gateway-flags-config-routes.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-FLAGS-002](../as-is/openspec/specs/feature-delivery/spec.md) | [264](../../specs/264-tenant-settings-writer.md) · [tenant-settings](../../openspec/specs/tenant-settings/spec.md) |
| [REQ-TENANT-001](../as-is/openspec/specs/tenant-operations/spec.md) | [135](../../specs/135-dotnet-building-blocks.md) · [service-foundations](../../openspec/specs/service-foundations/spec.md) |
| [REQ-TENANT-002](../as-is/openspec/specs/tenant-operations/spec.md) | [262](../../specs/262-tenant-config-read.md) · [tenant-settings](../../openspec/specs/tenant-settings/spec.md) / [265](../../specs/265-gateway-flags-config-routes.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-TENANT-003](../as-is/openspec/specs/tenant-operations/spec.md) | [263](../../specs/263-appearance-ops-tool.md) · [tenant-settings](../../openspec/specs/tenant-settings/spec.md) |
| [REQ-TENANT-004](../as-is/openspec/specs/tenant-operations/spec.md) | [262](../../specs/262-tenant-config-read.md) · [tenant-settings](../../openspec/specs/tenant-settings/spec.md) / [263](../../specs/263-appearance-ops-tool.md) · [tenant-settings](../../openspec/specs/tenant-settings/spec.md) / [265](../../specs/265-gateway-flags-config-routes.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-UI-001](../as-is/openspec/specs/vue-interactions/spec.md) | [156](../../specs/156-atlas-vue-form-builder.md) · [vue-builders](../../openspec/specs/vue-builders/spec.md) |
| [REQ-UI-002](../as-is/openspec/specs/vue-interactions/spec.md) | [154](../../specs/154-atlas-vue-route-guards.md) · [vue-access](../../openspec/specs/vue-access/spec.md) |
| [REQ-UI-003](../as-is/openspec/specs/vue-interactions/spec.md) | [141](../../specs/141-atlas-vue-button-link.md) · [vue-actions](../../openspec/specs/vue-actions/spec.md) / [158](../../specs/158-atlas-vue-storybook.md) · [vue-integration](../../openspec/specs/vue-integration/spec.md) |
| [REQ-UI-004](../as-is/openspec/specs/vue-interactions/spec.md) | [140](../../specs/140-atlas-vue-busy-state.md) · [vue-actions](../../openspec/specs/vue-actions/spec.md) |
| [REQ-UI-005](../as-is/openspec/specs/vue-interactions/spec.md) | [114](../../specs/114-atlas-vue-locale.md) · [vue-foundations](../../openspec/specs/vue-foundations/spec.md) |
| [REQ-UI-006](../as-is/openspec/specs/vue-interactions/spec.md) | [120](../../specs/120-utils-pure-utils.md) · [shared-utilities](../../openspec/specs/shared-utilities/spec.md) / [162](../../specs/162-admin-portal-tenant-presentation.md) · [admin-portal](../../openspec/specs/admin-portal/spec.md) |
| [REQ-DOCS-001](../as-is/openspec/specs/documentation-navigation/spec.md) | [170](../../specs/170-docs-portal.md) · [docs-portal](../../openspec/specs/docs-portal/spec.md) |
| [REQ-WIRE-001](../as-is/openspec/specs/request-handling/spec.md) | [120](../../specs/120-utils-pure-utils.md) · [shared-utilities](../../openspec/specs/shared-utilities/spec.md) / [225](../../specs/225-secure-transport.md) · [secure-transport](../../openspec/specs/secure-transport/spec.md) |
| [REQ-WIRE-002](../as-is/openspec/specs/request-handling/spec.md) | [225](../../specs/225-secure-transport.md) · [secure-transport](../../openspec/specs/secure-transport/spec.md) |
| [REQ-WIRE-003](../as-is/openspec/specs/request-handling/spec.md) | [200](../../specs/200-api-gateway.md) · [api-gateway](../../openspec/specs/api-gateway/spec.md) |
| [REQ-WIRE-004](../as-is/openspec/specs/request-handling/spec.md) | [120](../../specs/120-utils-pure-utils.md) · [shared-utilities](../../openspec/specs/shared-utilities/spec.md) |
