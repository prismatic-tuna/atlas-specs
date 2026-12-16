# Research: Docker images

No network, build or git command was run while this was written. Image tags
and tool behaviour below come from the spec's Stack field and from published
documentation. Every digest and version is resolved at implementation time on
hosted CI (see R-2).

## R-1 Base images per runtime

- **Decision**:

  | Role           | Image (tag family)                                                                                                                           | Runtime UID  |
  | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
  | Node build     | `node:24-bookworm-slim`                                                                                                                      | (build only) |
  | Node runtime   | `gcr.io/distroless/nodejs24-debian12:nonroot` (use `-debian13` if that is the only `nodejs24` variant published when the digest is resolved) | `65532`      |
  | .NET build     | `mcr.microsoft.com/dotnet/sdk:10.0`                                                                                                          | (build only) |
  | .NET runtime   | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled`                                                                                        | `1654`       |
  | Portal build   | `node:24-bookworm-slim`                                                                                                                      | (build only) |
  | Portal runtime | `nginxinc/nginx-unprivileged:<current stable>-alpine`                                                                                        | `101`        |

- **Rationale**: These match the Stack field. Distroless `:nonroot` and chiseled images
  have no shell or package manager (D-020-3) and ship a non-root user. The
  `nginx-unprivileged` image listens on 8080 by default. It already moves its
  pid and temp paths to `/tmp`, which suits R-020-5.
- **Alternatives considered**:
  - Alpine Node runtime: it has a shell and package manager (rejected by D-020-3).
  - `aspnet:10.0` full runtime: kept as the documented fallback in the spec's Risks, if the
    chiseled image lacks a native library. Switching needs a recorded decision.
  - `-chiseled-extra` (ICU and tzdata): use it only if a service needs culture or time zone data.
    This would be found by AC-020-5 at start-up.

## R-2 Pinning and digest resolution (R-020-4, G-7)

- **Decision**: Write every `FROM` as `FROM <image>:<tag>@sha256:<digest>`.
  Resolve digests with `docker buildx imagetools inspect <image>:<tag>` in a
  hosted Actions run, or take them from dependency-update PRs. The Cloud
  Build builder image is pinned the same way. Agents never invent a digest or
  resolve one on their own compute.
- **Rationale**: The tag keeps the pin readable and lets the dependency
  updater find it. The digest makes the build reproducible.
- **Alternatives considered**: Digest only (unreadable, and the updater can't
  tell the version line). Tag only (violates R-020-4).

## R-3 Dockerfile frontend and self-describing header

- **Decision**:
  - Use no `# syntax=` line. The BuildKit built-in frontend in the pinned
    Buildx supports multi-stage builds, `RUN --mount=type=cache` and
    `RUN --mount=type=secret`. It also reads `<Dockerfile>.dockerignore`
    beside the Dockerfile.
  - Each Dockerfile starts with comment lines that CI and the layout check
    read (contract: [dockerfile.md](contracts/dockerfile.md)):
    - `# atlas-image:`
    - `# atlas-context:`
    - optional `# atlas-prebuild:`
    - optional `# atlas-health:`
    - optional `# atlas-check-env:`
- **Rationale**: A `# syntax=` line pulls a frontend image, which would be one
  more thing to pin. The header keeps "add an image = add a Dockerfile" true
  for the CI job, without a manifest that can drift.
- **Alternatives considered**:
  - A pinned `# syntax=docker/dockerfile:1@sha256:…` line (more pull surface; no needed feature).
  - A central `images.json` (a second source of truth).

## R-4 Ignore files (R-020-2, D-020-1, D-020-2)

- **Decision**:
  - `Dockerfile.dockerignore` line 1 is `*`, followed by `!`-rules for the
    needed paths, then re-exclusions for test and local files inside those
    paths (`**/*.test.ts`, `**/*.spec.ts`, `**/tests/`, `**/bin/`, `**/obj/`,
    `**/.env*`, `**/*.pem`, `**/node_modules/`). The last matching rule wins.
  - No `.dockerignore` may exist anywhere in the repository; the layout check
    enforces this.
- **Rationale**: The ignore file fails closed. Re-excluding inside re-included
  folders stops the AC-020-4 plants (`src/*.test.ts`) and any local `.env`
  from entering the context.
- **Alternatives considered**: Allow-list only, with no re-exclusions. This
  is rejected because a re-included `src/` would carry planted tests and
  keys into the build stage.

## R-5 api-gateway (Node) build

