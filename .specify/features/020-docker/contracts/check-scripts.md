# Contract: check scripts

Both scripts are Bash and `set -euo pipefail`. They run only on GitHub-hosted
runners. The workflow installs the tools, pinned by version and checksum.
Neither script prints a secret value: gitleaks runs with `--redact`, and
findings name a file or key, never a value.

Exit codes: `0` pass, `1` findings, `2` environment or usage error. Every
finding is printed as `<AC-id> <subject> <reason>`, and all findings are
reported before exit.

## `infra/docker/check-docker-layout.sh`

- **Invocation**: no arguments, from the repository root. The `repo` CI job
  picks it up by the `check-*.sh` convention.
- **Needs**: `git` and `hadolint`. If either is missing, exit `2`.

| Check          | Fails when                                                                                                                                                 |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-020-1       | `hadolint` reports anything on any file from `git ls-files '*Dockerfile'`                                                                                  |
| AC-020-2a      | A Dockerfile has no sibling `Dockerfile.dockerignore`, or its first rule is not `*`                                                                        |
| AC-020-2b      | Any `.dockerignore` file is tracked or present                                                                                                             |
| AC-020-2c      | A `FROM` line lacks `@sha256:<64 hex>`                                                                                                                     |
| R-020-1        | A Dockerfile is under `infra/`, or one folder has more than one Dockerfile                                                                                 |
| R-020-1/header | A required header key is missing or unknown, or `atlas-image` ≠ folder name, or `atlas-context` does not contain the Dockerfile                            |
| R-020-5        | The final stage has no numeric non-zero `USER`                                                                                                             |
| R-020-8        | The final stage lacks the two labels, or sets a `created` label                                                                                            |
| R-020-9        | A `build.yaml` step's `-f`/context differs from the header, an image has no step, or a tag is not `:${COMMIT_SHA}`                                         |
| R-020-11       | A Compose service's `build` does not resolve to a tracked Dockerfile with the same context, or a Compose file is tracked with `env_file` other than `.env` |

## `infra/docker/image-checks.sh <Dockerfile>`

- **Invocation**: called by the `images` CI job once per Dockerfile, after
  Buildx is set up.
- **Environment**:
  - `VCS_REF`: the commit SHA (required).
  - `SOURCE_URL`: required.
  - `SOURCE_DATE_EPOCH`: required; the commit time.
- **Needs**: `docker` with Buildx, `curl`, `tar`, `gitleaks` and `trivy`. If
  any is missing, exit `2`.

Steps, in order. A failing step is reported, and later independent steps
still run where possible.

1. Read the header and run `atlas-prebuild`, if set.
2. **AC-020-4 plant**: create `.env`, `.keys/test.pem` and
   `src/zz-plant.test.ts` in the context root and in the project folder. A
   trap removes them on exit.
3. **AC-020-3**: run
   `docker buildx build -f <Dockerfile> <context> --load --tag atlas-check/<name>:<VCS_REF> --build-arg VCS_REF --build-arg SOURCE_URL`.
   This is the same file and context as release. There is no push.
4. **AC-020-4**: run `docker create`, then `docker export | tar -t`. Fail on
   any planted name, or on `*.ts`, `*.map`, `*.pdb`, `*.cs`, `*.csproj`,
   `.npm/`, `.nuget/`, or a `node_modules/` with dev-only packages
   (api-gateway: compared with `npm ls --omit=dev` output from the build
   stage).
5. **AC-020-5, inspect**: `Config.User` is numeric and not 0. The revision
   label equals `VCS_REF`. The source label is non-empty. There is no
   `created` label.
6. **AC-020-5, run**:
   - Start with `docker run -d --read-only --tmpfs /tmp -p 127.0.0.1::8080 [-e <check-env>…]`.
   - Poll `GET /healthz` for up to 60 s (`--http2-prior-knowledge` when
     `h2c`), and expect `200`.
   - On failure, print the last 50 log lines.
   - Always remove the container.
7. **AC-020-6**: write `docker history --no-trunc` and `docker inspect`
   output to a temporary directory, then run `gitleaks` over it with
   `--redact`.
8. **AC-020-7**: run
   `trivy image --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 atlas-check/<name>:<VCS_REF>`.
