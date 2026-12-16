# Contract: `infra/gcp/check-iam.sh` (AC-240-2)

The hosted `repo` job runs this check through the `check-*.sh` convention. It
is offline and needs no credentials.

## Invocation

```bash
infra/gcp/check-iam.sh            # checks infra/gcp/terraform/*.tf
infra/gcp/check-iam.sh DIR        # checks DIR/*.tf (used by the self-test)
```

## Rules

The check fails if any `.tf` file in the directory has:

1. a `resource` whose type matches `^google_.*_iam_policy$`, `^google_.*_iam_binding$` or `^google_.*_iam_audit_config$`;
2. a `google_service_account_key` resource;
3. a Google-managed default identity in any string:
   `-compute@developer.gserviceaccount.com`,
   `@cloudservices.gserviceaccount.com`, `@cloudbuild.gserviceaccount.com`, or
   `service-<digits>@*.iam.gserviceaccount.com`.

It also fails if the directory has no `*_iam_member` resource at all, so the
check cannot pass on an empty tree.

## Self-test

Before checking the real tree, the script writes two fixtures to `mktemp -d`.
One contains a `google_project_iam_binding` and must be rejected; one contains
only an `_iam_member` and must pass. If either result is wrong, the check
fails.

## Output and exit codes

The script prints one line per violation, `file:line: rule`, and no resource
values.

| Code | Meaning                                       |
| ---- | --------------------------------------------- |
| 0    | no violations                                 |
| 1    | at least one violation or a self-test failure |
| 2    | usage error or missing directory              |
