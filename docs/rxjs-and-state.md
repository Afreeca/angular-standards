# RxJS & Reactive State

Conventions for Observables, Signals, and reactive data flow in Angular.

## Prefer Signals and `AsyncPipe` over manual subscription

Most of the time, data presented to a component as an Observable should be
passed on to the template **as an Observable** (or a Signal) — don't subscribe
manually.

- **`toSignal()`** converts an Observable to a Signal and handles
  subscribing/unsubscribing for you.
- The **`async` pipe** does the same in the template.
- Use RxJS operators (`map`, `filter`, …) to shape the data *before* it reaches
  the template.

```ts
// ✅ Good: toSignal handles subscribe + unsubscribe for you
@Component({
  template: `Coffee arriving in {{ coffeeEtaSeconds() }} seconds`,
})
export class CoffeeMachine {
  private readonly coffeeService = inject(CoffeeService);
  private readonly coffeeEtaMinutes = toSignal(this.coffeeService.getEta());
  protected readonly coffeeEtaSeconds = computed(() => this.coffeeEtaMinutes() * 60);
}

// ❌ Avoid: manual subscribe to render data — easy to leak, more boilerplate
export class CoffeeMachine implements OnInit, OnDestroy {
  coffeeEtaSeconds = 0;
  private sub?: Subscription;
  ngOnInit() {
    this.sub = this.coffeeService.getEta().subscribe((m) => (this.coffeeEtaSeconds = m * 60));
  }
  ngOnDestroy() { this.sub?.unsubscribe(); }   // forget this → memory leak
}
```

### `AsyncPipe` gotchas

- **Not-yet-emitted Observables read as `null`.** In an interpolation that shows
  nothing (usually fine), but when bound to a child input
  (`<show-user [user]="obs | async">`) the child is initialized with `null` even
  if the type system forbids it — often a null-reference bug. Guard with `@if`:

  ```html
  @if (obs | async; as user) {
    <show-user [user]="user"></show-user>
  }
  ```

- **Each `async` pipe creates its own subscription.** With a cold,
  non-multicast Observable this means multiple executions (even multiple HTTP
  requests). Use the pipe once and store the value with `@let`, or multicast
  (below).

## Signals

- **`signal`** — holds a value and notifies readers when it changes.
- **`computed`** — a derived signal; express derived state with it rather than
  recomputing manually. Recomputed when its inputs change.
- **`effect`** — runs when a signal it reads changes; use for side effects, not
  for deriving state.
- Prefer **signal-based inputs**: `readonly value = input<number>()` returns a
  reactive `Signal<number | undefined>`, unlike `@Input()` which has no
  automatic reactivity. Query content/children reactively too
  (`contentChildren`, `viewChild`) and derive with `computed`.

## If you must subscribe, clean up

When `AsyncPipe`/`toSignal` is genuinely infeasible and you call `.subscribe()`
in the component, you **must** unsubscribe. A subscriber is held on a list; with
no weak references, that list keeps the subscriber (and everything it references)
from being garbage-collected for as long as the list lives — for a service,
potentially forever.

- **Failing to unsubscribe usually causes a memory leak**, often a bad one.
- Exception: if the Observable has a fixed lifespan or completes in known time
  (e.g. `Observable.of(...)`), not unsubscribing won't leak. Unless you're
  *sure* it's safe, assume the burden is yours.

### Use `takeUntilDestroyed`

Prefer the `takeUntilDestroyed` operator (from `@angular/core/rxjs-interop`) for
subscriptions that need cleanup on component/directive destruction. Pass a
`DestroyRef` explicitly to avoid surprise runtime errors.

```ts
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class CoffeeMachine {
  private readonly destroyRef = inject(DestroyRef);
  // ...
  source$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(/* ... */);
}
```

### Don't track the `Subscription` object

Subscribing returns a `Subscription`, but **don't reference, assign, track, or
manually `unsubscribe()` it.** Always use `takeUntil` / `takeUntilDestroyed` to
clean up the underlying subscription instead.

## Services return cold Observables

Prefer returning **cold Observables** from the methods of services, injectables,
and similar widely-used classes; let the consumer decide when to subscribe.

## Operators

- Compose with **pipeable operators**: `source.pipe(...operators)`.
- **Extract common operator sequences into a new operator** with `pipe()` — even
  a one-off sequence can read better as a named operator function:

  ```ts
  function extractMachines(
    machineCache: Map<string, CoffeeMachine>,
  ): OperatorFunction<OfficeState, CoffeeMachine> {
    return (obs) =>
      obs.pipe(
        mergeMap((state) => state.machineIds),
        map((id) => machineCache.get(id)),
        filter((m) => m != null && !m.inMaintenanceMode),
      );
  }
  ```

