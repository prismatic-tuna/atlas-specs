---
description: "Task list for 020-docker: Docker images"
---

# Tasks: Docker images

**Input**: Design documents from `.specify/features/020-docker/` (`spec.md` → `specs/020-docker.md`, read-only)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`dockerfile.md`, `image-runtime.md`, `check-scripts.md`, `release-build.md`, `compose.md`), quickstart.md

**Tests**: The spec does not ask for TDD or for separate test suites. Its acceptance criteria are checks that this feature delivers as scripts (`infra/docker/check-docker-layout.sh`, `infra/docker/image-checks.sh`), so they are implementation tasks. Each story ends with a validation task that runs those scripts on GitHub-hosted Actions.

**Organization**: The spec has no user stories. It says images are "added when [their] program exists" and must "meet every requirement here from [their] first build", and data-model.md _ImageDefinition → Lifecycle_ says that the same PR adds the Dockerfile, the `build.yaml` step and the Compose service. So each story is **one deployable image**, delivered end to end. Priorities put images with no open conflict first:

| Story | Image                | Priority  | Why this order                                                                  |
| ----- | -------------------- | --------- | ------------------------------------------------------------------------------- |
| US1   | admin-portal         | P1 🎯 MVP | No prebuild, no open conflict; sets the nginx pattern                           |
| US2   | docs-portal          | P2        | Reuses the US1 nginx pattern                                                    |
| US3   | api-gateway          | P3        | Depends on `pack-pure-utils.sh` (R-020-10), which this feature does not deliver |
| US4   | feature-flag-service | P4        | Sets the .NET pattern; not affected by the port conflict                        |
| US5   | auth-service         | P5        | AC-020-5 expected to fail until plan _Open item 1_ (port conflict) is resolved  |

## Execution rules (apply to every task)

- **Hosted CI only (G-1, AGENTS.md)**: every build, hadolint, Trivy, gitleaks, `docker` and digest lookup runs on GitHub-hosted Actions. Never run them on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.
- **Digests (research R-2)**: never invent a `sha256`. Resolve each one with `docker buildx imagetools inspect <image>:<tag>` in a hosted Actions run, or take it from a dependency-update PR.
- **Ownership (G-6)**: do not edit `.github/workflows/**`. Changes to the Cloud Build trigger, service account or registry are GCP changes. They go through `infra/atlas-terraform/AGENTS.md` and are out of scope here.
- **Gates (G-5)**: no deploys and no merges without explicit owner authorization. Keep all review, spend, deployment and merge gates.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1–US5)

## Path Conventions

These paths come from the spec's _Design_ and the plan's _Source Code_ tree. They assume the `atlas-workspace` layout (`apps/atlas-services/`, `apps/atlas-monorepo/`, `infra/gcp/`). See T001.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the preconditions and hand off the parts this feature does not own.

- [ ] T001 Confirm the checkout uses the spec's target layout: `apps/atlas-services/{api-gateway,auth-service,feature-flag-service,building-blocks,proto}/`, `apps/atlas-monorepo/{admin-portal,docs-portal,packages}/` and `infra/gcp/`. The current `atlas-monorepo` checkout has a flat `apps/<name>/` layout and no `infra/gcp/`. If the target layout is missing, stop and escalate to the owner. Do not remap the spec's paths onto another layout (`specs/020-docker.md` is approved and read-only).
- [ ] T002 [P] Ask the owner to approve `infra/docker/` as the location of the check scripts, recorded in `specs/structure.md` in the same PR (plan _Open item 2_). Do not edit `specs/020-docker.md`.
- [ ] T003 [P] Send the CI requirements to the owner of `.github/workflows/ci.yml`, without editing that file (G-6):
  - (a) the `repo` job installs `hadolint` pinned by version and checksum, and runs `infra/docker/check-docker-layout.sh` through the `check-*.sh` convention;
  - (b) a new `images` job installs Buildx, `trivy` and `gitleaks` pinned by version and checksum, exports `VCS_REF`, `SOURCE_URL` and `SOURCE_DATE_EPOCH` as in quickstart.md _Prerequisites_, and calls `infra/docker/image-checks.sh <Dockerfile>` once per file from `git ls-files '*Dockerfile'`.
