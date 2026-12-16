# Contract: `infra/gcp/bootstrap-ci.sh`

The project owner runs it once, and may re-run it safely. It is never run by
an agent, CI or the deploy.

## Invocation

```bash
GH_TOKEN=… ATLAS_BILLING_ACCOUNT=… infra/gcp/bootstrap-ci.sh PROJECT_ID OWNER/REPO
```

| Input                   | Source      | Rule                                                                                |
| ----------------------- | ----------- | ----------------------------------------------------------------------------------- |
| `PROJECT_ID`            | argument 1  | same validation as the Terraform `project_id`                                       |
| `OWNER/REPO`            | argument 2  | resolved to the immutable repository ID through the API                             |
| `GH_TOKEN`              | environment | read access to the repository and its environments; never printed or placed in argv |
| `ATLAS_BILLING_ACCOUNT` | environment | billing account ID that holds the budget                                            |
| active `gcloud` account | local       | must have Owner on the project and permission to list budgets on the account        |

## Steps (in order; any failure stops the script, and later steps never run)

1. Check arguments, the environment and that `gcloud`, `jq`, `shellcheck`,
   `curl` and `sha256sum` are present (exit 2). Compare the installed
   `shellcheck`, `jq` and Cloud SDK versions with `tools.env` (exit 1 on any
   difference).
2. Check the project exists and billing is enabled (exit 1).
3. Enable the bootstrap APIs.
4. Check a budget covering the project exists (exit 1, [R-8](../research.md#r-8-budget-alert-r-240-7)).
5. Check the GitHub environments ([R-7](../research.md#r-7-github-environment-verification-r-240-6)); exit 1 on any mismatch.
6. Create the state bucket if absent (versioned, UBLA, PAP enforced), seed an
   empty state if absent, and add the bucket access members.
7. Create `atlas-planner` and `atlas-deployer` if absent, and add their project
   role members.
8. Create pool `github` and provider `github` with the repository-ID
   condition, or confirm that the existing ones match it exactly (exit 1 if an
   existing provider has a different condition).
9. **Run step 5 again**, then add exactly one `roles/iam.workloadIdentityUser`
   member per account, for `gke-plan` and `gke-production` respectively.
10. Print the non-secret values the workflow needs: provider resource name,
    account emails, bucket name and repository ID.

## Guarantees

- The script never creates keys, never uses authoritative `set-iam-policy`
  calls, and never removes a member.
- The script never creates or edits GitHub environments or their protection
  rules.
- If the script fails at any step before 9, no CI identity is usable from
  GitHub.
- Output contains no token, credential, state or plan.

## Exit codes

| Code | Meaning                                                                                                |
| ---- | ------------------------------------------------------------------------------------------------------ |
| 0    | all checks passed and the bindings are in place                                                        |
| 1    | a precondition or verification failed (tool version, billing, budget, environments, provider mismatch) |
| 2    | usage error, missing input or missing tool                                                             |