- **Keep operator functions pure** — no side effects in `map`, `filter`, etc.
  Effects on the outside world belong in the **subscribe callback** (or the
  Observable's response), not inside operators.

  ```ts
  // ✅ Good: pure operators; the side effect lives in subscribe
  this.http.delete(url).pipe(
    map((rowCount) => rowCount > 0),
    catchError(() => of(false)),
  ).subscribe((ok) => alertUser(ok));

  // ❌ Avoid: mutating outside state inside an operator
  source.pipe(tap((v) => (this.currentValue = v))).subscribe();
  ```

- **Use `tap` for logging/debugging, not side effects.** `tap` is for observing
  the stream (e.g. `tap((v) => console.log(v))`); don't use it to change
  component state or the outside world — that belongs in `subscribe`.

### Avoid instantiating Observables directly

You rarely need to. The source usually comes from a library (Angular, XHR) or an
RxJS creation function (`timer`, `of`, `from`); most of the rest of the time you
want a `Subject` (both Observable and Observer). If you genuinely must wrap a
callback-based library, use `new Observable()` — **not** `Observable.create()`
(which has the wrong type).

### Avoid Observables inside subscription handlers

Don't call `mySubject.next(...)` from inside `myObs.subscribe(...)`. It decouples
the two, so RxJS loses control between the subscription firing and the `next`
call — leading to dropped errors, subscription leaks, and race conditions.
Compose with a pipe instead:

```ts
// GOOD
readonly myExposedObs = this.myObs.pipe(map((val) => foo(val)));
```

### Guard variadic operators

Operators that take a variable number of arguments (e.g. `zip`) may **never
complete or emit** if given an empty collection — often a bug. Add a guard
clause for the empty case before composing them.

## Observable properties

- **Initialize inline, in the declaration.** Reduces duplication and line count,
  removes the need for explicit typing, and keeps everything about the
  observable in one place.
- **Mark them `readonly`.** An observable represents change over time;
  reassigning it creates two "time axes" and complicates teardown.
- **Bind to the property directly in the template** (`{{ coffeeEta | async }}`),
  rather than through a getter/method — a method call runs every change-detection
  cycle, and a getter that only returns a field is contrary to accepted
  TypeScript style.
- **Use a type annotation instead of `asObservable()`** to expose a `Subject` as
  a plain `Observable` — the annotation has no runtime cost.

### Avoid creating new Observables after initialization

Don't bind a template to a function or getter that **creates** an Observable.
Each change-detection cycle calls it again, producing a *new* Observable
instance every time — which breaks subscribe/unsubscribe and hurts performance.
Create the Observable once, as an inline `readonly` property, and bind to it
directly.

```ts
// ❌ Avoid: getEta() builds a new Observable on every change-detection cycle
@Component({ template: `ETA: {{ getEta() | async }}` })
class CoffeeMachine {
  constructor(private readonly svc: CoffeeService) {}
  getEta() { return this.svc.getEta().pipe(map((m) => m * 60)); }
}
// (a getter — `get eta()` — is the same trap in disguise)

// ✅ Good: built once; template binds to the property
@Component({ template: `ETA: {{ coffeeEta | async }}` })
class CoffeeMachine {
  private readonly svc = inject(CoffeeService);
  readonly coffeeEta = this.svc.getEta().pipe(map((m) => m * 60));
}
```

## Multicasting

For Observables that complete (e.g. HTTP requests), avoid multiple-subscription
problems by multicasting:

```ts
readonly coffeeEta = this.coffeeMaker.getEta().pipe(
  /* ...operators... */
  shareReplay({ bufferSize: 1, refCount: true }),
);
```

- **Use the config-based `shareReplay({ bufferSize: 1, refCount: true })`**, not
  `shareReplay(1)`: with `shareReplay(1)` the source keeps being observed even
  after all subscribers unsubscribe (possibly beyond the component's lifetime),
  which leaks.
- `publishReplay(1)` + `refCount()` achieves the same effect.

## State management

Choose the **smallest** tool that holds the state:

1. **Local component state → signals.** A `signal` for a value, `computed` for
   derived state, `effect` only for side effects. No library needed.
2. **Shared, read-mostly state → a `providedIn: 'root'` service exposing
   signals** (or a cold Observable). Keep the writable signal private; expose a
   `readonly` signal or an `asReadonly()` view.
3. **Complex async / event-heavy flows → RxJS** in the service, surfaced to
   components via `toSignal`/`AsyncPipe`.
4. **Large cross-feature state → a signal store** (e.g. NgRx SignalStore) only
   when the app genuinely needs it — don't reach for a global store by default.

```ts
// ✅ Good: service owns the state; writes are encapsulated
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly itemsSignal = signal<readonly CartItem[]>([]);
  readonly items = this.itemsSignal.asReadonly();
  readonly total = computed(() => this.items().reduce((n, i) => n + i.price, 0));

  add(item: CartItem): void {
    this.itemsSignal.update((items) => [...items, item]);  // new array, immutable
  }
}
```

- **One source of truth** per piece of state; derive everything else.
- **Mutate through methods**, not by exposing a writable signal/subject.
- Keep state **immutable** (see
  [coding-standards.md](coding-standards.md#immutability--change-detection)) so
  `OnPush` and `computed` react correctly.

## Testing Observables

- **Don't put assertions inside `subscribe` callbacks** — the test can pass when
  it should fail if the callback never runs. Keep `expect` outside, or use
  `firstValueFrom` in an `async` test:

  ```ts
  const value = await firstValueFrom(myObservable);
  expect(value).toBe(600613);
  ```

- To assert a **sequence**, pipe through `take(n)` then `toArray()` and await
  `firstValueFrom`.

## Immutability & change detection

With `OnPush`, Angular detects changes by **reference**, so always produce new
objects/arrays (spread, `map`, `filter`) rather than mutating in place. See
[coding-standards.md](coding-standards.md#immutability--change-detection).
