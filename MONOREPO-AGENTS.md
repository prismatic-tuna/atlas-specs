# Repository instructions

The organization's _Operating rules for every agent_ govern precedence,
billing, models, machines, and usage-limit routing. This file adds Atlas rules
only; it does not restate or loosen those rules.

Before proposing or making any Atlas GCP configuration change, follow
[the infrastructure instructions](infra/atlas-terraform/AGENTS.md), including when
application or delivery changes also require GCP changes.

## Atlas execution and worker handoff

- When coordinating Atlas work as Captain, read and follow
  `.agents/skills/poteto-mode/SKILL.md`. This is repository guidance, not a
  Capy mode switch or platform setting.
- For every spawned worker, pin the task branch to a commit and explicitly pass
  that commit SHA and the path `agents/worker.md` in the kickoff brief, along
  with the values the operating rules require you to pass explicitly. Require
  the worker to read the contract before any work. Stop the handoff if it is
  unavailable; do not substitute another charter. Preserve role-specific
  instructions alongside the shared worker contract.
- Run Atlas builds, tests, and checks on GitHub-hosted Actions runners. The
  `atlas-sandbox` VM is retired; do not depend on it. If hosted Actions is
  unavailable, queue or escalate; do not fall back to Capy compute or run
  checks against the shared GKE cluster. Capy may coordinate, report, review,
  and handle Git/PR work.
- Preserve all existing review, spend, deployment, and merge approval gates.
  Do not infer merge authorization: merge only when an applicable explicit
  user authorization exists and all required gates pass. This file grants no
  merge authority.
