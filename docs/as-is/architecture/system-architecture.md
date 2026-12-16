# System and component architecture

At a5450f3 two audiences share the Vue toolkit. Account holders use the admin application. Readers and developers use the docs portal and Storybook. An operator invokes the appearance CLI separately. The [workspace map](../discovery/dependency-map.md) records package and project edges.

```mermaid
flowchart LR
  User --> Admin[Vue admin / Pinia]
  Reader --> Docs[Docs portal]
  Developer --> SB[Storybook]
  SB --> Vue[atlas-vue]
  Admin --> Vue
  Admin --> Client[pure-utils request]
  Client --> GW[Fastify gateway]
  GW --> Session[(Memory or Redis)]
  GW -->|gRPC| Auth[Auth host]
  GW -. development .-> Flags[Flag and config host]
  Flags -->|Auth RPC| Auth
  Auth --> Data[Atlas.Data]
  Flags --> Data
  Operator --> CLI[Appearance CLI]
  CLI --> Data
  Data --> Store[(Process memory or MongoDB)]
```

Shared library edges denote code reuse. In-memory instances are process-local. A common library cannot synchronize two independent hosts. Check provider and database identity before treating membership, settings or logo writes as visible across processes.

## Composition and constraints

- The portal bootstraps Vue, Pinia and router. Tenant-specific route descriptors select a dashboard at runtime. Route guards control navigation. The gateway and services own data access decisions. See [entry points](../discovery/entry-points.md) and [cycle analysis](../../analysis/recon/recon.md).
- Fastify builds a server with optional Auth and encryption. The main executable supplies both. It rejects an empty or malformed origin set and registers feature clients in development. Yoga handles health queries separately. See apps/api-gateway/src/main.ts:8–49 and server.ts:10–69.
- The Auth host maps AuthServiceImpl and health checks. The flag host maps FlagEvaluation and TenantConfigRead. Its verified tenant context is scoped per request and its snapshot cache is singleton (apps/feature-flag-service/src/Program.cs:25–46). The data extensions select repository and unit-of-work implementations and register startup checks (packages/dotnet/Atlas.Data/AtlasDataExtensions.cs:160–204).
- The CLI and scripts are distinct entry points. Existence of a service class or data writer does not establish an externally callable operation. See [integration boundaries](integration-architecture.md).

## Deployment

Local development uses Vite and Node alongside .NET hosts. The account npm command runs three projects. The flag host on loopback 5002 is an additional dependency for live config and flags. The admin and docs images select a static nginx payload. Storybook runs separately on 6006.

The GKE workload definitions specify one development replica each of gateway and Auth, private services and volatile state (infra/gke/apps/workloads.yaml:1–15,70–104). The Istio sidecars mediate local gRPC across pods. The workload file does not include the flag host. A Terraform proposal fixture and its standing environment have distinct paths. No apply, deployment or live cluster inspection was performed. See [deployment inputs and pipelines](../discovery/technology-stack.md).
