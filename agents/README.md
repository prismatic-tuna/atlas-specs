# Atlas Capy configuration snapshot

Verified **2026-12-07**. This is a sanitized, point-in-time reference for Atlas, not a backup or an executable configuration. Capy does not load or import these files automatically. Editing them does not change Capy, GitHub, or Atlas infrastructure.

| Reference                                               | Contents                                                                              |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Roles and delegation](roles.md)                        | Shared Captains, routing, and the distinction between delivery roles and access roles |
| [Verified Captain charters](captain-charters/README.md) | Owner-verified, sanitized role charters for the seven shared Atlas Captains           |
| [Instructions and workflow](policies.md)                | Instruction sources, model and machine policy, sandbox execution, and PR gates        |
| [Project settings](project.md)                          | Setup, snapshots, GitHub and Capy review settings, and integration prerequisites      |
| [Automations](automations.md)                           | Enabled state, schedules, and sanitized definitions of the two visible Atlas jobs     |

## Scope and audience

The Capy project is shared; the GitHub repository is private. GitHub access is separate from Capy access, and the two audiences were not assumed to be identical. This snapshot includes only Atlas-applicable policy and safe configuration metadata. It excludes private Captains and personal instructions, notes and transcripts, member assignments, identity and connection identifiers, secret values and mappings, billing accounts, runtime state, and other projects.

The live settings and applicable instructions remain authoritative. A **policy** describes expected behavior, not a platform setting. A **verified setting** describes what the named read surface returned on the date shown. An **unverified** setting is neither presumed absent nor filled in from a platform default. See [instruction sources](policies.md#instruction-sources) for scope and conflicts.

## Manual review and sync

1. Confirm the repository is still private and the intended reviewers may see the source material. Use the Atlas project and this repository as filters; do not use personal settings or broaden access to fill a gap.
2. Recheck the shared Captain roster, scoped Drive rules and skills, project Environment and snapshot settings, repository Review and GitHub settings, and each automation's full definition. Compare configured values with policy separately. Resolve contradictions with the relevant owner; do not overwrite either source from this snapshot.
3. Update only the affected entries and verification dates. Keep unreadable settings marked as such. Summarize rather than copy scripts or prompts; omit identities, bindings, private state, and secrets. Check the staged diff for scope and sensitive data and verify links before requesting review.
4. If rebuilding settings, have an authorized operator apply changes separately at the live source. Reconnect integrations and supply secrets through their approved controls, not through git. Compare automation scope, run-as permissions, schedules, and guardrails before enabling anything. Reread the live configuration after an approved change and record the result here. This procedure does not authorize a restore or an automation run.
