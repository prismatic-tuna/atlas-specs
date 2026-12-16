# Repository Specification

## Purpose

Define the workspace root, project placement and repository hygiene.

## Contract

### Rules 100

**Repository foundation** · [Acceptance](#requirement-100-repository-foundation)

**Scope** — Repository root files, top-level folders, `.gitignore`

**Prerequisites** — Nothing: an empty repository

- **R-100-1** The application repository MUST keep project-specific configuration under the owning build root. Allowed root entries are `README.md`, license notices, `.gitignore`, `.github/`, `.husky/`, `.vscode/`, `docs/`, `infra/` and `apps/`. This rule applies to the target application layout only.
- **R-100-2** The application MUST place the frontend workspace in `apps/atlas-monorepo/`, services in `apps/atlas-services/`, cloud definitions in `infra/gcp/` and shared operating guides in `docs/`.
- **R-100-3** `.gitignore` MUST ignore every `.env` (keeping `.env.example`), build outputs, generated code (`**/src/gen/`), keys (`.keys/`, `*.pem`) and Terraform state and plans.
- **R-100-5** The application README MUST explain Atlas, show the layout and link to the Atlas SDD in the documentation repository.
- **R-100-6** GitHub Actions MUST be enabled on the repository before this spec is accepted.

## Requirements

### Requirement: 100 Repository foundation

The root MUST hold shared repository assets only. Project-specific tool settings belong with their project.

Apply [the Repository foundation rules](#rules-100).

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

#### Scenario: EX-100-1 — Misplaced configuration

- **WHEN** a new project places its private compiler settings at the workspace root
- **THEN** layout review rejects the location and identifies the owning project as the destination.
