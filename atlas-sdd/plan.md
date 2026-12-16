# Delivery plan and decision record

The [capability index](README.md) owns the target. This plan connects it to the work needed to prove it. R0 through R5 are delivery stages. They are distinct from numbered product requirements.

## Sprint forecast

**Proposed sequence for the existing application.** Start with [S1 planning](implementation.md#first-planning-meeting). Each row is a candidate sprint goal. Dates, duration, people and velocity are unknown. Estimate the items with the team before committing scope. Split a large item at a demonstrable outcome or extend a stage over multiple sprints.

| Sprint | Stage | Primary items | Parallel work | Sprint review |
| --- | --- | --- | --- | --- |
| [S1](implementation.md#s1--establish-the-baseline) | R0 | B01–B04 | — | Show the CI and contract gaps at one revision. |
| [S2](implementation.md#s2--make-contract-checks-reproducible) | R0 | B05–B08 | — | Reproduce the checks and decide whether R0 can close. |
| [S3](implementation.md#s3--sign-in-and-restore-an-account) | R1 | B09–B11 | B12 | Sign in and restore a session with the reader absent. |
| [S4](implementation.md#s4--serve-an-admitted-tenant) | R1 | B13–B15 | B16 | Demonstrate integrated readiness and an isolated outage. |
| [S5](implementation.md#s5--switch-tenants-safely) | R2 | B17–B19 | — | Switch tenants while older requests finish late. |
| [S6](implementation.md#s6--recover-logout-after-restart) | R3 | B20–B21 | B22 | Recover pending logout across a restart. |
| [S7](implementation.md#s7--reconcile-operator-changes) | R4 | B23–B24 | B25 | Reconcile an uncertain write exactly once. |
| [S8](implementation.md#s8--isolate-the-frontend-build) | R5 | B26 | — | Build the frontend independently and reverse the move. |
| [S9](implementation.md#s9--isolate-services-and-images) | R5 | B27–B28 | — | Demonstrate clean service builds and wire compatibility. |
| [S10](implementation.md#s10--prove-deployment-safety) | R5 | B29–B30 | — | Present the reviewed plan, outstanding live gates and rollback package. |

**What can move?** After R1, the portal, recovery and operator tracks can run concurrently if their decisions and staffing allow. Keep the UI sequence B12 → B16 → B22 → B25 in dependency order. B16 also feeds the portal. The first root move waits for all three tracks and B25.

**Definition of ready.** A lead accepts the item, identifies its baseline scenario or reviewed change, confirms dependencies and fixture access, and defines the failing test or evidence gap. Bring unresolved decisions to the named role below.

**Definition of done.** Link the item to its reviewed change or existing requirement, application commit and [evidence record](evidence.md). Demonstrate the expected outcome and a failure case, explain skips, and record rollback where relevant. Carry unfinished work forward with its dependency intact. A sprint review cannot waive a stage exit or authorize deployment.

## Boundaries

Read the system in three views. The first shows **who owns each decision**, the second shows **how workloads trust one another**, and the third shows **how a change reaches the private cluster**. These are design boundaries. The evidence below limits what we can claim about a running environment.

### 1. Product and data

```mermaid
flowchart TB
    Member["Member browser"] --> Portal["Admin portal"]
    Vue["Atlas Vue + portable utilities"] -.-> Portal
    Vue -.-> Stories["Storybook and UI tests"]
    Reviewer["Reader"] --> Docs["Docs portal · product history"]
    Portal -->|"Same-origin HTTPS · cookie + device proof"| Gateway["API gateway"]
    Portal -->|"Public logo by digest"| Gateway
    Gateway -->|"Session, replay markers and locks"| Sessions[("Memory or Redis")]
    Gateway -->|"Auth gRPC"| Auth["Auth service"]
    Gateway -->|"Scoped gRPC · integrated only"| Reader["Flag and config reader"]
    Reader -->|"GetJwks · requires separate grant"| Auth
    Auth -->|"Users, devices, refresh families, memberships"| Platform[("Platform database")]
    Reader -->|"Membership, plan, flags, published assets"| Platform
    Reader -->|"After admission"| Tenant[("Tenant database")]
    Operator["Verified operator"] --> Writer["Settings writer or media command"]
    Writer -->|"Fenced change and audit"| Tenant
    Writer -->|"Publication and reference counts"| Platform
    Lifecycle["Lifecycle owner"] -->|"Registry and activation plan"| Platform
    Lifecycle -->|"Provision, adopt and migrate"| Tenant
```

- **Account.** The browser retains its non-exportable device key. The gateway holds tokens and the user receives an opaque cookie. Auth checks the user and device. Live membership precedes tenant exchange. An empty membership list still permits logout.
- **Integrated.** The reader verifies the dedicated audience, current roles and tenant admission. A fresh revision is required for a flag cache hit. A matching config ETag never bypasses authorization. The portal discards superseded results. Only published logo bytes are public. The reader has no settings-write RPC.
- **Persistence.** Single-process Memory fixtures lose state on restart. Separate Auth and reader processes need shared platform data and a matching activation plan. Persistent sessions need atomic logout handoff and recoverable revocation work. Redis requires TLS off loopback. Mesh evidence for gRPC says nothing about Redis or Mongo transport, access grants or backups.
- **Presentation.** Public documentation and component stories make no claim of backend readiness. Do not infer public ingress for the admin portal or services from this application view.

### 2. Workload trust and certificate issuance

```mermaid
flowchart TB
    subgraph Mesh["Private GKE · atlas namespace · Istio CNI · STRICT and default deny"]
        subgraph GW["Gateway pod"]
          G["Gateway process"] -->|"Loopback h2c"| GE["Envoy · gateway identity"]
        end
        subgraph AU["Auth pod"]
          AE["Envoy · Auth identity"] -->|"Loopback h2c"| A["Auth process · user checks"]
        end
        GE -->|"mTLS · peer SPIFFE ID and exact gRPC method"| AE
    end
    subgraph Issuance["Certificate issuance · separate from application traffic"]
        CSR["istio-csr"] -->|"CertificateRequest"| CM["cert-manager"]
        CM --> Issuer["GoogleCASIssuer controller"]
        Issuer -->|"Workload Identity · pool requester"| CAS[("Google CAS · atlas-mesh pool and root")]
    end
    GE -. "Workload CSR" .-> CSR
    AE -. "Workload CSR" .-> CSR
    CSR -. "Signed chain via local SDS" .-> GE
    CSR -. "Signed chain via local SDS" .-> AE
    Trust["Approved public root bundle"] -.-> GE
    Trust -.-> AE
    Control["istiod · built-in CA disabled"] -. "Routing and policy" .-> GE
    Control -. "Routing and policy" .-> AE
```

A workload generates its key locally. Its certificate signing request goes through istio-csr and cert-manager to the Google Certificate Authority Service (CAS) issuer. The local workload process responsible for certificates delivers the signed chain and key to Envoy through the Secret Discovery Service (SDS). The CA private key stays in CAS. The public trust bundle must match the approved root set independently of issuance.

On the request path, both peers authenticate with short-lived certificates. Auth's proxy enforces caller identity and exact RPC path. Auth still verifies application credentials and tenant scope as applicable. For example, an allowed gateway can reach GetMe yet receive UNAUTHENTICATED for a missing JWT. A caller without the workload grant must fail at the proxy before Auth handles the request.

The diagram shows the **account pair**. The integrated target needs two additional, independently authorized edges. Neither is implied by the ten Auth methods.

| Caller → destination | Required scope | Release condition |
| --- | --- | --- |
| Gateway → Auth | Exact ten methods in [R-250-4](openspec/specs/cloud-platform/spec.md#rules-250) on the Auth workload port | Verify the identity, method and application outcome for every path. |
| Gateway → reader | FeatureFlagService Evaluate and GetRevision, TenantConfigService GetConfig and GetPublishedLogo | Review the reader workload identity, port and exact methods. Deny any other caller or method. No deployment of the reader is established by the account smoke run. |
| Reader → Auth | GetJwks only | Block integrated mesh promotion until this narrow grant is approved and negative tests deny account methods. |

The imported private pair uses synthetic Development data, one replica per service and no public ingress. The earlier [smoke report](evidence.md#evidence-still-needed) sampled certificate and RPC behavior. The [standing acceptance gates](openspec/specs/cloud-platform/spec.md#standing-acceptance) remain unproven. Production requires independent approval, including evidence that gateway and Auth support the selected loopback transport safely.

### 3. Delivery and control

```mermaid
flowchart TB
    PR["Pull request"] --> CI["Hosted CI · isolated fixtures"]
    CI --> Review["Review and main"]
    Review --> Plan["gke-plan · read-only plan and hash"]
    WIF["GitHub OIDC → Google Workload Identity Federation"] -.-> Plan
    WIF -.-> Deploy["gke-production · re-plan and compare"]
    Plan -->|"Manual owner approval"| Deploy
    Deploy --> TF["Single Terraform owner · GCS state"]
    TF --> Cluster["Private GKE, network, IAM and CAS"]
    Deploy --> Build["Cloud Build"]
    Build --> Registry["Artifact Registry · digest"]
    Registry --> Work["Workloads after mesh policy"]
    Cluster --> Work
    Work --> Checks["Verify identities, probes and RPCs"]
```

CI federation binds repository and environment to separate planner and deployer identities. Kubernetes service accounts identify workloads. The certificate issuer has a distinct pool grant. None of those identities confers tenant access. Terraform provisioning alone cannot confirm that sidecars are injected, policies apply, certificates renew or requests succeed.

**Hold points.** Resolve bootstrap authority before any live mutation. Do not let the old and new Terraform roots write the same state. Confirm digest, workload identity, injection, readiness and rollback independently. Approval of an infrastructure change never authorizes production traffic. See the [source review](review/README.md) for the evidence and outstanding decisions.

## Order of work

The imported review authorized work starting at R0. Later stages require their own evidence. The role in each row owns the exit decision. No stage here is marked complete.

| Stage | Depends on | Work and exit check | Stop or reverse |
| --- | --- | --- | --- |
| R0 · Delivery and contract owners | Review this draft | Confirm CI path filters and required checks. Reconcile the [27 examples](evidence.md), schemas, Ping consumers and independent utility packaging against one revision. Require hosted results and named exceptions. | Stop on a missing test, unexplained skip, incompatible schema or unknown consumer. Keep the prior contract. |
| R1 · Platform and gateway | R0 | Exercise account-only and integrated fixtures. Use the same Mongo platform, activation plan and admitted synthetic tenant across processes. Prove missing reader denies integrated readiness while liveness stays healthy. | Revert profile wiring and probes together. Report omitted services explicitly. |
| R2 · Portal and UI | R0, then R1 for integration | Resolve imports including aliases. Inject routing at composition. Test A → B → A, logout during selection, stale 401, role removal, keyboard operation and busy rejection. | Restore the prior coordinator as a unit. Clear presentation and reverify the account. |
| R3 · Gateway and identity | R1 and approved recovery limits | Persist bounded protected revocation work atomically with session deletion. Test a full queue, concurrent refresh, lost acknowledgements, worker restart and expired claims. Drain old replicas before changing lock semantics. | Fence new writers and drain accepted work with a compatible worker. Never revive removed sessions or drop pending work. |
| R4 · Tenant operations | R1 and approved actor and retention policy | Test expected-version conflicts, tenant suspension, media replacement and audit failure using pinned Node validation and .NET tooling. Reconcile ambiguous outcomes by ID. | Pause commands, confirm stored outcomes and issue a new versioned correction. Avoid blind replay or destructive schema downgrade. |
| R5 · Build and platform | R2–R4 | Move one build root at a time. Prove same-commit utility tarball consumption, generated imports, path filters, digest identity and Terraform state mapping. | Stop on unexpected resource replacement. Reverse the affected move and restore the prior approved digest and state mapping after review. |

For a new workspace, establish repository, hosted checks and dependency boundaries first. Build the shared contracts before consumers. Deliver an account slice before tenant-specific reads. Ship Auth with the dedicated flags exchange, then the revision-capable reader, then the gateway routes and portal. Roll back in reverse order. Component families can progress independently behind their public exports.

## Conflicts resolved in this draft

These choices require review before a conflicting implementation changes. They explain which interpretation the capability tests use.

| Issue | Draft decision and reason | Required proof |
| --- | --- | --- |
| Source of truth | The 25 capabilities replace competing numbered drafts, planning folders and separate current/target trees. Preserve the earlier behavior as scoped regression cases. | No second definition of a requirement ID. A deliberate break names affected consumers and a replacement test. |
| Browser proof | Follow the documented v1 canonical origin and path, with body hash only for a body. Preserve directly loadable published logo URLs as a narrow public exception to the older universal proof rule. | Security review before changing protection. Verify rejected replay and a fresh browser image load. Never reuse the exception for config. |
| Session versus flag failure | Account and current config authentication failure ends local access. A flag-only denial clears flags and allows one eligibility recheck because it uses a distinct audience. | Verify both responses under current and superseded generations. A display flag never grants permission. |
| Tenant cache | Permit only transient verified presentation and current flag state. Keep preference IDs separately. | A repeated tenant ID cannot accept an older epoch's response or validator. |
| Client error taxonomy | The portable request guide and strict GraphQL case require `graphql`, absent from the prior closed list. Use the guide’s `graphql`, `decode` and `config` discriminants in the draft. | B06 must verify public types, decoders, partial results and existing consumers before retiring any `parse` or `protocol` handling. |
| Gateway errors and deadlines | Preserve the historical wire shape as a fixture. Target structured errors require consumer migration. Use the two-second Auth deadline and separate evaluation and config budgets. | Block the switch until old and new clients pass agreed boundary tests. Verify deadline, saturation and ambiguous refresh independently. |
| Deployment scope | Group 215 is reconstructed from the surviving plan, contracts, analysis and six checks. Its source pointer had no destination. A private Development pair does not imply integrated or production availability. | Platform owner confirms scope, health protocols, explicit cluster context and the cutover before rollout. |
| Mesh and reader | The gateway-only Auth policy cannot serve a reader that requests signing keys. Keep integrated promotion blocked pending a narrowly scoped reader path. | Confirm precise workload and allowed method. Deny all other caller and method combinations. Preserve production startup guards until verified. |

## Open release decisions

- **Product and identity** must decide who may register outside Development and how quickly revoked permissions must disappear. Test the present 60-second permission cache separately from membership lookups and token expiry.
- **Gateway and security** must agree revocation capacity, maximum pending age, encryption and key custody, and owner response to saturation. The observed volatile retry map of 128 entries is insufficient evidence for a durable capacity target.
- **Tenant operations** must approve the writer deployment, actor verification, receipt access, retention, and recovery procedure. Record each operation ID before dispatch. The CLI and settings writer have separate validation duties.
- **Delivery** must confirm branch protection and exception owners on the intended revision. A green workflow on an older branch cannot settle this question.
- **Platform** must approve load, alert, recovery and restore bounds, standing resource inventory and cost. Record readiness failures, oldest pending revocation, stale selections, version conflicts and unconfirmed audits. Use bounded labels and opaque correlation IDs. Keep identifiers, secrets, proofs and bodies out of telemetry.

Production activation requires separate owner authorization. The standing GKE procedure supersedes the disposable staging trial and the Cloud Run instructions. Before promotion verify issuer trust and identities, strict denial, allowed RPCs, renewal and adoption on both ends, connection turnover, outage behavior, root transition and rollback, fixture cleanup and residual cost. A smoke run cannot close these gates.