- [ ] T004 [P] List the legacy Docker files in the target checkout that break AC-020-2b or R-020-1, and their consumers. In the current checkout these are `.dockerignore`, `infra/portal/Dockerfile`, `infra/portal/default.conf.template`, `infra/gke/images/*.Dockerfile` and `infra/dev-mesh/*.Dockerfile`, used by `.github/workflows/gke-deploy.yml`, `infra/gke/cloudbuild-build.yaml` and `infra/dev-mesh/*.sh`. Report the list to the owner as a blocker for a green layout check. Delete nothing here (see T059).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The two check scripts, the `build.yaml` skeleton and the Compose skeletons that every image story adds to and is checked by.

**⚠️ CRITICAL**: No image story can be validated until this phase is complete.

### Layout check — `infra/docker/check-docker-layout.sh` (contracts/check-scripts.md)

- [ ] T005 Create `infra/docker/check-docker-layout.sh` (executable, Bash, `set -euo pipefail`, no arguments, run from the repository root) with:
  - tool checks for `git` and `hadolint`;
  - Dockerfile discovery through `git ls-files '*Dockerfile'`;
  - a finding collector that reports every finding before exit, using the output and exit-code rules in data-model.md `CheckResult`;
  - a header parser that follows contracts/dockerfile.md _Header_.
- [ ] T006 Add AC-020-1 to `infra/docker/check-docker-layout.sh`: run `hadolint` at its default threshold on every discovered Dockerfile. Report any inline `# hadolint ignore=` that has no reason comment (research R-10).
- [ ] T007 Add AC-020-2a, AC-020-2b and AC-020-2c to `infra/docker/check-docker-layout.sh`:
  - sibling ignore file and first-rule check per data-model.md `ImageDefinition.ignore_file` and data-model.md `IgnoreFile` (rule 1);
  - no `.dockerignore` tracked or present anywhere;
  - every `FROM` parsed as data-model.md `BaseImagePin.image`, `BaseImagePin.tag` and `BaseImagePin.digest`. Stage aliases after `AS` are allowed, and references to earlier stages are not counted as pins.
- [ ] T008 Add the R-020-1 and header checks to `infra/docker/check-docker-layout.sh`:
  - no Dockerfile under `infra/`, and one Dockerfile per folder;
  - required or unknown `atlas-*` keys;
  - each header value validated against data-model.md `ImageDefinition.name`, `ImageDefinition.dockerfile`, `ImageDefinition.context`, `ImageDefinition.prebuild`, `ImageDefinition.health` and `ImageDefinition.check_env`.
- [ ] T009 Add the static final-stage checks to `infra/docker/check-docker-layout.sh`. The final stage is the last `FROM`.
  - R-020-3: at least two stages.
  - R-020-5: final `USER` per data-model.md `ImageDefinition.uid`, matching the final base per data-model.md `ImageDefinition.runtime`.
  - R-020-6: the `ARG`/`ENV` name rule in contracts/dockerfile.md _Body rules_.
  - R-020-7: `EXPOSE` per data-model.md `ImageDefinition.port`.
  - R-020-8: the two `LABEL`s are present, and no label covered by data-model.md `ImageMetadata.Config.Labels["org.opencontainers.image.created"]` is set.
  - No `# syntax=` line.
- [ ] T010 Add R-020-9 to `infra/docker/check-docker-layout.sh`: parse `infra/gcp/cloudbuild/build.yaml` and check each build step against data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`. Also check that every tracked Dockerfile has exactly one step and that the builder image is a data-model.md `BaseImagePin`.
- [ ] T011 Add R-020-11 to `infra/docker/check-docker-layout.sh`: check every service in `apps/atlas-services/docker-compose.yml` and `apps/atlas-monorepo/docker-compose.yml` against data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`. Every Compose `image:` must be a data-model.md `BaseImagePin`. Report a tracked `.env` beside a Compose file.

### Per-image check — `infra/docker/image-checks.sh` (contracts/check-scripts.md)

- [ ] T012 [P] Create `infra/docker/image-checks.sh <Dockerfile>` (executable, Bash, `set -euo pipefail`) with:
  - a usage check;
  - required `VCS_REF`, `SOURCE_URL` and `SOURCE_DATE_EPOCH`;
  - tool checks for `docker` with Buildx, `curl`, `tar`, `gitleaks` and `trivy`;
  - the same header parsing as T005 (data-model.md `ImageDefinition.name`, `ImageDefinition.context`, `ImageDefinition.prebuild`);
  - running `atlas-prebuild` when it is set;
  - a finding collector that uses data-model.md `CheckResult` and lets later independent steps run after a failure.
