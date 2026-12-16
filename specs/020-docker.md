# SPEC-020: Docker images

| Field    | Value                                                                                                                                          |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                          |
| Phase    | Cross-cutting                                                                                                                                  |
| Assumes  | The deployable projects under `apps/`                                                                                                          |
| Delivers | One `Dockerfile` and one `Dockerfile.dockerignore` per deployable; `infra/gcp/cloudbuild/build.yaml`; the two local `docker-compose.yml` files |

## Context

This spec defines how Atlas is packaged into container
images. It does not care what each program does, only how it becomes an
image: where its Dockerfile lives, what goes into the
build context, which base image it uses, and which user it runs as. Each
Dockerfile sits next to the code it packages.

Each image is added when its program exists, and must meet every
requirement here from its first build.

## Goals

- Every deployable has exactly one Dockerfile, beside its code.
- Images contain only what runs: no source, secrets, tests or build tools.
- The same Dockerfile builds in pull-request checks and in release.

## Out of scope

- When and where builds run, pushing and deploying.
- The image registry.
- Kubernetes workload settings (resources, probes, security context).

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                      |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-020-1  | Each deployable MUST have exactly one `Dockerfile` in its project folder, built with the context in the table below. No Dockerfile lives under `infra/`.                                                                                         |
| R-020-2  | Each `Dockerfile` MUST have a `Dockerfile.dockerignore` beside it that starts by excluding everything (`*`) and then re-includes only the paths that image needs. The repository MUST NOT have a `.dockerignore` file at any build-context root. |
| R-020-3  | Builds MUST be multi-stage. The final stage MUST contain only the runtime and the built output: no SDK, compiler, package manager cache, dev dependencies, tests, source files or source maps.                                                   |
| R-020-4  | Every `FROM` MUST pin a tag and a `sha256` digest.                                                                                                                                                                                               |
| R-020-5  | The final stage MUST run as a fixed non-root numeric UID and MUST work with a read-only root file system, writing only to `/tmp`.                                                                                                                |
| R-020-6  | No secret MAY enter an image through `ARG`, `ENV`, `COPY` or a layer. A build that needs a secret MUST use a BuildKit secret mount; none is expected today.                                                                                      |
| R-020-7  | Each image MUST listen on one port, `8080`, and serve `GET /healthz`.                                                                                                                                                                            |
| R-020-8  | Each image MUST carry the labels `org.opencontainers.image.source` and `org.opencontainers.image.revision` (the commit SHA), and no build timestamp.                                                                                             |
| R-020-9  | The release build config `infra/gcp/cloudbuild/build.yaml` MUST build from the same Dockerfile and context as the pull-request build, and tag the image with the commit SHA only.                                                                |
| R-020-10 | The api-gateway build MUST install `@atlas/pure-utils` from the tarball `scripts/pack-pure-utils.sh` places in `vendor/` in its context, never from a copy of the source.                                                                        |
| R-020-11 | `docker-compose.yml` files are for local development only, MUST build from the same Dockerfiles, and MUST read settings from an uncommitted `.env`. No acceptance check depends on them.                                                         |
| R-020-12 | Every pull-request image build MUST be scanned for vulnerabilities and MUST fail on a critical finding that has a fix available.                                                                                                                 |

## Design

| Image                | Dockerfile                                            | Build context                                                  | Runtime base             |
| -------------------- | ----------------------------------------------------- | -------------------------------------------------------------- | ------------------------ |
| api-gateway          | `apps/atlas-services/api-gateway/Dockerfile`          | `apps/atlas-services/api-gateway/`                             | Node 24 distroless       |
| auth-service         | `apps/atlas-services/auth-service/Dockerfile`         | `apps/atlas-services/` (needs `building-blocks/` and `proto/`) | .NET 10 ASP.NET chiseled |
| feature-flag-service | `apps/atlas-services/feature-flag-service/Dockerfile` | `apps/atlas-services/`                                         | .NET 10 ASP.NET chiseled |
| admin-portal         | `apps/atlas-monorepo/admin-portal/Dockerfile`         | `apps/atlas-monorepo/` (needs the workspace)                   | nginx unprivileged       |
| docs-portal          | `apps/atlas-monorepo/docs-portal/Dockerfile`          | `apps/atlas-monorepo/`                                         | nginx unprivileged       |

Portals render `nginx.conf.template` (beside their Dockerfile) at start with
`envsubst`, and serve `/healthz` as a static response.

> **D-020-1** One ignore file per Dockerfile, not one per context. _Reason:_
> three images share the `apps/atlas-services/` context and two share
> `apps/atlas-monorepo/`; each needs a different set of files. BuildKit reads
> `Dockerfile.dockerignore` beside the Dockerfile in preference to the
> context's ignore file. Rejected: a root ignore file (it never applies,
> since no build uses the repository root as context).

> **D-020-2** Ignore files exclude everything first. _Reason:_ fail closed:
> a new `.env`, key or local file never enters a context by accident.

> **D-020-3** Distroless and chiseled runtimes. _Reason:_ no shell or package
> manager in production images, smaller attack surface, non-root by default.

> **D-020-4** Pull-request builds scan each image for vulnerabilities
> (R-020-12). _Reason:_ a pinned base image can carry known fixable flaws;
> catching them before merge is cheaper than after deploy.

## Acceptance criteria

| ID       | Check                                                                                                                                            | How it runs                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| AC-020-1 | `hadolint` passes on every Dockerfile                                                                                                            | `hadolint $(git ls-files '*Dockerfile')`                                   |
| AC-020-2 | Every Dockerfile has a `Dockerfile.dockerignore` whose first rule is `*`; no other ignore file exists; every `FROM` has `@sha256:`               | layout check script                                                        |
| AC-020-3 | Each image builds with BuildKit and no push                                                                                                      | `docker buildx build -f <Dockerfile> <context>` per image                  |
| AC-020-4 | Context leak test: with `.env`, `.keys/test.pem` and a `src/*.test.ts` planted in the context, the built image's file list contains none of them | build, then `docker export` and list the archive                           |
| AC-020-5 | The image's configured user is numeric and not 0; it starts with `--read-only --tmpfs /tmp` and `GET /healthz` on port 8080 returns 200          | `docker inspect` and `docker run` per image                                |
| AC-020-6 | Image history and config hold no value matching the secret patterns of `gitleaks`                                                                | `gitleaks` over `docker history --no-trunc` and `docker inspect` output    |
| AC-020-7 | The vulnerability scan runs on every image and fails a build that has a fixable critical finding                                                 | `trivy image --severity CRITICAL --ignore-unfixed --exit-code 1` per image |

## Risks

| Risk                                                  | Mitigation                                                                                                            |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| A pinned base image falls behind on fixes             | Automated dependency updates propose new digests as pull requests; the scan (R-020-12) blocks fixable critical flaws. |
| Chiseled .NET image lacks a library the service needs | AC-020-5 starts the real image; switch that image to the full runtime with a recorded decision if needed.             |
