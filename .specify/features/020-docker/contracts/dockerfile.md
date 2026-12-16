# Contract: Dockerfile and ignore file

Applies to every `apps/**/Dockerfile`.

## Header

The header is a block of comment lines at the top of the file. Keys are
lowercase and read up to the first non-comment line. An unknown `atlas-*` key
fails the layout check.

```dockerfile
# atlas-image: auth-service
# atlas-context: apps/atlas-services/
# atlas-health: h2c
# atlas-check-env: ASPNETCORE_ENVIRONMENT=Development
```

| Key               | Required       | Meaning                                                             |
| ----------------- | -------------- | ------------------------------------------------------------------- |
| `atlas-image`     | yes            | Image name; equals the folder name                                  |
| `atlas-context`   | yes            | Build context, relative to the repository root, with a trailing `/` |
| `atlas-prebuild`  | no             | Script to run from the repository root before the build             |
| `atlas-health`    | no             | `http1` (default) or `h2c`                                          |
| `atlas-check-env` | no, repeatable | Non-secret `KEY=value` passed only to the AC-020-5 run              |

There is no `# syntax=` line.

## Body rules

| Rule                                                                                                                                                        | Source  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| At least two stages. The final stage is the last `FROM`, and uses the runtime base for its type                                                             | R-020-3 |
| Every `FROM` is `image:tag@sha256:<64 hex>` (stage aliases may follow `AS`)                                                                                 | R-020-4 |
| The final stage copies only from earlier stages, except runtime config files (`nginx.conf.template`, `nginx.conf`, the entrypoint check)                    | R-020-3 |
| Package caches use `RUN --mount=type=cache`                                                                                                                 | R-020-3 |
| No `ARG`/`ENV` whose name matches `(?i)(secret\|token\|password\|passwd\|key\|credential\|auth)` other than `ASPNETCORE_*` and `NGINX_*`                    | R-020-6 |
| A secret, if ever needed, uses `RUN --mount=type=secret,id=…`                                                                                               | R-020-6 |
| The final stage sets `USER <uid>:<gid>`, numeric and not 0                                                                                                  | R-020-5 |
| The final stage declares `ARG VCS_REF`, `ARG SOURCE_URL` and `LABEL org.opencontainers.image.revision=$VCS_REF org.opencontainers.image.source=$SOURCE_URL` | R-020-8 |
| The final stage sets `EXPOSE 8080` and its runtime port variable                                                                                            | R-020-7 |
| No `LABEL org.opencontainers.image.created`, and no `date` in labels                                                                                        | R-020-8 |

## Ignore file (`Dockerfile.dockerignore`)

- The first non-comment, non-blank rule is exactly `*`.
- Then `!` re-includes only:

  | Image                | Re-includes (relative to its context)                                                                        |
  | -------------------- | ------------------------------------------------------------------------------------------------------------ |
  | api-gateway          | `package.json`, `package-lock.json`, `tsconfig*.json`, `src/`, `vendor/*.tgz`                                |
  | auth-service         | Shared build files at the context root; `building-blocks/` (no test projects); `proto/`; `auth-service/src/` |
  | feature-flag-service | As auth-service, with `feature-flag-service/src/` (not `ops/`, not `tests/`)                                 |
  | admin-portal         | Workspace manifests and root config needed by the build; `admin-portal/`; the `packages/` it depends on      |
  | docs-portal          | Workspace manifests and root config; `docs-portal/`                                                          |

- Then re-exclusions, at least: `**/.env*`, `**/*.pem`, `**/.keys/`,
  `**/*.test.ts`, `**/*.spec.ts`, `**/tests/`, `**/*.Tests/`, `**/bin/`,
  `**/obj/`, `**/node_modules/`, `**/dist/`.
- The portal ignore files also re-include their `nginx.conf.template`.
- No `.dockerignore` file may exist anywhere in the repository.
