# Contract: image runtime behaviour

What a running image guarantees to anything that starts it: `docker run`,
Compose, or a cluster.

| Property         | Guarantee                                                                    |
| ---------------- | ---------------------------------------------------------------------------- |
| User             | The fixed numeric UID shown below; never 0                                   |
| Root file system | Starts and serves with `--read-only --tmpfs /tmp`; writes only under `/tmp`  |
| Port             | Listens on `8080` only (default; set by the runtime variable shown below)    |
| Health           | `GET /healthz` on 8080 returns `200` without touching dependencies           |
| Shell            | None in Node and .NET images. nginx images have one (required by `envsubst`) |
| Labels           | `org.opencontainers.image.source`, `org.opencontainers.image.revision`       |
| Secrets          | None baked in. All configuration comes from the environment at start         |

| Runtime            | UID:GID       | Port variable                | Start                                                                        |
| ------------------ | ------------- | ---------------------------- | ---------------------------------------------------------------------------- |
| Node distroless    | `65532:65532` | `PORT=8080`, `HOST=0.0.0.0`  | `node dist/main.js` (distroless entrypoint is `node`)                        |
| ASP.NET chiseled   | `1654:1654`   | `ASPNETCORE_HTTP_PORTS=8080` | `dotnet <Service>.dll`                                                       |
| nginx unprivileged | `101:101`     | `listen 8080` in template    | stock entrypoint → `05-require-env.sh` → envsubst into `/tmp/nginx/` → nginx |

## nginx template (`nginx.conf.template`)

- It is a `server { … }` block with `listen 8080;`, which serves
  `/usr/share/nginx/html` with SPA fallback.
- It has `location = /healthz { access_log off; default_type text/plain; return 200 "ok\n"; }`.
- It uses `${VAR}` only for variables listed in the portal's `05-require-env.sh`.
  An unset variable stops the container with a non-zero exit before nginx
  starts.
- It is rendered at start to `/tmp/nginx/default.conf`
  (`NGINX_ENVSUBST_OUTPUT_DIR=/tmp/nginx`). The image's `nginx.conf` includes
  `/tmp/nginx/*.conf` and keeps the pid and temp paths in `/tmp`.

## Preconditions the program must meet (not delivered here)

- The Node server binds `HOST:PORT` from the environment.
- The .NET services honour `ASPNETCORE_HTTP_PORTS`. They do not hard-code a
  loopback listener (see plan _Open items_).
- `/healthz` exists in each service.
