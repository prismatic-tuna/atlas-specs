# Implementation Plan: Docker images

**Branch**: `020-docker` (feature folder; branch not read, no git run) | **Date**: 2026-12-10 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/020-docker.md` (via `spec.md` symlink)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Package every Atlas deployable as a container image under one set of rules.
Each of the five deployables gets one multi-stage `Dockerfile` beside its code
and a `Dockerfile.dockerignore` that starts with `*` and re-includes only what
that image needs. Every `FROM` is pinned by tag and digest. The final stages
use Node 24 distroless, .NET 10 ASP.NET chiseled, or nginx unprivileged. Each
runs as a fixed numeric non-root UID, works on a read-only root file system
(writing only to `/tmp`), listens on `8080`, serves `GET /healthz`, and
carries the OCI `source` and `revision` labels with no build timestamp.

The release build `infra/gcp/cloudbuild/build.yaml` uses the same Dockerfile
and context pairs as the pull-request build and tags with the commit SHA
only. Two local `docker-compose.yml` files build from the same Dockerfiles
and read an uncommitted `.env`.

Two scripts make the acceptance criteria machine-checkable on GitHub-hosted
Actions:

- `infra/docker/check-docker-layout.sh` covers AC-020-1 and AC-020-2. It is a
  static check that the `repo` job picks up by the `check-*.sh` convention.
- `infra/docker/image-checks.sh` covers AC-020-3 to AC-020-7. The `images` job
  runs it once per image to build, check for context leaks, inspect, run,
  run gitleaks and run Trivy.

Each Dockerfile describes itself with a short header (context, pre-build
step, health protocol and check-only environment). This means adding an image
only needs a Dockerfile, an ignore file and a `build.yaml` entry.

Images are added as their programs appear (spec _Context_). This plan
delivers the scripts and conventions first, then one image per program.

## Technical Context

**Language/Version**: Dockerfile syntax built by BuildKit's built-in Dockerfile frontend, with no `# syntax=` image pulled (research R-3). Node 24 (api-gateway build and runtime). .NET 10 SDK and ASP.NET runtime (auth-service, feature-flag-service). Node 24 build stage plus nginx runtime (portals). Bash for check scripts. YAML for Cloud Build and Compose.

**Primary Dependencies**:

- Base images (research R-1), each pinned `tag@sha256:`:
  - `node:24-bookworm-slim` as the Node build stage.
  - `gcr.io/distroless/nodejs24-debian12:nonroot` as the Node runtime.
  - `mcr.microsoft.com/dotnet/sdk:10.0` and `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` for .NET.
  - `nginxinc/nginx-unprivileged:<stable>-alpine` for the portals.
- Tools, pinned by version and checksum on the runner: Docker Buildx, hadolint, Trivy and gitleaks.
- `gcr.io/cloud-builders/docker` pinned by digest, for `build.yaml`.

**Storage**: N/A. Images are build outputs. The registry is out of scope.

**Testing**: `check-docker-layout.sh` covers AC-020-1 and AC-020-2. `image-checks.sh <Dockerfile>` covers AC-020-3 to AC-020-7. Both run only on GitHub-hosted Actions (G-1). Negative cases are in [quickstart.md](quickstart.md).

**Target Platform**: `linux/amd64` OCI images, built with BuildKit on GitHub-hosted Ubuntu runners for pull requests and in Cloud Build for release.

**Project Type**: Build and packaging configuration (no application code).

**Performance Goals**: N/A. Layer order keeps dependency restores cacheable (lockfiles and project files are copied before source), and cache mounts keep package caches out of layers.

**Constraints**:

- R-020-1 to R-020-12.
- No shell or package manager in the Node and .NET runtimes (D-020-3).
- Fail closed on missing build arguments, template variables and substitutions (G-3).
- No secrets in any layer, argument or label (G-2, R-020-6).
- Digests are resolved only from a registry query on hosted CI or from dependency-update PRs, and never invented (G-7, research R-2).

**Scale/Scope**:

- 5 Dockerfiles and 5 ignore files.
- 2 `nginx.conf.template` files and 2 Compose files.
- 1 `build.yaml` and 2 check scripts.

All items resolved; no NEEDS CLARIFICATION remains (see [research.md](research.md)). Two cross-artifact conflicts are recorded for the owner under _Open items_.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design             | Post-design            | Notes                                                                                                                                                                                                                                                                                                                |
| -------------------------- | ---------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency | ⚠ Pass with dependency | All checks are designed for GitHub-hosted runners. `check-docker-layout.sh` is picked up by the `repo` job's `check-*.sh` convention. The `images` job (in `.github/workflows/ci.yml`, not delivered here) must call `image-checks.sh` per Dockerfile. No check is run on local compute, a VM or the shared cluster. |
| G-2 No secrets in Git      | Pass                   | Pass                   | Ignore files fail closed (`*` first). No `ARG`/`ENV` carries a secret. Compose reads an uncommitted `.env`. gitleaks scans image history and config with `--redact`.                                                                                                                                                 |
| G-3 Fail closed            | Pass                   | Pass                   | Missing `VCS_REF`/`SOURCE_URL`, `_IMAGE_REPO`, `COMMIT_SHA` or required nginx template variables stop the build or start. Unknown Dockerfile header keys fail the layout check.                                                                                                                                      |
| G-4 Additive cloud IAM     | N/A                    | N/A                    | No IAM. The Cloud Build trigger, its service account and the registry are out of scope. Any of them would be proposed under `infra/atlas-terraform/` per its repository policy.                                                                                                                                            |
| G-5 Approval gates         | Pass                   | Pass                   | No deploys. `build.yaml` is a file in a PR, and nothing is applied to live GCP.                                                                                                                                                                                                                                      |
| G-6 One owner per contract | Pass                   | Pass                   | This feature owns Dockerfiles, ignore files, nginx templates, Compose files, `build.yaml` and `infra/docker/`. It writes nothing under `.github/workflows/`.                                                                                                                                                         |
| G-7 Reproducible builds    | Pass                   | Pass                   | Every `FROM` and the Cloud Build builder are pinned by digest. Lockfiles are used with `npm ci` and `dotnet restore --locked-mode`. `SOURCE_DATE_EPOCH` is set to the commit time. Release images are addressed by digest from the build output.                                                                     |
| G-8 One spec, one concern  | Pass                   | Pass                   | The plan names artifacts, not other specs.                                                                                                                                                                                                                                                                           |
| Execution & merge          | Pass                   | Pass                   | No merge authority is assumed. No builds were run while planning.                                                                                                                                                                                                                                                    |

