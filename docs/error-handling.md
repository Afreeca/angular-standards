# Error Handling

How to raise, propagate, and recover from errors in TypeScript and Angular. For
the *wording* of messages, see [error-messages.md](error-messages.md).

## Throw `Error`, never a bare value

```ts
// ✅ Good
throw new Error('Coffee machine is out of water.');

// ❌ Avoid: loses the stack trace and breaks `instanceof`
throw 'out of water';
throw { code: 42 };
```

Throw an `Error` (or a subclass). Only `Error` objects carry a stack trace.

## Custom error types for cases callers handle

When a caller needs to **react differently** to a failure, give it a named
subclass to catch — don't make callers parse message strings.

```ts
// ✅ Good
class OutOfWaterError extends Error {
  constructor() {
    super('Coffee machine is out of water.');
    this.name = 'OutOfWaterError';
  }
}

try {
  await brew();
} catch (error) {
  if (error instanceof OutOfWaterError) {
    promptRefill();
  } else {
    throw error;          // rethrow what you don't handle
  }
}
```

## `catch` gives you `unknown` — narrow it

```ts
// ✅ Good
try {
  risky();
} catch (error) {         // error: unknown
  if (error instanceof Error) {
    log(error.message);
  } else {
    log(`Non-error thrown: ${String(error)}`);
  }
}
```

Never type a catch variable as `any`. Narrow with `instanceof` before use.

## Handle or propagate — never swallow

```ts
// ❌ Avoid: silent empty catch hides real failures
try { save(); } catch {}

// ✅ Good: handle meaningfully, or let it propagate
try {
  save();
} catch (error) {
  telemetry.recordError(error);
  throw error;            // caller still learns it failed
}
```

- An empty `catch` is almost always a bug. If an error really is ignorable, add a
  comment saying why.
- Don't catch an error only to rethrow a vaguer one — you lose context. If you
  wrap, set `cause`: `throw new Error('Checkout failed', { cause: error });`.

## Fail fast on programmer errors

Distinguish **programmer errors** (bugs — bad arguments, invariant violations)
from **operational errors** (expected runtime conditions — network down, input
invalid).

- Programmer errors: assert/throw immediately so they surface in development.
  ```ts
  if (amountLitres <= 0) {
    throw new Error(`amountLitres must be positive, got ${amountLitres}`);
  }
  ```
- Operational errors: handle gracefully and recover (retry, fallback, user
  message).

## Async & promises

- In `async` code use `try/catch/finally`; don't mix with `.then().catch()`
  (see [typescript.md](typescript.md#11-promises--async)).
- **Never leave a promise floating** — an unhandled rejection is a silent error.
  `await` it, `return` it, or explicitly `void` it with a comment.

## RxJS error handling

- Handle stream failures with **`catchError`**, returning a fallback Observable;
  don't let an error tear down a long-lived stream you need to keep alive.
  ```ts
  this.http.get<Eta>(url).pipe(
    catchError((error) => {
      this.telemetry.recordError(error);
      return of(DEFAULT_ETA);        // recover with a fallback
    }),
  );
  ```
- Remember an Observable **error terminates the stream** — if you need it to
  survive, `catchError` *inside* a `switchMap`/`mergeMap` so only the inner
  stream fails.
- Keep error side effects (logging) in `catchError`/`subscribe`, not in `tap` or
  pure operators (see
  [rxjs-and-state.md](rxjs-and-state.md#operators)).

## Angular-specific

- Provide a global **`ErrorHandler`** to centralize uncaught-error reporting
  (telemetry, user-facing toast) instead of scattering `try/catch` everywhere.
- Surface failures to users through UI state (an error signal/branch in the
  template), not `alert()` or a swallowed console log.
- Don't expose raw error details (stack traces, internal messages) in the UI —
  log the detail, show the user an actionable message
  ([error-messages.md](error-messages.md)).
