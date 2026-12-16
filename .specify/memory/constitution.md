# Atlas Constitution

## Core Principles

These rules apply to every spec.

### G-1 Hosted CI only

Builds, tests and checks MUST run on GitHub-hosted Actions. No patch may rely on a
developer machine, a shared cluster or a VM for its acceptance.

### G-2 No secrets in Git

Credentials, keys, tfvars, state, plans, kubeconfigs and `.env` files MUST stay out
of Git, PRs, issues, logs and chat. Only `.env.example` files are committed.

### G-3 Fail closed

Missing configuration, unknown tenants, unverified identities and unavailable
dependencies MUST be errors, never silent defaults that grant access.

### G-4 Additive cloud IAM

Infrastructure MUST use additive IAM members only and MUST NOT take over
Google-managed default identities.

### G-5 Approval gates

A merged PR is not approval to deploy. Live changes MUST happen only through the
approval-gated deploy (SPEC-010).

### G-6 One owner per contract

Every API, schema and stored document MUST have one owning project. Others MUST
consume it through that project's published contract.

### G-7 Reproducible builds

Lockfiles MUST be committed, tool versions MUST be pinned, and container images MUST
be deployed by digest.

### G-8 One spec, one concern, no spec references

Each spec MUST be standalone and own exactly one technical concern. It names concrete
artifacts, never other specs. Only the spec index (`specs/README.md`) relates specs to
each other.

### G-9 Keep designs simple (KISS)

Choose the smallest design that satisfies the acceptance scenarios. Every new
dependency, abstraction or switch MUST address a current requirement or enforce
an ownership boundary. Remove unused paths. A single format needs no registry
for hypothetical formats.

### G-10 Separate responsibilities

Adapters parse inputs and translate outputs. Application code coordinates use
cases. The owning domain decides business outcomes. Domain rules MUST be testable
without a browser, network, framework runtime or database. Storage and transport
changes MUST leave these rules intact. A use case MUST call the owner's
published contract. It MUST NOT import another domain's private modules or
write directly to its storage.

### G-11 Reject legacy workarounds

Use `specs/` as the requirements baseline and `openspec/specs/` for accepted
target capabilities. Existing behavior alone cannot justify a requirement.
Resolve conflicting requirements before implementation. Never copy legacy
fallbacks, duplicate rules or introduce bypasses. Required compatibility MUST
have a documented contract and tests at the external boundary. Keep any
required translation in that adapter so the domain has one decision path.

## Atlas Target Architecture

These constraints describe the target derived from the numbered specifications.
Review changes against the applicable requirement IDs.

- **Layout (100, 105).** Keep project tooling with its project. Cross-cutting
  guides live in `docs/`, agent rules in `agents/` and cloud definitions in
  `infra/gcp/`. Maintain standalone specifications under `specs/`.
- **Frontend (105, 110–120, 160–170).** Under `apps/atlas-monorepo/`, use
  Node 24, npm workspaces, Nx and strict TypeScript. Keep Vue 3.5 components
  in `packages/libs/atlas-vue/`. Keep `packages/utils/pure-utils/` free of
  Vue and Node built-ins. Use Vite and Vitest for the component library.
  Applications live directly under the workspace. Packages follow
  `packages/<group>/<package>/` and expose their public API through ESM exports.
- **Component boundaries (112–116).** In `atlas-vue`, each family MUST own
  its parts, types, styles and messages in `src/components/<Family>/`.
  Other families MUST import through its public `index.ts`. Shared behavior
  belongs in `src/composables/` and shared library helpers in `src/utils/`.
- **Portals (160–163, 170).** `docs-portal/` presents stories. `admin-portal/`
  owns browser session state and tenant presentation. Its tenant store MUST
  accept only session memberships. On a switch, advance the tenant epoch,
  cancel outstanding requests and discard late responses from the old epoch.
  Client visibility rules never grant server access.
- **Gateway (200, 220–230, 265).** Under `apps/atlas-services/api-gateway/`,
  use standalone Node 24, Fastify 5 and strict TypeScript ESM with its own
  npm lockfile. The gateway enforces request security, exposes OpenAPI 3.1
  REST contracts and translates calls to versioned gRPC services.
  Keep flag and configuration routes in `src/flags/` and `src/tenant-config/`.
  Both MUST enforce session, device proof and tenant checks. Obtain flag
  tokens only via `ExchangeFlagsToken`. Never substitute another exchange.
- **Services (135, 210, 260–264).** Use .NET 10 with nullable analysis and
  warnings as errors. Under `apps/atlas-services/`, keep service code in
  `src/` and tests in `tests/` within each service. `auth-service/` owns
  identity and session decisions. `feature-flag-service/` owns evaluation,
  tenant configuration reads and audited settings writes. The appearance
  operations tool MUST respect version checks. Tenant access requires admission.
- **Trust and writes (261–265).** The flag service MUST verify the signed
  identity and intended audience independently. Reject contradictory caller
  identifiers. For configuration reads, require a matching membership and
  roles. The audited settings writer MUST commit the version-checked change
  and audit record atomically. A stale version returns a conflict. An
  unconfirmed commit MUST return unavailable with its audit ID.
- **Shared infrastructure (135, 230, 240, 250).** Keep `building-blocks/`
  limited to technical dependencies and published contracts. It MUST never
  reference services. Access Memory and Mongo providers through
  `Atlas.Data.Abstractions`. Place protobuf contracts under
  `apps/atlas-services/proto/atlas/<domain>/v1/` and use Buf for compatibility
  checks. Keep Terraform under `infra/gcp/terraform/` and workload manifests
  under `infra/gcp/gke/manifests/`. Use GKE and Istio mTLS for protected traffic.

## Atlas Execution and Merge Requirements

- Atlas work MUST run builds, tests and checks only on GitHub-hosted Actions runners,
  never on agent compute or the shared GKE cluster.
- Merges MUST have explicit owner authorisation and pass all review, spend and
  deployment gates.
- Proposals MUST identify the acceptance scenario, owner, changed contracts
  and affected paths. Reviewers MUST check for unnecessary complexity and
  cross-domain coupling. Record isolated rule tests and boundary test results
  for affected behavior in the PR. For example, a tenant-switch change MUST
  demonstrate that a delayed response cannot repopulate the previous tenant's
  data. An audited write change MUST demonstrate that a stale version cannot
  overwrite a newer setting.

## Governance

- This constitution governs every Atlas spec; specs and plans MUST comply with
  G-1 through G-11 and the Atlas Target Architecture and Atlas Execution and Merge Requirements.
- Amendments are made by editing this file through a reviewed PR, subject to the
  merge requirements above.
- Versioning follows semantic versioning: MAJOR for removing or redefining a rule,
  MINOR for adding a rule or section, PATCH for wording-only clarifications.
- Reviews of specs and PRs MUST check compliance with these rules.

**Version**: 1.2.0 | **Ratified**: 2026-12-10 | **Last Amended**: 2026-12-14
