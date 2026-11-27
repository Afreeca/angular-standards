# RxJS & Reactive State

Conventions for Observables, Signals, and reactive data flow in Angular.

## Prefer Signals and `AsyncPipe` over manual subscription

- **Don't subscribe directly** in components for values you render. Use
  **`toSignal()`** or the **`async` pipe** in the template — both handle
  subscribing and unsubscribing for you.
- Reach for a manual `subscribe()` only for genuine side effects (not for data
  that is simply displayed), and when you do, **always clean it up**.

```ts
@Component({
  template: `Coffee arriving in {{ coffeeEtaSeconds() }} seconds`,
})
export class CoffeeMachine {
  private readonly coffeeService = inject(CoffeeService);
  private readonly coffeeEtaMinutes = toSignal(this.coffeeService.getEta());
  protected readonly coffeeEtaSeconds = computed(() => this.coffeeEtaMinutes() * 60);
}
```

## Signals

- **`signal`** — a reactive primitive that holds a value and notifies readers
  when it changes.
- **`computed`** — a derived signal, recomputed when its inputs change.
- **`effect`** — runs a function whenever a signal it reads changes; use for
  side effects, not for deriving state.
- Prefer **signal-based inputs**: `readonly value = input<number>()` returns a
  reactive `Signal<number | undefined>`, unlike `@Input()` which has no
  automatic reactivity.

## Clean up subscriptions

If you must subscribe manually, unsubscribe to avoid memory leaks. Options, in
rough order of preference:

1. `toSignal()` / `async` pipe (no manual teardown needed).
2. `takeUntilDestroyed()`.
3. Store the `Subscription` and unsubscribe in `ngOnDestroy`.

## Observables from services

- Services should generally **return cold Observables** and let the consumer
  decide when to subscribe.
- **Don't instantiate Observables directly** inside subscription handlers, and
  avoid nesting subscriptions — compose with operators (`switchMap`,
  `mergeMap`, `concatMap`) instead.
- **Initialize Observable properties inline** where possible, rather than
  reassigning them after component/directive initialization.

## Operators

- Use the **`pipe()`** function to compose operators; write custom operators as
  functions that take and return an Observable.
- **Keep operator functions pure** — no side effects inside `map`, `filter`,
  etc. Use `tap` for logging/side effects, and keep it clearly separate.
- Annotate Observable properties with an explicit type where it aids clarity.

## Multicasting

- Understand hot vs. cold Observables. Use multicasting operators
  (`share`, `shareReplay`) deliberately.
- Use **`shareReplay` with caution** — be explicit about buffer size and
  `refCount` to avoid leaking subscriptions or replaying stale values.

## Immutability & change detection

See [coding-standards.md](coding-standards.md#immutability--change-detection).
With `OnPush`, Angular detects changes by **reference**, so always produce new
objects/arrays (spread, `map`, `filter`) rather than mutating in place.
