# SPEC-100: Repository foundation

| Field    | Value                                                                               |
| -------- | ----------------------------------------------------------------------------------- |
| Status   | Draft                                                                               |
| Phase    | Monorepo                                                                            |
| Assumes  | Nothing: an empty repository                                                        |
| Delivers | Repository root files, top-level folders, `.gitignore` |

## Context

Atlas has two halves with different toolchains: a TypeScript/Vue frontend and
services in .NET and Node. If one toolchain is configured at the repository
root, its tooling leaks into the other half. This spec creates the
empty repository: its top-level layout and ignore rules. It owns
no toolchain.

## Goals

- An empty repository with the agreed top-level layout.
- Ignore rules that keep secrets and generated files out of Git from the
  first commit.

## Out of scope

- Frontend tooling (npm, Nx, lint, format, hooks).
- CI and deploy workflows.
- Container images.
- Dependency updates.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-100-1 | The repository root MUST hold only cross-cutting entries: `.specify/`, `openspec/`, `README.md`, `.gitignore`, `.github/`, `.husky/`, `.vscode/`, `docs/`, `specs/`, `infra/`, `apps/`. Toolchain config MUST live in the folder of the project that uses it.                                                                                                           |
| R-100-2 | Top-level folders MUST be: `apps/atlas-monorepo/` (frontend), `apps/atlas-services/` (services), `infra/gcp/` (cloud), `docs/` (cross-cutting guides), `specs/` (this folder).                                                                                                                                                                                                     |
| R-100-3 | `.gitignore` MUST ignore every `.env` (keeping `.env.example`), build outputs, generated code (`**/src/gen/`), keys (`.keys/`, `*.pem`) and Terraform state and plans.                                                                                                                                                                                                                                      |
| R-100-5 | `README.md` MUST say what Atlas is, show the top-level layout, and link to `specs/README.md`.                                                                                                                                                                                                                                                                                                               |
| R-100-6 | GitHub Actions MUST be enabled on the repository before this spec is accepted.                                                                                                                                                                                                                                                                                                                              |

## Design

```
atlas-workspace/
├── README.md
├── .gitignore
├── .github/
├── .husky/
├── docs/
├── specs/
├── infra/gcp/
└── apps/
    ├── atlas-monorepo/       # frontend
    └── atlas-services/       # services
```

> **D-100-1** Each toolchain's config lives in its own project folder, not at
> the root. _Reason:_ the services side has its own toolchains; a root npm
> workspace forced Node tooling onto .NET and infra folders. Rejected: one root
> workspace for everything, separate repositories (too early, shared specs).

> **D-100-3** The repository is a new private repository named
> `atlas-workspace`. _Reason:_ a clean history for the new layout. Rejected:
> rebuilding inside an existing repository.

## Acceptance criteria

| ID       | Check                                                                                                                                                           | How it runs               |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| AC-100-1 | `git check-ignore` confirms `.env`, `.keys/x.pem`, `apps/x/src/gen/a.ts`, `terraform.tfstate` are ignored and `.env.example` is not                             | ignore-rules check script |
| AC-100-2 | The root holds only the entries in R-100-1                                                                                                                      | layout check script       |
| AC-100-3 | `gitleaks` finds no secret in the repository history                                                                                                            | `gitleaks detect`         |

## Risks

| Risk                                         | Mitigation                                                                 |
| -------------------------------------------- | -------------------------------------------------------------------------- |
| GitHub Actions is disabled on the repository | R-100-6 makes enabling it a precondition; nothing merges until checks run. |
