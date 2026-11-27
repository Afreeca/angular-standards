# TypeScript Practices

General TypeScript conventions for clear, safe, maintainable code. Aligned with
the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

Each rule below gives the **why**, and a ✅/❌ example where it helps.

---

## Naming & declarations

**Why:** names are the cheapest documentation — a good name removes the need for
a comment.

```ts
// ✅ Good: the name says what it is
readonly cardHeaderWidth = 200;

// ❌ Avoid: redundant suffix adds nothing over the type
readonly tooltipData: TooltipData = ...;   // just `tooltip`
```

- `UpperCamelCase` for types/classes/enums/interfaces.
- `lowerCamelCase` for variables/functions/methods/properties.
- `CONSTANT_CASE` for module-level and truly-immutable `static readonly` values.

## Variables & statements

**Why:** `const`/`let` are block-scoped and predictable; `var` is
function-scoped and causes subtle bugs.

```ts
// ✅ Good
const total = sum(items);   // never reassigned
let page = 1;               // reassigned later

// ❌ Avoid
var total = sum(items);     // var scoping is surprising
let a = 1, b = 2;           // one variable per declaration
```

- Control-flow statements use **braced blocks**; a one-line `if` may omit them.

```ts
// ✅ Good
if (user) {
  greet(user);
}
if (x) x.doFoo();           // one-liner may skip braces

// ❌ Avoid
if (x)
  doSomethingLong(x);       // body on its own line needs braces
```

- **`switch` must have a `default`** (even empty), placed last; cases must not
  fall through.

## Equality & coercion

**Why:** strict equality avoids surprising type juggling; explicit checks make
intent obvious.

```ts
// ✅ Good
if (foo) { ... }            // foo: Thing | null — implicit truthiness is fine
if (count === 0) { ... }

// ❌ Avoid
if (!!foo) { ... }          // redundant boolean coercion
if (level) { ... }          // enum must be compared explicitly:
if (level !== SupportLevel.NONE) { ... }   // ✅
```

Always use `===` / `!==`.

## Classes

**Why:** narrow visibility and immutability make a class easier to reason about
and safer to change.

```ts
// ✅ Good
@final
class GameShow {
  // readonly: can't be reassigned
  private readonly name: string;
  // readonly on the ref only — array contents can still change:
  private readonly questions: string[] = [];
  // readonly modifier on the type blocks mutation too:
  private readonly pastWinners: readonly string[] = [];

  constructor(name: string) {
    this.name = name;
  }
}

// ❌ Avoid
class GameShow {
  name: string;              // public by default — leaks internals
}
```

- **Use the `class` keyword** (not ES5 prototype chains).
- **Prefer limited visibility.** Keep a class module-scoped if it isn't needed
  outside its file. Members are public by default — mark them `private` /
  `protected` unless they must be public. A useful test: *does this class need to
  be constructed outside this file?*
- **Use `@final`** when a class wasn't designed to be subclassed ("design for
  inheritance or prohibit it").
- **`readonly`** is shallow — it blocks reassignment, not mutation of a
  non-primitive's contents. Use `readonly T[]` / `Readonly<T>` for shallow
  immutability, or `Object.freeze` at runtime.
- **Don't reference parameter properties from inline field initializers** (it's
  unsafe). In Angular, prefer `inject()` over injected parameter properties.

## Data objects — interface vs class

**When to use which** for a plain bag of data:

| Choose | When | Why |
|---|---|---|
| **`interface`** | most data shapes | disappears from output JS — smallest |
| **class w/ public members** | you need `instanceof`, default values, or methods | a middle ground, heavier than an interface |
| **value type** | you need value-equality or `Map`/`Set` keys | interned, immutable, `Foo.of(1) === Foo.of(1)` |

```ts
// ✅ Good: interface for plain data
interface Point { x: number; y: number; }

// ✅ Also fine: class when you want instanceof / defaults / methods
class Point { x = 0; y = 0; distanceTo(o: Point) { ... } }
```

Don't over-engineer encapsulation you don't need (YAGNI) — moving from a simple
class to a richer one later is trivial.

## Types & assertions

**Why:** assertions silence the compiler without any runtime check, so they can
crash at runtime.

