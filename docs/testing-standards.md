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

## Behavior-driven & minimal tests

- **One test per behavior**, named after the behavior it verifies
  (`it('disables submit while saving')`), not after the method. Adding a behavior
  means adding a test, not expanding an existing one.
- **Write the minimum test** that proves the behavior — the smallest arrange and
  the narrowest assertion. Extra setup and extra expectations are noise that make
  the test brittle and its intent unclear.
- **Make hard-to-test code testable by introducing a seam**, not a back door.
  Inject the awkward dependency (a clock, a random source, an API client) as an
  object the test can replace with a fake, instead of reaching into internals or
  adding test-only flags to production code.

## Test structure

- Structure every test as **Arrange, Act, Assert**.
- Keep the **minimum setup and data** necessary.
- **Control the data** the test depends on; don't rely on framework or factory
  defaults for values the assertion cares about.

## Test setup — prefer a `setup` function over `beforeEach`

Prefer a **`setup()` function called at the start of each test** over a shared
`beforeEach`. It makes each test self-contained, lets a test override only what
it needs, and keeps setup visible where it's used instead of hidden above.

```ts
// ✅ Good: explicit setup, per-test overrides, returns what tests need
interface SetupOptions {
  isAdmin?: boolean;
}
function setup({ isAdmin = false }: SetupOptions = {}) {
  const user = createUser({ isAdmin });
  const fixture = bootstrap(ProfileCard, { user });
  const harness = getHarness(ProfileCardHarness);
  return { user, fixture, harness };
}

it('shows the admin badge for admins', async () => {
  const { harness } = setup({ isAdmin: true });
  expect(await harness.hasAdminBadge()).toBe(true);
});

// ❌ Avoid: beforeEach with shared mutable state the reader must scroll up to find
let harness: ProfileCardHarness;
beforeEach(() => { harness = ...; });   // every test is coupled to one setup
```

- Return an object the test destructures — tests pull out only what they use.
- Pass options for the few fields a test varies; everything else stays a default.
- Reserve `beforeEach` for genuinely universal, side-effecting setup (e.g.
  `TestBed.configureTestingModule`).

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

### Constants & local variables in tests

- **Name shared, meaningful values as constants** (`CONSTANT_CASE`) so the same
  input isn't retyped — and typo'd — across tests.
- **Don't reuse one mutable variable across tests.** Build fresh data per test
  (via `setup()`/a factory) so one test can't leak state into another.
- **Inline a value that's only used once** and whose meaning is obvious — a
  constant for everything just adds indirection. Name it when the literal alone
  wouldn't tell the reader *why* this value.
- Keep the value the assertion depends on **visible in the test**, not buried in
  a far-away constant the reader must scroll to.

  ```ts
  // ✅ Good: the asserted value is right there; shared noise is a constant
  const DEFAULT_TIMEOUT_MS = 30_000;
  it('flags a slow request', () => {
    const result = classify({ durationMs: 45_000, limitMs: DEFAULT_TIMEOUT_MS });
    expect(result).toBe('slow');   // 45_000 is the point of the test — inline it
  });
  ```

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
- **Assert partially when only some fields matter.** Use matchers like
  `jasmine.objectContaining` / `jasmine.any(...)` so a test states exactly what it
  cares about and ignores the rest (e.g. a callback argument).

  ```ts
  expect(store.update).toHaveBeenCalledWith({
    agent: jasmine.objectContaining({ displayName: 'New name' }),
    onSuccess: jasmine.any(Function),   // we don't care which function
  });
  ```

## Working with time, the DOM, and dialogs

**Dates / time — control the clock.** Never let a test read the real
`Date.now()`; it makes the test non-deterministic. Freeze time to a fixed value
(a `describeWithDate`-style wrapper, or inject a fake clock) and assert against
that constant.

```ts
const DATE = new Date('2021-01-01T08:10:00.000');
// every test in this block sees Date.now() === DATE
```

**DOM elements — go through the harness, read `innerText`.**

