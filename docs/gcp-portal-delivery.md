# Portal delivery: review design and operator runbook

> **Deploy target changed (2026-12-08):** Atlas now runs on GKE. The Cloud Run
> deploy template was removed; portals deploy by digest with
> [`infra/gke/deploy.sh`](../infra/gke/README.md) and build with
> `infra/gke/cloudbuild-build.yaml`. The trust-boundary and admin-exposure
> requirements below still apply; the Cloud Run release steps are historical.

Status: **ready for design review, not ready to deploy**. No resources, IAM,
triggers, APIs, public access or billing changes are created by this proposal.
This corrects the attached Hybrid Capy/GCP specification in ATLAS-256.

## Architecture and evidence

Capy authors and reviews code. Existing GitHub CI remains authoritative;
optionally an isolated Cloud Build verifies PRs. A separately authorized,
protected-main build publishes an image. A distinct deploy identity accepts
only an operator-verified image digest and creates a Cloud Run revision with
no traffic. An operator verifies it and promotes traffic. Runtime identities
are separate and have no build or deploy privileges. No trigger is enabled
by these templates.

At repository commit `7b4b233`, npm workspaces cover `apps/*` and
`packages/*/*`; npm lockfile v3 locks Nx 24.1.0, Node 24 is used by existing
CI, and both portal projects infer `build`, `test`, and `typecheck` from
package scripts. Vite outputs `apps/<portal>/dist`, not `dist/apps/<portal>`.
Admin imports `packages/libs/atlas-vue` and `packages/utils/pure-utils` and
uses `/api`; the docs router uses `/docs` and redirects unknown client routes
there. Nx build has `^build` dependencies and includes workspace proto and
buf files in shared inputs. Root configuration, lockfile, scripts, package
changes and transitive dependencies can affect builds; portal-only path
filters are unsafe. Build both on protected main until a full dependency-aware
filter and regression tests are approved.

`.github/workflows/ci.yml` runs quality on PR and main; its data-contracts
job is explicitly paused. This proposal neither replaces CI nor restores
that coverage. Optional PR verification is not equivalent to the complete
existing quality job and must not be reported as data-contract coverage.

Read-only evidence on 2026-12-06 using the configured cloud identity:
Compute API returned `atlas-sandbox` RUNNING, `e2-medium`, zone
`asia-southeast1-b`. Cloud Resource Manager, Artifact Registry and Cloud Run
API requests returned 403 indicating disabled/not previously used APIs; this
does not prove resource absence. Billing, existing triggers, IAM, service URLs,
registry cleanup and actual ownership were not verified. No API was enabled.

## Trust boundaries

- Never attach a deployment-capable account, secrets, private network access,
  or registry write privileges to untrusted PR code. Prefer existing GitHub CI;
  any optional Cloud Build PR trigger requires an isolated minimal identity,
  safe logs/source access, no secrets and reviewed fork/comment-control policy.
  PR code and npm lifecycle scripts are arbitrary code; logs and network
  egress must not expose sensitive information. No trigger exists by default.
- A protected-main build identity may write only the intended Artifact
  Registry repository and write its logs. A separate deploy identity may
  deploy only approved services and read those images; grant
  `iam.serviceAccounts.actAs` only on the specific runtime identity. Control
  who can invoke or modify builds and impersonate the build/deploy identities.
  Avoid project-wide admin roles and legacy default service accounts. Exact
  custom permissions and resource-level support require operator validation.
- Each runtime service account starts without application privileges. Cloud
  Run service agent image access and cross-project permissions must be
  verified separately. No credentials in source, images, substitutions or PRs.
- Admin must remain private until an approved authentication/authorization
  architecture protects both static content and gateway. Cloud Run IAM alone
  is not a browser session solution. Admin requests `/api` on the same origin:
  the static server deliberately returns 404 for it. Provision an approved
  same-origin gateway/routing layer, session cookies, CSRF, CORS/origin and
  trusted-proxy configuration and test login/logout, tenant authorization and
  all deep links before any admin exposure. No API proxy is shipped here.

## Release and rollback

