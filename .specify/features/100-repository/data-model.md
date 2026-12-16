# Data model: Repository foundation (SPEC-100)

This feature has no database or runtime data. Its "entities" are repository
artifacts, plus the facts the acceptance checks read about them.

## E1. RootEntry

A name directly under the repository root, as tracked by Git.

| Field      | Type        | Rule                                                                                                                                                                                                           |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | string      | Must be one of the allowlist (R-100-1): `README.md`, `.gitignore`, `.github`, `.husky`, `.vscode`, `docs`, `specs`, `infra`, `apps`                                                     |
| `kind`     | file \| dir | `README.md` and `.gitignore` are files. All others are directories                                                                                                                                |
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

## E7. CheckResult

What each acceptance check outputs (see [contracts/checks.md](contracts/checks.md)).

| Field          | Type            | Rule                                                                           |
| -------------- | --------------- | ------------------------------------------------------------------------------ |
| `check`        | enum            | `ignore-rules` (AC-100-1), `layout` (AC-100-2), `secrets` (AC-100-3) |
| `status`       | pass \| fail    | Exit code 0 means pass. Any non-zero code means fail                           |
| `violations[]` | lines on stderr | One line per violation. Never prints file contents or secret values            |
