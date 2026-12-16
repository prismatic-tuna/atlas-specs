# Standing CAS issuer: stage direct GKE identity

The default remains the existing Google service account (GSA) impersonation
path. This change does not admit the ATLAS-12 fixture or authorize any live
operation. It keeps the same Helm release, Kubernetes service account (KSA),
issuer, CA pool, certificate policy, and trust roots. The
[identity review](../proposals/atlas12-first-window/issuer-identity.md) explains
why the UID, rather than namespace and name, is the trust boundary.

- **Legacy (default):** Leave `CAS_ISSUER_KSA_UID` unset and leave
  `CAS_ISSUER_AUTH` unset or set it to `legacy`. This retains the GSA
  annotation, IAM delegation and CA-pool requester.
- **Additive:** Set `CAS_ISSUER_KSA_UID` with `CAS_ISSUER_AUTH=legacy`.
  This adds only a direct `roles/privateca.certificateRequester` member on
  `atlas-mesh`. The controller still impersonates the GSA.
- **Direct, only after rollback is runnable:** Keep the same UID and select
  `CAS_ISSUER_AUTH=direct`. Both plans must see the existing direct member
  unchanged. Helm removes the GSA annotation in place and rolls the issuer Pods
  onto direct ADC. Both legacy grants stay in place.