- [ ] T013 Add the AC-020-4 plants and AC-020-3 build to `infra/docker/image-checks.sh`:
  - Create `.env`, `.keys/test.pem` and `src/zz-plant.test.ts` in the context root and in the project folder. Add only to this rule: exit `2` if any plant path already exists, and have the `trap` remove only what the script created.
  - Run `docker buildx build -f <Dockerfile> <context> --load --tag atlas-check/<name>:<VCS_REF> --build-arg VCS_REF --build-arg SOURCE_URL`, with no push.
- [ ] T014 Add the AC-020-4 file-list check to `infra/docker/image-checks.sh`. Use `docker create`, then `docker export | tar -t`, then remove the container. Fail on any planted name or any entry forbidden by data-model.md `ImageMetadata` _File list_, using the name patterns in contracts/check-scripts.md step 4. For api-gateway, compare `node_modules/` with `npm ls --omit=dev` output taken from the build stage.
- [ ] T015 Add the AC-020-5 inspect step to `infra/docker/image-checks.sh`. Check `docker inspect` against:
  - data-model.md `ImageMetadata.Config.User` and `ImageMetadata.Config.ExposedPorts`;
  - data-model.md `ImageMetadata.Config.Labels["org.opencontainers.image.revision"]`, which must equal `VCS_REF`;
  - data-model.md `ImageMetadata.Config.Labels["org.opencontainers.image.source"]`;
  - data-model.md `ImageMetadata.Config.Labels["org.opencontainers.image.created"]`;
  - data-model.md `ImageMetadata.Created`, compared with `SOURCE_DATE_EPOCH`.
- [ ] T016 Add the AC-020-5 run step to `infra/docker/image-checks.sh`:
  - Run `docker run -d --read-only --tmpfs /tmp -p 127.0.0.1::8080`, with `-e` for each data-model.md `ImageDefinition.check_env` entry.
  - Poll `GET /healthz` on data-model.md `ImageDefinition.port` for up to 60 s. Use `--http2-prior-knowledge` when data-model.md `ImageDefinition.health` is `h2c`.
  - On failure, print the last 50 log lines. Always remove the container.
- [ ] T017 Add AC-020-6 and AC-020-7 to `infra/docker/image-checks.sh`:
  - Write `docker history --no-trunc` and `docker inspect` output to a `mktemp -d` folder that a trap cleans up. Run `gitleaks` over it with `--redact --no-banner` (data-model.md `ImageMetadata.Config.Env`). Never print a matched value.
  - Run `trivy image --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 atlas-check/<name>:<VCS_REF>`.

### Release build and Compose skeletons

- [ ] T018 [P] Create `infra/gcp/cloudbuild/build.yaml` following contracts/release-build.md:
  - `COMMIT_SHA`, `_IMAGE_REPO` and `_SOURCE_URL` with no defaults, and `options.substitutionOption: MUST_MATCH`;
  - a `guard` step that fails on any empty substitution and writes `SOURCE_DATE_EPOCH` to `/workspace`;
  - the `gcr.io/cloud-builders/docker` builder pinned as a data-model.md `BaseImagePin`, with the digest resolved per R-2;
  - no image steps yet. Add no trigger, service account or registry resources.
- [ ] T019 [P] Create `apps/atlas-services/docker-compose.yml` with only the local backing stores from contracts/compose.md: Redis and a single-node Mongo replica set, each `image:` a data-model.md `BaseImagePin`. Add `apps/atlas-services/.env.example` with placeholder values only (G-2).
- [ ] T020 [P] Create `apps/atlas-monorepo/docker-compose.yml` with an empty `services:` map, ready for the portal services, and `apps/atlas-monorepo/.env.example` with placeholder values only (G-2).
- [ ] T021 [P] Check that `.gitignore` at the repository root ignores `apps/atlas-services/.env` and `apps/atlas-monorepo/.env` and does not ignore `.env.example`. Add rules only if they are missing (G-2, data-model.md `ComposeService.env_file`).

**Checkpoint**: Both scripts exist. `check-docker-layout.sh` passes on hosted Actions when no Dockerfile exists yet, unless T004 still has unresolved legacy files.

---

## Phase 3: User Story 1 — admin-portal image (Priority: P1) 🎯 MVP

**Goal**: admin-portal is packaged as an nginx-unprivileged image that meets R-020-1 to R-020-12, with its release step and Compose service.

