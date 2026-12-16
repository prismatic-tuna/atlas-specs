# Independent API contract review

Snapshot `a5450f3765ec9b7ad77e46a852a12a47a42aa769`. Static review of [HTTP definitions](../contracts/openapi.yaml), [contract notes](../contracts/api.md), source registrations, protobuf signatures and domain requirement IDs. No service requests, live ingress checks or executable contract tests were performed.

## Results

- Reconstructed 12 explicit Fastify method/path pairs across 10 paths. All 12 appear in the parsed OpenAPI paths with a resolving x-requirement. All local schema references resolved. GraphQL counts as three transport methods and one application query. Implicit framework methods are excluded.
- Found 18 unary RPC declarations. Matched 13 Auth, two feature and two tenant methods to registered classes, overrides and contract rows. All 17 associated IDs resolve in the domain specs. Three links are contextual only. The placeholder Ping signature has no identified application host.
- The Auth host also registers health middleware. The contract notes distinguish it from gateway health. It is outside the gateway OpenAPI scope. No separate acceptance criterion was found for the Auth middleware.
- These counts measure registration and link coverage. They do not measure exhaustive error coverage, deployed availability or approval. YAML parsing and reference resolution do not constitute formal OpenAPI conformance testing.

## HTTP reconciliation

Evidence paths are relative to `apps/api-gateway/src/` except where noted. Groups share a requirement when several operations support one behavior.

|Operation|Requirement|Source and observation|
|---|---|---|
|GET /healthz, GET/POST/OPTIONS /graphql|REQ-WIRE-003|server.ts:48–69. Local health constant and Yoga pass-through. OPTIONS is transport support only.|
|GET /api/crypto/keys|REQ-WIRE-002|server.ts:33–46 and crypto/keyring.ts:14–31. Public encryption key metadata or 503.|
|POST /api/auth/login|REQ-AUTH-002|auth/routes.ts:184–246. Envelope and proof precede login. Session creation returns user, summaries and selected tenant.|
|POST /api/auth/logout, GET /api/auth/session|REQ-AUTH-003|auth/routes.ts:325–387. Missing cookie can yield 204 or unauthenticated JSON respectively. Candidate sessions must pass binding checks.|
|GET /api/me|REQ-ACCESS-001|auth/routes.ts:254–317. Membership, account and permission reads feed the response.|
|GET /api/flags|REQ-FLAGS-001|flags/route.ts:22–65,247 onward. Distinguishes authorization failure, unavailable evaluation and validated feature output.|
|GET /api/tenant/config|REQ-TENANT-002|tenant-config/route.ts:21–65. Active session check precedes conditional 304.|
|GET /api/tenant/assets/{assetId}|REQ-TENANT-004|tenant-config/assets.ts:18–52. Public binary response with extension and size checks or JSON failure.|
|Auth host /healthz|Unassigned|apps/auth-service/src/auth-service/Program.cs:17,121. MapHealthChecks does not declare a GET-only route here. Do not transfer gateway response assertions to this host.|

Shared conditions are material. Gateway main.ts constructs development clients conditionally. server.ts:20–31 places the public asset route outside the auth plugin. auth/routes.ts:404–453 applies the auth hooks and registers tenant and flags handlers conditionally. REQ-WIRE-001 concerns browser proof preparation. Server-side proof checks and cookie parsing are complementary evidence. The OpenAPI security alternatives alone cannot express the conditional binding behavior.

## Unary RPC reconciliation

The source descriptors are `proto/atlas/auth/v1/auth.proto`, `proto/atlas/featureflag/v1/featureflag.proto` and `proto/placeholder/v1/ping.proto`. Auth mapping is in `apps/auth-service/src/auth-service/Program.cs:122`. Auth line references below use AuthServiceImpl.cs in that directory. Feature mappings are in `apps/feature-flag-service/src/Program.cs:45–46`.

|Methods|Requirement|Independent finding|
|---|---|---|
|Register|REQ-AUTH-001|Auth 24–56. Creates user only. Duplicate account has its own status.|
|Login|REQ-AUTH-002|Auth 58–112. Issues refresh material to the gateway. The HTTP response omits it.|
|Refresh|REQ-AUTH-004|Auth 114–131. Returns a new credential and expiry.|
|ExchangeToken, MintMembershipToken, GetMe, GetPermissions, ListMyMemberships|REQ-ACCESS-001|Auth 133–207,219–274. Distinct membership mode. MintMembershipToken returns ExchangeTokenResponse despite the separately declared message.|
|ExchangeFlagsToken|REQ-FLAGS-001|Auth 136–173. Feature audience and read-only exchange with explicit contention handling.|
|Logout|REQ-AUTH-003|Auth 209–217. Revocation returns an empty success message.|
|GetJwks|REQ-WIRE-002, contextual|Auth 276–277. Publishes signing verification keys. The requirement addresses gateway encryption key discovery. Separate acceptance coverage remains open.|
|ListDevices, RevokeDevice|REQ-AUTH-002, contextual|Auth 279–304. Current account and membership protect device reads and revocation. Successful login criteria do not test either operation.|
|Evaluate, GetRevision|REQ-FLAGS-001|FlagEvaluation.cs:13–76. Both check selectors, membership, roles, admission and version. A business failure may arrive in a successful transport response.|
|GetConfig|REQ-TENANT-002|TenantConfigRead.cs:15–73. Validates membership, version and logo consistency. HTTP caching belongs to the gateway.|
|GetPublishedLogo|REQ-TENANT-004|TenantConfigRead.cs:75–86. Public lookup distinguishes missing or unreferenced content from inconsistent content.|
|Ping|Unassigned|Empty request and response in placeholder.v1.PingService. Client presence is insufficient evidence of hosting.|

## Review disposition

No missing explicit gateway operation or hosted application RPC was found. Retain the three contextual mappings as related evidence. Before declaring complete acceptance coverage, decide whether signing-key publication, device listing and revocation, and Auth health deserve separate requirements. Keep Ping outside implemented behavior until a host is identified. Runtime validation of authentication failures, GraphQL negotiation, default middleware responses and effective ingress remains outstanding.

## Follow-up after first review

The three contextual RPC links above were superseded in the [revised contract](../contracts/api.md). ListDevices, RevokeDevice, GetJwks and Auth host health now have dedicated criteria REQ-AUTH-005 through REQ-AUTH-008 respectively. The original observations describe the first draft. See [independent review](independent-review.md) for the second pass.
