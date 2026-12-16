# Contract: `@atlas-vue/utils` public API

**Owner**: `packages/libs/atlas-vue` (G-6). Consumers import only through these
entry points. Deep imports such as `src/utils/cn` from outside the package are not
part of the contract.

## Entry points

| Entry point                                 | Exports                                                                                |
| ------------------------------------------- | -------------------------------------------------------------------------------------- |
| `@atlas-vue/utils` (→ `src/utils/index.ts`) | `cn`, `isDev`, `warnOnce`, `type ClassValue`                                           |
| atlas-vue root entry (`src/index.ts`)       | `cn` (and `type ClassValue` if the root already re-exports types; otherwise `cn` only) |

## Signatures

```ts
export type { ClassValue } from "clsx";

/** Joins class values using clsx semantics. */
export declare function cn(...inputs: ClassValue[]): string;

/** true unless process.env.NODE_ENV === "production"; false when process is unavailable. Never throws. */
export declare function isDev(): boolean;

/**
 * In development, prints `message` with console.warn the first time `id` is seen.
 * Later calls with the same id do nothing. In production (isDev() === false) it does
 * nothing and does not record the id. Never throws; returns nothing.
 */
export declare function warnOnce(id: string, message: string): void;
```

## Behavioural guarantees

| ID  | Guarantee                                                                                                                         | Spec trace        |
| --- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| C-1 | `cn(...x)` returns exactly `clsx(...x)` for every input.                                                                          | R-112-1, AC-112-1 |
| C-2 | `isDev()` reads `process.env.NODE_ENV` written literally, so bundler define/replace works.                                        | R-112-2, Risks    |
| C-3 | `isDev()` returns `false` and does not throw when `process` is undefined.                                                         | R-112-2, AC-112-2 |
| C-4 | `warnOnce` calls `console.warn` exactly once per `id`, with exactly one argument (`message`), and only while `isDev()` is `true`. | R-112-3, AC-112-3 |
| C-5 | The module's only import is `clsx`.                                                                                               | R-112-4, AC-112-4 |

## Warning message convention (for callers)

Every message a component passes to `warnOnce` starts with its tag in brackets:

```ts
if (isDev())
  warnOnce(
    "<area>:<key>",
    "[<ComponentTag>] <what went wrong and how to fix it>.",
  );
```

- The convention is the calling component's responsibility (R-112-5). `warnOnce` does not check it.
- Wrapping the call in `if (isDev())` lets production bundles drop the message string. `warnOnce` stays silent in production either way.
- Docs and tests inside `src/utils/` use the placeholder tag `[Example]` and never a real component name (R-112-4).
