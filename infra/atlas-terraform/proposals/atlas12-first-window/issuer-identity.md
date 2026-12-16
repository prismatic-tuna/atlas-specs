# Bind CAS issuance to each GKE issuer account object

**Review only.** GKE's Kubernetes service account (KSA) UID principal and
direct CA-pool IAM grant can isolate both issuer identities in the same project.
That is a supported credential design, not evidence that either issuer has
been migrated. **Do not launch the fixture:** the standing name-based
impersonation grant still trusts that namespace/KSA in the shared pool,
regardless of the issuing cluster.

## What Google evaluates

Both clusters use the Google-managed `PROJECT_ID.svc.id.goog` pool. The
[GKE principal table] gives three different selectors: namespace/name selects
the same identity across clusters; `kubernetes.cluster` selects **all** pods
in that cluster; `kubernetes.serviceaccount.uid` selects pods using one KSA
object. More than one allow member gives alternative grants, not an
intersection. Google mentions conditional policies for cluster scoping, but the
[attribute reference] does not document a caller-cluster predicate for either
CAS CreateCertificate or IAM Credentials GenerateAccessToken. `resource.name`
describes the target, not the caller's cluster; `principal.subject` is
documented for principal access boundary policy bindings, not allow bindings.
CAS certificate conditions constrain the request (for example, its SANs), not
where the controller obtained its credentials.

Use the KSA **UID** of the intended object read from the intended cluster's
API. The [Kubernetes API] assigns this read-only identifier, unique in time and
space. A same-name KSA in a different cluster or a replacement KSA is a
different object. This is equivalent to cluster-plus-workload isolation at the
KSA-object level, not a separate cluster-name check or a grant tied to a single
pod. Anyone permitted to use the trusted KSA in its own cluster is inside
that boundary.