**Independent Test**: On a PR, the hosted `repo` job's `infra/docker/check-docker-layout.sh` exits `0`. The hosted `images` job's `infra/docker/image-checks.sh apps/atlas-monorepo/admin-portal/Dockerfile` exits `0` (quickstart.md Scenarios 1–2).

- [ ] T022 [P] [US1] Create `apps/atlas-monorepo/admin-portal/Dockerfile.dockerignore` per data-model.md `IgnoreFile` and contracts/dockerfile.md _Ignore file_ (admin-portal row): workspace manifests and root config, `admin-portal/`, the `packages/` it depends on, and its `nginx.conf`, `nginx.conf.template` and `05-require-env.sh`. Then add the required re-exclusions.
- [ ] T023 [P] [US1] Create `apps/atlas-monorepo/admin-portal/nginx.conf.template` per contracts/image-runtime.md _nginx template_. Keep the behaviour of the legacy `infra/portal/default.conf.template`: the `/api` 404s, `index.html` `no-store`, the static-file rule and the SPA fallback. Set `/assets/` `Cache-Control` to admin-portal's legacy policy, `no-store`, as a literal value. Do not use the `__ASSET_CACHE_CONTROL__` sed placeholder or `${PORT}`.
- [ ] T024 [P] [US1] Create `apps/atlas-monorepo/admin-portal/nginx.conf`, the fixed main config. Its `http` block includes `/tmp/nginx/*.conf`, and the pid and all `*_temp_path` values are under `/tmp` (contracts/image-runtime.md).
- [ ] T025 [P] [US1] Create `apps/atlas-monorepo/admin-portal/05-require-env.sh`, the entrypoint check. It exits non-zero before nginx starts if any `${VAR}` used in `nginx.conf.template` is unset. If the template uses none, it lists none and exits `0`.
- [ ] T026 [US1] Create `apps/atlas-monorepo/admin-portal/Dockerfile` (research R-7):
  - Header from data-model.md `ImageDefinition.name`, `ImageDefinition.context` and `ImageDefinition.health` (admin-portal row).
  - Build stage `node:24-bookworm-slim`: workspace manifests first, then `npm ci` with an npm cache mount, then build only admin-portal, then delete `*.map`.
  - Final stage `nginxinc/nginx-unprivileged:<stable>-alpine` per data-model.md `ImageDefinition.runtime`:
    - copy `dist/`, the template to `/etc/nginx/templates/default.conf.template`, `nginx.conf`, and `05-require-env.sh` into `/docker-entrypoint.d/`;
    - `ENV NGINX_ENVSUBST_OUTPUT_DIR=/tmp/nginx`;
    - `USER` per data-model.md `ImageDefinition.uid`;
    - `ARG VCS_REF`, `ARG SOURCE_URL` and the two OCI `LABEL`s;
    - `EXPOSE 8080`.
  - Every `FROM` is a data-model.md `BaseImagePin`, with the digest resolved per R-2. Depends on T022–T025.
- [ ] T027 [US1] Add the `build-admin-portal` step and its `images:` entry to `infra/gcp/cloudbuild/build.yaml` per data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`.
- [ ] T028 [US1] Add the `admin-portal` service to `apps/atlas-monorepo/docker-compose.yml` per contracts/compose.md and data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`. Add any template variables to `apps/atlas-monorepo/.env.example` as placeholders.
- [ ] T029 [US1] Validate on GitHub-hosted Actions only: open the PR and confirm `infra/docker/check-docker-layout.sh` (repo job) and `infra/docker/image-checks.sh apps/atlas-monorepo/admin-portal/Dockerfile` (images job) both exit `0`. If the `images` job does not exist yet (T003), queue and escalate. Do not run the checks anywhere else.

**Checkpoint**: admin-portal is packaged and checked. This is the MVP.

---

## Phase 4: User Story 2 — docs-portal image (Priority: P2)

**Goal**: docs-portal is packaged as an nginx-unprivileged image with its release step and Compose service.

**Independent Test**: `infra/docker/image-checks.sh apps/atlas-monorepo/docs-portal/Dockerfile` exits `0` on the hosted `images` job, and `check-docker-layout.sh` stays green.

