# Contract: `infra/gcp/cloudbuild/build.yaml`

This file is only a Cloud Build config. This feature does not cover the
trigger, the service account, the registry or the push destination. Any of
those is a GCP change, proposed under `infra/atlas-terraform/` and applied
only through its approval-gated path.

## Substitutions

| Name          | Required                                                            | Meaning                                     |
| ------------- | ------------------------------------------------------------------- | ------------------------------------------- |
| `COMMIT_SHA`  | yes (built-in for triggered builds; must be passed for manual ones) | Commit being released; the only tag         |
| `_IMAGE_REPO` | yes, no default                                                     | Registry path prefix                        |
| `_SOURCE_URL` | yes, no default                                                     | Value for `org.opencontainers.image.source` |

`options.substitutionOption: MUST_MATCH`.

## Steps

1. The `guard` step fails when any required substitution is empty.
2. The `pack-pure-utils` step (pinned `node:24-bookworm-slim@sha256:…`) runs
   `apps/atlas-services/api-gateway/scripts/pack-pure-utils.sh`.
3. There is one `build-<name>` step per ImageDefinition. Each uses
   `gcr.io/cloud-builders/docker:<tag>@sha256:…` with env
   `DOCKER_BUILDKIT=1` and `SOURCE_DATE_EPOCH` (the commit time, computed in
   the guard step and passed via `/workspace`). Each runs:

   ```
   docker buildx build -f <Dockerfile> <context> \
     --tag ${_IMAGE_REPO}/<name>:${COMMIT_SHA} \
     --build-arg VCS_REF=${COMMIT_SHA} --build-arg SOURCE_URL=${_SOURCE_URL} --load
   ```

   `<Dockerfile>` and `<context>` must equal the Dockerfile header. This is
   checked by `check-docker-layout.sh` (R-020-9).

## Output

- `images:` lists exactly `${_IMAGE_REPO}/<name>:${COMMIT_SHA}` for each
  image. There is no other tag.
- Cloud Build records each pushed digest. Consumers deploy by digest (G-7).
