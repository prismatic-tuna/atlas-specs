# Tenant access

## Purpose

Describe how the gateway checks current membership and the portal selects a tenant without committing stale results.

## Requirements

### Requirement: REQ-ACCESS-001 Resolve a member’s tenant access

The gateway SHALL check fresh admitted membership before tenant exchange for `/api/me` and return HTTP 403 when the requested tenant is absent. Membership summaries SHALL omit missing registry entries.

[Evidence](#req-access-001)

#### Scenario: REQ-ACCESS-001 Resolve a member’s tenant access

- **GIVEN** a bound session and tenant outside the fresh list
- **WHEN** the member requests /api/me
- **THEN** the gateway returns 403 without tenant exchange.

### Requirement: REQ-ACCESS-002 Switch tenant context

The portal SHALL discard a pending tenant selection when a newer selection supersedes it or the session generation changes.

[Evidence](#req-access-002)

#### Scenario: REQ-ACCESS-002 Switch tenant context

- **GIVEN** two eligible overlapping tenant switches
- **WHEN** the older configuration completes after the newer selection commits
- **THEN** the newer tenant and configuration remain selected.

## Implementation evidence

### REQ-ACCESS-001

[Supporting analysis](../../../domains/access/spec.md) · BR-ACCESS-001 · source snapshot `a5450f3`

- [`apps/api-gateway/src/auth/routes.ts`](../../../../../apps/api-gateway/src/auth/routes.ts#L248) · `registerMe` · lines 248-317
- [`apps/api-gateway/src/auth/memberships.ts`](../../../../../apps/api-gateway/src/auth/memberships.ts#L13) · `membershipSummaries` · lines 13-34
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L219) · `GetMe and GetPermissions` · lines 219-243
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L244) · `ListMyMemberships` · lines 244-273
- [`apps/auth-service/src/auth-service/AuthServiceImpl.cs`](../../../../../apps/auth-service/src/auth-service/AuthServiceImpl.cs#L22) · `MembershipLimit` · lines 22

### REQ-ACCESS-002

[Supporting analysis](../../../domains/access/spec.md) · BR-ACCESS-002 · source snapshot `a5450f3`

- [`apps/admin-portal/src/stores/tenant.ts`](../../../../../apps/admin-portal/src/stores/tenant.ts#L81) · `setTenant` · lines 81-173
- [`apps/admin-portal/src/router/index.ts`](../../../../../apps/admin-portal/src/router/index.ts#L41) · `switchTenantRoutes` · lines 41-55
