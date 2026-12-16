# Atlas repository inventory

Snapshot `a5450f3765ec9b7ad77e46a852a12a47a42aa769` on the requested main checkout. [Selected paths and classifications](files.csv) come from the HEAD tree, excluding this report, installed dependencies and local build outputs.

| Area | Files | How to navigate |
|---|---:|---|
| apps | 238 | [Six deployable or development surfaces](application-services.md), [routes, RPCs and timers](entry-points.md) |
| packages | 404 | Vue, utility code, .NET data and contracts. See [dependency edges](dependency-map.md). |
| proto | 3 | Auth and feature/tenant contracts plus a placeholder Ping. Its use is unresolved. |
| infra | 87 | Mesh, GKE, Terraform, portal images and proposals. [Stack and deployment](technology-stack.md) distinguishes fixtures from workloads. |
| scripts, eslint-rules, .github | 30 | Developer wrappers, smoke and deployment checks, lint rules, five workflows and Dependabot |
| docs, specs, openspec, .specify | 880 | Guides, images, target designs and workflow records. See [framework review](../../analysis/frameworks.md). |
| Remaining paths | 43 | Root tooling, policies, licensing, editor settings and reports |

Counts describe the full source snapshot. The linked inventory includes only selected paths.

## Operational evidence

[Environment references](environment.csv) indexes 73 distinct names at 133 locations without values. It covers example assignments, literal Node and Vite properties, quoted lookups, direct .NET environment calls and selected shell expansions. Start with .env.example and scripts/dev-env.sh. Some entries are local script variables. Dynamic keys, hierarchical .NET configuration and external bindings need further tracing. Presence does not imply a required secret.

Filter files.csv by Test for stories, fixtures and suites. Gateway examples include memory-auth-fixture, redis-fixture and g3-runtime-fixture under apps/api-gateway/src/tests. Auth tests include gateway and tenant fixtures. Compare apps/auth-service/src/auth-service/migrations.lock with packages/dotnet/Atlas.Data.Tests/migrations.lock and Atlas.Data/TenantMigrationPlan.cs during data analysis. No standalone tracked SQL scripts surfaced. Migration execution in any live database is unknown.

## Change history

Git reports 50 reachable commits and a non-shallow checkout. History begins at 20d25ef (Init). Commit 32fbb30 added private gateway fixture work, 6c83719 exercised Mongo-backed auth, 78c9dd4 separated fixture issuer configuration and a5450f3 staged standing issuer access. This sequence helps distinguish rehearsal from standing infrastructure. It cannot establish live deployment or which approvals were obtained.
