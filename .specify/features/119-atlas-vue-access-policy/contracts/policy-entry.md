# Contract: `atlas-vue/policy` entry

**Owner**: `atlas-vue` package (`packages/libs/atlas-vue`)
**Specifier**: `atlas-vue/policy` → `dist/policy.js` with types at `dist/src/policy.d.ts`, from the existing `exports["./policy"]`
**Runtime imports allowed**: `vue` and `@atlas-vue/utils` (`isDev` only). It must not import any component, and the root entry `atlas-vue` must contain no policy code (R-119-10).

## Exports

Signatures are in TypeScript. Names marked **(changed)** differ from the
current code. Everything else is already exported and must keep its shape.

```ts
// ── plugin ─────────────────────────────────────────────
function policies(setup: PolicySetup): PolicyPlugin;
interface PolicySetup { identity: IdentityAdapter; rules?: PolicyRules }
interface PolicyPlugin { install(app: App): void }
interface PolicyStore { /* internal shape, exported as a type */ }
const ATLAS_POLICY_KEY: InjectionKey<PolicyStore>;

// ── composables ────────────────────────────────────────
function useCan(rule: PolicyRule): ComputedRef<boolean>;
function usePolicy(): {
  can(rule: PolicyRule, route?: unknown): boolean;
  check(rule: PolicyRule, route?: unknown): PolicyResult;
  identity: ComputedRef<Identity>;
  ready: Readonly<Ref<boolean>>;
};

// ── rule builders ──────────────────────────────────────
function all(...of: PolicyRule[]): PolicyNode;
function any(...of: PolicyRule[]): PolicyNode;
function not(of: PolicyRule): PolicyNode;
function describePolicy(rule: PolicyRule): string; // e.g. all("Admin", not("Suspended"))

// ── identity adapters ──────────────────────────────────
function fromStore(get: () => Identity, ready?: Promise<void>): IdentityAdapter;
function jwtClaims(                                   // (changed)
  getToken: () => string | undefined,
  options: JwtClaimsOptions,                          // now required
): IdentityAdapter;                                   // always has ready and subscribe
interface JwtClaimsOptions {                          // (new)
  verified: () => boolean;
  roles?: string;        // default "roles"
  permissions?: string;  // default "permissions"
}
/** @deprecated Use JwtClaimsOptions. */
type JwtClaimNames = Pick<JwtClaimsOptions, "roles" | "permissions">; // (changed, type-only)

// ── types ──────────────────────────────────────────────
interface Identity { authenticated: boolean; userId?: string; tenantId?: string;
  roles: readonly string[]; permissions: readonly string[];
  claims?: Readonly<Record<string, unknown>> }
interface IdentityAdapter { read(): Identity; ready?: Promise<void>;
  subscribe?(listener: () => void): () => void }
type PolicyPredicate = (identity: Identity, route?: unknown) => boolean;
type PolicyRules = Readonly<Partial<Record<AtlasPolicy, PolicyPredicate>>>;
type PolicyNode = /* closed union: policy | predicate | all | any | not */;
type PolicyRule<N extends string = AtlasPolicy> =
  N | PolicyNode | PolicyPredicate | readonly PolicyRule<N>[];
type DenyReason = "unauthenticated" | "forbidden";
type PolicyResult = { allowed: true }
  | { allowed: false; reason: DenyReason; rule: PolicyNode };
interface PolicyRegistry {}               // augment: { names: "a" | "b" }
type AtlasPolicy = PolicyRegistry extends { names: infer N extends string } ? N : string;
```

## Behavioural guarantees

| #   | Guarantee                                                                                                                                                                                                                   | Source                    |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| C1  | No check ever throws. Every failure path returns `{ allowed: false, … }`.                                                                                                                                                   | R-119-4, D-119-1          |
| C2  | Each deny path, with its reason and warning, is as listed in [deny-matrix.md](./deny-matrix.md).                                                                                                                            | R-119-4, R-119-5, R-119-9 |
| C3  | `useCan(rule).value` recomputes when (a) a reactive dependency read by `read()`/`verified()`/`getToken()` changes, (b) the adapter calls its `subscribe` listener, or (c) a `jwtClaims` token reaches `exp`.                | R-119-6, R-119-8          |
| C4  | `jwtClaims` never verifies a signature, never makes network calls, and stays not-ready until `verified()` first returns `true`.                                                                                             | R-119-8, D-119-2          |
| C5  | Once `PolicyRegistry` is augmented through `declare module "atlas-vue/policy"`, a name outside `names` passed as a rule to `useCan`, `usePolicy().can/check`, `all`, `any`, `not` or `PolicyRules` keys is a compile error. | R-119-7, AC-119-3         |
| C6  | `policy.js` plus the chunks it does not share with the root entry are ≤ 4,420 B raw / 1,960 B gzip-9. Its import closure contains no component chunk. `atlas-vue.js` contains neither `atlas:policy` nor `policy.js`.       | R-119-10, AC-119-4        |
| C7  | Every public export carries JSDoc.                                                                                                                                                                                          | Package rule              |

## Example (consumer)

```ts
declare module "atlas-vue/policy" {
  interface PolicyRegistry {
    names: "billing.manage" | "users.invite" | "trial";
  }
}

app.use(
  policies({
    identity: jwtClaims(() => session.token, {
      verified: () => session.confirmed,
    }),
    rules: { "billing.manage": (id) => id.roles.includes("owner") },
  }),
);

const canInvite = useCan("users.invite");
const canBoth = useCan(all("users.invite", not("trial")));
// useCan("user.invite")  ← compile error once the registry is declared
```

`session.token` and `session.confirmed` must be reactive, for example
Pinia state. `session.confirmed` becomes `true` only after the app's server
accepts the session (for example `GET /api/me` returns 200).
