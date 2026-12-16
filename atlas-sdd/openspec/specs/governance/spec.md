# Governance Specification

## Purpose

Apply Atlas ownership, safety and review rules to every proposed change.

## Requirements

### Requirement: G-1 Hosted CI only

Builds, tests and checks MUST run on GitHub-hosted Actions. No patch may rely on a
developer machine, a shared cluster or a VM for its acceptance.

#### Scenario: AC-GOV1-1 — Hosted evidence

- **WHEN** a proposed change offers only a workstation or shared-cluster result
- **THEN** the change lacks acceptable evidence until a GitHub-hosted runner produces it.

### Requirement: G-2 No secrets in Git

Credentials, keys, tfvars, state, plans, kubeconfigs and `.env` files MUST stay out
of Git, PRs, issues, logs and chat. Only `.env.example` files are committed.

#### Scenario: AC-GOV2-1 — Secret exposure

- **WHEN** a patch includes a populated environment file or credentials in diagnostic output
- **THEN** review blocks the exposure and requires sanitized evidence.

### Requirement: G-3 Fail closed

Missing configuration, unknown tenants, unverified identities and unavailable
dependencies MUST be errors, never silent defaults that grant access.

#### Scenario: AC-GOV3-1 — Unknown tenant

- **WHEN** tenant admission fails or its dependency is unavailable
- **THEN** the request fails without granting access through a default.

### Requirement: G-4 Additive cloud IAM

Infrastructure MUST use additive IAM members only and MUST NOT take over
Google-managed default identities.

#### Scenario: AC-GOV4-1 — IAM ownership

- **WHEN** a plan replaces an entire role binding to add a member
- **THEN** review rejects the replacement and requires an additive grant.

### Requirement: G-5 Approval gates

A merged PR is not approval to deploy. Live changes MUST happen only through the
approval-gated deploy.

#### Scenario: AC-GOV5-1 — Release approval

- **WHEN** a reviewed pull request merges without deployment approval
- **THEN** no live infrastructure or workload changes occur.

### Requirement: G-6 One owner per contract

Every API, schema and stored document MUST have one owning project. Others MUST
consume it through that project's published contract.

#### Scenario: AC-GOV6-1 — Contract ownership

- **WHEN** two services propose independent writes to the same owned document
- **THEN** one owner publishes the write contract and consumers use it.

### Requirement: G-7 Reproducible builds

Lockfiles MUST be committed, tool versions MUST be pinned, and container images MUST
be deployed by digest.

#### Scenario: AC-GOV7-1 — Immutable rollout

- **WHEN** an image tag moves after a build
- **THEN** the release still selects the approved digest.

### Requirement: G-8 One spec, one concern, no spec references

Each spec MUST be standalone and own exactly one technical concern. It names concrete
artifacts, never other specs. The capability index in `atlas-sdd/README.md` maps dependencies. Delivery and evidence records can cite requirements but cannot redefine them.

#### Scenario: AC-GOV8-1 — Independent requirements

- **WHEN** a draft relies on a second document for its behavior
- **THEN** the author states the contract locally and keeps dependency links in the index.

### Requirement: G-9 Keep designs simple (KISS)

Choose the smallest design that satisfies the acceptance scenarios. Every new
dependency, abstraction or switch MUST address a current requirement or enforce
an ownership boundary. Remove unused paths. A single format needs no registry
for hypothetical formats.

#### Scenario: AC-GOV9-1 — Speculative abstraction

- **WHEN** a proposal adds a provider switch for an unrequested backend
- **THEN** review requires a current scenario or ownership boundary before accepting the switch.

### Requirement: G-10 Separate responsibilities

Adapters parse inputs and translate outputs. Application code coordinates use
cases. The owning domain decides business outcomes. Domain rules MUST be testable
without a browser, network, framework runtime or database. Storage and transport
changes MUST leave these rules intact. A use case MUST call the owner's
published contract. It MUST NOT import another domain's private modules or
write directly to its storage.

#### Scenario: AC-GOV10-1 — Domain isolation

- **WHEN** a team replaces a database adapter
- **THEN** the same business rules run in isolation and produce unchanged decisions.

### Requirement: G-11 Reject legacy workarounds

Use the reviewed Atlas SDD capability specifications as the single target baseline. Existing behavior alone cannot justify a requirement.
Resolve conflicting requirements before implementation. Never copy legacy
fallbacks, duplicate rules or introduce bypasses. Required compatibility MUST
have a documented contract and tests at the external boundary. Keep any
required translation in that adapter so the domain has one decision path.

#### Scenario: AC-GOV11-1 — Compatibility at the edge

- **WHEN** a supported client requires an older payload shape
- **THEN** the boundary adapter translates the payload under contract tests and calls the same domain decision path.

### Requirement: Review and amendment control

Changes MUST identify the affected paths, owner, contracts and acceptance scenario.
Reviewers MUST examine coupling and unnecessary complexity and require isolated
rule tests and contract evidence for affected behavior. Merges MUST have explicit
owner authorization and meet review, spend and deployment gates.

#### Scenario: AC-GOV12-1 — Tenant isolation changes

- **WHEN** the tenant switching implementation changes
- **THEN** review evidence demonstrates that a late response cannot restore data from the previous tenant.

#### Scenario: AC-GOV12-2 — Governance amendment

- **WHEN** an amendment changes the governance rules
- **THEN** it goes through a reviewed pull request with a major version for removal or redefinition, minor for additions and patch for wording alone.

#### Scenario: AC-GOV12-3 — Transitional dependency review

- **WHEN** a proposal retains a temporary shared contract or compatibility adapter
- **THEN** the reviewer requires a named owner, a current consumer, a removal condition and evidence that the adapter does not decide business outcomes.

### Requirement: MIG-1 Dependency boundaries

Hosted checks SHALL reject portal store imports of the router, service references from shared building blocks and private package imports across workspace boundaries.

#### Scenario: AC-MIG1-1 — Cycle reintroduced

- **GIVEN** a tenant store imports the router through an alias
- **WHEN** the resolved dependency graph is checked
- **THEN** the review identifies the offending edge and blocks promotion.

### Requirement: MIG-2 Tenant selection compatibility

A portal migration SHALL demonstrate that superseded asynchronous work cannot commit routes or presentation after a newer selection or session change.

#### Scenario: AC-MIG2-1 — Late tenant response

- **GIVEN** two eligible tenant selections overlap
- **WHEN** the older configuration resolves after the newer commit
- **THEN** both routing and presentation retain the newer selection.

### Requirement: MIG-3 Release evidence

Promotion SHALL require hosted contract results, a verified rollback path and review of persistent resource identity for affected modules. Unexplained destructive changes SHALL block promotion.

#### Scenario: AC-MIG3-1 — Path move changes resource identity

- **GIVEN** a path-only infrastructure move
- **WHEN** the plan indicates an unexpected replacement
- **THEN** promotion stops pending review of the state mapping.
