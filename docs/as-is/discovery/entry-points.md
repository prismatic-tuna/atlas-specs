# Entry points and route inventory

Gate 1 static discovery. Paths are repository-relative. Counts describe explicit route declarations, excluding framework-generated methods, tool UI routes and test fixtures. Mapping a handler establishes implementation evidence only. Deployed reachability and effective authorization remain unverified.

## Browser entry points

| Bootstrap | Route table | Screens and navigation |
|---|---|---|
| `apps/admin-portal/index.html` → `src/main.ts` | `apps/admin-portal/src/router/index.ts:14–35` | `/` redirects to `/dashboard` (TenantDashboard). `/login` and `/account` lazy-load LoginView and AccountView. Catch-all renders Not found. |
| `apps/docs-portal/index.html` → `src/main.ts` | `apps/docs-portal/src/router.ts:8–14` | Root and catch-all redirect to `/docs` (DocsView). Hashes scroll to sections. `src/modules/docs/stories.ts` includes both shipped and proposed content, so navigation here cannot establish feature delivery. |
| `apps/storybook-vue/package.json` dev script | `apps/storybook-vue/.storybook/main.ts` | Vue/Vite story discovery via the configured stories glob. Component examples and interactive checks live under `src/stories`. |

The admin guard redirects anonymous visitors to Login with a next path and redirects authenticated Login visits through nextPath. The fallback is the dashboard (`apps/admin-portal/src/router/session.ts:6–45`). Default and Orca tenant route modules both target the dashboard (`src/tenants/default.routes.ts:5`, `src/tenants/orca/orca.routes.ts:5` under admin). The asynchronous switch checks sequence and permission before committing routes. Tenant variants do not add distinct URLs.

## Gateway HTTP inventory

All references in this table are under `apps/api-gateway/src/`. `main.ts:8–49` validates allowed origins, opens the encryption keyring, creates the auth client and starts Fastify. Flags and tenant clients are constructed only in development. `server.ts:15–31` strips incoming identity headers and requires encryption for auth registration.

| Method | Path | Registration and scope |
|---|---|---|
| GET | `/healthz` | `server.ts` health response |
| GET, POST, OPTIONS | `/graphql` | `server.ts` Yoga schema exposes Query.health |
| GET | `/api/crypto/keys` | `server.ts:33` public keys when keyring present |
| POST | `/api/auth/login` | `auth/routes.ts:42,184–195` login and proof processing |
| POST | `/api/auth/logout` | `auth/routes.ts:325–326,451` session revocation and CSRF dependency |
| GET | `/api/me` | `auth/routes.ts:254,430` current identity |
| GET | `/api/auth/session` | `auth/routes.ts:371,453` session status |
| GET | `/api/flags` | `flags/route.ts:247`, conditional at `auth/routes.ts:439` |
| GET | `/api/tenant/config` | `tenant-config/route.ts:21`, conditional at `auth/routes.ts:433` |
| GET | `/api/tenant/assets/:assetId` | `tenant-config/asset-key.ts:1`, `tenant-config/assets.ts:18–34` published logo when tenant client present |

## Internal services and operations

Both .NET services explicitly reject non-development startup and bind loopback HTTP/2. The auth host maps a separate `/healthz` health check and AuthServiceImpl (`apps/auth-service/src/auth-service/Program.cs:8–18,121–122`). The feature host maps two services and uses a gRPC auth client, scoped verified tenant context and tenant settings reader (`apps/feature-flag-service/src/Program.cs:14–47`). These restrictions warrant checking separately against deployment definitions.

| Contract | RPC declarations | Implementation |
|---|---|---|
| `proto/atlas/auth/v1/auth.proto:7–25` | Register, Login, Refresh, ExchangeToken, ExchangeFlagsToken, MintMembershipToken, Logout, GetMe, ListMyMemberships, GetPermissions, GetJwks, ListDevices, RevokeDevice | `apps/auth-service/src/auth-service/AuthServiceImpl.cs:24–294` (method starts) |
| `proto/atlas/featureflag/v1/featureflag.proto:7–10` | Evaluate, GetRevision | `apps/feature-flag-service/src/FlagEvaluation.cs:13,21` |
| Same file, lines 12–15 | GetConfig, GetPublishedLogo | `apps/feature-flag-service/src/TenantConfigRead.cs:15,75` |

All 17 Atlas RPC names have matching override declarations. No corresponding mapped Ping service was found for `proto/placeholder/v1/ping.proto`. Registration and device administration have no matching dedicated gateway URLs in the ten paths above. Whether additional consumers exist remains open.

An independent write path is the appearance seed CLI (`apps/feature-flag-service/ops/Program.cs:12–35`). It selects seed, logo publish or unpublish, checks tenant and version operands and launches Node validation for seeds. The benchmark (`scripts/tenant-fence-bench/Program.cs`) and account smoke client (`scripts/smoke-account.mjs`) are separate tooling entry points.

## Background and event triggers

- In auth Sweep mode, the default, `Program.cs:25–35` registers RefreshRecoveryWorker and AuthExpiryWorker. Both use ten-second periodic timers (`RefreshRecoveryWorker.cs:13`, `AuthExpiryWorker.cs:71` alongside the auth host).
- Gateway timers and close handlers appear in `apps/api-gateway/src/auth/{memory-session-store.ts:12,sessions.ts:83,revocations.ts:65,routes.ts:455}`. Redis client error handling appears in `redis-session-store.ts:128`. This is session infrastructure. Message delivery guarantees are unknown.
- Under `apps/admin-portal/src/modules/`, `account/useSessionExpiry.ts:24–39` schedules expiry warnings and expiration, polling on focus and every minute. `flags/portal.ts:172,228–229` refreshes on timeout, visibility changes and focus.
- Searches for RabbitMQ, Kafka, PubSub, ServiceBus, BullMQ and CronJob markers in apps, packages, infrastructure and workflows, plus workflow schedule keys, found no explicit broker consumer or cron schedule. External scheduling and dynamically configured consumers remain unverified.
