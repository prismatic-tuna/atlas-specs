# Data model: Repository foundation (SPEC-100)

This feature has no database or runtime data. Its "entities" are repository
artifacts, plus the facts the acceptance checks read about them.

## E1. RootEntry

A name directly under the repository root, as tracked by Git.

| Field      | Type        | Rule                                                                                                                                                                                                           |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | string      | Must be one of the allowlist (R-100-1): `README.md`, `AGENTS.md`, `.gitignore`, `.github`, `.husky`, `.vscode`, `agents`, `docs`, `specs`, `infra`, `apps`                                                     |
| `kind`     | file \| dir | `README.md`, `AGENTS.md` and `.gitignore` are files. All others are directories                                                                                                                                |
| `required` | bool        | Required: everything except `.vscode` (allowed, but not created). `.github` is required because it holds the acceptance workflow ([research R3](research.md#r3-where-the-check-scripts-and-their-runner-live)) |

**Source of truth**: `git ls-files`, first path segment, de-duplicated.
Untracked files and `.git` are ignored.
**Change rule**: A new allowlist entry needs a spec change first (Design →
Usage).

## E2. RequiredFolder

Folders R-100-2 requires below the root. Each one must contain at least one
tracked file.

| Path                   | Purpose              | Placeholder                        |
| ---------------------- | -------------------- | ---------------------------------- |
| `apps/atlas-monorepo/` | frontend             | `README.md`                        |
| `apps/atlas-services/` | services             | `README.md`                        |
| `infra/gcp/`           | cloud                | `README.md`                        |
| `docs/`                | cross-cutting guides | `README.md`                        |
| `specs/`               | specs + index        | `specs/README.md` (the spec index) |
| `agents/`              | agent rules          | `agents/README.md`                 |

## E3. IgnoreRule

A line in the root `.gitignore`.

| Field      | Type   | Rule                                                                                          |
| ---------- | ------ | --------------------------------------------------------------------------------------------- |
| `pattern`  | string | Pattern syntax from gitignore(5)                                                              |
| `category` | enum   | `env`, `build`, `generated`, `keys`, `kubeconfig`, `terraform`                                |
| `negated`  | bool   | Only `!.env.example` may be `true` (R-100-3, [R5](research.md#r5-detecting-forbidden--rules)) |

**Validation**: The probe table in
[contracts/ignore-rules.md](contracts/ignore-rules.md) must pass under
`git check-ignore --no-index`.

## E4. AgentRulesFile

The root `AGENTS.md`.

| Field     | Type                     | Rule                                                           |
| --------- | ------------------------ | -------------------------------------------------------------- |
| `path`    | const                    | `AGENTS.md` at the root. Exactly one root rules file (R-100-4) |
| `links[]` | list of relative targets | Every one must resolve (AC-100-4)                              |

**Relationships**: 1 → 0..n `AgentsFolderEntry` (only by link).

## E5. AgentsFolderEntry

A file under `agents/`.

| Field  | Type   | Rule                                                                                 |
| ------ | ------ | ------------------------------------------------------------------------------------ |
| `path` | string | `agents/README.md` is always present. Any other file must be linked from `AGENTS.md` |
| —      | —      | `agents/AGENTS.md` is forbidden                                                      |

**State over time**:
`initial` (only `README.md`) → `extended` (each new file arrives in the same
change that links it from the root `AGENTS.md`). A file whose link is removed
must be removed too, or the check fails.

## E6. NestedAgentRules

Any `*/AGENTS.md` below the root, other than `agents/AGENTS.md`. Allowed only
to scope extra rules to its own folder (e.g. `infra/gcp/terraform/AGENTS.md`).
This spec creates none. The checks allow them anywhere except under `agents/`.

## E7. CheckResult

What each acceptance check outputs (see [contracts/checks.md](contracts/checks.md)).

| Field          | Type            | Rule                                                                           |
| -------------- | --------------- | ------------------------------------------------------------------------------ |
| `check`        | enum            | `ignore-rules` (AC-100-1), `layout` (AC-100-2, AC-100-4), `secrets` (AC-100-3) |
| `status`       | pass \| fail    | Exit code 0 means pass. Any non-zero code means fail                           |
| `violations[]` | lines on stderr | One line per violation. Never prints file contents or secret values            |
