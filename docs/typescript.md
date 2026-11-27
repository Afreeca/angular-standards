# TypeScript Practices

General TypeScript conventions for clear, safe, maintainable code. Aligned with
the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

Each rule gives the **why**, and a ✅/❌ example where it helps. Sections are
numbered so they can be referenced directly (e.g. §7.3).

---

## 1. Source files

### 1.1 File names & structure

- File names are lower case. The base TS/JS style guide uses `snake_case`, but
  **Angular projects use `kebab-case`** (dashes) — follow the Angular convention
  here. A file exporting one main symbol is named after it
  (`analytics-logger.ts` → `AnalyticsLogger`). No dots in the basename.
- A source file is, in order: (1) license/copyright if required, (2) `@fileoverview`
  JSDoc if useful, (3) imports, (4) the implementation. Separate each with one
  blank line.

### 1.2 Test files

- A test file sits **beside** the file it tests: `foo.ts` → `foo.spec.ts` (or
  `foo.test.ts` — pick one per project and keep it consistent).
- Test-only helpers live in the test file or a `testing/` subfolder, never
  shipped in production code.

### 1.3 File encoding

- Files are **UTF-8**.
- Use the actual Unicode character (`∞`, `→`) rather than an escape where it
  reads clearly; use escapes (`∞`) only for non-printable characters, and
  add a comment.

### 1.4 Declaration files (`.d.ts`)

- Prefer real `.ts` source over hand-written `.d.ts`. Write a declaration file
  only to type an external JS dependency that ships none.

---

## 2. Imports & exports

### 2.1 Named vs namespace imports

```ts
// ✅ Good: named imports — tree-shakeable, explicit
import { map, filter } from 'rxjs/operators';

// ✅ Also fine: namespace import when a module exports many symbols you group
import * as path from 'path';

// ❌ Avoid: default-importing a whole module just to reach one symbol
import rxjs from 'rxjs';
```

- Prefer **named imports** for a few symbols.
- Use a **namespace import** (`import * as`) when a module has many exports and
  the namespace prefix aids readability (`path.join`).
- Don't mix a default import and named imports from the same module in a
  confusing way.

### 2.2 Renaming imports

Rename to resolve a collision, or when a bare name is unclear or too generic:

```ts
import { from as observableFrom } from 'rxjs';
import { Component as MatComponent } from './material';
```

### 2.3 Global symbol import

Don't rely on globals that aren't imported. Import what you use so the
dependency is explicit and the symbol is typed.

### 2.4 Exports

- Use **named exports** only. **Avoid `export default`** — it makes a symbol
  harder to find, refactor, and re-export, and lets each importer rename it
  silently.

  ```ts
  // ✅ Good
  export class AnalyticsLogger {}

  // ❌ Avoid
  export default class {}
  ```
- Keep a module's **public surface small** — export only what's used elsewhere.
- Order imports alphabetically within groups (external, then internal).

---

## 3. Variables & declarations

### 3.1 Local variable declaration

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

- Prefer `const`; use `let` only when you reassign. Never `var`.
- **One variable per declaration.**

### 3.2 Array literals

```ts
// ✅ Good
const names = ['Ada', 'Alan'];
const copy = [...names];

// ❌ Avoid
const a = new Array(3);        // confusing: length vs element
const b = Array(1, 2, 3);      // use a literal
```

- Use `[]`, not the `Array` constructor (`new Array(2)` is `[undefined,
  undefined]` but `new Array(2, 3)` is `[2, 3]` — confusing). For a sized array
  use `Array.from<number>({length: 5}).fill(0)`.
- Don't leave holes (`[1, , 3]`).
- **Don't define non-numeric properties on an array** (other than `length`) —
  use a `Map` or object instead.

### 3.3 Object literals

```ts
// ✅ Good
const user = { id, name };     // shorthand when key === variable
const next = { ...user, name: 'New' };

// ❌ Avoid
const o = new Object();
```