1. Confirm project, billing, ownership, chosen region, permitted audiences,
   budgets, API activation, repository, identity bindings, source protection,
   review gates, and operator approvals. Resolve the admin gateway prerequisite.
   Provision separately under a reviewed infrastructure change; do not infer
   that this PR authorizes any such change.
2. Validate both portal images and security scans in the target environment.
   `infra/gke/cloudbuild-build.yaml` is a template for a protected main
   source at an immutable commit; invoke once for each `_APP`. It tags by
   commit, but tags can move: record the resulting registry **digest** and
   build provenance, independently verify commit and image, and retain it.
   Pin and maintain base/builder image digests before production release.
3. Use a separately controlled deploy build with `_IMAGE` set to the verified
   full `...@sha256:...`, `_SERVICE`, `_REGION`, and `_RUNTIME_SA`. Restrict
   callers and enforce the approved repository/digest and source provenance
   outside this example: its regex checks syntax only. `--no-traffic` is not an
   access-control mechanism. Review initial-service behavior, ingress,
   invocation IAM, traffic and revision settings before running it.
   Record the exact revision created by the approved deploy, and bind its
   revision name, digest, runtime identity and effective configuration to
   the release approval. Before release closeout or service handoff, the release
   owner or backup must account for every submitted deploy, including rollback
   replacements, and reconcile each operation to a terminal outcome; identify
   any revision created even if its response was lost. Reconcile a partially
   successful deploy before retry.
4. Discover the service URL from `gcloud run services describe ... --format='value(status.url)'`;
   never construct it from project number. This URL can still serve the old
   revision. Enforce a durable, fenced release lease for all deploy (including
   rollback replacement), tag, gateway and traffic mutations: each admission
   must atomically verify and record the current lease owner and release state
   at the controlling system. Abandonment revokes
   promotion authority and prevents stale operators from submitting later
   changes. This controller is not implemented here; without it or an
   independently verified equivalent, do not stage. Before assigning a unique candidate tag, persist its name, cleanup
   owner, backup owner, lease and expiry; the backup checks for expiry and
   obtains release-owner confirmation before cleanup so an active test is not
   interrupted. Before tagging, designate an escalation decision-maker and
   response deadline; if the release owner is unreachable after expiry, that
   decision-maker authorizes cleanup or a documented lease extension. If both
   are unreachable by that deadline, the preauthorized backup retires the tag
   and verifies removal; it must not extend the lease. Assign the tag without changing traffic,
   discover its tag URL from the service's traffic status, and verify that
   the tagged revision is the recorded candidate and uses its approved digest,
   runtime identity and configuration. Promote only that revision. Keep invocation and ingress
   restrictions in force. The backup verifies tag removal and escalation if
   the primary fails to acknowledge cleanup. Before closing cleanup, reconcile
   any interrupted tag assignment or removal until its operation has completed,
   failed or been cancelled, then check tag absence again; a single absence
   check while an operation is pending is insufficient. Directly smoke test that private
   tagged revision:
   `/healthz`, `/docs`, refresh/deep links, hashed asset, missing asset and
   `/api` failure. Before submitting an admin gateway change, persist the route
   identity and cleanup owner and backup. For admin, separately use an approved candidate-specific
   same-origin gateway route verified to target this tagged revision to test
   login, session and API flows; the static URL cannot perform those tests.
   Serialise deployments per service. Before changing traffic, record and
   preserve the approved project, region, service, current revisions, their approved full revision configuration
   (including memory, CPU, environment references and runtime identities) and
   complete traffic percentages as an immutable release record. A resumed
   release reuses that original record rather than recapturing traffic after
   a possibly successful promotion. Before promotion, implement and verify an
   approved mechanism that retains both old and new revisions' hashed assets at
   their original URLs throughout promotion and rollback overlap, or client
   recovery from failed lazy chunk loads. Neither mechanism is implemented here: until verified, do not
   promote. A manual reload can recover by fetching the no-store index, but
   does not preserve an in-progress navigation. Promote only after approval
   and successful candidate checks.
   Remove the candidate tag after promotion, rejection, abandonment, or rollback, and verify
   its URL is no longer reachable; access restrictions apply until removal.
   Record any candidate-specific gateway route and its owner and backup.
   Before closing the release, require the gateway owner or backup to reconcile
   outstanding route changes to a terminal state, acknowledge retirement and
   verify the route no longer forwards to the candidate.
