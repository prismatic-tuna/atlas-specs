# Quickstart: validating the repository foundation (SPEC-100)

Every check below runs on **GitHub-hosted Actions** through
`.github/workflows/repository-checks.yml` (G-1). Do not run them on a developer
machine, a VM or the shared cluster to accept this spec. Contracts:
[checks.md](contracts/checks.md), [ignore-rules.md](contracts/ignore-rules.md).

## Prerequisites (owner actions)

1. The private repository `atlas-workspace` exists (D-100-3).
2. GitHub Actions is enabled on it (R-100-6). In the repository settings,
   Actions → General must show "Allow all actions" or an allowlist that
   includes `actions/checkout`.
3. The foundation change is open as a PR. It contains the files in
   [plan.md → Project Structure](plan.md#source-code-repository-root),
   including `specs/README.md`.

## Scenario 1: happy path

Open or update the PR. The `repository-checks` workflow must finish green, with
every step passing:

| Step                       | Expected stdout                  |
| -------------------------- | -------------------------------- |
| shellcheck                 | no findings                      |
| `check-ignore-rules.sh`    | `OK ignore-rules` (AC-100-1)     |
| `check-layout.sh`          | `OK layout` (AC-100-2, AC-100-4) |
| `gitleaks detect --redact` | `no leaks found` (AC-100-3)      |

## Scenario 2: negative checks

Run these on a throwaway branch. Each commit must make the workflow fail with
the line shown. Discard the branch afterwards. Never merge it.

| Change pushed                                             | Expected failure                                   |
| --------------------------------------------------------- | -------------------------------------------------- |
| Add a root `package.json`                                 | `FAIL root-entry-not-allowed: package.json`        |
| Add a `!*.tfvars.example` line to `.gitignore`            | `FAIL forbidden-negation: line <n>`                |
| Change `**/src/gen/` to `src/gen/`                        | `FAIL ignored-expected: apps/x/src/gen/a.ts`       |
| Add `agents/notes.md` without linking it from `AGENTS.md` | `FAIL unlinked-agents-file: agents/notes.md`       |
| Add `agents/AGENTS.md`                                    | `FAIL forbidden-file: agents/AGENTS.md`            |
| Add a link `[x](docs/missing.md)` to `AGENTS.md`          | `FAIL broken-link: docs/missing.md`                |
| Commit a fake but realistic-looking key in a test file    | gitleaks fails, with the value redacted in the log |

The gitleaks scenario adds the fake key to that branch's history. Delete the
branch and make sure it is never merged. Never use a real credential (G-2).

## Scenario 3: manual review items (not scripted)

- `README.md` says what Atlas is, shows the layout and links to
  `specs/README.md` (R-100-5).
- `agents/README.md` says what the folder is for (R-100-4).
- No `.github/README.md` exists ([research R6](research.md#r6-keeping-empty-top-level-folders-in-git)).

## Accept

The spec can be accepted when Scenario 1 is green on the PR, the Scenario 2
failures were seen, the Scenario 3 items are ticked in review, and all existing
review and merge gates pass. A green run is not merge authorisation.
