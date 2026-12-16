# Spec Delta

## MODIFIED Requirements

### Requirement: Repository foundation

The root MUST hold shared repository assets only. Project-specific tool settings belong with their project.

The local rules R-100-1 through R-100-6 apply.

#### Scenario: AC-100-1 — Git evaluates ignored paths

- **WHEN** Git evaluates ignored paths
- **THEN** `git check-ignore` confirms `.env`, `.keys/x.pem`, `apps/x/src/gen/a.ts`, `terraform.tfstate` are ignored and `.env.example` is not.

_Verification_ — ignore-rules check script

#### Scenario: AC-100-2 — A contributor adds a root entry

- **WHEN** a contributor adds a root entry
- **THEN** The root holds only the entries in R-100-1.

_Verification_ — layout check script

#### Scenario: AC-100-3 — History is scanned for secrets

- **WHEN** history is scanned for secrets
- **THEN** `gitleaks` finds no secret in the repository history.

_Verification_ — `gitleaks detect`

#### Scenario: AC-100-4 — An agent resolves its instructions

- **WHEN** an agent resolves its instructions
- **THEN** `AGENTS.md` exists at the root; `agents/` holds `README.md` plus only files the root `AGENTS.md` links to; every relative link in the root `AGENTS.md` resolves.

_Verification_ — layout check script

#### Scenario: Misplaced configuration

- **WHEN** a new project places its private compiler settings at the workspace root
- **THEN** layout review rejects the location and identifies the owning project as the destination.