**Gate result**: PASS. There is one recorded dependency and no unjustified violations. Two open items need an owner decision outside this feature (below).

## Project Structure

### Documentation (this feature)

```text
.specify/features/020-docker/
├── spec.md              # symlink → specs/020-docker.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── dockerfile.md        # Dockerfile header, stages, pins, labels, ignore files
│   ├── image-runtime.md     # user, port, /healthz, read-only FS, per runtime
│   ├── check-scripts.md     # CLI of check-docker-layout.sh and image-checks.sh
│   ├── release-build.md     # infra/gcp/cloudbuild/build.yaml
│   └── compose.md           # the two local docker-compose.yml files
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root of `atlas-workspace`)

```text
apps/atlas-services/
├── api-gateway/
│   ├── Dockerfile                  # node build → distroless nodejs24, context = this folder
│   └── Dockerfile.dockerignore
├── auth-service/
│   ├── Dockerfile                  # sdk 10.0 → aspnet 10.0 chiseled, context = apps/atlas-services/
│   └── Dockerfile.dockerignore
├── feature-flag-service/
│   ├── Dockerfile                  # sdk 10.0 → aspnet 10.0 chiseled, context = apps/atlas-services/
│   └── Dockerfile.dockerignore
└── docker-compose.yml              # local services (+ local Redis/Mongo, pinned)
apps/atlas-monorepo/
├── admin-portal/
│   ├── Dockerfile                  # node build (workspace) → nginx unprivileged
│   ├── Dockerfile.dockerignore
│   └── nginx.conf.template
├── docs-portal/
│   ├── Dockerfile
│   ├── Dockerfile.dockerignore
│   └── nginx.conf.template
└── docker-compose.yml              # local portals
infra/gcp/cloudbuild/
└── build.yaml                      # release build, SHA tag only
infra/docker/
├── check-docker-layout.sh          # AC-020-1, AC-020-2 (+ static R-020-9/R-020-11 cross-checks)
└── image-checks.sh                 # AC-020-3 … AC-020-7, one Dockerfile per call
```

**Structure Decision**: Use the paths in the spec's Design. The check scripts
are added in `infra/docker/`, because the spec's _Delivers_ field does not list
them and needs a place for them. `infra/docker/` holds only scripts, which
keeps R-020-1 (no Dockerfile under `infra/`). The per-image script is named
`image-checks.sh`, not `check-*.sh`, so the `repo` job does not run it without
a Docker daemon. See Complexity Tracking.

## Open items (owner decision; do not block this plan)

1. **Port conflict.** R-020-7 fixes `8080`. The deploy manifests planned under
   `infra/gcp/gke/manifests/` assume api-gateway on `3000`, and auth-service on
   loopback `5001` over HTTP/2. This plan sets `8080` as the image default
   through `PORT` / `ASPNETCORE_HTTP_PORTS`. A service that hard-codes a
   loopback listener cannot pass AC-020-5. The spec index owner must align the
   two specs. Until then, AC-020-5 for auth-service is expected to fail rather
   than be weakened (research R-9).
2. **Script location.** `infra/docker/` is not in `specs/structure.md` or the
   spec's _Delivers_. The owner should add it, or name another location, in
   the same PR.

## Complexity Tracking

| Violation                                                        | Why Needed                                                                                                                                                         | Simpler Alternative Rejected Because                                                                                  |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Two scripts outside the spec's _Delivers_ list (`infra/docker/`) | AC-020-2 names a "layout check script", and AC-020-3 to AC-020-7 need one repeatable per-image procedure that hosted CI can call                                   | Inlining the steps in `.github/workflows/ci.yml` puts Docker rules in a file this feature does not own (G-6).         |
| A comment header in each Dockerfile (`# atlas-context:` etc.)    | The context differs per image and three images share one context. The CI job and the layout check must find the context without a separate manifest that can drift | A separate `images.json` manifest would be a second source of truth that has to be kept in sync with the Dockerfiles. |
| Dependency on the `images` job calling `image-checks.sh`         | AC-020-3 to AC-020-7 must run on hosted Actions (G-1)                                                                                                              | Running them anywhere else breaks G-1 and the Atlas execution rules.                                                  |
