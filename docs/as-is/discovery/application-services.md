# Applications and services

Gate 1 static inventory. Paths below are relative to `apps/`. The root `package.json` target `dev:account` selects the first three rows. It does not launch the flag service. Availability in a particular environment remains unverified.

|Unit|Role and runtime boundary|Evidence|
|---|---|---|
|admin-portal|Vue browser app for account, session and tenant interactions. Pinia manages state. Vite serves development assets.|admin-portal/src/main.ts, admin-portal/src/api/client.ts, admin-portal/package.json|
|api-gateway|Node HTTP boundary. Fastify hosts GraphQL Yoga. Opens a keyring, checks allowed origins, selects upstream clients and defaults to port 3000.|api-gateway/src/main.ts, api-gateway/src/server.ts|
|auth-service|Development only (Program.cs lines 9–12). ASP.NET Core gRPC account service with shared data and tenant contracts. Gateway defaults to port 5001 for this upstream.|auth-service/src/auth-service/Program.cs and Atlas.AuthService.csproj, api-gateway/src/main.ts|
|feature-flag-service|Development only. Kestrel binds loopback HTTP/2 on 5002, exposes flag evaluation and tenant configuration reads, and connects to Auth. Startup rejects other environments because production transport is missing.|feature-flag-service/src/Program.cs lines 15–46|
|docs-portal|Separately served Vue application. The root redirects to /docs. Editorial story data includes work at different delivery stages, so inclusion is insufficient evidence of implementation.|docs-portal/README.md, docs-portal/src/modules/docs/stories.ts|
|storybook-vue|Component catalogue and browser test host on port 6006. Vue stories import the library and exercise interactions.|storybook-vue/package.json, storybook-vue/.storybook/main.ts, storybook-vue/src/stories/Button.stories.ts|

## Auxiliary executables

- `apps/feature-flag-service/ops/Atlas.AppearanceSeed.csproj` defines a separate operational seed utility. Its presence does not establish execution against any tenant.
- `scripts/tenant-fence-bench/tenant-fence-bench.csproj` compares data-provider behavior. `scripts/g4-g6-offline/project.json` defines a Node conformance test target. Neither declares a continuously running service.
- `infra/gke/g1-certificate/main.go` is a certificate utility. `scripts/istio-xds/auth_listener_test.go` is a Go test for mesh configuration.

See [dependency map](dependency-map.md) for libraries, tests and runtime connections and [technology stack](technology-stack.md) for deployment scope.