- **Decision**:
  - The context is `apps/atlas-services/api-gateway/`.
  - `deps` stage:
    - copy `package.json`, `package-lock.json` and `vendor/*.tgz`;
    - run `npm ci` with `--mount=type=cache,target=/root/.npm`.
  - `build` stage:
    - copy `tsconfig*.json` and `src/`;
    - run `npm run build`, then delete any `*.map` from the output.
  - `prod-deps` stage: run `npm ci --omit=dev` from the same tarball.
  - Final stage: copy only `dist/`, production `node_modules/` and `package.json`, then:
    - `USER 65532:65532`;
    - `ENV NODE_ENV=production PORT=8080 HOST=0.0.0.0`;
    - `CMD ["dist/main.js"]`.
  - `# atlas-prebuild:` runs `scripts/pack-pure-utils.sh`.
- **Rationale**: R-020-10 requires the tarball in `vendor/`. `package.json`
  resolves it with `file:vendor/…`, so no source of `pure-utils` enters the
  context. The cache mount keeps the npm cache out of layers (R-020-3).
- **Alternatives considered**:
  - Copying `pure-utils` source into the context (forbidden by R-020-10).
  - `npm prune --omit=dev` in the build stage (this leaves the build tools' cache in that layer's lineage, and a separate stage is cleaner).

## R-6 .NET services build

- **Decision**:
  - The context is `apps/atlas-services/`.
  - `build` stage, from `sdk:10.0`:
    - copy the shared build files (`Directory.Build.props`,
      `Directory.Packages.props`, `global.json` and `nuget.config` when present);
    - copy the service's `*.csproj` files and the `building-blocks/` `*.csproj`
      and lock files;
    - run `dotnet restore --locked-mode` with a NuGet cache mount;
    - copy `building-blocks/`, `proto/` and the service `src/`;
    - run `dotnet publish -c Release --no-restore -o /out -p:UseAppHost=false -p:DebugType=none -p:GenerateDocumentationFile=false`.
  - Final stage, from `aspnet:10.0-noble-chiseled`:
    - `USER 1654:1654`;
    - `ENV ASPNETCORE_HTTP_PORTS=8080 DOTNET_EnableDiagnostics=0 TMPDIR=/tmp`;
    - `ENTRYPOINT ["dotnet", "<Service>.dll"]`.
- **Rationale**: Project-file-first copies keep the restore layer cacheable.
  `DebugType=none` keeps `.pdb` files (the .NET counterpart of source maps)
  out of the image. Turning diagnostics off avoids IPC files on the read-only
  file system. Data-protection keys fall back to memory with a warning, which
  is acceptable for these services.
- **Alternatives considered**: `dotnet publish` with a self-contained or
  trimmed output. This is not needed, because the chiseled runtime already
  carries the framework.

## R-7 Portals (nginx)

- **Decision**:
  - The context is `apps/atlas-monorepo/`.
  - `build` stage, from `node:24-bookworm-slim`:
    - copy the workspace manifests (`package.json`, `package-lock.json`,
      `nx.json`, the root TS and ESLint config as needed);
    - copy the portal's own folder and the `packages/` it depends on;
    - run `npm ci`;
    - build only that portal;
    - delete `*.map`.
  - Final stage, from `nginx-unprivileged`, copies:
    - `dist/` to `/usr/share/nginx/html`;
    - `nginx.conf.template` to `/etc/nginx/templates/default.conf.template`;
    - a fixed `nginx.conf` whose `http` block includes `/tmp/nginx/*.conf`.
  - Final stage settings:
    - `ENV NGINX_ENVSUBST_OUTPUT_DIR=/tmp/nginx`;
    - `USER 101:101`.
  - The template serves `location = /healthz { return 200 "ok\n"; }` and
    `listen 8080`.
  - A `docker-entrypoint.d/05-require-env.sh` stops the container when a
    variable the template uses is unset (G-3). It runs before the stock
    `20-envsubst-on-templates.sh`.
- **Rationale**: The spec requires `envsubst` at start. The stock entrypoint
  writes into `/etc/nginx/conf.d` unless redirected, which would break
  R-020-5. `envsubst` silently replaces an unset variable with empty text,
  which is why the extra check is needed. nginx-unprivileged contains a
  shell; the spec chose it explicitly, and envsubst needs one.
