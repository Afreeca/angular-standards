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

- **Don't mix `await` and `.then()`** chaining in the same flow — pick one style
  (prefer `async`/`await`).
- **Don't over-use async functions.** An `async` function always returns a
  promise and schedules a microtask; don't wrap synchronous logic in one
  needlessly.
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

## Imports & file structure

- Order imports consistently (and alphabetically within groups).
- Keep a module's **public surface small**; export only what is used elsewhere.
- Follow a predictable in-file order (see
  [coding-standards.md](coding-standards.md#file-structure)).
