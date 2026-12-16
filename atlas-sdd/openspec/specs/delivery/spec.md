# Delivery Specification

## Purpose

Make CI, image publication and dependency updates reproducible and keep live deployment behind owner approval.

## Contract

### Rules 010

**GitHub workflows** · [Acceptance](#requirement-010-github-workflows)

**Scope** — `.github/workflows/ci.yml`, `.github/workflows/terraform-validate.yml`, `.github/workflows/gke-deploy.yml`

**Prerequisites** — A GitHub repository with Actions enabled

- **R-010-1** Every job MUST run on a GitHub-hosted runner. Self-hosted runners, developer machines, VMs and the shared cluster MUST NOT run checks.
- **R-010-2** Every workflow MUST set top-level `permissions: {}` and grant each job only the permissions it uses.
- **R-010-3** Third-party actions MUST be pinned to a full commit SHA, with the version in a comment. Tools downloaded by a step MUST be pinned by version and checksum.
- **R-010-4** Workflows MUST NOT print secrets, tokens, plans with values, kubeconfigs or IAM member lists. Untrusted event text (titles, branch names, comments) MUST reach scripts through environment variables, never by expression interpolation into `run:`.
- **R-010-5** `ci.yml` MUST run on pull requests and on pushes to `main`, with one job per area. Each job MUST run only when its paths change and otherwise succeed without work.
- **R-010-6** A job named `ci-pass` MUST depend on every CI job and be the single required status check. It MUST fail when any job failed or was cancelled, and treat a skipped job as success only when that job's path filter reported no change.
- **R-010-7** Workflows triggered by `pull_request_target` or `workflow_run` MUST NOT exist. Forked pull requests MUST get no secrets and no cloud identity.
- **R-010-8** `ci.yml` MUST cancel superseded runs on the same pull request. `gke-deploy.yml` MUST never cancel an in-progress run and MUST allow only one run at a time.
- **R-010-9** `gke-deploy.yml` MUST be started manually from `main` only. Its plan job MUST run in environment `gke-plan` and its apply job in environment `gke-production`, which requires an owner's review and allows branch `main` only.
- **R-010-10** The plan job MUST publish only resource addresses and actions, plus a hash of the change set (addresses, actions, before and after values). The apply job MUST re-plan and proceed only when the new hash matches the approved one.
- **R-010-11** After apply, the deploy MUST build each image from its Dockerfile, deploy it by the digest the build returned, run `infra/gcp/gke/verify.sh`, and fail the run if any step fails.
- **R-010-12** Both environments MUST exist, limited to `main`, with the required reviewer on `gke-production`, before any cloud identity is bound to them. The bootstrap MUST check this and stop otherwise.

| Job               | Runs when these paths change                                                                                             | Runs                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `repo`            | any                                                                                                                      | `actionlint`, `zizmor`, the pin check, and every `check-*.sh` script tracked in Git                                                          |
| `frontend`        | `apps/atlas-monorepo/**`                                                                                                 | `npm ci`, then `lint`, `format:check`, `typecheck`, `build`, `test` in `apps/atlas-monorepo/`                                                |
| `services-dotnet` | `apps/atlas-services/**` except `api-gateway/`                                                                           | `dotnet build` and `dotnet test` of `apps/atlas-services/Atlas.Services.slnx`, with a Mongo replica set                                      |
| `services-node`   | `apps/atlas-services/api-gateway/**`, `apps/atlas-monorepo/packages/utils/pure-utils/**`, `apps/atlas-services/proto/**` | `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh`, then `npm ci` and `npm test` in `apps/atlas-services/api-gateway/`, with Redis |
| `proto`           | `apps/atlas-services/proto/**`                                                                                           | `buf lint`, `buf breaking` against `main`, `buf generate`                                                                                    |
| `images`          | any `Dockerfile` or any file in an image build context                                                                   | `docker buildx build` of every Dockerfile (no push), then each image's checks                                                                |
| `ci-pass`         | always                                                                                                                   | – (gate)                                                                                                                                     |

### Rules 020

**Docker images** · [Acceptance](#requirement-020-docker-images)

**Scope** — One `Dockerfile` and one `Dockerfile.dockerignore` per deployable; `infra/gcp/cloudbuild/build.yaml`; the two local `docker-compose.yml` files

**Prerequisites** — The deployable projects under `apps/`

- **R-020-1** Each deployable MUST have exactly one `Dockerfile` in its project folder, built with the context in the table below. No Dockerfile lives under `infra/`.
- **R-020-2** Each `Dockerfile` MUST have a `Dockerfile.dockerignore` beside it that starts by excluding everything (`*`) and then re-includes only the paths that image needs. The repository MUST NOT have a `.dockerignore` file at any build-context root.
- **R-020-3** Builds MUST be multi-stage. The final stage MUST contain only the runtime and the built output: no SDK, compiler, package manager cache, dev dependencies, tests, source files or source maps.
- **R-020-4** Every `FROM` MUST pin a tag and a `sha256` digest.
- **R-020-5** The final stage MUST run as a fixed non-root numeric UID and MUST work with a read-only root file system, writing only to `/tmp`.
- **R-020-6** No secret MAY enter an image through `ARG`, `ENV`, `COPY` or a layer. A build that needs a secret MUST use a BuildKit secret mount; none is expected today.
- **R-020-7** Each image MUST listen on one port, `8080`, and serve `GET /healthz`.
- **R-020-8** Each image MUST carry the labels `org.opencontainers.image.source` and `org.opencontainers.image.revision` (the commit SHA), and no build timestamp.
- **R-020-9** The release build config `infra/gcp/cloudbuild/build.yaml` MUST build from the same Dockerfile and context as the pull-request build, and tag the image with the commit SHA only.
- **R-020-10** The api-gateway build MUST install `@atlas/pure-utils` from the tarball `scripts/pack-pure-utils.sh` places in `vendor/` in its context, never from a copy of the source.
- **R-020-11** `docker-compose.yml` files are for local development only, MUST build from the same Dockerfiles, and MUST read settings from an uncommitted `.env`. No acceptance check depends on them.
- **R-020-12** Every pull-request image build MUST be scanned for vulnerabilities and MUST fail on a critical finding that has a fix available.

| Image                | Dockerfile                                            | Build context                                                  | Runtime base             |
| -------------------- | ----------------------------------------------------- | -------------------------------------------------------------- | ------------------------ |
| api-gateway          | `apps/atlas-services/api-gateway/Dockerfile`          | `apps/atlas-services/api-gateway/`                             | Node 24 distroless       |
| auth-service         | `apps/atlas-services/auth-service/Dockerfile`         | `apps/atlas-services/` (needs `building-blocks/` and `proto/`) | .NET 10 ASP.NET chiseled |
| feature-flag-service | `apps/atlas-services/feature-flag-service/Dockerfile` | `apps/atlas-services/`                                         | .NET 10 ASP.NET chiseled |
| admin-portal         | `apps/atlas-monorepo/admin-portal/Dockerfile`         | `apps/atlas-monorepo/` (needs the workspace)                   | nginx unprivileged       |
| docs-portal          | `apps/atlas-monorepo/docs-portal/Dockerfile`          | `apps/atlas-monorepo/`                                         | nginx unprivileged       |

### Rules 030

**Dependency updates** · [Acceptance](#requirement-030-dependency-updates)

**Scope** — `.github/dependabot.yml`

**Prerequisites** — A GitHub repository

- **R-030-1** Dependabot MUST cover each ecosystem at its own folder: npm at `apps/atlas-monorepo/` and `apps/atlas-services/api-gateway/`; NuGet at `apps/atlas-services/`; Docker at each Dockerfile folder; GitHub Actions at `/`; Terraform at `infra/gcp/terraform/`.
- **R-030-2** Updates MUST run weekly, grouped per ecosystem and folder for minor and patch versions; major versions MUST come as separate pull requests.
- **R-030-3** Open Dependabot pull requests MUST be limited per ecosystem (5) so review keeps pace.
- **R-030-4** Dependabot pull requests MUST get no secrets beyond the Dependabot defaults, and MUST merge only through the normal review gate.

## Requirements

### Requirement: 010 GitHub workflows

CI MUST make every applicable job count towards the merge decision and require independent approval for live deployment.

Apply [the GitHub workflows rules](#rules-010).

#### Scenario: AC-010-1 — Workflows go through static analysis

- **WHEN** workflows go through static analysis
- **THEN** `actionlint` and `zizmor` pass on every workflow.

_Verification_ — `repo` job

#### Scenario: AC-010-2 — A workflow declares permissions and external actions

- **WHEN** a workflow declares permissions and external actions
- **THEN** A check confirms every `uses:` is pinned to a 40-character SHA and every workflow sets `permissions: {}`.

_Verification_ — `repo` job

#### Scenario: AC-010-3 — A PR changes only documentation

- **WHEN** a PR changes only documentation
- **THEN** A pull request that only touches `docs/` runs no build job and `ci-pass` is green.

_Verification_ — a docs-only pull request

#### Scenario: AC-010-4 — A test fails in one area

- **WHEN** a test fails in one area
- **THEN** A failing test in any one area turns `ci-pass` red.

_Verification_ — a pull request with a deliberately failing test, then reverted

#### Scenario: AC-010-5 — The deployment plan changes after approval

- **WHEN** the deployment plan changes after approval
- **THEN** The plan job's log and summary show only addresses and actions; apply refuses when the plan changed after approval.

_Verification_ — owner-approved `gke-deploy.yml` run with a change pushed between plan and apply

#### Scenario: AC-010-6 — An unchanged release is deployed twice

- **WHEN** an unchanged release is deployed twice
- **THEN** Running the deploy twice with no change applies nothing and verification still passes.

_Verification_ — second owner-approved run

#### Scenario: EX-010-1 — Cancelled work

- **WHEN** an applicable test job is cancelled after starting
- **THEN** ci-pass fails even if every other job passed.

### Requirement: 020 Docker images

Image builds MUST isolate their contexts and produce reproducible, non-root runtimes.

Apply [the Docker images rules](#rules-020).

#### Scenario: AC-020-1 — Dockerfiles are linted

- **WHEN** Dockerfiles are linted
- **THEN** `hadolint` passes on every Dockerfile.

_Verification_ — `hadolint $(git ls-files '*Dockerfile')`

#### Scenario: AC-020-2 — A build context and base image are selected

- **WHEN** a build context and base image are selected
- **THEN** Every Dockerfile has a `Dockerfile.dockerignore` whose first rule is `*`; no other ignore file exists; every `FROM` has `@sha256:`.

_Verification_ — layout check script

#### Scenario: AC-020-3 — BuildKit builds without publishing

- **WHEN** BuildKit builds without publishing
- **THEN** Each image builds with BuildKit and no push.

_Verification_ — `docker buildx build -f <Dockerfile> <context>` per image

#### Scenario: AC-020-4 — The context contains secrets and test files

- **WHEN** the context contains secrets and test files
- **THEN** The built image excludes the planted .env, .keys/test.pem and src/*.test.ts files.

_Verification_ — build, then `docker export` and list the archive

#### Scenario: AC-020-5 — The runtime stage starts

- **WHEN** the runtime stage starts
- **THEN** The image's configured user is numeric and not 0; it starts with `--read-only --tmpfs /tmp` and `GET /healthz` on port 8080 returns 200.

_Verification_ — `docker inspect` and `docker run` per image

#### Scenario: AC-020-6 — Image history and configuration are inspected

- **WHEN** image history and configuration are inspected
- **THEN** Image history and config hold no value matching the secret patterns of `gitleaks`.

_Verification_ — `gitleaks` over `docker history --no-trunc` and `docker inspect` output

#### Scenario: AC-020-7 — A fixable critical vulnerability is present

- **WHEN** a fixable critical vulnerability is present
- **THEN** The vulnerability scan runs on every image and fails a build that has a fixable critical finding.

_Verification_ — `trivy image --severity CRITICAL --ignore-unfixed --exit-code 1` per image

#### Scenario: EX-020-1 — Unexpected context file

- **WHEN** a developer leaves a private key next to an allowed input
- **THEN** the image contains neither the key nor its contents in an earlier layer.

### Requirement: 030 Dependency updates

Dependabot MUST cover each supported ecosystem wherever a dependency manifest is introduced.

Apply [the Dependency updates rules](#rules-030).

#### Scenario: AC-030-1 — Dependabot loads its configuration

- **WHEN** Dependabot loads its configuration
- **THEN** The Dependabot config validates.

_Verification_ — GitHub's Dependabot config check on the pull request

#### Scenario: AC-030-2 — A supported dependency manifest exists

- **WHEN** a supported dependency manifest exists
- **THEN** Every folder with a `package-lock.json`, `*.slnx`, `Dockerfile` or `*.tf` is listed for its ecosystem.

_Verification_ — coverage check script

#### Scenario: EX-030-1 — New nested project

- **WHEN** a new workspace adds its first lockfile
- **THEN** the coverage check identifies the missing update entry until its ecosystem and path are covered.
