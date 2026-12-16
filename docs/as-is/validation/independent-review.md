# Independent source review

Reviewed a5450f3765ec9b7ad77e46a852a12a47a42aa769 in a separate agent context. This pass traces the principal implementation decision and acceptance example for each VERIFIED ID across seven domain specs. Source names below refer to the evidence blocks in those specs. A match means a supporting code path exists, subject to successful dependencies unless failure is the scenario. No application, tests, hosted services or browser ran. This does not certify every alternate flow, timing claim, error schema or test mapping.

| Requirement | Static finding |
|---|---|
| REQ-ACCESS-001 | registerMe returns 403 on a negative summaries lookup before obtaining tenant access. ListMyMemberships limits raw rows before registry resolution. |
| REQ-ACCESS-002 | setTenant checks allowed after asynchronous work. switchTenantRoutes also compares the latest sequence before committing. This supports the stale completion scenario. |
| REQ-AUTH-001 | Register validates inputs, hashes the password, inserts an account and returns User. The handler makes no membership grant. |
| REQ-AUTH-002 | Login issues refresh material to the gateway. registerLogin and establishSession keep it in session handling and return selected account fields with a cookie. |
| REQ-AUTH-003 | registerLogout runs CSRF and binding, rejects bodies, clears the cookie and awaits removal before 204. Loss of access assumes successful session deletion. Remote revocation timing remains unmeasured. |
| REQ-AUTH-004 | RotateAsync checks the claimed hash, device and expiry and replaces family state while retaining session expiry. The example requires the current active credential. |
| REQ-AUTH-005 | ListAsync filters by caller ID without excluding revoked registrations. ListDevices maps the flag to revoked. AuthRpcTests.cs lines 902–917 check active and revoked summaries and reject missing credentials. |
| REQ-AUTH-006 | RevokeAsync sets Revoked by version on the caller’s composite key. AuthServiceImpl.cs lines 114–124 check device activity during refresh. AuthRpcTests.cs lines 913–922 cover denial for another device, revoked status and failed refresh after a rejected exchange. |
| REQ-AUTH-007 | SigningKeys.Jwks projects public parameters only. AuthRpcTests.cs lines 739–745 compare the single fixture key ID to the JWT and assert a null private exponent. Rotation overlap remains untested by this example. |
| REQ-AUTH-008 | Program.cs registers health checks and maps /healthz on the auth host. SmokeTests.cs lines 15–20 assert HTTP 200 for GET there. The assertion does not establish dependency readiness. |
| REQ-DOCS-001 | The Vue catch-all redirects /missing to /docs. Direct navigation also depends on the host serving the router. |
| REQ-FLAGS-001 | FlagEngine chooses defaults.Get on the kill branch before override selection. This describes evaluation with valid inputs and defaults. Gateway reuse is separately revision-gated. |
| REQ-FLAGS-002 | SettingsWriter checks authorization and returns Conflict on a stale version before replacement. Storage contention can also produce Conflict. |
| REQ-TENANT-001 | QueueMigrationAsync checks the row version after a successful read and returns ConcurrencyConflict before calling registry queueing. |
| REQ-TENANT-002 | registerTenantConfigRoute sets ETag before matching a weak tag and returning 304. The serialized bytes must be unchanged. |
| REQ-TENANT-003 | The seed replacement in ops/Program.cs line 119 copies prior.Logo into the new appearance under the expected version. |
| REQ-TENANT-004 | GetPublishedLogo treats zero references as NotFound. The origin route defaults to no-store and maps that status to 404. Previously cached assets are outside this assertion. |
| REQ-UI-001 | builder/condition.ts lines 8–13 classify the empty string as empty. checkFieldRules selects builder.required for required values. |
| REQ-UI-002 | decide evaluates again after readiness. Remaining waiting gates select forbidden. |
| REQ-UI-003 | WithIcon supplies the icon slot and checks data-icon, aria-hidden and size lg. These are story assertions. Browser rendering remains unobserved. |
| REQ-UI-004 | useBusyScope records rejection and requires no rejection before announcing completion for the cycle. |
| REQ-UI-005 | Qualified match. In useLocale.ts lines 29–56 missing child messages inherit the parent if the child resolver does not override it. An explicit empty string remains empty. The revised criterion specifies an absent message and no child resolver. |
| REQ-UI-006 | sanitizeBranding separates rejected keys from accepted tokens. Both presentation and gateway appearance handling call the helper. |
| REQ-WIRE-001 | The DPoP middleware sets the proof. Gateway key fetch is inside envelope creation, which bodyless REST skips. See also request/rest.ts line 53. |
| REQ-WIRE-002 | buildServer sends the keyring keys with the returned maxAge and must-revalidate on success. |
| REQ-WIRE-003 | buildServer registers healthz and the Yoga health resolver outside the auth conditional. Both produce ok. HTTP success depends on the Fastify and Yoga adapters. |
| REQ-WIRE-004 | The GraphQL engine throws a graphql error for nonempty validated errors when partial mode is off, even with data. |

## Contract and authorization cross-checks

- Login sequence checked against apps/api-gateway/src/auth/memberships.ts lines 13–34 and 67–96. The gateway persists the session before fetching fresh summaries and checking session activity. Only then does it return account data and a cookie. On lookup failure it attempts to remove the new session.

- Matched 12 explicit gateway method/path pairs to OpenAPI across ten paths, counting GET, POST and OPTIONS for GraphQL separately. Checked server.ts, auth/routes.ts, flags/route.ts and tenant-config routes. Framework-generated methods and environment availability are outside that denominator.
- Matched 13 auth and four feature/config RPC names under proto/atlas to the API tables and service implementations. The separate placeholder Ping declaration has no confirmed mounted service. Descriptor presence alone cannot establish deployment.
- Matched all 15 production Entity attributes in apps and packages/dotnet to entity-inventory.csv by declaration and scope. Twelve are platform scoped. The probe, settings and audit records are tenant scoped. The audit declaration is insert-only. Both publication records and settings specify versioned deletion. Physical indexes and production contents remain unchecked.
- No named administrator hierarchy follows from the reviewed guards. Registration and login have no prior tenant role requirement. Bound users need current membership for tenant access. FlagEvaluation.cs line 47 and TenantConfigRead.cs line 31 compare a single assignment's role set against the token. SettingsWriter.cs lines 39–57 additionally checks settings.flags.write or settings.appearance.write by namespace. The operator CLI has no equivalent interactive role guard. Public asset reads, docs and local component behavior convey no tenant grant.

The BMAD verification-gap guidance distinguishes executable assertions from observed outcomes. This documentation change introduces no executable behavior. No claim of absent regression tests is made. The locale distinction above resolves an ambiguity found during source tracing. Entry-point, integration and test inventories require separate reconciliation.
