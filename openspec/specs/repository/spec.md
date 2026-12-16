# Repository Specification

## Purpose

Define the workspace root, project placement and repository hygiene.

## Normative rules

### Repository foundation

**Scope** — Repository root files, top-level folders, `.gitignore`

**Prerequisites** — Nothing: an empty repository

- **R-100-1** The repository root MUST hold only cross-cutting entries: `.specify/`, `openspec/`, `README.md`, `.gitignore`, `.github/`, `.husky/`, `.vscode/`, `docs/`, `specs/`, `infra/`, `apps/`. Toolchain config MUST live in the folder of the project that uses it.
- **R-100-2** Top-level folders MUST be: `apps/atlas-monorepo/` (frontend), `apps/atlas-services/` (services), `infra/gcp/` (cloud), `docs/` (cross-cutting guides), `specs/` (this folder).
- **R-100-3** `.gitignore` MUST ignore every `.env` (keeping `.env.example`), build outputs, generated code (`**/src/gen/`), keys (`.keys/`, `*.pem`) and Terraform state and plans.
- **R-100-5** `README.md` MUST say what Atlas is, show the top-level layout, and link to `specs/README.md`.
- **R-100-6** GitHub Actions MUST be enabled on the repository before this spec is accepted.

## Requirements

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

#### Scenario: Misplaced configuration

- **WHEN** a new project places its private compiler settings at the workspace root
- **THEN** layout review rejects the location and identifies the owning project as the destination.
