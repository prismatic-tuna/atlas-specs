# DOM-ACCESS · Membership and tenant selection

Snapshot `a5450f3765ec9b7ad77e46a852a12a47a42aa769`. VERIFIED denotes static implementation evidence. Test references indicate relevant scenarios, without execution or a claim of full branch coverage.

The gateway returns registry-filtered summaries but touches the session with the legacy account membership list. Treat these representations separately. The portal commits route descriptors after async checks. A client selection alone grants no server permission.

## FEAT-ACCESS-001 · Resolve a member’s tenant access

```text
ID: REQ-ACCESS-001
Title: Resolve a member’s tenant access
Status: VERIFIED
Confidence: HIGH

Description:
  Check admitted membership before tenant exchange. Missing registry entries are skipped.

Business Purpose: Show identity and permissions only for an admitted tenant.
Actors: Authenticated member, gateway, AuthService
Preconditions: Bound session and membership-read capability.
Trigger: GET /api/me with tenant header.
Main Success Flow: Verify session, read fresh summaries with dedicated token, check target, obtain tenant access, read permissions and account, check identity, touch session and return user, summaries, tenant, roles and permissions.
Alternative Flows: Reuse permissions for a matching unexpired token until the earlier of its expiry and 60 seconds. Coalesce in-flight account reads per session.
Failure Flows: Missing or unlisted tenant returns 403. Excess memberships exhaust the RPC limit. Registry or malformed publication failures can make summaries unavailable. Mismatched account ID invalidates the read.
Postconditions: Caller receives tenant-specific roles and permissions with admitted membership summaries.
Business Rules: BR-ACCESS-001 applies as stated in Description.
Validation Rules: Limit raw membership list to 100 before filtering. Check optional published logo keys and user identity.
Permissions: Session-bound proof and membership required. Membership token and tenant access token have distinct purposes.
State Changes: Permissions may enter the tenant cache and the session is touched using account RPC memberships.
Side Effects: Consumes proof, reads tenant registration and logo data and refreshes session metadata.
Dependencies: Membership token mint, tenant access, membership registry, published logos, account and permission RPCs.

Acceptance Criteria:
  Given a bound session and tenant outside the fresh list
  When the member requests /api/me
  Then the gateway returns 403 without tenant exchange.

Evidence:
  - File: apps/api-gateway/src/auth/routes.ts
    Symbol: registerMe
    Lines: 248-317
  - File: apps/api-gateway/src/auth/memberships.ts
    Symbol: membershipSummaries
    Lines: 13-34
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: GetMe and GetPermissions
    Lines: 219-243
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: ListMyMemberships
    Lines: 244-273
  - File: apps/auth-service/src/auth-service/AuthServiceImpl.cs
    Symbol: MembershipLimit
    Lines: 22

Test: apps/api-gateway/src/tests/auth.test.ts:881 fresh membership rejection, 900 permission caching. Service admission in apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs:522

Related Requirements:
  - REQ-AUTH-002
  - REQ-ACCESS-002

Open Questions:
  - How should permission changes propagate within the cache window?
```

## FEAT-ACCESS-002 · Switch tenant context

```text
ID: REQ-ACCESS-002
Title: Switch tenant context
Status: VERIFIED
Confidence: HIGH

Description:
  Newer selection or session generation change disqualifies an older request.

Business Purpose: Keep the visible tenant aligned with the latest authorized selection.
Actors: Portal member and Vue tenant store
Preconditions: Session has target membership. Configuration-enabled operation also needs a session version.
Trigger: Call setTenant with a target ID.
Main Success Flow: Validate membership, advance sequence and epoch, read configuration when enabled, load tenant routes, recheck currentness and commit descriptor, selection and configuration.
Alternative Flows: Disabled configuration skips the read. Storage exceptions are ignored. Unknown tenant is ignored before switching.
Failure Flows: Current 401 clears session. Current-tenant 403 clears verification, descriptor and configuration. Other current failures record cause and target. Stale results cannot commit.
Postconditions: Last eligible switch publishes tenant state. Only the latest operation clears switching in finally.
Business Rules: BR-ACCESS-002 applies as stated in Description.
Validation Rules: Compare selection sequence, membership, generation and applicable version after asynchronous work. Router separately guards its latest sequence.
Permissions: Local membership check controls selection. Server authorization remains independent.
State Changes: Idle → switching → committed or failed. A superseded operation yields to the latest one.
Side Effects: Advances tenant epoch and attempts sessionStorage and localStorage preference writes.
Dependencies: Session store, tenant config reader, route loader and browser storage.

Acceptance Criteria:
  Given two eligible overlapping tenant switches
  When the older configuration completes after the newer selection commits
  Then the newer tenant and configuration remain selected.

Evidence:
  - File: apps/admin-portal/src/stores/tenant.ts
    Symbol: setTenant
    Lines: 81-173
  - File: apps/admin-portal/src/router/index.ts
    Symbol: switchTenantRoutes
    Lines: 41-55

Test: apps/admin-portal/src/tests/tenant-config-activation.test.ts:152 session replacement, 233 overlapping selection, 260 target failure

Related Requirements:
  - REQ-ACCESS-001
  - REQ-TENANT-002

Open Questions:
  - Is navigation expected from switchTenantRoutes? The helper accepts an unused _navigate argument and commits route data.
```