- [ ] T030 [P] [US2] Create `apps/atlas-monorepo/docs-portal/Dockerfile.dockerignore` per data-model.md `IgnoreFile` and contracts/dockerfile.md _Ignore file_ (docs-portal row): workspace manifests and root config, `docs-portal/`, and its `nginx.conf`, `nginx.conf.template` and `05-require-env.sh`. Then add the required re-exclusions.
- [ ] T031 [P] [US2] Create `apps/atlas-monorepo/docs-portal/nginx.conf.template` as in T023, but set `/assets/` `Cache-Control` to docs-portal's legacy policy, `private, max-age=31536000, immutable`, as a literal value.
- [ ] T032 [P] [US2] Create `apps/atlas-monorepo/docs-portal/nginx.conf`, the same fixed config as T024.
- [ ] T033 [P] [US2] Create `apps/atlas-monorepo/docs-portal/05-require-env.sh` for this portal's template variables, as in T025.
- [ ] T034 [US2] Create `apps/atlas-monorepo/docs-portal/Dockerfile` with the same structure as T026, using the header values from data-model.md `ImageDefinition.name`, `ImageDefinition.context` and `ImageDefinition.health`, plus `ImageDefinition.runtime` and `ImageDefinition.uid` (docs-portal row). The build stage builds only docs-portal. Every `FROM` is a data-model.md `BaseImagePin`. Depends on T030–T033.
- [ ] T035 [US2] Add the `build-docs-portal` step and its `images:` entry to `infra/gcp/cloudbuild/build.yaml` per data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`. Same file as T027, so do these edits one after the other.
- [ ] T036 [US2] Add the `docs-portal` service to `apps/atlas-monorepo/docker-compose.yml` per data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`. Same file as T028, so do these edits one after the other.
- [ ] T037 [US2] Validate on GitHub-hosted Actions only: `infra/docker/check-docker-layout.sh` and `infra/docker/image-checks.sh apps/atlas-monorepo/docs-portal/Dockerfile` both exit `0`.

**Checkpoint**: Both portal images pass on their own.

---

## Phase 5: User Story 3 — api-gateway image (Priority: P3)

**Goal**: api-gateway is packaged as a Node 24 distroless image that installs `@atlas/pure-utils` only from the `vendor/` tarball (R-020-10).

**Independent Test**: `infra/docker/image-checks.sh apps/atlas-services/api-gateway/Dockerfile` exits `0` on the hosted `images` job. This includes the prebuild step and the dev-dependency comparison in AC-020-4.

- [ ] T038 [US3] Check the preconditions by reading only, and escalate any gap instead of changing the program (contracts/image-runtime.md _Preconditions_):
  - `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh` exists and writes a tarball to `vendor/`;
  - `apps/atlas-services/api-gateway/package.json` depends on it through `file:vendor/…`;
  - the server binds `HOST`:`PORT` from the environment;
  - it serves `GET /healthz`.
- [ ] T039 [P] [US3] Create `apps/atlas-services/api-gateway/Dockerfile.dockerignore` per data-model.md `IgnoreFile` and contracts/dockerfile.md _Ignore file_ (api-gateway row). It re-includes `package.json`, `package-lock.json`, `tsconfig*.json`, `src/` and `vendor/*.tgz`, then adds the required re-exclusions.
- [ ] T040 [US3] Create `apps/atlas-services/api-gateway/Dockerfile` (research R-5):
  - Header from data-model.md `ImageDefinition.name`, `ImageDefinition.context`, `ImageDefinition.prebuild` and `ImageDefinition.health` (api-gateway row).
  - Stages: `deps` (`npm ci` with an `/root/.npm` cache mount), `build` (`npm run build`, then delete `*.map`), `prod-deps` (`npm ci --omit=dev` from the same tarball).
  - Final stage `gcr.io/distroless/nodejs24-debian12:nonroot` per data-model.md `ImageDefinition.runtime`. If only `-debian13` is published when the digest is resolved, use that (R-1).
    - Copy only `dist/`, production `node_modules/` and `package.json`.
    - `USER` per data-model.md `ImageDefinition.uid`.
    - `ENV NODE_ENV=production PORT=8080 HOST=0.0.0.0`.
    - `CMD ["dist/main.js"]`.
    - The labels and `EXPOSE 8080`.
  - Every `FROM` is a data-model.md `BaseImagePin`. Depends on T038 and T039.
- [ ] T041 [US3] Add to `infra/gcp/cloudbuild/build.yaml`:
  - the `pack-pure-utils` step, using `node:24-bookworm-slim` pinned as a data-model.md `BaseImagePin`;
  - the `build-api-gateway` step and its `images:` entry per data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`.

  This file is shared with the other stories, so make the edits one after the other.

- [ ] T042 [US3] Add the `api-gateway` service to `apps/atlas-services/docker-compose.yml` per data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`, depending on the local Redis. Add its settings to `apps/atlas-services/.env.example` as placeholders.
- [ ] T043 [US3] Validate on GitHub-hosted Actions only: `infra/docker/check-docker-layout.sh` and `infra/docker/image-checks.sh apps/atlas-services/api-gateway/Dockerfile` both exit `0`.

