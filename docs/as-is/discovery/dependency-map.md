# Dependency map

Arrows run from consumer to dependency. Manifest references establish build coupling. Runtime observations come from composition code. Optional edges depend on configuration.

## Runtime connections

|Consumer → provider|Condition and evidence|
|---|---|
|Admin portal → gateway|Browser requests use a fetch adapter with tenant and authentication handling. Compare `apps/admin-portal/src/api/client.ts` and `apps/api-gateway/src/server.ts`. Hosting and origin policy determine reachability.|
|Gateway → Auth|Gateway constructs AuthClient with the configured gRPC address. See `apps/api-gateway/src/main.ts`, `src/clients/auth.ts` in that app and `proto/atlas/auth/v1/auth.proto`.|
|Gateway → flag and tenant clients → feature-flag-service → Auth|Only development wires both gateway clients. Flag service registers an Auth gRPC channel and maps FlagEvaluation and TenantConfigRead. See both apps’ main entry points, `apps/api-gateway/src/clients/{feature-flags,tenant-config}.ts` and `proto/atlas/featureflag/v1/featureflag.proto`. The flag service assumes local Auth, so separate container placement needs review.|
|Gateway → memory or Redis|Session provider selection in `apps/api-gateway/src/auth/open-session-store.ts` is separate from .NET data provider selection.|
|Auth and flag services → Atlas.Data → memory or MongoDB|See both service project files, `packages/dotnet/Atlas.Data/{AtlasDataExtensions,DataSettings}.cs`. Shared contracts do not establish a shared live database.|

The Ping client and `proto/placeholder/v1/ping.proto` exist. Production routing to a separate Ping service is unconfirmed.

## JavaScript workspace edges

Evidence comes from the six child package.json files matched by root workspaces. The root supplies shared Nx, Vite, Vitest, lint and formatting tooling.

|Path|Direct local dependencies|Other selected dependencies|
|---|---|---|
|apps/admin-portal|@atlas/pure-utils, atlas-vue|Pinia, Vue Router|
|apps/api-gateway|@atlas/pure-utils|Fastify, GraphQL Yoga, jose, grpc-js, Buf protobuf, redis|
|apps/docs-portal|None declared|Vue, Vue Router|
|apps/storybook-vue|atlas-vue|Lucide Vue, Storybook and Playwright tooling|
|packages/libs/atlas-vue|@atlas/pure-utils as a development dependency|class-variance-authority, clsx, ts-pattern, Vue peer and optional Vue Router peer|
|packages/utils/pure-utils|None declared|file-saver|

## .NET project references

Each row summarizes direct ProjectReference entries in the corresponding .csproj. Shared projects live in `packages/dotnet/<project>/<project>.csproj`. Service and operational projects live under their application folders.

|Consumer|Direct project references|
|---|---|
|Atlas.AuthService, Atlas.FeatureFlagService|Each references Atlas.Auth.Contracts, Atlas.Data and Atlas.TenantSettings.Contracts|
|Atlas.AppearanceSeed|Atlas.Data, Atlas.TenantSettings.Contracts|
|Atlas.TenantSettings.Contracts|Atlas.Data|
|Atlas.Auth.Contracts|Atlas.Data.Abstractions|
|Atlas.Data|Atlas.Data.Abstractions, Atlas.Data.InMemory, Atlas.Data.MongoDb|
|Atlas.Data.InMemory, Atlas.Data.MongoDb|Each references Atlas.Data.Abstractions|
|Atlas.Data.Abstractions|None|
|Atlas.AuthService.Tests|Atlas.AuthService|
|Atlas.FeatureFlagService.Tests|Atlas.FeatureFlagService, Atlas.AppearanceSeed|
|Atlas.Data.Tests|Atlas.Data, Atlas.Data.Contracts.Tests, Atlas.TenantSettings.Contracts|
|Atlas.Data.Contracts.Tests|Atlas.Data.Abstractions, Atlas.Data|
|scripts/tenant-fence-bench|Atlas.Data.InMemory, Atlas.Data.MongoDb|

The tenant settings contract pulls in the data composition project and both provider implementations transitively. The auth contract depends only on abstractions. Whether this asymmetry is intended remains open. Dynamic imports, indirect package dependencies and runtime cycles await deeper tracing.
