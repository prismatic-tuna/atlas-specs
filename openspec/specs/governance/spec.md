# Governance Specification

## Purpose

Apply Atlas ownership, safety and review rules to every proposed change.

## Requirements

### Requirement: G-1 Hosted CI only

Builds, tests and checks MUST run on GitHub-hosted Actions. No patch may rely on a
developer machine, a shared cluster or a VM for its acceptance.

#### Scenario: Hosted evidence

- **WHEN** a proposed change offers only a workstation or shared-cluster result
- **THEN** the change lacks acceptable evidence until a GitHub-hosted runner produces it.

### Requirement: G-2 No secrets in Git

Credentials, keys, tfvars, state, plans, kubeconfigs and `.env` files MUST stay out
of Git, PRs, issues, logs and chat. Only `.env.example` files are committed.

#### Scenario: Secret exposure

- **WHEN** a patch includes a populated environment file or credentials in diagnostic output
- **THEN** review blocks the exposure and requires sanitized evidence.

### Requirement: G-3 Fail closed

Missing configuration, unknown tenants, unverified identities and unavailable
dependencies MUST be errors, never silent defaults that grant access.

#### Scenario: Unknown tenant

- **WHEN** tenant admission fails or its dependency is unavailable
- **THEN** the request fails without granting access through a default.

### Requirement: G-4 Additive cloud IAM

Infrastructure MUST use additive IAM members only and MUST NOT take over
Google-managed default identities.

#### Scenario: IAM ownership

- **WHEN** a plan replaces an entire role binding to add a member
- **THEN** review rejects the replacement and requires an additive grant.

### Requirement: G-5 Approval gates

A merged PR is not approval to deploy. Live changes MUST happen only through the
approval-gated deploy.

#### Scenario: Release approval

- **WHEN** a reviewed pull request merges without deployment approval
- **THEN** no live infrastructure or workload changes occur.

### Requirement: G-6 One owner per contract

Every API, schema and stored document MUST have one owning project. Others MUST
consume it through that project's published contract.

#### Scenario: Contract ownership

- **WHEN** two services propose independent writes to the same owned document
- **THEN** one owner publishes the write contract and consumers use it.

### Requirement: G-7 Reproducible builds

Lockfiles MUST be committed, tool versions MUST be pinned, and container images MUST
be deployed by digest.

#### Scenario: Immutable rollout

- **WHEN** an image tag moves after a build
- **THEN** the release still selects the approved digest.

### Requirement: G-8 One spec, one concern, no spec references

Each spec MUST be standalone and own exactly one technical concern. It names concrete
artifacts, never other specs. Only the spec index (`specs/README.md`) relates specs to
each other.

#### Scenario: Independent requirements

- **WHEN** a draft relies on a second document for its behavior
- **THEN** the author states the contract locally and keeps dependency links in the index.

### Requirement: G-9 Keep designs simple (KISS)

Choose the smallest design that satisfies the acceptance scenarios. Every new
dependency, abstraction or switch MUST address a current requirement or enforce
an ownership boundary. Remove unused paths. A single format needs no registry
for hypothetical formats.

#### Scenario: Speculative abstraction

- **WHEN** a proposal adds a provider switch for an unrequested backend
- **THEN** review requires a current scenario or ownership boundary before accepting the switch.

### Requirement: G-10 Separate responsibilities

Adapters parse inputs and translate outputs. Application code coordinates use
cases. The owning domain decides business outcomes. Domain rules MUST be testable
without a browser, network, framework runtime or database. Storage and transport
changes MUST leave these rules intact. A use case MUST call the owner's
published contract. It MUST NOT import another domain's private modules or
write directly to its storage.

#### Scenario: Domain isolation

- **WHEN** a team replaces a database adapter
- **THEN** the same business rules run in isolation and produce unchanged decisions.

### Requirement: G-11 Reject legacy workarounds

Use `specs/` as the requirements baseline and `openspec/specs/` for accepted
target capabilities. Existing behavior alone cannot justify a requirement.
Resolve conflicting requirements before implementation. Never copy legacy
fallbacks, duplicate rules or introduce bypasses. Required compatibility MUST
have a documented contract and tests at the external boundary. Keep any
required translation in that adapter so the domain has one decision path.

#### Scenario: Compatibility at the edge

- **WHEN** a supported client requires an older payload shape
- **THEN** the boundary adapter translates the payload under contract tests and calls the same domain decision path.

### Requirement: Review and amendment control

Changes MUST identify the affected paths, owner, contracts and acceptance scenario.
Reviewers MUST examine coupling and unnecessary complexity and require isolated
rule tests and contract evidence for affected behavior. Merges MUST have explicit
owner authorization and meet review, spend and deployment gates.

#### Scenario: Tenant isolation changes

- **WHEN** the tenant switching implementation changes
- **THEN** review evidence demonstrates that a late response cannot restore data from the previous tenant.

#### Scenario: Governance amendment

- **WHEN** an amendment changes the constitution
- **THEN** it goes through a reviewed pull request with a major version for removal or redefinition, minor for additions and patch for wording alone.

#### Scenario: Transitional dependency review

- **WHEN** a proposal retains a temporary shared contract or compatibility adapter
- **THEN** the reviewer requires a named owner, a current consumer, a removal condition and evidence that the adapter does not decide business outcomes.