**Checkpoint**: api-gateway passes on its own.

---

## Phase 6: User Story 4 — feature-flag-service image (Priority: P4)

**Goal**: feature-flag-service is packaged as a .NET 10 ASP.NET chiseled image built from the shared `apps/atlas-services/` context.

**Independent Test**: `infra/docker/image-checks.sh apps/atlas-services/feature-flag-service/Dockerfile` exits `0` on the hosted `images` job.

- [ ] T044 [US4] Check `apps/atlas-services/feature-flag-service/src/` by reading only, and escalate any gap instead of changing the program:
  - the service honours `ASPNETCORE_HTTP_PORTS` and has no hard-coded loopback listener;
  - it serves `GET /healthz`;
  - whether its listener is HTTP/2-only. This sets data-model.md `ImageDefinition.health` and any data-model.md `ImageDefinition.check_env`;
  - whether it needs ICU or tzdata. If it does, record a decision to use `-chiseled-extra` (research R-1).
- [ ] T045 [P] [US4] Create `apps/atlas-services/feature-flag-service/Dockerfile.dockerignore` per data-model.md `IgnoreFile` and contracts/dockerfile.md _Ignore file_ (feature-flag-service row):
  - re-include the shared build files at the context root, `building-blocks/` without test projects, `proto/` and `feature-flag-service/src/`;
  - do not re-include `feature-flag-service/ops/` or `feature-flag-service/tests/`;
  - add the required re-exclusions.
- [ ] T046 [US4] Create `apps/atlas-services/feature-flag-service/Dockerfile` (research R-6):
  - Header from data-model.md `ImageDefinition.name`, `ImageDefinition.context`, `ImageDefinition.health` and `ImageDefinition.check_env`, using the T044 results.
  - Build stage `mcr.microsoft.com/dotnet/sdk:10.0`:
    - copy the shared build files and the `*.csproj` and lock files first;
    - `dotnet restore --locked-mode` with a NuGet cache mount;
    - copy `building-blocks/`, `proto/` and the service `src/`;
    - `dotnet publish -c Release --no-restore -o /out -p:UseAppHost=false -p:DebugType=none -p:GenerateDocumentationFile=false`.
  - Final stage `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` per data-model.md `ImageDefinition.runtime`:
    - `USER` per data-model.md `ImageDefinition.uid`;
    - `ENV ASPNETCORE_HTTP_PORTS=8080 DOTNET_EnableDiagnostics=0 TMPDIR=/tmp`;
    - `ENTRYPOINT ["dotnet", "<Service>.dll"]`;
    - the labels and `EXPOSE 8080`.
  - Every `FROM` is a data-model.md `BaseImagePin`. Depends on T044 and T045.
- [ ] T047 [US4] Add the `build-feature-flag-service` step and its `images:` entry to `infra/gcp/cloudbuild/build.yaml` per data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`. This file is shared, so make the edits one after the other.
- [ ] T048 [US4] Add the `feature-flag-service` service to `apps/atlas-services/docker-compose.yml` per data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`, depending on the local Mongo and Redis as needed. Add placeholders to `apps/atlas-services/.env.example`.
- [ ] T049 [US4] Validate on GitHub-hosted Actions only: `infra/docker/check-docker-layout.sh` and `infra/docker/image-checks.sh apps/atlas-services/feature-flag-service/Dockerfile` both exit `0`. If the chiseled runtime is missing a library, do not switch to the full runtime without a recorded owner decision (spec _Risks_).

**Checkpoint**: feature-flag-service passes on its own, and the .NET pattern is established.

---

## Phase 7: User Story 5 — auth-service image (Priority: P5)

**Goal**: auth-service is packaged as a .NET 10 ASP.NET chiseled image built from the shared `apps/atlas-services/` context.

**Independent Test**: `infra/docker/image-checks.sh apps/atlas-services/auth-service/Dockerfile` passes AC-020-3, -4, -6 and -7 on the hosted `images` job. AC-020-5 passes only after plan _Open item 1_ is resolved.

