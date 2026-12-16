# Quickstart: validating Docker images

Every step below runs **only on GitHub-hosted Actions** (G-1). There is no
local, VM or cluster fallback. If hosted Actions is unavailable, queue or
escalate the run instead. Script interfaces are in
[contracts/check-scripts.md](contracts/check-scripts.md), and the rules they
enforce are in [contracts/dockerfile.md](contracts/dockerfile.md) and
[contracts/image-runtime.md](contracts/image-runtime.md).

## Prerequisites

- The `repo` and `images` jobs exist in `.github/workflows/ci.yml`. They
  install `hadolint`, `trivy` and `gitleaks`, pinned by version and checksum,
  and Buildx.
- The `images` job exports `VCS_REF=${{ github.sha }}`,
  `SOURCE_URL=https://github.com/${{ github.repository }}`, and
  `SOURCE_DATE_EPOCH=$(git log -1 --format=%ct)`.
- At least one deployable's program exists, so its Dockerfile can be added.

## Scenario 1: static layout (AC-020-1, AC-020-2)

Open a PR that adds or changes any Dockerfile. In the `repo` job:

```bash
infra/docker/check-docker-layout.sh
```

**Expected**: exit `0`. `hadolint` is clean, each Dockerfile has a
`Dockerfile.dockerignore` starting with `*`, there is no `.dockerignore`, and
every `FROM` has `@sha256:`. Every `build.yaml` and Compose entry matches a
Dockerfile header.

Negative cases (in a throwaway PR, then reverted). Each should exit `1` and
name the file:

| Change                                           | Expected finding |
| ------------------------------------------------ | ---------------- |
| Add `apps/atlas-services/.dockerignore`          | `AC-020-2b`      |
| Drop `@sha256:…` from one `FROM`                 | `AC-020-2c`      |
| Make the ignore file's first rule `node_modules` | `AC-020-2a`      |
| Change a `build.yaml` context                    | `R-020-9`        |
| Set the final `USER` to `root`                   | `R-020-5`        |

## Scenario 2: per-image build and runtime (AC-020-3 to AC-020-7)

In the `images` job, for each tracked Dockerfile:

```bash
infra/docker/image-checks.sh apps/atlas-services/auth-service/Dockerfile
```

**Expected**: exit `0`, with these results:

- The image builds without a push.
- The exported file list has none of `.env`, `test.pem`, `zz-plant.test.ts`,
  source, maps or pdbs.
- The user is numeric and not 0.
- The container starts with `--read-only --tmpfs /tmp`, and `GET /healthz` on
  8080 returns 200.
- gitleaks finds nothing.
- Trivy finds no fixable critical vulnerability.

Negative cases:

| Change                                                                      | Expected                                  |
| --------------------------------------------------------------------------- | ----------------------------------------- |
| Remove the `**/.env*` and `*` rules from one ignore file                    | AC-020-4 fails, naming the planted `.env` |
| Add `ENV API_TOKEN=ghp_…` (a fake, pattern-matching value) to a final stage | AC-020-6 fails, with the value redacted   |
| Pin a base image digest with a known fixable critical CVE                   | AC-020-7 fails                            |
| Make the app write to `/app/cache` at start                                 | AC-020-5 fails on the read-only start     |

## Scenario 3: release parity (R-020-9)

This is a review step only; no Cloud Build run is part of acceptance. Check
that the `check-docker-layout.sh` R-020-9 rule is green, and that every
`build.yaml` tag ends in `:${COMMIT_SHA}`.

## Scenario 4: local Compose (R-020-11, optional, developer machine)

Compose is not an acceptance check. A developer may copy `.env.example` to
`.env` and run `docker compose up --build` in either app folder.
`curl localhost:<port>/healthz` should return 200.
