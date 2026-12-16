# Feature inventory at Gate 1

Each identifier points to a source observation. The middle segment links to the [candidate domain](../product/business-domain-map.md). Line numbers refer to the analysis snapshot. These examples establish scope only. They do not certify runtime success or define requirements.

| ID | Behavior visible in code | Repository-relative evidence |
|---|---|---|
| FEAT-AUTH-001 | Registration RPC trims email and display name and rejects invalid details. Public registration screen remains unconfirmed. | `apps/auth-service/src/auth-service/AuthServiceImpl.cs:24-39` |
| FEAT-AUTH-002 | Login reads device proof and returns memberships. Refresh checks device activity. | `apps/auth-service/src/auth-service/AuthServiceImpl.cs:58-117` |
| FEAT-AUTH-003 | Gateway exposes logout and session lookup. Portal routes include login and account. | `apps/api-gateway/src/auth/routes.ts:326-371`, `apps/admin-portal/src/router/index.ts:14-32` |
| FEAT-ACCESS-001 | Account lookup checks membership for a requested tenant and returns roles and permissions. | `apps/api-gateway/src/auth/routes.ts:254-315` |
| FEAT-ACCESS-002 | Tenant switching rejects unknown membership and tracks overlapping requests against session generation. | `apps/admin-portal/src/stores/tenant.ts:81-109` |
| FEAT-TENANT-001 | Coordinator exposes provisioning, versioned migration queueing and processing of due work. | `packages/dotnet/Atlas.Data/TenantProvisioningCoordinator.cs:40-114` |
| FEAT-TENANT-002 | Gateway validates tenant ID, projects configuration and checks conditional request tags. | `apps/api-gateway/src/tenant-config/route.ts:21-58` |
| FEAT-TENANT-003 | Operations CLI accepts appearance seed and logo publish/unpublish commands with tenant and version checks. | `apps/feature-flag-service/ops/Program.cs:11-25` |
| FEAT-FLAGS-001 | Gateway obtains a flags token for the tenant. The evaluator uses platform and override inputs, weighted variants and unavailable defaults. | `apps/api-gateway/src/flags/route.ts:247-265`, `apps/feature-flag-service/src/FlagEngine.cs:84-216` |
| FEAT-FLAGS-002 | Settings writer distinguishes denied, unavailable and invalid operations. Caller exposure needs tracing. | `apps/feature-flag-service/src/SettingsWriter.cs:47-62` |
| FEAT-UI-001 | Builder checks field rules and maps schema issues to fields. | `packages/libs/atlas-vue/src/builder/validate.ts:68-156` |
| FEAT-UI-002 | Route gate distinguishes waiting, allowing and denial for authentication, permission or feature state. | `packages/libs/atlas-vue/src/router/index.ts:9-37` |
| FEAT-UI-003 | Button stories include interactive play functions. | `apps/storybook-vue/src/stories/Button.stories.ts:209,236,297,343,391` |
| FEAT-DOCS-001 | Portal redirects unknown paths to the docs index and provides section links and anchor scrolling. | `apps/docs-portal/src/router.ts:5-14`, `apps/docs-portal/src/modules/docs/DocsView.vue:1-28` |
| FEAT-WIRE-001 | Client exposes device key creation, proof middleware and body encryption. Coverage across callers remains open. | `packages/utils/pure-utils/src/request/secure.ts:49,118,328` |

## Gate 2 supplement

The [expanded matrix](../validation/traceability-matrix.md) retains these 15 IDs and adds AUTH-004–008 (rotation, device management, signing keys and health), TENANT-004 (public asset delivery), UI-004–006 (busy announcements, message inheritance and palette validation) and WIRE-002–004 (key discovery, health and GraphQL error handling). See [library surfaces](library-surfaces.md) for inventory-only exports.