- **Alternatives considered**:
  - A distroless static server (it can't render templates).
  - Rendering at build time (the spec requires start time).

## R-8 Labels and timestamps (R-020-8)

- **Decision**:
  - Each final stage declares `ARG VCS_REF` and `ARG SOURCE_URL` and sets
    `LABEL org.opencontainers.image.revision=$VCS_REF org.opencontainers.image.source=$SOURCE_URL`.
  - No `org.opencontainers.image.created` label is set.
  - Builds pass `SOURCE_DATE_EPOCH=<commit time>`, so the config `created`
    field is the commit time, not the build time.
  - `image-checks.sh` fails when either label is empty, when `revision` is
    not the checked-out SHA, or when a `created` label exists.
- **Rationale**: Neither value is secret. `SOURCE_DATE_EPOCH` is honoured by
  BuildKit and makes builds reproducible (G-7).
- **Alternatives considered**: A hard-coded `source` URL. The repository owner
  or path is not fixed by the spec, so CI passes it as
  `https://github.com/${GITHUB_REPOSITORY}`.

## R-9 Port and health per image (R-020-7, AC-020-5)

- **Decision**:
  - Every image defaults to `8080`.
  - `# atlas-health:` is `http1` by default, or `h2c` for a service whose
    listener is HTTP/2 only. For `h2c`, the check uses
    `curl --http2-prior-knowledge`.
  - `# atlas-check-env:` lists non-secret variables used only by the check
    run (for example `ASPNETCORE_ENVIRONMENT=Development`). They are never
    baked into the image.
- **Rationale**: Kestrel serves cleartext HTTP/2 only on HTTP/2-only
  endpoints, so a plain HTTP/1.1 probe would fail a correct gRPC service.
- **Open conflict**: The planned deploy manifests expect api-gateway on
  `3000` and auth-service on loopback `5001`. The images still default to
  `8080`, which follows this spec. A loopback-only listener cannot answer
  `docker run -p`, so AC-020-5 would fail by design until the owner aligns
  the specs. This is recorded in plan _Open items_.

## R-10 Check tooling (AC-020-1, -4, -6, -7)

- **Decision**:
  - **AC-020-1**: `hadolint` at its default failure threshold. Any inline
    `# hadolint ignore=` must carry a reason comment.
  - **AC-020-4**:
    1. Plant `.env`, `.keys/test.pem` and `src/zz-plant.test.ts` in the
       context root and in the project folder.
    2. Build.
    3. Run `docker create`, then `docker export | tar -t`, and fail on any
       listed name matching `.env`, `*.pem`, `*.test.ts`, `*.ts`, `*.map`,
       `*.pdb`, `*.cs`, `*.csproj`, `.npm/` or `.nuget/`.
    4. A `trap` removes the plants.
  - **AC-020-6**: Run `gitleaks dir --redact --no-banner` (or
    `detect --no-git` on older pinned versions) over files holding
    `docker history --no-trunc` and `docker inspect` output.
  - **AC-020-7**: Run
    `trivy image --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1`
    on the locally loaded image.
- **Rationale**: These are the exact commands named in the acceptance
  criteria, with flags that keep logs free of secret values (G-2).
- **Alternatives considered**: Docker Scout (needs an account), and
  `dive` (not required).

## R-11 Release build (R-020-9)

- **Decision**:
  - `build.yaml` has one Cloud Build step per image, using the pinned
    `gcr.io/cloud-builders/docker` with `DOCKER_BUILDKIT=1`. Each step runs
    `docker buildx build -f <Dockerfile> <context> --tag ${_IMAGE_REPO}/<image>:${COMMIT_SHA} --build-arg VCS_REF=${COMMIT_SHA} --build-arg SOURCE_URL=${_SOURCE_URL} --load`.
  - A pinned `node` step runs `pack-pure-utils.sh` before the api-gateway
    build.
  - A first step fails when `COMMIT_SHA`, `_IMAGE_REPO` or `_SOURCE_URL` is
    empty.
  - `images:` lists only the SHA tags, and there is no `latest` tag.
  - `options.substitutionOption: MUST_MATCH`.
  - `check-docker-layout.sh` checks that every `-f`/context pair in
    `build.yaml` equals the matching Dockerfile header.
- **Rationale**: A static cross-check enforces "same Dockerfile and context"
  without running Cloud Build. The registry and the trigger are out of
  scope, so they come in as substitutions. Creating the trigger, its
  service account or the repository is a GCP change, which goes through
  `infra/atlas-terraform/`.
- **Alternatives considered**: Calling `image-checks.sh` from Cloud Build.
  The builder image lacks the pinned tools, and release is not where checks
  gate (spec: PR builds).

## R-12 Local Compose (R-020-11)

- **Decision**:
  - Each Compose file builds every service with `build.context` and
    `build.dockerfile` equal to the Dockerfile header.
  - Each service sets `env_file: .env` (`required: true`), `read_only: true`
    and `tmpfs: [/tmp]`, and maps `8080`.
  - The services Compose file may add local backing stores (Redis, a
    single-node Mongo replica set), pinned `tag@sha256:`.
  - Neither file contains secrets or `image: …:latest`.
- **Rationale**: Local runs behave like production limits. `.env` stays out
  of Git (G-2). No acceptance check depends on Compose.
- **Alternatives considered**: `environment:` blocks with defaults. These are
  silent defaults, which go against G-3.
