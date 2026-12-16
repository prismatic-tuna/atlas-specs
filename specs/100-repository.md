# SPEC-100: Repository foundation

| Field    | Value                                                                               |
| -------- | ----------------------------------------------------------------------------------- |
| Status   | Draft                                                                               |
| Phase    | Monorepo                                                                            |
| Assumes  | Nothing: an empty repository                                                        |
| Delivers | Repository root files, top-level folders, `.gitignore`, root `AGENTS.md`, `agents/` |

## Context

Atlas has two halves with different toolchains: a TypeScript/Vue frontend and
services in .NET and Node. If one toolchain is configured at the repository
root, its tooling leaks into the other half. This spec creates the
empty repository: its top-level layout, ignore rules and agent rules. It owns
no toolchain.

## Goals

- An empty repository with the agreed top-level layout.
- Ignore rules that keep secrets and generated files out of Git from the
  first commit.
- Repository rules for agents in place before any code.

## Out of scope

- Frontend tooling (npm, Nx, lint, format, hooks).
- CI and deploy workflows.
- Container images.
- Dependency updates.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-100-1 | The repository root MUST hold only cross-cutting entries: `.agents/`, `.specify/`, `openspec/`, `README.md`, `AGENTS.md`, `.gitignore`, `.github/`, `.husky/`, `.vscode/`, `agents/`, `docs/`, `specs/`, `infra/`, `apps/`. Toolchain config MUST live in the folder of the project that uses it.                                                                                                           |
| R-100-2 | Top-level folders MUST be: `apps/atlas-monorepo/` (frontend), `apps/atlas-services/` (services), `infra/gcp/` (cloud), `docs/` (cross-cutting guides), `specs/` (this folder), `agents/` (agent rules).                                                                                                                                                                                                     |
| R-100-3 | `.gitignore` MUST ignore every `.env` (keeping `.env.example`), build outputs, generated code (`**/src/gen/`), keys (`.keys/`, `*.pem`) and Terraform state and plans.                                                                                                                                                                                                                                      |
| R-100-4 | The repository rules MUST live in one `AGENTS.md` at the root, where agent tools load it. `agents/` MUST start with only a `README.md` that says what the folder is for; a file is added there only when the root `AGENTS.md` links to it. `agents/` MUST NOT contain another `AGENTS.md`. A nested `AGENTS.md` MAY exist only to scope extra rules to its own folder (for example `infra/gcp/terraform/`). |
| R-100-5 | `README.md` MUST say what Atlas is, show the top-level layout, and link to `specs/README.md`.                                                                                                                                                                                                                                                                                                               |
| R-100-6 | GitHub Actions MUST be enabled on the repository before this spec is accepted.                                                                                                                                                                                                                                                                                                                              |

## Design

```
atlas-workspace/
├── AGENTS.md                 # repository rules for agents
├── README.md
├── .gitignore
├── .github/
├── .husky/
├── agents/README.md          # the only file in agents/ for now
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

> **D-100-2** The rules file lives at the root, not in `agents/`. _Reason:_
> agent tools load `AGENTS.md` only from the root and the folders on the way
> to where they work; a file in `agents/` would load only inside that folder,
> and a root pointer to it is plain text that tools don't follow. Rejected:
> `agents/AGENTS.md` with a one-line root pointer.

> **D-100-3** The repository is a new private repository named
> `atlas-workspace`. _Reason:_ a clean history for the new layout. Rejected:
> rebuilding inside an existing repository.

## Acceptance criteria

| ID       | Check                                                                                                                                                           | How it runs               |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| AC-100-1 | `git check-ignore` confirms `.env`, `.keys/x.pem`, `apps/x/src/gen/a.ts`, `terraform.tfstate` are ignored and `.env.example` is not                             | ignore-rules check script |
| AC-100-2 | The root holds only the entries in R-100-1                                                                                                                      | layout check script       |
| AC-100-3 | `gitleaks` finds no secret in the repository history                                                                                                            | `gitleaks detect`         |
| AC-100-4 | `AGENTS.md` exists at the root; `agents/` holds `README.md` plus only files the root `AGENTS.md` links to; every relative link in the root `AGENTS.md` resolves | layout check script       |

## Risks

| Risk                                         | Mitigation                                                                 |
| -------------------------------------------- | -------------------------------------------------------------------------- |
| GitHub Actions is disabled on the repository | R-100-6 makes enabling it a precondition; nothing merges until checks run. |