5. Before retrying, rolling back or closing an abandoned release, reconcile any outstanding traffic update to
   a terminal state and inspect its actual outcome; retain the original release
   record. Before closing abandonment, verify the final serving split matches
   the approved outcome and no pending update can change it. After preparing and verifying any required replacement revision as described
   below, roll back with `gcloud run services update-traffic SERVICE --project PROJECT --region REGION
--to-revisions REVISION_A=80,REVISION_B=20`, substituting every revision
   and percentage from the recorded previous split. Use a single revision at
   100% only when that was the previous allocation. Use the recorded project,
   region and service for restoration and verification. Confirm the restored split,
   health and sessions; restore a retained digest if the revision is
   unavailable; restore and verify its recorded approved revision configuration
   and runtime identity before routing traffic. Record each replacement revision
   name and substitute it for the unavailable revision in the recorded traffic
   split, preserving its percentage, before running the traffic command.
   Test an already-open session
   from the displaced revision across rollback, including its lazy routes.
   Keep rollback images
   and revisions protected from cleanup. For the first release there is no
   prior revision: establish, approve and verify an emergency withdrawal
   procedure and its approved non-serving outcome before promotion instead.

The container listens on Cloud Run's `PORT` via the official nginx template
entrypoint, serves docs hashed assets with private immutable cache headers and
admin assets with `no-store`, and does not rewrite missing assets, file-like
URLs, or `/api` to HTML. SPA routes fall back to index; client-side routing
still decides whether a route exists. This does not implement per-route HTTP
404s or protect static files.

## Local verification and remaining gaps

On 2026-12-06, both images built locally with the locked dependencies and
their Nx build targets. Each passed `nginx -t` at a non-default `PORT`;
`/healthz`, portal deep links and an emitted JavaScript asset returned 200,
while a missing asset, a missing file and `/api/test` returned 404. YAML
parsed and formatting passed. These checks do not exercise browser routing,
real gateway authentication, Cloud Build's substitution validation, IAM,
registry pushes, Cloud Run deployment or traffic promotion. The separate
host Nx run was cancelled after hanging; the image builds did complete.
Full lint, typecheck and test suites were not run for this infrastructure-only
change. The templates and operator access controls require an environment
review and integration test before use.

On 2026-12-06, Atlas approved a bounded sandbox window after a read-only
occupancy check. On `atlas-sandbox`, both portal images built from commit
`bf515a61b7e7a396af95544f4139a987e967b0d6` and passed nginx syntax,
localhost health/deep-link/JS asset and negative asset/file/API checks.
Admin assets returned `no-store` and docs assets returned private immutable
caching. The VM's legacy Docker builder required omitting `--progress`;
the first attempt failed before build and was retried. Task containers, image
tags and isolated workspaces were removed; Docker's shared build cache/layers
were not pruned and disk use rose from 7.5 GiB to 12 GiB. The VM was not
stopped. This verifies neither Cloud Build nor hosted Cloud Run.

At that time Cloud Build, Cloud Run, Artifact Registry, Service Usage, Cloud
Billing and Resource Manager inventory calls returned 403, including on retry,
with API-disabled/not-used messages. The agent had VM OS Login and OS Admin
Login permissions, but project-wide effective permissions, billing, ownership,
hosted resources, triggers and rollback state could not be verified. No private
hosting or CI resources were staged. An owner must first establish billing and
resource ownership, enable or grant access to the required inventory APIs
through an approved change, and authorize costs and scoped identities; only
then can the separately approved provisioning be planned and tested.

## Private staging readiness: owner handoff

