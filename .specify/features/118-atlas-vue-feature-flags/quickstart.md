# Quickstart: validating atlas-vue feature flags

**Where checks run**: only on GitHub-hosted Actions (G-1). The `quality` job in
`.github/workflows/ci.yml` (`ubuntu-latest`) runs, in order: `npm ci`,
`npm run typecheck`, `npm run build`, `npm run lint:package -w atlas-vue` and
`npm test`. Because the build runs first, the size and entry tests can read
`packages/libs/atlas-vue/dist/`. Do not run these checks on agent compute or the
shared cluster. If hosted Actions is down, queue the run or escalate.

To validate, push the task branch, open or refresh its PR, and read the
`quality` job results.

## Scenarios

| #   | Scenario                                                                                                                  | Proven by (in `packages/libs/atlas-vue/src/tests/flags/`)                         | Expected                               |
| --- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------- |
| 1   | Bootstrap answers before ready, then the adapter answers                                                                  | `flags.test.ts` "answers from bootstrap until start resolves…"                    | pass                                   |
| 2   | A key not in bootstrap reads **off** before ready, even if the client already has it cached (GAP-1)                       | new case in `flags.test.ts`                                                       | pass                                   |
| 3   | Timeout ends `loading` with one warning, then late success recovers                                                       | `flags.test.ts` "ends loading at readyTimeout…"                                   | pass                                   |
| 4   | A rejected `start` sets `error`, warns once and applies defaults                                                          | `flags.test.ts` "sets error and warns once…"                                      | pass                                   |
| 5   | A throwing `read` and a wrong-type payload both fall back with one warning and no throw                                   | `flags.test.ts`                                                                   | pass                                   |
| 6   | Context updates run in order, keep old values while pending, and keep the old context on failure                          | `flags.test.ts` "queues context changes…", `unleash.test.ts`, `flagsmith.test.ts` | pass                                   |
| 7   | SSR provides the store but does not start the adapter                                                                     | `flags.test.ts` "never starts during SSR"                                         | pass                                   |
| 8   | Memory, Unleash and Flagsmith adapters pass `runFlagAdapterContract`, including against the real SDK with `fetch` mocked  | `flags.test.ts`, `unleash.test.ts`, `flagsmith.test.ts`                           | pass                                   |
| 9   | The contract rejects a cache-swapping adapter, empty `probeKeys` and an adapter that never becomes ready, naming the rule | `flags.test.ts` (existing case plus new cases, GAP-2)                             | the error message contains `(R-118-…)` |
| 10  | The root entry has no flag code. Flags entries reach no component or vendor code, and each stays within its budget        | `bundleSize.test.ts` (extended, GAP-3 and GAP-4)                                  | pass                                   |
| 11  | Package exports resolve correctly                                                                                         | `npm run lint:package -w atlas-vue` (publint, attw)                               | no errors                              |

AC mapping: AC-118-1 → 1–7. AC-118-2 → 8–9. AC-118-3 → 10–11.

## Manual smoke test (optional, in a preview built by CI)

```ts
import { createAtlas } from "atlas-vue";
import { memoryFlags, useFlags } from "atlas-vue/flags";

const flags = memoryFlags({
  beta: true,
  plan: { enabled: true, variant: "pro" },
});
app.use(createAtlas({ flags }));
// In a component: all(flag("beta"), flag("plan").variant.is("pro")).value === true
flags.set("beta", false); // the expression re-evaluates to false
```

API details: [contracts/package-entries.md](contracts/package-entries.md) and
[contracts/flag-adapter.md](contracts/flag-adapter.md). State rules:
[data-model.md](data-model.md).