- Use `{}`, not the `Object` constructor.
- Use property **shorthand** and **method shorthand** where available.
- Don't mix quoted and unquoted keys in the same literal.

### 3.4 Spread syntax

- Prefer spread for shallow copies and merges (`[...arr]`, `{...obj}`). It's
  clearer than `Object.assign`/`concat` and keeps immutability (see
  [coding-standards.md](coding-standards.md#immutability--change-detection)).
- Spreading `null`/`undefined` into an object is safe (`{...maybe}`); into an
  array it throws — guard first.

### 3.5 Object destructuring

```ts
// ✅ Good
const { id, name = 'Anon' } = user;
function draw({ x, y }: Point) { ... }

// ❌ Avoid: deep destructuring that hurts readability
const { a: { b: { c } } } = obj;
```

Use destructuring for parameters and multiple returns; keep it shallow (a
single level of unquoted shorthand — no deep nesting or computed keys in
parameter destructuring). For an optional destructured parameter, default the
**whole** pattern to `{}`/`[]` and put field defaults on the left-hand side
(`function f({str = 'x'}: Opts = {})`), not on the right. Prefer **object**
destructuring over array destructuring when unpacking into parameters/returns —
it lets you name each element and give it its own type.

---

## 4. Naming

**Why:** names are the cheapest documentation — a good name removes the need for
a comment.

```ts
// ✅ Good: the name says what it is
readonly cardHeaderWidth = 200;

// ❌ Avoid: redundant suffix adds nothing over the type
readonly tooltipData: TooltipData = ...;   // just `tooltip`
```

- `UpperCamelCase` — types, classes, enums, interfaces, decorators, type params.
- `lowerCamelCase` — variables, functions, methods, properties, parameters.
- `CONSTANT_CASE` — module-level and truly-immutable `static readonly` values.
- **No Hungarian notation**, no `_`-prefixed privates (use `private`), no `$`
  except where a library convention requires it.
- Name by **role**, not type (`tooltip`, not `tooltipData`). Don't abbreviate
  unfamiliarly.

---

## 5. Functions

### 5.1 Prefer function declarations for named functions

```ts
// ✅ Good: hoisted, named in stack traces
function computeTotal(items: Item[]): number { ... }

// ❌ Avoid: anonymous function assigned to a const for a top-level named fn
const computeTotal = function (items: Item[]): number { ... };
```

### 5.2 Exported functions

- **Always annotate the return type** of an exported function/method.
- Document every exported function (§9).

### 5.3 Nested functions

Functions nested inside other functions are fine for local helpers, but if a
nested function grows or is reused, hoist it to module scope.

### 5.4 Don't use function expressions (use arrows)

For callbacks and inline functions, prefer **arrow functions** over `function`
expressions — they're terser and lexically bind `this`.

```ts
// ✅ Good
const doubled = nums.map((n) => n * 2);

// ❌ Avoid
const doubled = nums.map(function (n) { return n * 2; });
```

### 5.5 Arrow function bodies

```ts
// ✅ Good: expression body when returning a value
const names = users.map((u) => u.name);

// ✅ Good: block body (with braces) when you need statements
const ids = users.map((u) => {
  log(u);
  return u.id;
});

// ❌ Avoid: block body that just returns — use an expression body
const names = users.map((u) => { return u.name; });
```

Wrap an object-literal return in parens: `(u) => ({ id: u.id })`.

**Use a concise body only when the return value is actually used.** When it
isn't, use a block body (or the `void` operator) so the arrow doesn't silently
leak a value into a `void`-typed slot:

```ts
// ❌ Avoid: concise body leaks a return value into a void callback
myPromise.then((v) => console.log(v));

// ✅ Good: block body (return type is void, no leak)
myPromise.then((v) => { console.log(v); });
```

### 5.6 Rebinding `this`

**Why:** `this` in a torn-off callback isn't what you expect.

```ts
// ✅ Good: arrow preserves `this`
button.addEventListener('click', () => this.handleClick());

// ❌ Avoid: `this` is lost; and don't rebind manually
button.addEventListener('click', this.handleClick);
const self = this;             // ❌ no `const self = this`
button.addEventListener('click', function () { self.handleClick(); });
```

Don't reference static members via `this` — use the class name.

### 5.7 Passing arrow functions as callbacks

Prefer passing an arrow that calls the method (`() => this.foo()`) over passing
`this.foo` directly, so `this` stays bound and extra arguments aren't forwarded
by accident.

### 5.8 Arrow functions as properties

A class field initialized to an arrow (`handleClick = () => {...}`) binds `this`
per instance — useful for event handlers, but costs one closure per instance.
Use a normal method when `this` binding isn't needed.

### 5.9 Event handlers

```ts
// ✅ Good: bound handler, no accidental args passed on
@Component({ template: `<button (click)="onClick()">` })
class C { onClick() { ... } }
```

In templates, call the handler explicitly (`(click)="onClick($event)"`). In
plain DOM, pass an arrow.

### 5.10 Prefer rest/spread; keep functions small

- Use a **rest parameter** (`...args`) instead of the `arguments` object; it must
  be last, with no space after `...`, and never named `var_args`. Never shadow
  the built-in name `arguments`.
- Use **function spread** (`fn(...array)`) instead of `Function.prototype.apply`.
- **Write small, focused functions.** There's no hard limit, but past ~40 lines,
  or when a function has several nesting levels / blocks that each need a comment
  / handles many exception types, consider breaking it up.

---

## 6. Literals & coercion

### 6.1 Primitive literals

- Strings use **single quotes** `'...'`; use **template literals** for
  interpolation and multi-line, never string concatenation with `+`.

  ```ts
  // ✅ Good
  const msg = `Hello, ${name}`;
  // ❌ Avoid
  const msg = 'Hello, ' + name;
  ```

### 6.2 Number literals

- Use `0x`, `0o`, `0b` in lower case for hex/octal/binary.
- Don't rely on octal escapes; don't write a leading/trailing dot (`.5`, `5.`) —
  write `0.5`, `5`.

### 6.3 Type coercion

**Why:** implicit coercion hides bugs; explicit conversion states intent.

```ts
// ✅ Good: explicit
const n = Number(input);
const s = String(count);
const b = value != null;

// ❌ Avoid: implicit / clever coercion
const n = +input;
const s = '' + count;
const b = !!value;        // see §7.2 equality
```

Use `String(x)`/`Number(x)`. Parse with care (`Number.parseInt(x, 10)` with an
explicit radix).

---

## 7. Equality, null-safety & control flow

### 7.1 Control structures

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
  fall through (except empty fall-through between labels).

### 7.2 Equality checks

**Why:** strict equality avoids surprising type juggling.

```ts
// ✅ Good
if (foo) { ... }            // foo: Thing | null — implicit truthiness is fine
if (count === 0) { ... }

// ❌ Avoid
if (!!foo) { ... }          // redundant boolean coercion
if (level) { ... }          // enum must be compared explicitly:
if (level !== SupportLevel.NONE) { ... }   // ✅
```

Always use `===` / `!==`. The one allowed exception is `== null` / `!= null` to
match both `null` and `undefined` — prefer explicit `=== null` where you mean
only one.

### 7.3 Type & non-nullability assertions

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

- Avoid type assertions (`as`) and non-null assertions (`!`). Narrow instead.
- When an assertion is truly unavoidable, add a comment justifying why it's safe.
- Use `as const` for literal/readonly inference — that's not an unsafe assertion.

### 7.4 Strict null checks, `?.` and `??`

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

---

## 8. Classes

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

### 8.1 Use the `class` keyword

Use `class` (not ES5 prototype chains or factory-of-closures where a class fits).

### 8.2 Constructors

- Parentheses are required even with no arguments (`new Foo()`); omitting them
  (`new Foo`) can cause subtle bugs (`new Foo().Bar()` ≠ `new Foo.Bar()`).
- **Omit empty or purely-delegating constructors** — ES2015 provides a default.
  But *keep* a constructor that declares parameter properties, visibility
  modifiers, or parameter decorators, even if its body is empty.
- Keep constructors light: one-time setup only. In Angular, prefer `inject()`
  over constructor-parameter injection, and see
  [coding-standards.md](coding-standards.md#lifecycle).

### 8.3 Don't create member variables only used in constructors

If a value is used only inside the constructor, make it a **local**, not a field.

```ts
// ✅ Good
constructor(config: Config) {
  const parsed = parse(config);
  this.timeout = parsed.timeout;
}

// ❌ Avoid: field that nothing outside the constructor reads
private parsed: Parsed;
constructor(config: Config) { this.parsed = parse(config); this.timeout = this.parsed.timeout; }
```

### 8.4 Class method declaration

- Use method shorthand (`foo() {}`), not a field assigned a function
  (`foo = function () {}`), unless you need per-instance `this` binding (§5.8).
  Don't separate method declarations with semicolons.
- Don't write a getter that only returns a field — expose the field (`readonly`).
  Use getters/setters only when they add logic, and keep them side-effect-free.
- **Prefer a module-local function over a `private static` method** where it
  doesn't hurt readability.
- **`toString()` may be overridden, but must always succeed and have no visible
  side effects** — beware of calling other methods from it (risk of infinite
  loops).

### 8.5 Class members, visibility & `readonly`

- Members are **public by default** — mark them `private` / `protected` unless
  they must be public. A useful test: *does this need to be used outside the
  class/file?*
- Keep a class **module-scoped** if it isn't needed outside its file.
- **Don't use `#private` fields** (private identifiers) — use TypeScript's
  `private` visibility modifier instead.
- **`readonly`** is shallow — it blocks reassignment, not mutation of a
  non-primitive's contents. Use `readonly T[]` / `Readonly<T>` for shallow
  immutability, or `Object.freeze` at runtime.
- **Don't reference parameter properties from inline field initializers** (it's
  unsafe ordering).

### 8.6 Use `@final`

Mark a class **`@final`** when it wasn't designed to be subclassed — "design for
inheritance or prohibit it."

### 8.7 Decorators

- Place each decorator on its **own line** above what it decorates.
- Only use decorators from frameworks/established libraries; don't invent ad-hoc
  ones for business logic.

---

## 9. Comments & JSDoc

**Why:** docs are the contract of how your code must behave; write for humans
first.

### 9.1 Use JSDoc, not TSDoc

Document with **JSDoc** (`/** ... */`) blocks — the toolchain and editors read
them. Don't invent a parallel comment style.

### 9.2 JSDoc general form

```ts
// ✅ Good: documents an export; says what the method does (verb, 3rd person)
/** Posts the request to start brewing. */
export function brew(amountLitres: number): Promise<void> { ... }

// ❌ Avoid: restates the name/type, adds nothing
/** @param fooService The Foo service. */
```

- A single-line block stays on one line; a multi-line block opens and closes on
  their own lines.
- Method/function descriptions begin with a **verb phrase in the third person**
  ("Returns the…", "Posts the…").

### 9.3 Markdown in JSDoc

JSDoc renders Markdown — use backticks for `code`, lists, and links where they
help. Don't over-format.

### 9.4 JSDoc tags & line wrapping

- Common tags: `@param`, `@return`, `@throws`, `@deprecated`, `@see`,
  `@fileoverview`.
- Wrap long JSDoc at the project's column limit; align nothing with spaces
  (don't vertically align `@param` descriptions).

### 9.5 Document all top-level exports

- **Document all top-level exports** of a module, and any member (public or not)
  whose purpose isn't obvious from its name. *Exception:* tooling-only exports
  like `@NgModule` classes.
- **All classes/interfaces/records must be documented** — not just exported ones.

### 9.6 Method, function & parameter-property comments

- `@param` / `@return` **only when they add information** beyond the name and
  type. A `@param userId The user id.` on `userId: string` adds nothing — omit it.
- For a **parameter property** (constructor param with a modifier), document it
  with a normal JSDoc on the parameter if it needs explanation.

### 9.7 JSDoc type annotations

Don't put TypeScript types in JSDoc (`@param {string} x`) — the type system
already has them. JSDoc describes *meaning*, the signature describes *types*.

### 9.8 Make comments that add information

```ts
// ✅ Good: explains WHY
// Retry once: the upstream service drops the first request after a cold start.
await retry(fetchData, 1);

// ❌ Avoid: restates WHAT the code already says
// Retry fetchData one time.
await retry(fetchData, 1);
```

Comments explain **why**, not **what**. See
[documentation.md](documentation.md) for the broader story-of-your-code view.

---

## 10. Type system

### 10.1 Prefer interfaces over type-literal aliases

```ts
// ✅ Good
interface Point { x: number; y: number; }

// ❌ Avoid for object shapes
type Point = { x: number; y: number; };
```

Use `interface` for object shapes (better error messages, declaration merging,
`implements`). Use `type` for unions, tuples, mapped/conditional types, and
primitives.

### 10.2 Data objects — interface vs class vs value type

| Choose | When | Why |
|---|---|---|
| **`interface`** | most data shapes | disappears from output JS — smallest |
| **class w/ public members** | you need `instanceof`, default values, or methods | a middle ground, heavier than an interface |
| **value type** | you need value-equality or `Map`/`Set` keys | interned, immutable, `Foo.of(1) === Foo.of(1)` |

```ts
// ✅ interface for plain data
interface Point { x: number; y: number; }
// ✅ class when you want instanceof / defaults / methods
class Point { x = 0; y = 0; distanceTo(o: Point): number { ... } }
```

Don't over-engineer encapsulation you don't need (YAGNI) — going from a simple
class to a richer one later is trivial.

### 10.3 `Array<T>` type

```ts
// ✅ Good: shorthand for simple element types
const names: string[] = [];
// ✅ Good: Array<T> for complex element types (reads left-to-right)
const entries: Array<[string, number]> = [];
```

Use `T[]` for simple types, `Array<T>` when `T` is a union or long.

### 10.4 Indexable types / index signatures

```ts
// ✅ Prefer a Record / Map with meaningful key naming
const counts: Record<string, number> = {};
const byId = new Map<string, User>();

// index signature — name the key for the reader
interface Dictionary { [username: string]: User; }
```

Prefer `Map` for a true dynamic collection (real `.has`/`.size`, any key type).
Use index signatures for plain JSON-shaped bags, naming the key.

### 10.5 Mapped & conditional types

Powerful but easy to overuse — they can make types unreadable and errors
cryptic. Reach for built-ins (`Partial`, `Pick`, `Omit`, `Record`,
`ReturnType`) first; write a bespoke mapped/conditional type only when it
genuinely removes duplication, and comment it.

```ts
// ✅ Good: a built-in utility says it clearly
function update(overrides: Partial<User>): User { ... }
```

### 10.6 `any`

**Why:** `any` disables type-checking and spreads silently through the code.

```ts
// ✅ Good: unknown forces you to narrow before use
function parse(json: string): unknown { return JSON.parse(json); }
const data = parse(s);
if (isUser(data)) use(data);

// ❌ Avoid
function parse(json: string): any { return JSON.parse(json); }
```

- Prefer **`unknown`** over `any` — it forces a narrowing before use.
- If you must use `any`, scope it as narrowly as possible and comment why.

### 10.7 "Surprising `any`" lint alert

An implicit `any` (e.g. an untyped parameter, an unresolved import) is flagged.
Don't silence it with `any` — add the real type, or `unknown` + a guard.

### 10.8 `any` for external/untyped code

When wrapping an untyped library, isolate the `any` in one thin typed wrapper so
it doesn't leak into the rest of the codebase; the wrapper exposes proper types.

### 10.9 The `{}` type

Avoid `{}` — it means "any non-null value", not "empty object", which surprises
readers. Use `object`, a concrete interface, `Record<string, unknown>`, or
`unknown` as appropriate.

### 10.10 Tuple types

```ts
// ✅ Good: label tuple members for readers
type LatLng = [lat: number, lng: number];
```

Use tuples for small fixed-shape pairs; beyond two or three fields, prefer a
named interface.

### 10.11 Wrapper types

Never use the object-wrapper types `String`, `Number`, `Boolean`, `Object`,
`Symbol` as type annotations — use the lowercase primitives (`string`, `number`,
`boolean`, `object`, `symbol`). The wrappers behave surprisingly (`new Number(0)`
is truthy).

### 10.12 Return-type-only generics

Don't add a type parameter that appears **only** in the return position — the
caller must then supply it as an assertion, which is unsafe.

```ts
// ❌ Avoid: T only in return → caller asserts, no real check
function parse<T>(json: string): T { return JSON.parse(json); }
const u = parse<User>(s);   // no validation happened

// ✅ Good: return unknown and narrow, or take a validator
function parse(json: string): unknown { ... }
```

### 10.13 Enums

**Why:** make illegal states unrepresentable and force new cases to be handled.

```ts
enum SupportLevel { NONE, BASIC, ADVANCED }

// compare explicitly, never coerce to boolean
if (level === SupportLevel.NONE) { ... }
```

Prefer a plain `enum`; avoid `const enum` (inlining breaks under isolated
compilation). A union of string literals (`type Level = 'none' | 'basic'`) is a
lighter alternative for simple cases.

### 10.14 Exhaustiveness checks

**Why:** adding a new case becomes a **compile error** until it's handled.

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

---

## 11. Promises & async

**Why:** one consistent style reads better and avoids dropped errors.

```ts
// ✅ Good: await + try/catch/finally
async function load(): Promise<void> {
  await init();
  try {
    const resp = await fetchValue();
    handle(resp);
  } catch (error) {           // error is unknown — narrow before use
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

- Plain `.then()` is fine where there's no `await` to mix with (a function that
  just returns a chained promise, or inside `Promise.all([...])`).
- **Don't over-use `async`** — it always returns a promise and schedules a
  microtask; don't wrap synchronous logic in one.
- **Never leave a promise floating** — `await` it, `return` it, or explicitly
  `void` it. An unhandled rejection is a silent bug.
- Support cancellation with **`AbortSignal`**, not ad-hoc boolean flags.
- In `catch`, the error is **`unknown`** — narrow it before use.

---

## 12. Iteration

**Why:** `for...of` reads clearly and allows `await`/`break`/`continue`;
`map`/`filter` avoid mutation.

```ts
// ✅ Good
for (const item of items) { process(item); }
const names = users.map((u) => u.name);

// ❌ Avoid
items.forEach((item) => process(item));   // can't await/break
for (const i in arr) { ... }              // for...in is for object keys, not arrays
```

Use `for...of` over `Array.forEach` when you may need `await`/`break`. Never use
`for...in` to iterate arrays (it walks keys, including inherited ones).

---

## 13. Disallowed & discouraged features

- **`with`** — forbidden (ambiguous scope).
- **`eval`** and the `Function` constructor — forbidden (injection risk).
- **`var`** — use `const`/`let` (§3.1).
- **`==` / `!=`** — except `== null` (§7.2).
- **Non-null `!` and `as` assertions** — avoid (§7.3).
- **Modifying built-in prototypes** — forbidden.
- **`export default`** — avoid (§2.4).
- **Automatic semicolon insertion reliance** — always write semicolons.

---

## 14. Toolchain & formatting

- A formatter (e.g. Prettier) and linter (e.g. ESLint) are the source of truth
  for layout and many of these rules — run them in CI; don't hand-fight them.
- Keep `strict` (and `strictNullChecks`, `noImplicitAny`,
  `noImplicitReturns`, `noFallthroughCasesInSwitch`) on in `tsconfig`.
