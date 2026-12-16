# Data model: Docker images

There are no stored data. The "entities" below are the configuration objects
this feature defines and that the checks validate.

## ImageDefinition

One per deployable. It is declared by the Dockerfile header ([contracts/dockerfile.md](contracts/dockerfile.md)).

| Field         | Source                                      | Rule                                                                                         |
| ------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `name`        | `# atlas-image:`                            | Unique; `[a-z0-9-]+`; equals the project folder name                                         |
| `dockerfile`  | file path                                   | `apps/**/<name>/Dockerfile`; never under `infra/` (R-020-1)                                  |
| `context`     | `# atlas-context:`                          | Repository-relative folder; must contain the Dockerfile's project folder                     |
| `ignore_file` | `<dockerfile>.dockerignore`                 | Must exist; first rule `*` (R-020-2)                                                         |
| `prebuild`    | `# atlas-prebuild:` (optional)              | Repository-relative executable script, run before the build                                  |
| `health`      | `# atlas-health:` (optional)                | `http1` (default) or `h2c`                                                                   |
| `check_env`   | `# atlas-check-env:` (optional, repeatable) | `KEY=value`; key matches `[A-Z_][A-Z0-9_]*`; value is non-secret; used only by the check run |
| `runtime`     | final `FROM`                                | One of `node-distroless`, `aspnet-chiseled`, `nginx-unprivileged`                            |
| `uid`         | final `USER`                                | Numeric, not `0`; fixed per runtime (table below)                                            |
| `port`        | runtime env                                 | `8080` (R-020-7)                                                                             |

The expected instances are:

| name                 | context                            | runtime            | uid   | prebuild                                                     | health                                                 |
| -------------------- | ---------------------------------- | ------------------ | ----- | ------------------------------------------------------------ | ------------------------------------------------------ |
| api-gateway          | `apps/atlas-services/api-gateway/` | node-distroless    | 65532 | `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh` | http1                                                  |
| auth-service         | `apps/atlas-services/`             | aspnet-chiseled    | 1654  | –                                                            | h2c if the service listener is HTTP/2-only, else http1 |
| feature-flag-service | `apps/atlas-services/`             | aspnet-chiseled    | 1654  | –                                                            | as auth-service                                        |
| admin-portal         | `apps/atlas-monorepo/`             | nginx-unprivileged | 101   | –                                                            | http1                                                  |
| docs-portal          | `apps/atlas-monorepo/`             | nginx-unprivileged | 101   | –                                                            | http1                                                  |

**Lifecycle**: An ImageDefinition goes from _absent_ to _present_ when its
program's folder exists. It must pass every check from its first build. The
same PR that adds it adds the `build.yaml` step and the Compose service.
Removal deletes all three.

## BaseImagePin

| Field    | Rule                                                        |
| -------- | ----------------------------------------------------------- |
| `image`  | Registry/repository, e.g. `mcr.microsoft.com/dotnet/aspnet` |
| `tag`    | Not `latest`                                                |
| `digest` | `sha256:` + 64 hex characters                               |

Every `FROM` line, the Cloud Build builder, and every Compose `image:` hold one
BaseImagePin. They are written as `image:tag@digest`.

## IgnoreFile

This is an ordered list of rules. Rule 1 must be `*`. Re-includes (`!path`)
name only paths the image needs. Re-exclusions after them remove test and
local files inside re-included paths. A file in the context is sent to the
build only if the last rule that matches it is a re-include.

## ImageMetadata (built image)

| Field                                                | Rule                                                                |
| ---------------------------------------------------- | ------------------------------------------------------------------- |
| `Config.User`                                        | Numeric UID (optionally `:GID`), not `0`                            |
| `Config.ExposedPorts`                                | Exactly `8080/tcp`, or none, with the process on 8080               |
| `Config.Labels["org.opencontainers.image.revision"]` | Equals the commit SHA                                               |
| `Config.Labels["org.opencontainers.image.source"]`   | Non-empty URL                                                       |
| `Config.Labels["org.opencontainers.image.created"]`  | Absent                                                              |
| `Created`                                            | Equals `SOURCE_DATE_EPOCH` (the commit time)                        |
| `Config.Env`                                         | No value that matches gitleaks rules                                |
| File list                                            | No source, tests, maps, pdbs, SDKs, package caches or planted files |

## ReleaseBuildStep (`build.yaml`)

| Field                   | Rule                                                                              |
| ----------------------- | --------------------------------------------------------------------------------- |
| `dockerfile`, `context` | Equal the ImageDefinition header                                                  |
| `tag`                   | `${_IMAGE_REPO}/<name>:${COMMIT_SHA}`; exactly one tag                            |
| `build_args`            | `VCS_REF=${COMMIT_SHA}`, `SOURCE_URL=${_SOURCE_URL}`; nothing else secret-bearing |

## ComposeService

| Field                               | Rule                                                           |
| ----------------------------------- | -------------------------------------------------------------- |
| `build.context`, `build.dockerfile` | Equal the ImageDefinition (paths relative to the Compose file) |
| `env_file`                          | `.env`, required, uncommitted                                  |
| `read_only` / `tmpfs`               | `true` / `/tmp`                                                |

## CheckResult

Each check prints one line per finding: `<check-id> <path-or-image> <reason>`.
It never prints a matched secret value. Exit codes: `0` pass, `1` findings,
`2` environment error (missing tool, daemon or input). Exit code `2` is
fail-closed (G-3).
