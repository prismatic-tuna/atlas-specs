# Atlas GCP changes

Propose every GCP configuration change in a PR touching this directory before
changing live GCP: APIs, IAM, network, GKE, CAS, Artifact Registry and new
designs. A merged PR is not approval to apply: changes reach GCP only through
the `GKE deploy` workflow after the owner approves its `gke-production`
deployment, or by the owner as an emergency change.

- The GKE root is `environments/gke`. The `atlas-sandbox` VM and its
  observation baseline are retired; do not reintroduce dependencies on them.
- Validate on GitHub-hosted Actions (`terraform-validate.yml`), which has no
  cloud credentials. Review the plan job's change list before approving a
  deploy; never apply an unreviewed plan. Do not approve deployments,
  change the pipeline identities, or edit environment protection rules on the
  owner's behalf.
- Keep credentials, tfvars, state, plans, kubeconfigs and IAM member exports
  out of Git, PRs, Issues, Actions logs and chat. The deploy workflow shows
  only changed resource addresses, never plan contents.
- Use additive IAM members only. Never use an authoritative IAM policy or take
  over default Google-managed identities or services.
- Only an incident owner may authorize an emergency live exception. Record and
  reconcile it through the [emergency workflow](docs/sync-workflow.md#emergency-changes).
