# Proposed repository structure

This is a destination map derived from the [constitution](../../.specify/memory/constitution.md) and [current dependency inventory](../as-is/discovery/dependency-map.md). No directory move is part of this review.

| Current path | Proposed destination | Boundary and migration prerequisite |
|---|---|---|
| apps/admin-portal, apps/docs-portal, apps/storybook-vue | apps/atlas-monorepo/{admin-portal,docs-portal,storybook-vue} | One frontend Nx workspace. Preserve package names, Vite aliases, story discovery and static hosting fallbacks. |
| packages/libs/atlas-vue, packages/utils/pure-utils | apps/atlas-monorepo/packages/{libs/atlas-vue,utils/pure-utils} | Preserve ESM export paths, CSS entry points and browser compatibility. |
| apps/api-gateway | apps/atlas-services/api-gateway | Standalone Node 24 project with its own lockfile. First prove the exact utility artifact resolves in a clean isolated build. |
| apps/auth-service, apps/feature-flag-service | apps/atlas-services/{auth-service,feature-flag-service} | Retain src and tests per service. Keep appearance tooling with the flag service under ops. |
| packages/dotnet | apps/atlas-services/building-blocks | Move technical adapters and published contracts only. Place service policies with their owners before extraction. |
| proto/atlas | apps/atlas-services/proto/atlas | Preserve versioned protobuf packages, field numbers, service names and generated client imports. Investigate placeholder Ping separately. |
| infra/atlas-terraform, infra/gke/apps | infra/gcp/terraform, infra/gcp/gke/manifests | Preserve backend state keys, resource addresses, overlays and identity bindings. Keep fixture and standing definitions separate. |
| scripts, .github/workflows, docs, specs, openspec | Retain cross-project locations | Scope project-only scripts locally after checking callers. Keep prior evidence paths pinned to their source commit. |

## Dependency rules

1. Portal composition wires router, session store, tenant coordinator and API adapters. Stores never import the router. Views dispatch intents and receive results. Verify the import graph with alias resolution and runtime imports separated from type-only edges.
2. Applications consume public package entry points. Vue families import peers through public indexes. Pure utilities have no Vue or Node runtime dependencies. The gateway consumes a pinned, integrity-verified utility artifact. If distribution is unresolved, retain the current workspace edge and block extraction.
3. Gateway handlers depend on scoped interfaces and generated clients. Services share versioned messages and published data abstractions. No service imports another host or reaches into its internal repositories. Shared building blocks have no service project references.
4. Domain decisions depend on data interfaces. Storage adapters implement them. Separate grants enforce read, mutation and lifecycle roles even where collections are shared.
5. Check dependency direction through Nx graph and import rules, .NET project references, clean package consumer builds and Buf compatibility. Keep a before/after caller inventory for workflow paths, Docker build contexts, test fixtures, generation roots and documentation links.