- Interact via a component **harness**, not raw `document`/`DebugElement`, unless
  you're testing a plain native element or a component that has no harness.
- Prefer **`innerText`** over `textContent` for assertions — `textContent`
  includes hidden characters and doesn't collapse whitespace.

**Dialogs — open and drive them as a user.** Bootstrap a dialog through the
test dialog opener, then interact through harnesses and assert on the closed
result — don't poke the dialog instance.

```ts
it('closes with the value', async () => {
  const instance = bootstrap(
    MatTestDialogOpener.withComponent(MyDialog, { data: { value: 'xyz' } }),
  );
  const close = await getHarness(MatButtonHarness.with({ text: 'Close' }));
  await close.click();
  expect(instance.closedResult).toEqual('xyz');
});
```

## Async testing

- **Prefer truly-async tests over fake-async.** Real-async testing comes with
  **observable matchers** and avoids the foot-guns of manually advancing a fake
  clock. Reach for `fakeAsync`/`tick` only when you must.
- **Don't subscribe to Observables (or inject spies) just to assert emissions.**
  Use an observable matcher (`toEmit(...)`), or capture the last value with a
  helper / `firstValueFrom`, and assert outside any `subscribe` callback.
- **Use a `ReplaySubject` to test hot Observables**, so a late subscriber still
  sees the value.

```ts
it('emits the edited agent', async () => {
  const onEdit = captureLastValue(get(AgentApi).onEdit$);  // or firstValueFrom
  await doStuff();
  expect(onEdit).toEmit({ name: 'Jane Doe' });
});
```

## Testing callbacks

Don't put the only `expect` **inside** a callback — if the code under test is
broken and never calls back, the assertion never runs and the test **passes
falsely** (common with async code). Instead, have the callback record a simple
value, and assert that value in the normal assert block.

```ts
// ❌ Avoid: assert lives inside the callback — may never run
it('loads data', async () => {
  spyOn(dataService, 'fetchData').and.returnValue('data');
  myService.onDataLoaded.then((result) => {
    expect(result).toBe('data');   // silently skipped if it never fires
  });
});

// ✅ Good: callback sets a value; assert it afterwards
it('loads data', async () => {
  spyOn(dataService, 'fetchData').and.returnValue('data');
  let loaded: string | undefined;
  myService.onDataLoaded.then((result) => (loaded = result));
  await myService.load();
  expect(loaded).toBe('data');
});
```

## Helper & factory methods

- **Helper methods** move *unimportant* details out of the test body so the
  reader can focus on how the arrangement relates to the assertion. A good helper
  clarifies that relation; a bad one hides it and makes the test look incomplete.