The [pinned controller's client] uses Application Default Credentials (ADC)
when `spec.credentials` is absent, as in both Atlas issuer definitions. With
GKE metadata enabled and **no** `iam.gke.io/gcp-service-account` annotation, the
[documented direct GKE path] gives the client the federated KSA identity, not
an impersonated IAM service account. CAS [supports direct federation] at GA
with no known API limitation. The controller sends a [CSR to CreateCertificate]
without reflected-subject mode. CAS checks `privateca.certificates.create` on
the [requested pool]. Keep `roles/privateca.certificateRequester`; the
reflected-identity `workloadCertificateRequester` role means a different
permission and is not a substitute. `Ready` alone is not proof of issuance:
the controller's [readiness check] creates and closes a client.

The standing annotation selects the IAM service account that GKE impersonates
using the `iam.serviceAccounts.getAccessToken` permission in
[`roles/iam.workloadIdentityUser`]. CAS then sees the IAM service account, not
the KSA. The fixture proposal removed its own impersonation grant but still
renders a fixture IAM service account annotation. Neither renaming the fixture
workload nor adding a direct fixture grant changes the standing grant. A
[self-managed fleet pool]
can isolate a nominated fleet namespace using an explicit ADC file, but is not
an exclusive credential source for the entire fixture cluster. The supported
[GKE fleet configuration] also requires native Workload Identity Federation
for GKE. Do not assume the separate fleet namespace eliminates the native
path for other fixture workloads.

## Proposed implementation, subject to separate approval

Use only additive CA-pool IAM members, with the same format for each side:

```text
principal://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/PROJECT_ID.svc.id.goog/kubernetes.serviceaccount.uid/KSA_UID
```

- `atlas-mesh`: `roles/privateca.certificateRequester` for the UID of
  `cert-manager/cert-manager-google-cas-issuer` in standing `atlas`.
- `atlas12-mesh`: `roles/privateca.certificateRequester` for the UID of
  `atlas12-issuer/atlas12-cas-issuer` in the admitted fixture cluster.

1. **Standing owner change, before fixture admission.** In a separate infra
   PR, add the standing UID grant to `environments/gke/cas.tf`. Switch only
   the controller's credential source in `infra/gke/install-mesh.sh` from the
   IAM service account annotation to direct ADC; preserve the KSA object,
   issuer version, CSR flow, CA pool, root and mesh trust. The owner must
   approve and verify renewal under the direct principal, then remove the
   legacy `roles/iam.workloadIdentityUser` member and the old IAM service
   account's `certificateRequester` member. Never admit the fixture during
   overlap or rollback. If only CAS issuance is at issue, removing the old
   IAM service account's effective CAS permission closes that edge; it still
   leaves standing credential acquisition and does not meet the two-way
   identity requirement. While that account can issue, leaving its legacy
   delegation effective does not meet either requirement.
2. **Fixture change.** In the proposal module, replace the fixture IAM service
   account requester in `fixture/cas.tf` with the fixture KSA UID member and
   remove the annotation from `fixture/issuer.tf`. There is no need for a
   fixture issuer IAM service account or an impersonation grant. Have the
   protected owner obtain the KSA UID from the admitted private cluster before
   enabling that pool grant. No default, name fallback, reusable UID or
   caller-supplied UID. If the KSA is recreated, issuance must remain closed
   until the new object is authenticated and the grant is explicitly
   reconciled. Apply the same rule to standing replacement. Keep the two
   implementation changes in separate PRs.

## What review can and cannot establish

For implementation PRs, the existing credential-free hosted checks can render
the actual pinned chart and inspect a mocked plan: the expected Pod/KSA,
absence of the GSA annotation or other ADC override, and the exact UID member
on the corresponding pool. This documentation does not add a validator.
Neither a mocked plan nor chart rendering proves the KSA object's live origin,
Google's effective policy, or successful issuance.

The protected owner must attest the cluster-to-UID mapping, removal of the
standing legacy access, effective exclusive grants on both sides, and the
absence of alternate issuance or impersonation authority through installers,
node identities, other inherited grants or alternate credentials. Don't assume
`GKE_METADATA` alone is sufficient: [host-network pods] can use node
credentials. Constrain who can run as either issuer KSA, and keep fixture
admission and recovery independent of standing ownership. Hold fixture
admission until the standing cutover and residual credential lifetime are
accounted for. Separate lifecycle, protected approval, cost and managed E2E
gates remain in force. If the owner does not approve the standing credential
migration and no separately proven equivalent is available, keep the fixture
disabled.

[GKE principal table]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity#kubernetes-resources-iam-policies
[attribute reference]: https://docs.cloud.google.com/iam/docs/conditions-attribute-reference
[Kubernetes API]: https://kubernetes.io/docs/reference/kubernetes-api/definitions/object-meta-v1-meta/
[pinned controller's client]: https://github.com/cert-manager/google-cas-issuer/blob/5eec7b2db488f3fb49727eb101698c0808223b7f/pkg/controllers/signer.go#L348-L381
[documented direct GKE path]: https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity#authenticating_to
[supports direct federation]: https://docs.cloud.google.com/iam/docs/federated-identity-supported-services
[CSR to CreateCertificate]: https://github.com/cert-manager/google-cas-issuer/blob/5eec7b2db488f3fb49727eb101698c0808223b7f/pkg/controllers/signer.go#L202-L230
[requested pool]: https://docs.cloud.google.com/certificate-authority-service/docs/reference/rest/v1/projects.locations.caPools.certificates/create
[readiness check]: https://github.com/cert-manager/google-cas-issuer/blob/5eec7b2db488f3fb49727eb101698c0808223b7f/pkg/controllers/signer.go#L132-L142
[`roles/iam.workloadIdentityUser`]: https://docs.cloud.google.com/iam/docs/service-account-permissions#workload-identity-user-role
[self-managed fleet pool]: https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/authenticate-mixed-trust-workloads
[GKE fleet configuration]: https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/before-you-begin/gke
[host-network pods]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity#restrictions
