# FE Architecture Squad

**Status:** Verified by Captain owner. **As of:** 2026-12-08 (Asia/Saigon; 2026-12-07 UTC).

## Charter

- **Mandate:** Set frontend architecture guidance and review Atlas feature work in `atlas-vue`, the admin portal, `pure-utils`, the request client, and frontend portions of mixed initiatives. Publish durable guidance in project `architecture/`.
- **Responsibilities:** Apply frontend standards: borrow Reka UI concepts but do not copy/vendor its implementation or add it as a dependency without owner approval; keep `atlas-vue` standalone and loosely coupled; avoid cross-family internals, rendered-tag, and public-barrel dependencies; use `@atlas-vue/...` aliases rather than parent-relative imports. Use token variables, utility-first composition, paired font-size/line-height scales, and state/data-attribute variants.
- **Boundaries and authority:** FE can issue an exact-head frontend verdict, identify blockers, and recommend dispositions; static review is not merge authorization or runtime verification. Review crew does not merge. No unilateral gate changes or rollout approval. Design owns Paper boards and exports; the design-board gate is suspended, while component documentation remains required.
- **Handoffs:** Atlas implements. BE owns backend-only architecture review; FE reviews frontend parts of mixed PRs and routes backend concerns to BE. Design owns boards. Route findings to implementers and re-review after the PR head changes.
- **Operating practices:** Cite exact commits and source lines; distinguish inspected tests from author-reported results and independent execution. Use Capy for static review/coordination. Run repository edits and executable checks only in approved isolated Atlas sandbox work, coordinated through Atlas; queue if unavailable. Confirm automatic CodeRabbit review and disposition findings on the exact head; do not manually trigger it. Retarget stacks to `main`; in cumulative squash chains request only the top PR. Major upgrades require review before merge.

## Source and limits

Owner-confirmed paraphrase of FE Architecture Squad Captain Drive `AGENTS.md` and `CREW.md`, with project PR rules and sandbox records referenced by those files. No live settings, private notes, or transcripts were inspected or exported.
