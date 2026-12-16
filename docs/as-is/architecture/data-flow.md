# Account and tenant flows

```mermaid
sequenceDiagram
  participant B as Admin browser
  participant G as Gateway
  participant A as Auth
  participant S as Session store
  participant F as Flag/config host
  B->>G: Read public keys and submit protected login
  G->>A: Login
  alt Credentials and proof accepted
    A-->>G: Auth result and membership context
    G->>S: Persist session
    G->>A: MintMembershipToken and ListMyMemberships
    G->>G: Check active session and validate logo references
    alt Membership read fails
      G->>S: Attempt removal
      G->>A: Attempt upstream cleanup if removal permits
      G-->>B: Error without successful session establishment
    else Membership read succeeds
      G-->>B: Cookie and account response
    B->>G: Request tenant configuration
    G->>A: Request scoped authority
    G->>F: GetConfig
    F-->>G: Tenant projection inputs
    G-->>B: Projection or cache response
    end
  else Denied or unavailable
    G-->>B: Mapped error
  end
```

Session creation precedes the summary read. Cleanup is compensating work (apps/api-gateway/src/auth/memberships.ts:58–end). The diagram condenses successful dependencies and omits cache hits and intermediate checks. The config branch requires the development client. See apps/api-gateway/src/auth/routes.ts, tenant-config/route.ts and clients/tenant-config.ts, and apps/feature-flag-service/src/TenantConfigRead.cs. A published logo has its own asset path. User membership and tenant registration are different records.

```mermaid
stateDiagram-v2
  [*] --> Anonymous
  Anonymous --> Active: login and persistence succeed
  Active --> Rotating: claim refresh ownership
  Rotating --> Active: replace record
  Active --> Anonymous: logout or expiry
  Rotating --> Unresolved: owner or deadline changes
  Unresolved --> Active: valid current record recovered
  Unresolved --> Anonymous: session invalidated
```

These are analytical states. The gateway tracks rotation in a session record, while Auth manages refresh material separately. A missing response alone cannot identify the committed state. See apps/api-gateway/src/auth/session-store.ts:21, sessions.ts:319–410 and apps/auth-service/src/auth-service/RefreshRecoveryWorker.cs. Portal generation and tenant sequence checks guard late UI responses independently.
