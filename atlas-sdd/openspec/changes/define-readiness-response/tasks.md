## 1. Contract review

- [ ] 1.1 Platform and gateway owners confirm R0, access policy, timing bounds and rollback pairing. Record the decision in the proposal.
- [ ] 1.2 Gateway owner adds failing HTTP contract tests for AC-RUN3-1 through AC-RUN3-4, missing evidence, store outage and forbidden response fields.

## 2. Implementation in the application repository

- [ ] 2.1 Add the application OpenAPI operation and a generation-aware result store. Verify expiry and out-of-order completion with a fake clock.
- [ ] 2.2 Wire the fixture and profile-specific dependency checks. Verify isolated accounts and integrated shared data, session cleanup and bounded work.
- [ ] 2.3 Serve the private response without executing an upstream operation per probe. Exercise failure and recovery while checking local health.

## 3. Evidence and closure

- [ ] 3.1 Attach hosted results and commit, executed case counts, redaction check and rollback rehearsal to the change review. Resolve failures and unexplained skips.
- [ ] 3.2 After acceptance, merge RUN-3 into the capability, retain approval and evidence in Git history and remove the proposal. Deployment requires separate review.