```ts
// ✅ Good: narrow with a type guard
function isUser(x: unknown): x is User {
  return x != null && typeof (x as User).id === 'string';
}
if (isUser(value)) { use(value.id); }

// ❌ Avoid
const user = value as User;   // no runtime check — may crash
const id = maybe!.id;         // non-null assertion is banned
```

- Always **annotate return types** on exported functions/methods.
- Don't use `Object` wrapper types (`String`, `Number`) — use `string`, `number`.
- Use **explicit conversions** (`String(x)`, `Number(x)`), not implicit coercion.
- In `catch`, type the error as **`unknown`** and narrow it.

## Enums

**Why:** make illegal states unrepresentable and force new cases to be handled.

```ts
enum SupportLevel { NONE, BASIC, ADVANCED }

// compare explicitly, never coerce to boolean
if (level === SupportLevel.NONE) { ... }
```

## Strict null checks, `?.` and `??`

**Why:** `?.` and `??` express "missing" precisely; `||` also triggers on `0`,
`''`, and `false`.

```ts
// ✅ Good
const name = user?.profile?.name ?? 'Anonymous';

// ❌ Avoid
const name = user && user.profile && user.profile.name || 'Anonymous';
//                                                       ^ '' / 0 fall through wrongly
```

Narrow before dereferencing; don't assert non-null. Note `a?: T` (may be absent)
differs from `a: T | null` (present but null).

## Exhaustiveness checks

**Why:** adding a new case becomes a **compile error** until it's handled —
the compiler watches your back.

```ts
function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle': return Math.PI * shape.r ** 2;
    case 'square': return shape.side ** 2;
    default:       return assertNever(shape);   // ❌ compile error if a kind is unhandled
  }
}
function assertNever(value: never): never {
  throw new Error(`Unexpected: ${value}`);
}
```

## Promises & async

**Why:** one consistent style reads better and avoids dropped errors.

```ts
// ✅ Good: await + try/catch/finally
async function load(): Promise<void> {
  await init();
  try {
    const resp = await fetchValue();
    handle(resp);
  } catch (error) {
    handleError(error);
  } finally {
    cleanup();
  }
}

// ❌ Avoid: mixing await with .then()/.catch()/.finally()
async function load(): Promise<void> {
  await init();
  await fetchValue().then(handle).catch(handleError).finally(cleanup);
}
```

- Plain `.then()` is still fine where there's no `await` to mix with (e.g. a
  function that just returns a chained promise, or inside `Promise.all([...])`).
- **Don't over-use `async`** — it always returns a promise and schedules a
  microtask; don't wrap synchronous logic in one.
- Support cancellation with **`AbortSignal`**, not ad-hoc flags.

## Iteration

**Why:** `for...of` reads clearly and allows `await`/`break`/`continue`;
`map`/`filter` avoid mutation.

```ts
// ✅ Good
for (const item of items) { process(item); }
const names = users.map((u) => u.name);

// ❌ Avoid
items.forEach((item) => process(item));   // can't await/break
```

## `this`

**Why:** `this` in a torn-off callback isn't what you expect.

```ts
// ✅ Good: arrow preserves `this`
button.addEventListener('click', () => this.handleClick());

// ❌ Avoid: `this` is lost
button.addEventListener('click', this.handleClick);
```

Don't reference static members via `this` — use the class name.

## Comments & JSDoc

**Why:** docs are the contract of how your code must behave; write for humans
first.

```ts
// ✅ Good: documents an export; says what the method does (verb, 3rd person)
/** Posts the request to start brewing. */
export function brew(amountLitres: number): Promise<void> { ... }

// ❌ Avoid: restates the name/type, adds nothing
/** @param fooService The Foo service. */
```

- **Document all top-level exports**, and any member (public or not) whose
  purpose isn't obvious from its name. *Exception:* tooling-only exports like
  `@NgModule` classes.
- **All classes/interfaces/records must be documented** — not just exported ones.
- `@param`/`@return` only when they add information beyond the name and type.
- Method descriptions begin with a **verb phrase in the third person**
  ("Returns the…").

## Imports & file structure

- Order imports consistently (alphabetical within groups).
- **Rename imports** to resolve collisions, or for clarity when a bare name is
  unclear/long (`import { from as observableFrom } from 'rxjs';`).
- Keep a module's **public surface small** — export only what's used elsewhere.
- Follow a predictable in-file order (see
  [coding-standards.md](coding-standards.md#file-structure)).
