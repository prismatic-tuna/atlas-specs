# Observable quality constraints

These observations describe implementation limits and evidence gaps. No SLA, load result or recovery objective is implied.

| Dimension | Configured or coded behavior | Verification limit |
|---|---|---|
| Performance | Gateway Auth RPC deadline 2 s, evaluation 1.25 s and tenant reads 2.5 s. See [client evidence](../architecture/integration-architecture.md). | No tail latency or throughput measurements. |
| Scale | Auth client pools 32/8/8 per client, separate login handling. Membership listing limits to 100. Deployment requests one replica per shown service. | No sustainable concurrency established. |
| Availability | Gateway health handler returns a local result. Failure circuits and cache revision checks constrain upstream calls. | Health alone says nothing about end-to-end serviceability. |
| Reliability | Bounded revocation timers and periodic recovery. See [events](../contracts/event-contracts.md). | No durable retry guarantee or recovery-time measurement. |
| Security | Gateway session constants define 30 min idle, 7 day absolute and 60 s touch interval (apps/api-gateway/src/auth/sessions.ts). | Effective expiry also depends on Auth and storage. |
| Data integrity | Version checks, tenant scopes, startup validation and confirmation reads. See [data model](../contracts/database-schema.md). | Live indexes, transaction topology and migration completion unknown. |
| Maintainability | Workspace packages, project references and generated RPC inputs enforce build ordering. Tenant store and router form a static cycle. | No measured cost or change-failure rate. |
| Observability | Worker warnings in packages/dotnet/Atlas.Data/AtlasDataExtensions.cs:253–270, audit persistence in SettingsWriter.cs, separate health routes. | No evidence of operator alert delivery or audit retention period. |
| Accessibility | Live regions in ToastViewport.vue:71,79 and FieldMessage.vue:25 under packages/libs/atlas-vue/src/components. Storybook assertions and focus tests exist. | No independent assistive technology or conformance audit. |
| Compatibility | Browser flows depend on Web Crypto and IndexedDB. BroadcastChannel presence is checked. Both .NET hosts require Development. | No device or browser support matrix validated. |
| Disaster recovery | Development replicas use in-memory state per infra/gke/apps/workloads.yaml:1–5. Persistent provider code exists. | Backup, restore drill, RTO and RPO unknown. |
