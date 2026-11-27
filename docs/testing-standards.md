# Testing Standards

Conventions for unit testing Angular components and TypeScript code. The
principles here are general industry best practice, aligned with the publicly
published [Testing on the Toilet](https://testing.googleblog.com/) series and
common Angular testing guidance.

## Core principles

- **Test behavior, not implementation.** Assert on observable outputs and
  effects, not on private internals. Implementation can change freely as long as
  behavior holds.
- **Test through public APIs.** Exercise the code the way a real caller
  (or user) would, rather than reaching into internals or adding test-only
  back doors.
- **Follow the user for UI logic.** Drive components through their rendered
  surface and interactions, not by poking the instance directly.
- **Don't put logic in tests.** No loops, conditionals, or computed expected
  values — spell out the expectation literally so the test is obviously correct.

  ```ts
  // ✅ Good: the expected value is a literal
  expect(fullName(user)).toBe('Ada Lovelace');

  // ❌ Avoid: reuses the code's own logic — a bug in both still "passes"
  expect(fullName(user)).toBe(user.first + ' ' + user.last);
  ```
- **Keep cause and effect clear.** Arrange, act, assert — in that order, close
  together, so a reader sees what triggers what.
- **Keep tests focused.** One test verifies one fact and contains only the setup
  relevant to that fact. Prefer **narrow assertions** on the specific thing under
  test.
- **Include only relevant details.** Data that isn't part of what you're
  verifying is noise — leave it out or hide it behind a factory default.
- **Make test failures actionable.** A failure message should make the cause
  obvious without debugging.

## Test structure

- Structure every test as **Arrange, Act, Assert**.
- Keep the **minimum setup and data** necessary.
- **Control the data** the test depends on; don't rely on framework or factory
  defaults for values the assertion cares about.

## Test data

- Create test data with **factory methods** (especially when you'd otherwise
  declare many near-identical constants).
- A factory supplies sensible defaults; each test overrides only the fields it
  actually exercises.

  ```ts
  // ✅ Good: factory with defaults; test shows only what it cares about
  function createUser(overrides: Partial<User> = {}): User {
    return { id: '1', name: 'Test', isAdmin: false, ...overrides };
  }
  const admin = createUser({ isAdmin: true });   // the one field under test

  // ❌ Avoid: many near-identical constants; noise obscures what matters
  const USER_A = { id: '1', name: 'Test', isAdmin: true };
  const USER_B = { id: '2', name: 'Test', isAdmin: false };
  ```
- Always **parse structured data** (e.g. compare mapped results) rather than
  asserting brittle, index-by-index snapshots.

```ts
// Prefer comparing the full mapped result ...
expect(options.map((o) => o.nativeElement.innerText)).toEqual(
  RADIO_OPTIONS.map((o) => `${o}`),
);
// ... over asserting length plus each element separately.
```

## Assertions

- **Avoid `toBeTruthy` / `toBeDefined`.** Assert the specific expected value, or
  use explicit `null` / `not null` checks when testing existence (truthiness
  also matches `0`, `''`, `false`).

  ```ts
  // ✅ Good: specific, and existence checks are explicit
  expect(await harness.getMessage()).toBe('My Message');
  expect(element).not.toBeNull();

  // ❌ Avoid: passes for 0, '', false — hides bugs
  expect(await harness.getMessage()).toBeTruthy();
  expect(element).toBeDefined();
  ```
- **Prefer literals or constants in assertions** over recomputing the expected
  value from the same logic the code uses.
- **Don't test static text** (titles, descriptions) unless logic drives how it
  is rendered.
- **Don't test CSS behavior** in unit tests.
- **Change-detector tests are harmful** — don't write tests whose only purpose
  is to assert that a value was passed through unchanged; they pin implementation
  without verifying behavior.

## Choosing test doubles

Prefer, in order:

1. **Real implementation** — most accurate; use it when it is fast,
   deterministic, and has simple dependencies.
2. **Fake** — a lightweight working implementation (e.g. an in-memory version)
   with fidelity to the real one. Ideal when the real thing can't be used in a
   test.
3. **Stub** — hard-coded return values to steer a specific path. Useful but
   overuse makes tests brittle and couples them to implementation.
4. **Interaction verification (mock expectations)** — verify *how* a dependency
   was called. Use sparingly; it is the most implementation-coupled.

Guidance:

- **Aim for realism rather than isolation.** Prefer real/fake over mocks —
  partly because real and fake implementations are themselves tested.
- Keep the number of mocks/fakes **as small as possible**. Prefer using the real
  implementation and faking individual calls as needed, with a spy overriding
  just the behavior that matters.
- **Don't mock types you don't own** — wrap them and mock your own wrapper.
- **Only verify relevant arguments**, and **only verify state-changing calls**
  (calls with side effects). Verifying a non-state-changing call (a getter)
  asserts nothing meaningful and makes tests brittle.
- **Don't instantiate fake API clients directly** — obtain them through the
  provided accessor.

### Mocks vs. spies

- A **mock** replaces a method's implementation with predefined behavior — use
  when you only care that it was called correctly, or need specific return
  values, and don't need the real logic.
- A **spy** wraps an existing method, keeping the real implementation by default
  while letting you observe calls or override behavior selectively.

```ts
spyOn(service, 'isAdmin').and.returnValue(false);
spyOn(apiService, 'checkUserHasAccess').and.resolveTo(false);
```

- **Create mocks with a function / factory**, not by hand each time.

## Harnesses

A harness is an interface for interacting with a component **without caring about
its implementation details**. Most Angular and component-library components ship
one.

- **Use harnesses to interact with child components** as much as possible.
- **Expose the child component's harness** and let the consumer call its
  methods, unless there is extra processing worth encapsulating.
- Use the **convenience accessors** — `getHarness`, `getHarnessOrNull`,
  `getAllHarnesses`, `getHarnessAtIndex`, `hasHarness`, `countHarnesses` — rather
  than low-level loader APIs.
- **Filter harnesses by user-facing properties** (icon, label, text content,
  aria). Only if that's impossible, fall back to a `data-test-id` attribute (and
  prefer that over a CSS class used only for targeting).
