# Contract: `atlas-vue/router`

**Build entry**: `router` → `src/router.ts` (re-exports `src/router/index.ts`, alias `@atlas-vue/router`)
**Published files**: `dist/router.js`, `dist/src/router.d.ts`
**Peer dependencies**: `vue ^3.5`; `vue-router ^5` (optional, external, types only)
**Must not contain**: flag or policy runtime code (D-154-2). The size test checks this (AC-154-8).

## Exports

```ts
export type DenyReason = "unauthenticated" | "forbidden" | "flag-off";

export interface Denial {
  readonly reason: DenyReason;
  readonly rule: unknown;
}

export type GateDecision = "allow" | "wait" | Denial;

export interface Gate {
  readonly option: string;
  check(rule: unknown, to: RouteLocationNormalized): GateDecision;
  whenReady(): Promise<void>;
  subscribe(onChange: () => void): () => void;
}

export type GateFactory = (app: App) => Gate;

export interface GuardOptions {
  gates: readonly GateFactory[];
  onDenied(
    to: RouteLocationNormalized,
    denial: Denial,
  ): RouteLocationRaw | false | undefined;
}

export function atlasGuard(router: Router, options: GuardOptions): Plugin;
```

## Type augmentation (gap G-1, R-154-10)

```ts
declare module "vue-router" {
  interface RouteMeta {
    flag?: string | readonly string[];
    policy?: PolicyRule; // `import type` from @atlas-vue/policy/types, erased at build
  }
}
```

## Behavioural guarantees

| ID   | Guarantee                                                                                                                                                      | Requirement       |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| C-R1 | `meta` rules are checked in `beforeEach`, before lazy chunks load                                                                                              | R-154-3, AC-154-1 |
| C-R2 | `meta` and component-option rules are checked in `beforeResolve`, across every matched record and every named view                                             | R-154-3, AC-154-2 |
| C-R3 | `"wait"` → await `whenReady()` of the waiting gates → check again. A gate that still waits, a failed or throwing wait, or a throwing `check` gives `forbidden` | R-154-4, AC-154-3 |
| C-R4 | The reported reason is the most urgent: `unauthenticated` < `forbidden` < `flag-off`                                                                           | R-154-5, AC-154-4 |
| C-R5 | Never redirects to the denied route or again from a target it just produced. Cancels if `onDenied` throws or returns a falsy value                             | R-154-6, AC-154-5 |
| C-R6 | Any gate's `subscribe` triggers a recheck of the current route. A denial leads to `router.replace(onDenied target)`                                            | R-154-7, AC-154-6 |
| C-R7 | Every hook and subscription stops on `app.unmount()`                                                                                                           | R-154-7           |

## Non-guarantees

- No security. The server enforces access (spec Risks; `docs/policy.md`).
- No timeout of its own on a `whenReady()` that never resolves (see research
  R-4). Gates must settle.