- **Factory methods** are named constructors used only in tests: they build a
  complex object with sensible defaults and let each test pass only the one or
  two fields it cares about (see [Test data](#test-data)).

  ```ts
  // factory = named constructor with arbitrary defaults
  function createAccount(
    balance = 100_000,
    status: Status = Status.OPEN,
    country: RegionCode = RegionCode.US,
  ): Account {
    return new Account().setBalance(balance).setStatus(status).setRegion(country);
  }
  const account = createAccount(0);   // the test only cares about an empty balance
  ```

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

### How to decide (real → fake → stub → interaction)

1. **Can you use the real implementation?** Use it if it's fast, deterministic,
   and has simple dependencies. Most accurate.
2. **If not, is there (or can you write) a fake?** A fake is a lightweight working
   implementation with fidelity to the real contract.
3. **Only to steer one specific path**, stub a return value — sparingly, since
   stubs couple the test to implementation and go stale.
4. **Only to assert an effect happened**, verify the interaction (mock) — the
   most brittle; reserve for state-changing calls.

### Creating a fake service

A fake is a real class implementing the same interface, backed by in-memory
state — not a pile of stubs. Provide it through DI in the test.

```ts
// ✅ Good: a fake with real behaviour and fidelity to the contract
class FakeEnvironmentService implements EnvironmentService {
  private readonly flags = new Map<string, boolean>();
  isProd(): boolean { return false; }
  isEnabled(flag: string): boolean { return this.flags.get(flag) ?? false; }
  // test-only helper to arrange state
  setEnabled(flag: string, value: boolean): void { this.flags.set(flag, value); }
}

// wired up in setup()
TestBed.configureTestingModule({
  providers: [{ provide: EnvironmentService, useClass: FakeEnvironmentService }],
});
```

- Implement the **interface** so the compiler keeps the fake honest as the real
  one evolves.
- Give it small test-only arrange helpers (`setEnabled`), not getters that just
  mirror fields.
- Keep one fake per collaborator, reused across tests — don't hand-roll stubs in
  every test.

### Don't test your dependencies

Test **your** code, not the framework or a third-party library. Assume the
Angular router, `HttpClient`, RxJS, etc. already work. If you find yourself
asserting a library's behaviour, delete the test or move it to a thin wrapper you
own.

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

### Emulate the user

When a harness interacts with its host component, it should replicate what a
**user** would do (click the button, type in the field) — **never reach into the
component's own methods**.

```ts
// ❌ Avoid: harness pokes the component instance directly
async close(): Promise<void> {
  const component = this.getDebugEl(...).componentInstance;
  await component.close();
}

// ✅ Good: harness drives the UI as a user would
async close(): Promise<void> {
  const button = await this.getCloseButton();
  await button.click();
}
```

### Avoid wrapper methods

Don't add a harness method that just performs a single straightforward action on
a child — **expose a getter that returns the child's harness** instead, so tests
get its full API.

```ts
// ❌ Avoid: thin wrapper exposes one action, hides the rest
await harness.clickUndoButton();
expect(await harness.isUndoButtonDisabled()).toBe(true);

// ✅ Good: expose the child harness; the test uses all of it
const undo = await harness.getUndoButton();   // Promise<MatButtonHarness>
await undo.click();
expect(await undo.isDisabled()).toBe(true);
expect(await undo.getText()).toBe('Please wait');
```

Exception: a wrapper is fine for a **complex or multi-step** interaction where
the details genuinely don't matter (triggering a menu, closing a dialog).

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

  ```ts
  class ProfileFormHarness extends ComponentHarness {
    static hostSelector = 'profile-form';

    // one getter per field — prefixed with `get`, returns the child harness
    getNameField = this.locatorFor(MatInputHarness.with({ selector: '[name]' }));
    getEmailField = this.locatorFor(MatInputHarness.with({ selector: '[email]' }));

    // destructurable bundle: a test pulls out only what it needs
    async getAllFields() {
      return {
        name: await this.getNameField(),
        email: await this.getEmailField(),
      };
    }
  }

  // in a test
  const { email } = await harness.getAllFields();
  await email.setValue('a@b.com');
  expect(await email.getValue()).toBe('a@b.com');
  ```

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
- **Screenshot / visual tests** catch rendering regressions a DOM assertion
  would miss (layout, spacing, theming). Keep them for components whose *look*
  matters, not for logic. Always **wrap the diff in an `expect`** so a mismatch
  actually fails the test (a bare screenshot call that isn't asserted passes
  silently), and keep them deterministic — freeze time/data so pixels don't
  flap. They're slower and more brittle than unit tests, so use them sparingly.
- **Accessibility (a11y) tests** verify roles, labels, focus order, and keyboard
  behaviour — worth adding for user-facing components. Prefer driving the
  component the way assistive tech would (by role/label) and asserting the
  accessible name, rather than inspecting DOM structure.

## Properties of a good unit test

- **Focused** — verifies one behavior.
- **Understandable** — reads clearly; failures are self-explanatory.
- **Fast** — runs in milliseconds.
- **Deterministic** — same result every run; no reliance on time, ordering, or
  external state.
- **Resilient** — survives unrelated refactors; doesn't pin implementation.
- **Hermetic** — no dependence on shared or external environment.
- **Actionable** — a failure points straight at the problem.
