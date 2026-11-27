# TypeScript Practices

General TypeScript conventions for writing clear, safe, maintainable code.
These are widely-held industry best practices, aligned with the official
[TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

## Naming & declarations

- Names must **carry meaning**. Avoid redundant suffixes (`tooltipData` → `data`
  when the type already says it is tooltip data).
- `UpperCamelCase` for types, classes, enums, interfaces.
- `lowerCamelCase` for variables, functions, methods, properties.
- `CONSTANT_CASE` for module-level and `static readonly` constants.
- Don't abbreviate in ways that lose meaning.

## Visibility & immutability

- Declare the **narrowest visibility** that works: `private` by default,
  `protected` only when a subclass or template needs it, `public` only for the
  intended API.
- Mark properties **`readonly`** whenever they are assigned once and never
  reassigned. Prefer immutable data.
- Prefer deeply immutable structures (`ReadonlyArray<T>`, `readonly` fields)
  for shared state.
- Don't create member fields that are only used in the constructor — scope them
  to the constructor body instead.

## Classes

- **Use the `class` keyword** to create classes — not ES5-style prototype chains.
- **Prefer limited visibility.** Keep a class module-scoped if it isn't needed
  outside its file. A useful test: *does this class need to be constructed
  outside this file?* For members, use `private`/`protected` to restrict
  visibility as much as possible — members are public by default, so don't leave
  them public unless they need to be.
- **Use `@final` when possible.** "Design for inheritance or prohibit it." If a
  class wasn't explicitly designed to be subclassed, mark it `@final` so that
  subclassing requires a deliberate conversation.
- **Mark properties `readonly`** whenever possible to prevent reassignment. Note
  `readonly` is shallow — it stops the property being reassigned but does not
  freeze a non-primitive's contents (`readonly items: readonly string[]` is
  needed to block array mutation). `Readonly<T>` gives shallow compile-time
  immutability; `Object.freeze` gives shallow runtime immutability. For truly
  immutable `static` constants, use `CONSTANT_CASE`.
- **Don't reference parameter properties from inline field initializers** — it's
  unsafe. In Angular, prefer the `inject()` function over injecting parameter
  properties.

## Data objects

For a plain bag of data, choose deliberately:

- **Interface** — disappears entirely from the output JS (smallest). Preferred
  for most data shapes. (One caveat: structural typing can limit some
  whole-program optimizations and grow output size in heavily-optimized builds.)
- **Class with public members** — a middle ground; lets you use `instanceof`,
  provide default values/initializers in the constructor, and add methods. Still
  heavier than an interface. Don't over-engineer encapsulation you don't need
  (YAGNI) — moving from a simple class to a richer one later is trivial.
- **Value type** — interned instances with value-equality semantics (two equal
  values compare `===`), usable as `Map`/`Set` keys, and immutable. Immutability
  often leads to cleaner code.

## Types

- **Always annotate return types** on exported functions and methods.
- Prefer **interfaces and plain object literals** over classes for simple data
  ("POD"/"struct") objects — classes with getters/setters add boilerplate and
  code size for no benefit.
- Prefer interfaces over type-literal aliases for object shapes that are
  extended or implemented.
- Don't use the `Object` wrapper types (`String`, `Number`, `Boolean`) — use the
  primitives (`string`, `number`, `boolean`).
- Use **explicit conversions** for primitives (`String(x)`, `Number(x)`), not
  implicit coercion.

### Type & non-null assertions

- **Avoid type assertions (`x as T`) and non-null assertions (`y!`).** They only
  silence the compiler and insert no runtime check, so they can crash at
  runtime. Trailing non-null casts are banned.
- When you must assert, prefer a checked helper (a runtime "exists" assertion)
  over a bare `!`.

### Error handling

- In `catch`, type the error as **`unknown`** and narrow it, rather than
  assuming a shape.
- Instead of repeatedly casting an error, write a **user-defined type guard**
  (`function isFooError(e: unknown): e is FooError`).

## Enums

- Prefer string-valued or plain `const` unions where they are clearer.
- Use TypeScript `enum` types deliberately; understand ordinal vs. non-ordinal
  (Closure-style) enums and how they are reflected.
- Prefer exhaustiveness checks over open-ended `switch` on an enum (see below).

## Strict null checks

- Enable `strictNullChecks`. Treat `null` and `undefined` as distinct and
  explicit.
- **Narrow** before dereferencing; let the compiler prove non-nullability rather
  than asserting it.
- **Optional chaining (`?.`)** reads a property/calls a method only when the base
  is non-nullish — prefer it over manual `&&` guards.
- **Nullish coalescing (`??`)** falls back only on `null`/`undefined`, unlike
  `||` which also falls back on `0`, `''`, and `false`. Prefer `??` when you mean
  "missing", not "falsy".
- Understand **nullable vs. optional**: `?` on a property (may be absent) is
  distinct from a `T | null` type (present but null).

