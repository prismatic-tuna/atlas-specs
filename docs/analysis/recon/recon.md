---
title: Atlas execution boundaries
type: codebase
repository: prismatic-tuna/atlas-monorepo
branch: work
commit: a5450f3765ec9b7ad77e46a852a12a47a42aa769
status: draft
validation: static
---
# Atlas execution boundaries

Use the [brief](brief.md) for scope. Each citation applies to the commit above.

1. The browser uses a session-oriented API. The gateway discards asserted identity headers before route processing (apps/api-gateway/src/server.ts:15–29, buildServer). Its GraphQL schema only defines health. Login and account access use the HTTP handlers in auth/routes.ts and a typed gRPC client. Registration exists in the Auth contract without a corresponding gateway registration path.
2. Tenant selection crosses store, reader and router. The store imports switchTenantRoutes (apps/admin-portal/src/stores/tenant.ts:12,120), the router imports TenantDashboard (router/index.ts:9) and that component imports the store (tenants/TenantDashboard.vue:6). This is a static dependency cycle. Store access in component setup defers evaluation. No initialization failure was observed or established. Session record rotation and ownership processing appear in apps/api-gateway/src/auth/sessions.ts:319–410. Storage and the Auth recovery worker are separate consistency boundaries.
3. The portal launch set in package.json omits the flag host, although development constructs both clients (apps/api-gateway/src/main.ts:36–44). Their shared upstream maps two services (apps/feature-flag-service/src/Program.cs:35–46). A reachable login does not establish that configuration or evaluation works.
4. The mesh policy explicitly bridges loopback calls (infra/gke/apps/mesh-policy.yaml:49–85). The same policy lists ten Auth operations at lines 29–47. RPC definitions alone overstate that caller's reach. The private fixture additions 32fbb30 and 6c83719 describe gateway and Mongo testing history. The Auth startup file's available history begins with 20d25ef. Earlier design rationale is unknown.

Detailed traces and exceptions are indexed in [the functional catalogue](../../as-is/product/functional-requirements.md).
