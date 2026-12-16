# Contract: package export `@atlas/api-gateway/tenant-config`

The api-gateway owns this export (G-6, R-265-11). Other projects MUST import the
projection and the appearance validator from here and nowhere else.

## package.json

```json
{
  "exports": {
    "./tenant-config": {
      "types": "./dist/tenant-config/index.d.ts",
      "default": "./dist/tenant-config/index.js"
    }
  }
}
```

## Surface

| Export                                                  | Kind            | Description                                                                                                                                                                           |
| ------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `projectTenantConfig(reply, expectedTenantId)`          | function (pure) | Returns `{ ok: true, config, body, etag }` or `{ ok: false, reason }`. `reason` is one of `schema_version`, `tenant_mismatch`, `label_too_long`, `invalid_appearance`, `over_budget`. |
| `validateAppearance`                                    | function        | Re-export of the validator from `@atlas/pure-utils/branding`.                                                                                                                         |
| `TenantConfig`, `TenantConfigReply`, `ProjectionResult` | types           | See [data-model.md](../data-model.md).                                                                                                                                                |
| `TENANT_CONFIG_GZIP_BUDGET_BYTES`                       | const `4096`    |                                                                                                                                                                                       |

## Rules

- The entry point imports nothing from Fastify, gRPC, Redis or the Node HTTP
  stack. The only Node built-ins it uses are `zlib` and `crypto`.
- Both JavaScript and type declarations are published.
- Breaking changes to this surface follow semver on the gateway package.