The attached private-staging runbook in ATLAS-256 is input, not a command
sequence to execute as written. Its Profiles A/B grant project-wide roles,
including broad service-account impersonation and admin roles; the proposed
default Cloud Build account is not a substitute for distinct scoped build,
deploy and runtime identities. Do not apply those bindings. Its two
`gcloud run deploy --source .` commands do not select different portal builds;
use the per-app image build template and deploy independently verified digests.
The attached blanket zero-cost, 120-minutes-per-day, storage size, stopped-VM
cost and public-cache claims are not established; use the pricing and
ownership rules below. Do not stop or delete the shared sandbox.

Initial recheck 2026-12-06: the connected principal is
`capy-agent@gen-lang-client-0227896673.iam.gserviceaccount.com`, and
`atlas-sandbox` remains RUNNING. Two read-only attempts for each of Service
Usage, Cloud Billing, Resource Manager, Cloud Build, Cloud Run and Artifact
Registry returned 403 with API-disabled/not-used messages. This does not
establish that their resources are absent, or whether the caller lacks
additional permissions. No staging endpoint, revision, invoker policy, image
digest or rollback state can be reported as existing or absent.

After owner API enablement on 2026-12-06, Service Usage reported all six APIs
ENABLED and Cloud Billing reported billing enabled. Run inventory then denied
`run.services.list` and `run.services.get`; Artifact Registry denied
`artifactregistry.repositories.list` and `.get`. Cloud Build continued to
return its earlier disabled message despite its enabled state, so propagation
remains unconfirmed. Project permission testing did not return the relevant
build, Run or Registry mutation permissions, but did return
`iam.serviceAccounts.actAs` at project scope; the owner should assess its
effective breadth rather than expand it. Resource existence, ownership and
rollback state remain unknown and no managed staging was deployed.

Later on 2026-12-06, after the owner marked read scopes done, a fresh Run list
in `asia-southeast1` returned an empty list and direct reads for `admin-portal`
and `docs-portal` returned 404. This is evidence those named services were
absent at that time, not evidence for other regions or future state. Registry
list and `atlas-repo` get still returned 403, so its existence and ownership
are unknown. Cloud Build changed from a disabled-service response to 403
caller-permission denial for build and trigger lists. Project
`testIamPermissions` returned Run list/get/getIamPolicy and Registry list/get,
but the actual Registry calls still denied access; do not treat the project
test alone as proof of access. It did not return Run create/update/setIamPolicy,
Registry create/upload, or Cloud Build create/list/get. No deploy, IAM change,
image push, revision, URL, traffic change or rollback state was created.

The owner later supplied project binding names: the agent has Registry Reader,
Run Viewer, Compute Viewer/OS Admin Login, Logging Viewer, Service Account
User and CAS roles; the legacy Cloud Build account has builds.builder. No
conditions were shown, but this is not evidence of effective deploy permissions
or a selection of build/runtime identities. A subsequent scoped check returned
an empty Registry repository list for `asia-southeast1`, with
`atlas-repo` returning 404. At that instant the named repository was absent in
that location. Cloud Build build and trigger lists returned 403
`PERMISSION_DENIED` without a specific permission in the error. No staging
resources were created.

### Least-privilege bootstrap checklist

1. The owner confirms the project, billing account, budget, cost response
   owner and repository/service ownership, and checks for conflicts in other
   locations. Current observations are time-bound; re-inventory before changes.
2. The owner diagnoses the Cloud Build list denial and enables minimum
   read-only build and trigger inventory for the agent; confirm actual calls.
   Inspect existing triggers and service accounts rather than assuming the
   legacy Cloud Build identity should be used.
3. In a separate reviewed infrastructure change, the owner creates the
   intended regional Docker repository only if still absent, names separate
   user-managed build, deploy and runtime identities, and defines restricted
   callers. Build may write only that repository; deploy may read its images
   and update only the approved staging services; `actAs` is limited to the
   approved runtime identity. Verify effective permissions and service-agent
   image access. Review the existing project-scope Service Account User grant
   and remove or narrow it only through owner-controlled change.
4. Before creating either service, approve and verify a private invocation
   policy, ingress, runtime identity, cost limits and first-release withdrawal
   plan. Grant no public invoker, do not disable the invoker check, and do not
   change unrelated services or shared resources. The current template does
   not create or enforce these prerequisites.
