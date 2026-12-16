# Contract: root pre-commit hook (`.husky/pre-commit`)

**Consumers:** every committer to the repository. Git runs the hook through
Husky 9, with `core.hooksPath=.husky/_` set by the workspace `prepare` script.

## Behaviour

| Step | Behaviour                                                                                                |
| ---- | -------------------------------------------------------------------------------------------------------- |
| 1    | Run `git diff --cached --name-only --diff-filter=ACMR -- apps/atlas-monorepo/` from the repository root. |
| 2    | If it lists nothing, exit 0 and do not start `lint-staged` or `npx`.                                     |
| 3    | Otherwise, `cd apps/atlas-monorepo` and run `npx --no-install lint-staged`.                              |
| 4    | Exit with lint-staged's exit code. A non-zero code blocks the commit.                                    |

Constraints:

- POSIX `sh` (Husky 9 runs hook files with `sh`). No Bash-only syntax.
- No network. `--no-install` fails if `node_modules` is missing (G-3).
- Deleted-only changes under the workspace (`D`) don't start lint-staged.
- The hook never touches staged files outside `apps/atlas-monorepo/`.

## lint-staged config (in `apps/atlas-monorepo/package.json`)

```json
{
  "*.{js,mjs,cjs,ts,mts,cts,tsx,vue}": [
    "eslint --fix --max-warnings=0",
    "prettier --write"
  ],
  "*.{json,md,yml,yaml,css,scss,html}": ["prettier --write"]
}
```

lint-staged finds the Git root on its own. It applies this config only to
staged files under the config's folder, and it re-stages the files it fixed.

## Test (`.husky/test-pre-commit.sh`, AC-105-3)

The script is Bash. It exits 0 only if every case passes. It runs in a
temporary directory and removes the directory on exit.

| Case | Staged change                               | Expected stub `npx` calls                                               |
| ---- | ------------------------------------------- | ----------------------------------------------------------------------- |
| T-1  | `apps/atlas-services/x.txt` only            | 0 (AC-105-3)                                                            |
| T-2  | `apps/atlas-monorepo/a.ts`                  | 1, with args `--no-install lint-staged`, from cwd `apps/atlas-monorepo` |
| T-3  | both of the above                           | 1                                                                       |
| T-4  | delete of `apps/atlas-monorepo/old.ts` only | 0                                                                       |
| T-5  | stub `npx` exits 1 for a workspace change   | the hook exits non-zero                                                 |

The stub `npx` is put first on `PATH` and appends its cwd and arguments to a
log file. The test doesn't run real lint-staged and needs no `node_modules`.