- [ ] T050 [US5] Check `apps/atlas-services/auth-service/src/` by reading only, as in T044:
  - `ASPNETCORE_HTTP_PORTS` support versus a hard-coded loopback `5001` listener;
  - `GET /healthz`;
  - whether the listener is HTTP/2-only. This sets data-model.md `ImageDefinition.health` (`h2c` if so) and data-model.md `ImageDefinition.check_env`;
  - whether it needs ICU or tzdata.

  If the listener is loopback-only, report it to the owner as plan _Open item 1_ and do not change the program.

- [ ] T051 [P] [US5] Create `apps/atlas-services/auth-service/Dockerfile.dockerignore` per data-model.md `IgnoreFile` and contracts/dockerfile.md _Ignore file_ (auth-service row): the shared build files, `building-blocks/` without test projects, `proto/` and `auth-service/src/`, followed by the required re-exclusions.
- [ ] T052 [US5] Create `apps/atlas-services/auth-service/Dockerfile` with the same structure as T046, using data-model.md `ImageDefinition.name`, `ImageDefinition.context`, `ImageDefinition.health`, `ImageDefinition.check_env`, `ImageDefinition.runtime` and `ImageDefinition.uid` (auth-service row). Every `FROM` is a data-model.md `BaseImagePin`. Depends on T050 and T051.
- [ ] T053 [US5] Add the `build-auth-service` step and its `images:` entry to `infra/gcp/cloudbuild/build.yaml` per data-model.md `ReleaseBuildStep.dockerfile`, `ReleaseBuildStep.context`, `ReleaseBuildStep.tag` and `ReleaseBuildStep.build_args`. This file is shared, so make the edits one after the other.
- [ ] T054 [US5] Add the `auth-service` service to `apps/atlas-services/docker-compose.yml` per data-model.md `ComposeService.build.context`, `ComposeService.build.dockerfile`, `ComposeService.env_file` and `ComposeService.read_only`/`tmpfs`. Add placeholders to `apps/atlas-services/.env.example`.
- [ ] T055 [US5] Validate on GitHub-hosted Actions only with `infra/docker/check-docker-layout.sh` and `infra/docker/image-checks.sh apps/atlas-services/auth-service/Dockerfile`. If AC-020-5 fails because of the open port conflict, report it as expected and blocked on the owner (research R-9). Do not weaken or skip the check.

**Checkpoint**: All five images are packaged. auth-service runtime acceptance is gated on the owner's decision.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T056 Run quickstart.md _Scenario 1_ negative cases in a throwaway PR on hosted Actions, then revert them. Confirm `infra/docker/check-docker-layout.sh` exits `1` with `AC-020-2b`, `AC-020-2c`, `AC-020-2a`, `R-020-9` and `R-020-5` findings as listed.
- [ ] T057 Run quickstart.md _Scenario 2_ negative cases in a throwaway PR on hosted Actions, then revert them. Confirm `infra/docker/image-checks.sh` fails AC-020-4, AC-020-6 (value redacted in the log), AC-020-7 and AC-020-5 as listed. Use only fake, pattern-matching secret values. Close the PR without merging.
- [ ] T058 [P] Review `infra/gcp/cloudbuild/build.yaml` for release parity as in quickstart.md _Scenario 3_: one step per Dockerfile, every tag ends in `:${COMMIT_SHA}`, there is no `latest`, and the R-020-9 rule is green. This is a review only; do not run Cloud Build.
- [ ] T059 Retire the legacy Docker files listed in T004 (`.dockerignore`, `infra/portal/Dockerfile`, `infra/portal/default.conf.template` and the others) only after the owner approves and the owners of `.github/workflows/gke-deploy.yml` and `infra/gke/cloudbuild-build.yaml` have moved those consumers to the new Dockerfiles. Keep all deploy approval gates (G-5). Any Cloud Build trigger or registry change goes through `infra/atlas-terraform/AGENTS.md`.
- [ ] T060 [P] Do a final secrets and pinning review of every new Dockerfile, `Dockerfile.dockerignore`, `apps/atlas-services/.env.example`, `apps/atlas-monorepo/.env.example`, both `docker-compose.yml` files and `infra/gcp/cloudbuild/build.yaml`. Check for:
  - no secret values (G-2);
  - no `latest` tags;
  - every `# hadolint ignore=` has a reason;
  - every digest traces to a hosted-CI lookup or a dependency-update PR (R-2).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 gates everything. T002–T004 are owner hand-offs and can run in parallel after T001.
