# Contract: development server and serving (R-160-10)

Owner: `@atlas/admin-portal` (`vite.config.ts`, `README.md`).

| Setting                | Value                                              | Rule                                                                                                                    |
| ---------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `server.proxy["/api"]` | `"http://127.0.0.1:3000"` (string form)            | No `rewrite`: `/api/auth/session` reaches the gateway as `/api/auth/session`                                            |
| `changeOrigin`         | not set                                            | The browser's `Origin` (`http://localhost:5173`) reaches the gateway, which checks it against its development allowlist |
| `envDir`               | `import.meta.dirname` (the app directory) (GAP-10) | The repository root `.env` is never read. Only `VITE_*` variables in the app directory are exposed                      |
| `test.environment`     | `jsdom`                                            |                                                                                                                         |

## Outside loopback development

- Portal and gateway are served from **one HTTPS origin**; `/api` is a path on it.
- `dpop()` refuses to sign a non-HTTPS, non-loopback URL, so a mis-served portal
  fails closed instead of sending unprotected calls.
- Deployment is not part of this feature (G-5).

## Verified by

`src/tests/vite-config.test.ts` (new, GAP-10): proxy target, no `rewrite`, and
`envDir` equals the app directory and differs from the repository root.
