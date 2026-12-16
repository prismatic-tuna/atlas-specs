# Architecture and tech stack

[Atlas](README.md) / Architecture

Atlas has one browser-facing API. The gateway holds the session and calls two private services. **Auth** establishes identity and membership. The **tenant reader** answers questions about appearance and features. A separate operator tool changes stored settings.

## Following a request

```text
Browser
  │ HTTPS on one origin
  ├── Portal files
  └── API gateway ───────────────────── Redis (sessions and replay records)
        │
        ├── Auth ────────────────────── MongoDB (accounts and membership)
        └── Tenant reader ───────────── MongoDB (platform and tenant reads)
              └── Auth (public signing key lookup)

Operator tool ───────────────────────── MongoDB (versioned edits and audit)
Lifecycle coordinator ───────────────── MongoDB (tenant creation and migration)
```

The database labels describe ownership. Platform collections can share one database. Each tenant has a separate database. Only the gateway and static content are exposed to browsers. Private service calls use gRPC with [mutual TLS](operations.md#service-identities). The tenant reader fetches public signing keys from Auth. The operator tool has its own credentials and no public write route.

1. **Sign in.** The browser proves it holds a device key and sends encrypted credentials. Auth verifies them. The gateway stores the refresh credential and returns an opaque session cookie with the current membership list.
2. **Open a tenant.** The browser nominates a tenant. The gateway checks live membership before requesting a token scoped to that tenant. Auth returns identity, roles and permissions. Only a verified account can own a displayed tenant.
3. **Personalize the page.** The gateway requests a separate token for the reader. The reader checks the signed claims against current membership and verifies the tenant is active before opening its database. Only public feature values and validated presentation fields reach the browser.
4. **Edit settings.** A verified operator writes a versioned change and its audit evidence in one transaction. Readers can pick it up without an application deployment.
5. **Sign out.** The gateway removes access locally and retains the work needed to revoke the credential at Auth. Other tabs clear their account views.

## Technology choices

| Layer | Baseline | Why it is here |
| --- | --- | --- |
| Admin portal | Vue 3.5, Vue Router 5, Pinia 3, Vite, strict TypeScript 7 | Route changes and in-memory account state have one owner. |
| Design system | `atlas-vue`, CSS custom properties, optional Tailwind bridge, Storybook | Shared accessible components can adopt a tenant theme without recompiling. |
| Request client | `@atlas/pure-utils`, Fetch, Web Crypto, IndexedDB | A non-extractable browser key signs requests. The gateway reuses the branding validator. |
| Gateway | Node.js 24, Fastify 5, TypeScript ESM, REST, OpenAPI 3.1 | One same-origin API owns cookies, request verification and upstream calls. GraphQL Yoga exposes health only. |
| Private services | C# on .NET 10, ASP.NET Core, gRPC over HTTP/2, Protocol Buffers v1 | Auth and the reader share typed interfaces while retaining separate permissions. |
| Durable records | MongoDB replica set through `Atlas.Data` | Transactions keep settings, asset references and audit records consistent. |
| Sessions | Redis over TLS for persistent deployments, in-memory store for isolated development | Multiple gateway instances must agree on session versions, replay checks and logout. |
| Trust | X.509 workload certificates, private certificate authority, TLS, signed JWTs | Certificates identify services. Tokens identify the user and the purpose of a call. |
| Builds and tests | npm, Nx, ESLint, Prettier, Vitest, browser tests, .NET SDK, Buf | Locked builds, package checks and shared contract tests can run locally or in continuous integration. |

## Two ways to run Atlas

**Account only.** Run the portal, gateway and Auth with test identities and memberships. In-memory providers are sufficient for a disposable development run. Verify sign-in, membership lookup, account access and logout. Report the omitted reader capabilities explicitly.

**Integrated.** Add the reader, a tenant with a recognized plan, a feature snapshot and valid appearance settings. Verify both private reads for the same synthetic tenant. Test persistence with Redis and a transactional MongoDB replica set. The operator and lifecycle tools run separately and need no browser traffic.

Both profiles fit on a development machine. Processes and containers are interchangeable if they meet the same security and recovery requirements. Development may use a Vite proxy from `/api` to port 3000 without changing paths. Keep secrets out of the frontend environment. Use HTTPS for protected browser tests. Only isolated, literal loopback service calls in development may use cleartext HTTP/2.

## Ownership

- **Portal** decides which view is current. An ID saved by a tab is a preference. It confers no access.
- **Gateway** owns cookies, device binding, replay state, token caches and pending logout work. Strip client-supplied identity and role headers before building upstream calls.
- **Auth** owns accounts, credentials, membership, devices and signing keys. Membership and permission checks have different freshness rules.
- **Reader** owns evaluation and configuration projections. It has no settings or lifecycle write privileges.
- **Lifecycle coordinator** controls admission, schema versions and migrations. A previously authorized writer must stop when the registration changes.
- **Operator** can change only the authorized tenant and namespace. Publication is explicit because a public image can outlive its origin record in a browser cache.

See the [data model](contracts/data.md) for ownership during migration and the [implementation map](plan.md) for delivery order.