## Exhaustiveness checks

Make `switch` statements over unions/enums exhaustive so that adding a new case
is a compile error until it is handled:

```ts
function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.r ** 2;
    case 'square':
      return shape.side ** 2;
    default:
      // Compile error if a new Shape kind is added and not handled here.
      return assertNever(shape);
  }
}

function assertNever(value: never): never {
  throw new Error(`Unexpected: ${value}`);
}
```

## Promises & async

- **Don't mix `await` and `.then()`** chaining in the same flow — prefer `await`
  with `try`/`catch`/`finally`, which reads better:

  ```ts
  async function asyncFunc(): Promise<void> {
    await anotherAsyncFunc();
    try {
      const resp = await getValueAsyncFunc();
      handleResponse(resp);
    } catch (error) {
      handleError(error);
    } finally {
      alwaysDoThis();
    }
  }
  ```

  Plain `.then()` chaining is still acceptable where there's no `await` to mix
  with (e.g. a function that just returns a chained promise, or inside a
  `Promise.all([...])` where an inline `async` IIFE would be noisier).
- **Don't over-use async functions.** An `async` function always returns a
  promise and schedules a microtask; don't wrap synchronous logic in one
  needlessly.
- Be aware of **`await` operator precedence** — in expressions it can bind in
  non-obvious ways; parenthesize when in doubt.
- Support **cancellation** with `AbortSignal` where an operation can be
  abandoned, rather than ad-hoc cancel flags.

## `this`

- Be careful with `this` in callbacks — prefer arrow functions, or bind
  explicitly, so `this` refers to what you expect.
- Don't reference static members through `this` (`this.staticField`); static
  fields are inherited and this is surprising. Reference them through the class.

## Iteration

- Prefer **`for...of`** over `Array.prototype.forEach` for readability and to
  allow `await`/`break`/`continue`.
- For transformations, prefer `map` / `filter` / `reduce` that return new arrays
  over mutating in place.

## Variables & statements

- **Use `const` and `let`, never `var`.** Default to `const`; use `let` only when
  the variable is reassigned. `const`/`let` are block-scoped; `var` is
  function-scoped and causes subtle bugs.
- **One variable per declaration** — not `let a = 1, b = 2;`.
- Never use a variable before its declaration.
- **Control-flow statements use braced blocks** (`if`/`else`/`for`/`while`/…),
  even for a single statement; the first statement starts on its own line. A
  one-line `if` may omit the block (`if (x) x.doFoo();`).
- Avoid assignment inside control statements (it reads like a mistaken `==`).
- **`switch` must have a `default`** group (even if empty), placed last, and
  non-empty cases **must not fall through**.

## Equality & coercion

- Use **`===` / `!==`** (strict equality).
- Don't add explicit boolean coercions (`!!foo`) in conditions that already
  coerce — write `if (foo)`, not `if (!!foo)`.
- **Enum values must not be implicitly coerced to booleans** — compare them
  explicitly with a comparison operator.

## Comments & JSDoc

- **Document all top-level exports of a module** with `/** JSDoc */` comments, to
  communicate information to users of your code. Also document any property or
  method (exported/public **or not**) whose purpose isn't immediately obvious
  from its name, as judged by your reviewer.
  - *Exception:* symbols exported only to be consumed by tooling (e.g.
    `@NgModule` classes) don't require comments.
- **All classes, interfaces, and records must be documented** with a description
  and any relevant tags (template parameters, implemented interfaces,
  visibility) — this applies to *all* classes, not just exported ones. Textual
  descriptions may be omitted on a constructor.
  - With the `class` keyword, don't use `@constructor`/`@extends`; `@extends` is
    only for an `@interface`/`@record` subclass that avoids the `extends`
    keyword.
- **Write for humans first.** Explain *why*, not *what* the code plainly says.
- Method descriptions begin with a **verb phrase in the third person** —
  "Returns the …", as if preceded by an implied "This method…".
- **Make comments that add information.** Don't restate a parameter's name and
  type; `@param`/`@return` lines are only needed when they add something, and may
  be omitted when obvious from the name and type signature.
- Document **parameter properties** with JSDoc `@param`.
- Line-wrapped block tags are indented four spaces; don't line up (or indent) a
  wrapped `@desc`/`@fileoverview` description.
- Use **"parameter-name" comments** (`doFoo(/* retries= */ 3)`) when the call
  site doesn't make an argument's meaning clear — or better, refactor the method
  to take a destructured options object.

## Imports & file structure

- Order imports consistently (and alphabetically within groups).
- **Rename imports** to fix name collisions (namespace import or
  `import { X as Y }`), or for clarity when a bare name is unclear or long (e.g.
  RxJS's `from` → `observableFrom`).
- Keep a module's **public surface small**; export only what is used elsewhere.
- Follow a predictable in-file order (see
  [coding-standards.md](coding-standards.md#file-structure)).