- **Harness selector methods should be prefixed with `get`.**
- A harness should **throw when an element is not found**, not return nothing.
- A harness should expose **only functions related to the harness itself.**

### Custom harnesses

- **You don't always need one.** Most components aren't reused enough to benefit;
  a harness can always be added later.
- They're worth it for **highly reusable** components — especially forms and
  form fields.
- Derive from `ComponentHarness` (or `ContentContainerComponentHarness` for
  components that expose `<ng-content>`) and specify a `hostSelector`. Keep the
  custom harness in a separate file beside the component's tests, or in a
  `testing/` subdirectory.
- The static `with(...)` filtering predicate is mostly boilerplate — copy it and
  adjust.
- For a form harness, consider an optional `getAllFields()` that returns a
  destructurable object of per-field harnesses, so tests can pull out just the
  fields they need.

## Test components & bootstrapping

- A `bootstrap()`-style helper creates the component under test and inserts it
  into the DOM — ideal for simple cases.
- A **Test Component** is a host component defined in the test file. Use it when
  direct bootstrapping isn't possible — e.g. the component relies on directives
  provided by other modules (such as `[formControl]` from `ReactiveFormsModule`)
  — or to test how the component interacts with a parent. Keep Test Component
  implementations **as small as possible**, avoid any business logic that could
  interfere with the component under test, and put the Test Component in the
  **same file** as the tests that use it.
- Avoid shared template-bootstrapping helpers; they become messy when different
  tests need different inputs and obscure what each test exercises.

### When an inline `bootstrap` is enough

```ts
it('should show a specific message', async () => {
  bootstrap(ConfirmationDialog, {
    data: { title: 'My Title', confirmationMessage: 'My Message', action: 'Ok' },
  });
  const dialog = await getDialogHarness();
  expect(await dialog.getMessage()).toBe('My Message');
});
```

### When you need a Test Component

Use one when you must test a component that takes a **template** as input,
**change inputs during** the test, or **test outputs**. Reading an output off
the instance directly bypasses change detection and doesn't reflect real usage:

```ts
// BAD: pokes the instance, not as a user would
const cmp = bootstrap(ConfirmationDialog, { data: {} });
cmp.confirm.subscribe((v) => expect(v).toBe(true)); // may never run
cmp.confirm();
```

```ts
// GOOD: drive it through the harness, as a user would
const opener = bootstrapDialog({});
const dialog = await getDialogHarness();
await dialog.clickConfirmButton();
expect(opener.closedResult).toBe(true);
```

To change inputs during a test, update a Test Component's properties (Angular
propagates the change), or change a **signal input** directly:

```ts
@Component({ template: `<confirmation-dialog [data]="dialogData" />` })
class TestComponent {
  dialogData: ConfirmationDialogData = { title: 'Initial', message: 'message', action: 'ok' };
  changeMessage(newMessage: string) {
    this.dialogData = { ...this.dialogData, confirmationMessage: newMessage };
  }
}

it('reacts to input changes', async () => {
  const host = bootstrap(TestComponent);
  const dialog = await getDialogHarness();
  expect(await dialog.getMessage()).toBe('message');
  host.changeMessage('New Message');
  expect(await dialog.getMessage()).toBe('New Message');
});
```

## `destroyAfterEach`

Enable `destroyAfterEach: true` so each test is isolated:

- **Prevents state leaking** between tests (a leading cause of order-dependent,
  hard-to-debug failures).
- **Cleans up the DOM** that components add, avoiding accumulation.
- **Cleans up subscriptions** as components are destroyed.
- Produces **hermetic** tests — each runs in its own isolated environment.

Especially important for components with lifecycle hooks (`ngOnInit`,
`ngOnChanges`, `ngOnDestroy`) or stateful services.

## Test sizes

- **Small (unit) tests** are the default: fast, focused, and run in isolation.
- **Medium tests** exercise a component together with its children as a whole.
  They give broader coverage but are slower, risk over-testing, and need more
  review — use them **sparingly**.
- **Screenshot / visual tests** catch rendering regressions; wrap the
  diff assertion in an `expect` so a failure actually fails the test.
- **Accessibility (a11y) tests** verify roles, labels, and keyboard behaviour —
  worth adding for user-facing components.

## Properties of a good unit test

- **Focused** — verifies one behavior.
- **Understandable** — reads clearly; failures are self-explanatory.
- **Fast** — runs in milliseconds.
- **Deterministic** — same result every run; no reliance on time, ordering, or
  external state.
- **Resilient** — survives unrelated refactors; doesn't pin implementation.
- **Hermetic** — no dependence on shared or external environment.
- **Actionable** — a failure points straight at the problem.