5. Only after these gates and the admin gateway and lazy-chunk requirements
   above pass may an authorized operator build each image, verify its digest,
   deploy a private no-traffic candidate and run the documented denial,
   authorized smoke and rollback checks. Otherwise keep staging unprovisioned.

The project owner should inspect billing and the project in Cloud Console
and confirm the budget and resource ownership. Restore Cloud Build build and
trigger inventory access using an approved owner-controlled change. Verify
actual list/get calls, not only project permission tests. API enablement requires
`serviceusage.services.enable`; it can enable billable usage and is not a grant
to this agent. Provide narrowly
scoped read access to inventory only, then inspect actual service settings,
IAM, registry, triggers and effective permissions before approving separate,
resource-scoped provisioning rights. Do not grant project-wide
`iam.serviceAccountUser`, `run.admin`, `artifactregistry.admin` or the legacy
default build account by default.

Before any private staging deployment, verify the Cloud Run Invoker IAM check
is enabled and neither `allUsers` nor `allAuthenticatedUsers` can invoke;
`--no-allow-unauthenticated` alone is not sufficient evidence if the invoker
check is disabled. Confirm ingress and any alternate paths. The example deploy
template does not enforce these conditions and is not authorization to create
an unverified service. Preserve existing traffic and access settings. Test an
unauthenticated request is denied, then test `/healthz`, `/docs` and deep links
on the exact approved tagged revision with an authorized identity. For a
tagged URL, the ID-token audience remains the service URL unless an approved
custom audience is used. Admin gateway/session and lazy-chunk gates remain
mandatory; static HTTP tests alone do not validate them. Record observed URL,
revision, digest, IAM, traffic and rollback configuration only after actual
verification.

## Offload, cost and ownership

`atlas-sandbox` is shared infrastructure, not disposable by this change.
Confirm its owner and coordinate with CAS before any operation. Use an
exclusive lease/queue with owner, task, expiry and heartbeat; serialize
resource-heavy kind builds and avoid stopping, deleting, rebooting, cleaning
Docker volumes or changing networking while another workload owns the VM.
Only its owner decides start/stop after checking active leases and CAS; a stop
does not delete persistent disks, reserved IPs, snapshots, logs or charges.
No concurrency limit or scheduler is implemented here.

Cloud Build currently documents 2,500 promotional monthly default-pool
e2-standard-2 build minutes per **billing account**, subject to change; other
machine types, storage and egress can cost extra. Cloud Run request-based free
allowance is shared by billing account, measured in requests, CPU and memory,
and expressed as a Tier 1 price-based discount; Singapore is Tier 2, not an
unlimited free region. Trial credits, expiration, taxes, discounts, network,
registry storage, load balancing, logs and VM costs require current billing
verification. Max instances and scale-to-zero reduce exposure but are not a
hard total-cost cap. Ordinary budget alerts notify rather than stop spending;
Cloud Run's separately configured spend cap is a different feature with scope
and limitations. Agree on thresholds and response owner before provisioning.
Registry cleanup is not automatic unless configured; use dry runs, retain
deployed/rollback digests and verify active revision dependencies first.

## References

- [Cloud Run container contract](https://cloud.google.com/run/docs/container-contract)
- [Cloud Run pricing](https://cloud.google.com/run/pricing)
- [Cloud Build pricing](https://cloud.google.com/build/pricing)
- [Build service account and trigger trust](https://cloud.google.com/build/docs/cloud-build-service-account)
- [Cloud Run deploy identity](https://cloud.google.com/build/docs/deploying-builds/cb-sa-imp)
- [Budget notifications](https://cloud.google.com/billing/docs/how-to/budgets)
- [Cloud Run billing settings and spend caps](https://cloud.google.com/run/docs/configuring/billing-settings)
- [Cloud Run public access and invoker checks](https://cloud.google.com/run/docs/authenticating/public)
- [Cloud Run service-to-service token audiences](https://cloud.google.com/run/docs/authenticating/service-to-service)
- [Service Usage API enable permission](https://cloud.google.com/service-usage/docs/reference/rest/v1/services/enable)
