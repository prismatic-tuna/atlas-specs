# Technology stack and delivery boundaries

## Build and runtime

- Root `package.json`, `package-lock.json` and `nx.json` define npm workspaces and Nx 24 orchestration. Build, typecheck and test depend on upstream builds. Protocol files and Buf configuration participate in shared inputs. Node 24 appears in CI and the portal container build. TypeScript, JavaScript, Vue SFCs and CSS make up the main browser stack. Vite 8 bundles assets. Storybook 10 hosts component examples.
- C# projects target .NET 10 with NuGet project dependencies. Auth has a .sln and flags a .slnx. The latter has its own build workflow. The Nx project files do not cover every .NET project. See [project references](dependency-map.md).
- Protocol Buffers and gRPC connect service processes. `buf.yaml`, `buf.gen.yaml`, `proto/` and the gateway package generation script describe contract inputs. Fastify, GraphQL and GraphQL Yoga provide the public-facing server stack. Argon2 and JWT libraries are declared in the Auth project.
- Bash, Python, Go and Node scripts support operations and verification. HCL defines cloud resources. YAML describes Actions, Kubernetes and Cloud Build operations.
- Vitest 5, Playwright Chromium, xUnit, Node test and Go tests appear in manifests, `apps/storybook-vue/vitest.config.ts`, `scripts/g4-g6-offline/project.json` and `scripts/istio-xds/`. Presence establishes test tooling only.

## Data lifecycle

`packages/dotnet/Atlas.Data/TenantMigrationPlan.cs` and `TenantProvisioningCoordinator*.cs` cover tenant provisioning and migration coordination. Auth's tracked `apps/auth-service/src/auth-service/migrations.lock` is empty at this snapshot. Compare `apps/auth-service/tests/auth-service-tests/MigrationLockTests.cs` with the separate data test lock and `TenantMigrationContract.cs` under Atlas.Data.Contracts.Tests. No applied production schema or migration history can be inferred from these files. MongoDB.Driver backs Atlas.Data.MongoDb. The repository also contains an in-memory provider, memory and Redis gateway sessions, and browser IndexedDB usage in `packages/utils/pure-utils/src/request/secure.ts`. CI's paused contracts job names MongoDB 8 and Redis 7. These versions describe fixtures.

## Infrastructure

|Evidence|Declared scope|
|---|---|
|infra/atlas-terraform/environments/gke/*.tf|Terraform 1.13.5, Google provider 6.50.0, GCS backend, cluster and network, IAM, registry and certificate authority resources. The separate proposals/atlas12-first-window/fixture tree is proposal evidence only.|
|infra/dev-mesh/README.md, render*.sh and Dockerfiles|Development mesh rendering and Auth and gateway images.|
|infra/gke/cloudbuild-build.yaml, images/, apps/workloads.yaml and mesh-policy.yaml|Cloud Build inputs and Kubernetes definitions for Auth and gateway. Mesh installation and verification scripts sit alongside them. No flag service workload identified in this manifest.|
|infra/portal/Dockerfile and default.conf.template|Build selects admin or docs portal, then serves static assets through nginx 1.27 on port 8080 with distinct cache policies. Actual hosting status is unknown.|

## GitHub Actions

All five definitions below live under `.github/workflows/`. This is a static assessment. Runner history, repository-level disablement, secrets, approvals and deployed state were not verified.

|File|Triggers and responsibility|
|---|---|
|ci.yml|PR and main push. The data-contracts job has a constant false guard. The quality job has no equivalent job guard and includes npm, lint, typecheck, build and browser tooling. README describes CI as disabled. Check repository settings before treating quality as enforced.|
|feature-flag-build.yml|Path-filtered PR check restoring and compiling the flag service in Release using SDK 10.|
|gke-deploy.yml|Push and manual dispatch with plan, deploy and fixture preflight, creation and retirement jobs. Operations are conditional.|
|istio-offline-xds.yml|PR job for synthetic listener and cluster configuration checks.|
|terraform-validate.yml|Manual, PR and push triggers for Istio charts and infrastructure validation.|
