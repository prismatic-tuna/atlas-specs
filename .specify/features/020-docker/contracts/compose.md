# Contract: local `docker-compose.yml` files

Compose is for local development only. No acceptance check runs Compose. The
layout check only verifies the static rules below.

| File                                     | Services                                                                                                                    |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `apps/atlas-services/docker-compose.yml` | `api-gateway`, `auth-service`, `feature-flag-service` (as they exist), plus local Redis and a single-node Mongo replica set |
| `apps/atlas-monorepo/docker-compose.yml` | `admin-portal`, `docs-portal` (as they exist)                                                                               |

Each built service has:

```yaml
build:
  context: <header atlas-context, relative to this file>
  dockerfile: <Dockerfile path relative to that context>
  args: { VCS_REF: local, SOURCE_URL: local }
env_file:
  - path: .env
    required: true
read_only: true
tmpfs: [/tmp]
ports: ["127.0.0.1:<host-port>:8080"]
```

- `.env` sits beside the Compose file and is never committed. Only an
  `.env.example` with placeholder values may be committed (G-2).
- Backing-store images are pinned `tag@sha256:`. There is no `latest` tag.
- There are no `environment:` defaults for settings that are required (G-3).