- **Intended rollback during overlap:** Keep the same UID and return to
  `CAS_ISSUER_AUTH=legacy`. The intended Helm change restores the GSA annotation
  and legacy Pod template without changing IAM or recreating the KSA. The
  [stage-one guard](#stage-one-configuration-check-and-plan-only) blocks this
  standing rollout until there is a separately reviewed rollback path.

## Future owner-only execution

1. Before the additive stage, confirm the exact standing `atlas` cluster and
   its workload identity pool. Read the UID of its **existing**
   `cert-manager/cert-manager-google-cas-issuer` KSA from that cluster's API.
   Do not use a dispatch input, guessed UID, same-name KSA from another
   cluster, fixture UID, or committed tfvars. Keep identities, raw audit
   entries, plans and state out of logs and shared artifacts.
2. Review the [stage-one plan](#stage-one-configuration-check-and-plan-only)
   for only the intended additive IAM member. A separately reviewed apply
   path must preserve the [deployment approval gates](sync-workflow.md#owner-reviewed-acceptance-deploy).
   Verify the actual pool grant and propagation before changing the auth setting.
   The KSA must not be deleted, uninstalled, or recreated.
3. Do not select `direct` until the UID-retaining rollback can be run through
   the protected workflow. In a second separately authorized rollout, select
   `direct` and use those same gates. The workflow rejects creating or
   changing the direct grant in a direct rollout; the reviewed plan
   fingerprint includes auth mode and UID.
   The installer checks the live UID before and after the Helm upgrade and
   rejects a remaining GSA annotation. A UID mismatch is not an invitation to
   substitute the new UID. Stop and reconcile the identity and access in a
   separately approved change. Keep the direct UID grant in place if rolling
   back during overlap; clearing or replacing it is not part of rollback.
4. Before retirement is even proposed, establish a renewal baseline and
   confirm the owner can observe successful
   [CAS `CreateCertificate` Data Access logs](https://docs.cloud.google.com/certificate-authority-service/docs/audit-logging#createcertificate).
   After the direct rollout, observe an actual renewal of an existing standing
   certificate, such as istiod's, using its new CertificateRequest/revision and
   changed issued leaf serial or validity. Correlate that renewal to the
   successful CAS request to the standing pool and establish that it used the
   intended federated KSA, not the legacy GSA. Tie the attribution to the
   observed cluster, KSA UID and rolled issuer workload. An ambiguous or
   name-only audit record without that binding is insufficient. `Ready`, an
   existing leaf, an unattributed renewal, or a renewal authenticated as the
   old GSA do not pass. If auditing cannot establish attribution, keep both
   legacy grants and keep the fixture disabled.
5. Retirement of **both** the old delegation and the old pool requester
   requires a new reviewed change and distinct owner authorization that
   references the verified renewal. This PR adds no retirement selector,
   evidence flag, or deletion exception. The existing workflow blocks
   IAM-member deletes, replacements and forget actions; a normal rollout cannot
   retire them. Before any fixture admission, independently verify that both
   legacy grants are ineffective, residual credentials are accounted for, and
   no inherited role, alternate credential, node identity or installer can
   cross the intended boundary. All separate fixture gates still apply.

Credential-free PR checks validate the mocked Terraform resources, plan guard
decisions and the real pinned chart rendered from installer arguments. They do
not verify the live KSA or grant, IAM propagation, authentication, renewal,
retirement, or fixture admission.

## Stage-one configuration check and plan only

**GKE stage-one planner** is manual-only on `main` in `gke-plan`. Supply the
full, separately approved `main` SHA as `expected_sha`. `check` (the default)
compares the protected inputs without OIDC, cloud authentication or Terraform.
`plan` repeats that check in the job that uses the inputs, before authenticating
or initializing Terraform. It requires exactly one change: creation of the
standing additive UID grant. It has no apply, deploy or fixture path and
produces no deploy approval output. Neither selection authorizes execution.

The check covers this opt-in route only. It does not attest to the existing
standing workflow variables, GitHub settings, live IAM, backend contents or
the live KSA. This change does not provision or change any settings. Before
executing it, the owner would need separate authorization to provision these
individual **`gke-plan` environment secrets**, not dispatch arguments or
repository variables:

- `ATLAS_STAGE_ONE_PROJECT_ID` and `ATLAS_STAGE_ONE_TF_STATE_BUCKET`: the
  confirmed Atlas project and exact bootstrap state bucket. The root, prefix
  and workspace are fixed.
- `ATLAS_STAGE_ONE_PLANNER_SA` and `ATLAS_STAGE_ONE_WIF_PROVIDER`: the exact
  bootstrap planner and provider for that project.
- `ATLAS_STAGE_ONE_CAS_ISSUER_AUTH` and `ATLAS_STAGE_ONE_KSA_UID`: explicit
  `legacy` and the standing issuer UID this plan will consume.
- `ATLAS_STAGE_ONE_EXPECTED_PROJECT_NUMBER`: the independently attested Atlas
  project number from Project info, not the project ID suffix or provider
  being checked.
- `ATLAS_STAGE_ONE_EXPECTED_KSA_UID_SHA256`: lowercase SHA-256 of the previously
  verified canonical UID bytes, without a newline. Derive independently of the
  effective UID secret.

Keep the UID and comparison value out of workflow inputs, chat and artifacts.
Missing, malformed or mismatched protected values stop the run before auth.
Do not use an earlier successful check to authorize a later plan.

The standing workflow still defaults to legacy with no UID. It refuses a
UID-bearing legacy plan before authentication, including attempts with
`apply` selected. This does not change the running issuer or standing
legacy-without-UID rollout, but it removes the previous standing route to
apply the additive grant or roll back with the UID retained. **Do not proceed
to direct cutover until a protected rollback writer is available.** Do not
clear the UID to bypass the block: this could
propose deleting the direct grant.

A safe rollback needs an exact protected target and UID check, the existing
owner-approved deploy gate, and a fresh plan confirming the direct grant
exists unchanged and no IAM change is proposed. A no-op-only check after
Terraform does not by itself establish which target was authenticated. The
plan-only stage-one configuration does not bind the existing deploy job's
inputs and must not be used as its approval.

A merge can still start the existing automatic, potentially authenticated
standing plan on a `main` push. Review that consequence before separately
authorizing a merge.

## Issuer-only rollback preparation (not runnable)

The opt-in rollback writer is **not registered** in `GKE deploy`. The
credential-free validation checks reusable rollback components only. There
is no command, selector, manual run, reuse of a stage-one result, or standing
fallback that admits an issuer rollback with the UID retained.

- Target comparison takes the expected project number and UID digest from
  an independent source, separately from each job's actual input set. A
  same-named environment secret shadows a repository secret in GitHub
  Actions; storing the digest at repository scope by naming convention
  alone would not enforce independence. A job without an environment
  cannot read either job's actual environment bindings, so a generic
  pass/fail from that job does not validate them.
- Read-only planning downloads the exact canonical GCS object generation into
  a private temporary directory and runs refreshed Terraform planning against
  that local snapshot. It never initializes the GCS backend. Admission
  rejects drift and requires the three exact grants to be concrete no-ops.
  Any future deploy integration must match the planner's state generation,
  plan again after owner approval, and recheck it before attempting changes.
- The proposed Kubernetes writer uses update-only JSON Patch with UID and
  resource-version tests. It adds only the GSA annotation on the existing
  ServiceAccount, then removes only the direct-auth marker from the issuer
  Deployment's Pod template. It stops on failed verification or partial
  failure; it does not install, replace, retry, or change Helm release
  history. An in-place Helm upgrade without `--install` is not an equivalent
  precondition: Helm can create a missing target during an upgrade.

Before registering any writer, establish the independent owner-controlled
binding, confirm the existing protected jobs and live cluster/chart
baseline, and review concrete adapters for conditional writes, live
template comparison and Ready-Pod verification. Direct patches leave Helm
recording the previous direct-mode release; after any partial or successful
rollback, the owner must reconcile that divergence under a separate review
before another rollout. Do not use a full rollout for reconciliation during
the rollback, or reapply direct-mode settings while the hold is in effect.
None of this authorizes provisioning, dispatch, merge, or live mutation.
