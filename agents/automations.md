# Atlas automations

The Atlas project list included enabled and disabled entries and returned two jobs, with no further page, on **2026-12-07**. Both detail records were readable. These summaries describe current behavior; they are not reusable prompts or executable manifests. Archived/deleted history and other projects were not inventoried.

| Automation                      | State   | Schedule                          | Execution metadata                                                                                       | Checked    |
| ------------------------------- | ------- | --------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------- |
| Atlas idle-worker check         | Enabled | `0 */2 * * *`, `Asia/Ho_Chi_Minh` | Standing thread, human run-as type. No explicit model, size, or daily cap returned.                      | 2026-12-07 |
| Two-hourly Codex 5h-limit retry | Enabled | `0 */2 * * *`, `Asia/Ho_Chi_Minh` | New thread per run, human run-as type, `openai/gpt-6-luna` low, `small`. No explicit daily cap returned. | 2026-12-07 |

Both run at the top of every second hour in the configured timezone. Both detail records had only a schedule trigger, with no repository override or attachments. Slack impersonation and quiet Slack posting were both off. Effective inherited settings, run-as identities, standing-thread links, and run history are not exported.

## Atlas idle-worker check

Backstop event-driven follow-up by inspecting Atlas issues, their owning threads, checkpoints, and actual worker state. An open issue alone does not qualify. Resume only an existing idle worker with approved unfinished work and a verified unblocked next step, after checking FinOps eligibility. Recheck before sending one specific resume instruction to the worker or its owning Captain. Skip duplicate instructions, queued/working workers, and anything blocked, parked, archived, awaiting approval, quota-limited, or genuinely waiting. Record material resumes or blockers on their issues; no notification for a no-op. Do not create replacement workers, build on Capy, deploy, spend, change rollout or merge gates, or restart canceled PR watches. Leave quota retries to the next job.

## Two-hourly Codex 5h-limit retry

Use only explicitly reported five-hour Codex holds from the FinOps ledger, not inactivity inferred from threads. Compare the reported reset with current UTC time; end quietly if no unresolved hold is due. After reset, verify the work is still unfinished and notify its owning Captain to retry with an authorized available Codex route, preserving context and avoiding duplicate retries. Report a renewed limit to FinOps and wait when no authorized route remains; no Claude or paid fallback under the current override. Do not call the retry successful without confirmation or touch unrelated work, PR review holds, or merge decisions.

See [Capy Automations](https://docs.capy.ai/automations) for schedule, thread mode, and run-as semantics. Use [manual review and sync](README.md#manual-review-and-sync) rather than importing these descriptions or inferring identity bindings.