- **Foundational (Phase 2)**: Depends on T001. T005–T011 are sequential (same file). The T012–T017 chain runs in parallel with T005–T011. T018–T021 run in parallel with both chains. A green layout check also needs the T004 blocker resolved.
- **User stories (Phases 3–7)**: Depend on Phase 2. The `images` CI job (T003) must exist before any story's validation task can finish.
- **Polish (Phase 8)**: T056–T058 need at least US1. T059 needs owner and consumer sign-off. T060 runs last.

### User Story Dependencies

- **US1 (P1)**: Only Phase 2.
- **US2 (P2)**: Only Phase 2. It shares `apps/atlas-monorepo/docker-compose.yml` and `build.yaml` with US1, so those two edits run one after the other, but the story itself does not depend on US1.
- **US3 (P3)**: Phase 2, plus the `pack-pure-utils.sh` precondition (T038), which comes from outside this feature.
- **US4 (P4)**: Only Phase 2.
- **US5 (P5)**: Only Phase 2. AC-020-5 depends on the owner resolving plan _Open item 1_.
- **Shared files**: `infra/gcp/cloudbuild/build.yaml` (T027, T035, T041, T047, T053), `apps/atlas-monorepo/docker-compose.yml` (T028, T036) and `apps/atlas-services/docker-compose.yml` (T042, T048, T054) are edited by several stories. Edit each file one change at a time.

### Within Each User Story

The preconditions check (US3–US5) comes first. The ignore file and the runtime config files come next and can run in parallel. Then the Dockerfile, then the `build.yaml` step, then the Compose service, then hosted validation.

### Parallel Opportunities

- Phase 1: T002, T003 and T004.
- Phase 2: three tracks: T005→T011, T012→T017, and T018, T019, T020 and T021 together.
- US1: T022, T023, T024 and T025. US2: T030, T031, T032 and T033.
- Across stories: once Phase 2 is done, the Dockerfile, ignore-file and nginx-file tasks of US1–US5 can all run in parallel, because they touch different folders.
- Polish: T058 and T060.

---

## Parallel Example: User Story 1

```bash
# After Phase 2, launch together:
Task: "Create apps/atlas-monorepo/admin-portal/Dockerfile.dockerignore (T022)"
Task: "Create apps/atlas-monorepo/admin-portal/nginx.conf.template (T023)"
Task: "Create apps/atlas-monorepo/admin-portal/nginx.conf (T024)"
Task: "Create apps/atlas-monorepo/admin-portal/05-require-env.sh (T025)"
# Then, in order: T026 Dockerfile → T027 build.yaml → T028 compose → T029 hosted validation
```

## Parallel Example: Phase 2

```bash
Task: "check-docker-layout.sh chain T005→T011"
Task: "image-checks.sh chain T012→T017"
Task: "infra/gcp/cloudbuild/build.yaml skeleton (T018)"
Task: "apps/atlas-services/docker-compose.yml skeleton (T019)"
Task: "apps/atlas-monorepo/docker-compose.yml skeleton (T020)"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. T001 (layout precondition), then hand off T002–T004.
2. Phase 2: both check scripts and the skeletons.
3. Phase 3: admin-portal.
4. **STOP and VALIDATE** on hosted Actions (T029).
5. Ask for review. Merge only with explicit owner authorization and all gates passing.

### Incremental Delivery

Each image story is one PR that adds the Dockerfile, ignore file, `build.yaml` step and Compose service together (data-model.md _Lifecycle_). Order: US1 → US2 → US3 → US4 → US5. Each PR keeps the earlier images green.

### Parallel Team Strategy

After Phase 2, give the portal stories (US1, US2), api-gateway (US3) and the .NET stories (US4, US5) to separate workers. Coordinate edits to the shared `build.yaml` and Compose files.

---

## Notes

- **Layout mismatch (blocker, T001)**: every path in the spec and plan assumes the `atlas-workspace` layout. The current `atlas-monorepo` checkout has `apps/<name>/`, a root `.dockerignore` and Dockerfiles under `infra/`. Do not adapt the paths. Escalate.
- **Files not named in the plan tree**: `05-require-env.sh` and the fixed `nginx.conf` come from research R-7 and contracts/dockerfile.md. They are placed beside each portal's Dockerfile. `.env.example` files come from contracts/compose.md.
- [P] = different files and no dependency on an unfinished task. [USn] = traceability to the image story.
- No task authorizes merging, deploying or changing live GCP.
