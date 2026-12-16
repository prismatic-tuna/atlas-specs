# Spec Delta

## MODIFIED Requirements

### Requirement: GitHub workflows

CI MUST make every applicable job count towards the merge decision and require independent approval for live deployment.

The local rules R-010-1 through R-010-12 apply.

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

#### Scenario: Cancelled work

- **WHEN** an applicable test job is cancelled after starting
- **THEN** ci-pass fails even if every other job passed.

### Requirement: Docker images

Image builds MUST isolate their contexts and produce reproducible, non-root runtimes.

The local rules R-020-1 through R-020-12 apply.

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

#### Scenario: Unexpected context file

- **WHEN** a developer leaves a private key next to an allowed input
- **THEN** the image contains neither the key nor its contents in an earlier layer.

### Requirement: Dependency updates

Dependabot MUST cover each supported ecosystem wherever a dependency manifest is introduced.

The local rules R-030-1 through R-030-4 apply.

#### Scenario: AC-030-1 — Dependabot loads its configuration

- **WHEN** Dependabot loads its configuration
- **THEN** The Dependabot config validates.

_Verification_ — GitHub's Dependabot config check on the pull request

#### Scenario: AC-030-2 — A supported dependency manifest exists

- **WHEN** a supported dependency manifest exists
- **THEN** Every folder with a `package-lock.json`, `*.slnx`, `Dockerfile` or `*.tf` is listed for its ecosystem.

_Verification_ — coverage check script

#### Scenario: New nested project

- **WHEN** a new workspace adds its first lockfile
- **THEN** the coverage check identifies the missing update entry until its ecosystem and path are covered.
