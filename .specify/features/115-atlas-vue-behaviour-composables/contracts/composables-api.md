# Contract: `@atlas-vue/composables` public API

The owner is the `atlas-vue` package (G-6). Consumers import only from
`@atlas-vue/composables`; file paths are internal. Every export carries JSDoc,
and no signature uses `any`. Names already exported from the barrel today stay
exported.

```ts
import type {
  ComputedRef,
  InjectionKey,
  MaybeRefOrGetter,
  Ref,
  WritableComputedRef,
} from "vue";

// ── Shared types (R-115-15) ─────────────────────────────────────────────
export type Side = "top" | "right" | "bottom" | "left";
export type Align = "start" | "center" | "end";
export type Orientation = "horizontal" | "vertical" | "both";
export type Direction = "ltr" | "rtl";
export type PositionEngine = "css" | "js";

// ── R-115-1 ─────────────────────────────────────────────────────────────
export function createContext<T>(providerName: string): readonly [
  inject: () => T, // throws "Use this part inside <providerName>: context missing"
  provide: (value: T) => T,
  injectOptional: () => T | undefined,
];

// ── R-115-2 ─────────────────────────────────────────────────────────────
export function useAtlasId(part: string): string; // "atlas-<part>-<useId()>"; throws outside setup()

// ── R-115-3 ─────────────────────────────────────────────────────────────
export function useControllable<T>(
  model: Ref<T | undefined>,
  initial: T,
): WritableComputedRef<T>;
export function useControllableProp<T>(
  get: () => T | undefined,
  initial: T,
  emit: (value: T) => void,
): WritableComputedRef<T>;

// ── R-115-4 ─────────────────────────────────────────────────────────────
export interface CollectionItem {
  id: string;
  element: HTMLElement;
  disabled: boolean;
}
export interface Collection {
  register(item: CollectionItem): () => void;
  items(options?: { enabled?: boolean }): CollectionItem[]; // document order
}
export function useCollection(): Collection;

// ── R-115-5 ─────────────────────────────────────────────────────────────
export interface RovingFocusOptions {
  collection: Collection;
  orientation?: MaybeRefOrGetter<Orientation>; // default "horizontal"
  loop?: MaybeRefOrGetter<boolean>; // default false
  dir?: MaybeRefOrGetter<Direction | undefined>;
}
export function useRovingFocus(options: RovingFocusOptions): {
  activeId: Ref<string | undefined>;
  onKeydown(event: KeyboardEvent): void;
  getTabIndex(id: string): 0 | -1;
  focus(id: string): void;
};

// ── R-115-6 ─────────────────────────────────────────────────────────────
export function usePresence(
  open: MaybeRefOrGetter<boolean>,
  getContent: () => HTMLElement | null | undefined,
): { isPresent: Readonly<Ref<boolean>> };

// ── R-115-7 ─────────────────────────────────────────────────────────────
export function useTopLayer(): {
  register(element: HTMLElement | null): void;
  unregister(): void;
  isTop: ComputedRef<boolean>;
  host: ComputedRef<HTMLElement>;
};
export function resetTopLayer(): void; // tests only

// ── R-115-8 ─────────────────────────────────────────────────────────────
export function useDismiss(
  open: MaybeRefOrGetter<boolean>,
  getContent: () => HTMLElement | null | undefined,
  getTrigger: () => HTMLElement | null | undefined,
  options: { dismiss: () => void; focusOutside?: boolean },
): void;

// ── R-115-9 ─────────────────────────────────────────────────────────────
export interface PositionOptions {
  open: MaybeRefOrGetter<boolean>;
  getAnchor: () => HTMLElement | null | undefined;
  getContent: () => HTMLElement | null | undefined;
  side?: MaybeRefOrGetter<Side>; // default "bottom"
  align?: MaybeRefOrGetter<Align>; // default "center"
  offset?: MaybeRefOrGetter<number>;
  dir?: MaybeRefOrGetter<Direction | undefined>;
}
export function usePosition(options: PositionOptions): {
  side: Readonly<Ref<Side>>; // after flip
  align: Readonly<Ref<Align>>;
  engine: Readonly<Ref<PositionEngine>>;
  update(): void;
};
export function setPositionEngine(engine?: PositionEngine): void; // undefined = auto-detect

// ── R-115-10 ────────────────────────────────────────────────────────────
export function useAnchoredLayer(options: PositionOptions): {
  isPresent: Readonly<Ref<boolean>>;
  side: Readonly<Ref<Side>>;
  align: Readonly<Ref<Align>>;
  attrs: ComputedRef<{
    "data-state": "open" | "closed";
    "data-side": Side;
    "data-align": Align;
  }>;
};

// ── R-115-11 ────────────────────────────────────────────────────────────
export function useDelayedFlag(
  source: MaybeRefOrGetter<boolean>,
  options?: { delay?: number; minDuration?: number }, // 150 / 400
): Readonly<Ref<boolean>>;

// ── R-115-12 ────────────────────────────────────────────────────────────
export function useAnnouncer(): { announce(text: string): void };

// ── R-115-13 ────────────────────────────────────────────────────────────
export type StateValue = string | { [region: string]: StateValue };
export interface MachineEvent {
  type: string;
}
// MachineConfig<Ctx, Ev>, MachineNode, MachineTransition, MachineAction and
// UseMachineOptions keep their current exported names. Ev is inferred from the
// config's `on` keys.
export function createMachine<Ctx, Ev extends MachineEvent>(
  config: MachineConfig<Ctx, Ev>,
): Machine<Ctx, Ev>;
export function useMachine<Ctx, Ev extends MachineEvent>(
  machine: Machine<Ctx, Ev>,
  options?: UseMachineOptions<Ctx, Ev>, // { context?: Partial<Ctx>; onTransition?(state, event): void }
): {
  state: Readonly<Ref<{ value: StateValue; context: Ctx }>>;
  send(event: Ev): void; // unknown event type = compile error; no transition = ignored
  matches(value: StateValue): boolean;
};

// ── R-115-14 ────────────────────────────────────────────────────────────
export function restoreNativeChecked(
  input: HTMLInputElement | null | undefined,
  checked: boolean,
): void;
export function restoreNativeValue(
  input:
    | HTMLInputElement
    | HTMLTextAreaElement
    | HTMLSelectElement
    | null
    | undefined,
  value: string,
): void;
```

## Behavioural guarantees

| Guarantee                                                                                  | Source                                               |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------- |
| No function renders markup or imports a component, locale message, style or feature module | R-115-15; see [lint-boundary.md](./lint-boundary.md) |
| Listeners, timers and observers are released on `onScopeDispose`                           | All composables                                      |
| Only the top layer reacts to `Escape`, outside presses and outside focus                   | R-115-8, D-115-3                                     |
| Writes to a controllable value always emit, whether or not it is controlled                | R-115-3                                              |
| Events with no transition leave the state unchanged and do not call `onTransition`         | R-115-13                                             |

The detailed state rules are in [data-model.md](../data-model.md).
