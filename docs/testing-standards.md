# Testing Standards

Conventions for unit testing Angular components.

## Key principles

- **Prefer real or fake implementations over mocks.** A common argument for
  this is that real and fake implementations are themselves tested, whereas
  mocks encode assumptions that can drift from reality.
- Structure every test as **Arrange, Act, Assert**.
- A test should **verify a single fact** and contain only information relevant
  to that fact.
- Keep tests with the **minimum setup and data possible**.
- **Control the test data** a test depends on; do not rely on default values.
- **Focus on testing user behaviour**, not implementation details.

## Test data

- In most cases, create test data with **factory methods**.
- When you would otherwise declare many similar constants of the same type with
  only slight variations, use a **factory method** instead.
- Add only the data that is actually being tested.

## Assertions

- **Avoid `toBeTruthy` and `toBeDefined`.** Prefer asserting the specific
  expected value.
- To check whether an element exists, prefer explicit **`null` / `not null`**
  checks over truthy/falsy, since falsy covers `false`, `null`, and `undefined`.
- **Don't test static text** (descriptions, titles) unless there is logic
  behind how it is rendered. Test it only when it is relevant to the feature
  breaking.
- **Don't test CSS behaviour** in unit tests.

```ts
// Prefer comparing the full mapped result ...
expect(options.map((option) => option.nativeElement.innerText)).toEqual(
  RADIO_OPTIONS.map((option) => `${option}`),
);

// ... over index-by-index assertions on length and each element.
```

## Mocks vs. spies

**Mock** — an object that simulates the behaviour of a real object by replacing
the actual implementation of its methods with predefined behaviour. Used to
simulate external dependencies without invoking the real code.

Call something a **mock** when:

- You are not interested in the actual implementation of a method, only that it
  is called correctly (e.g. with the right arguments).
- You want to define specific behaviour or return values for method calls.
- You don't need the real logic or side effects — it is purely a stand-in.

**Spy** — a test double that *wraps* an existing object or function, letting you
observe and control specific methods. Spies retain the real implementation by
default but let you track calls and arguments.

Call something a **spy** when:

- You want to observe a method's calls — how many times, with what arguments.
- You still want to run the real implementation but verify things about it.
- You need to override behaviour temporarily while preserving the original
  logic.

> In short: use a **mock** when you need a fake object or method with specific
> behaviour; use a **spy** when you want to keep the original behaviour but also
> track or manipulate it.

Prefer **as few mocks / fakes as possible**. Ideally use the real
implementation and fake individual calls as needed, with a spy overriding
behaviour:

```ts
spyOn(service, 'isAdmin').and.returnValue(false);
spyOn(apiService, 'checkUserHasAccess').and.resolveTo(false);
```

- **Always create mocks with a function**, or create them through a factory.
- **Don't instantiate fake API clients directly** — obtain them through the
  provided accessor.

## Harnesses

- **Expose the child component's harness** and let the consumer call its
  methods, unless there is extra processing worth encapsulating.
- **Harness selector methods should be prefixed with `get`.**
- A harness should **throw an error when an element is not found**, rather than
  returning nothing.
- A harness should **only expose functions related to the harness itself.**

## Test components & bootstrapping

- A `bootstrap()`-style helper creates an instance of the component under test
  and inserts it into the test's DOM. It is ideal for simple cases.
- A **Test Component** is a separate component defined in the test file that
  hosts the component under test. Use it to set up complex scenarios or to test
  how the component interacts with its parent.
- Template-bootstrapping helpers should **no longer be used**; a shared
  `bootstrapDialog`-style helper can quickly become messy when different tests
  need different inputs, and it makes it less clear what is being tested in each
  case.

### When an inline `bootstrap` is enough

If you only need to set a few initial inputs and don't need to change them
during the test:

```ts
// Fine if you only need to set initial data:
it('should show a specific message', async () => {
  bootstrap(ConfirmationDialog, {
    data: { title: 'My Title', confirmationMessage: 'My Message', action: 'Ok' },
  });
  const dialog = await getDialogHarness();
  expect(await dialog.getMessage()).toBe('My Message');
});
```

### When you need a Test Component

An inline `bootstrap` is no longer enough when you need to:

- Test a component that receives a **template** as input.
- **Change inputs** during the test.
- **Test outputs.**

Accessing a component instance's output directly (e.g.
`cmp.someOutput.subscribe(...)`) bypasses Angular's change detection and event
handling, so it does not reflect how the component behaves in a real
application.

```ts
// BAD: interacts with the instance, not as a user would
it('should emit true when confirm button is clicked', () => {
  const cmp = bootstrap(ConfirmationDialog, { data: {} });
  cmp.confirm.subscribe((output) => {
    expect(output).toBe(true); // may not be executed
  });
  cmp.confirm(); // not how a user would interact with the component
});
```

```ts
// GOOD: drive it through the harness, as a user would
it('should emit true when confirm button is clicked', async () => {
  const opener = bootstrapDialog({});
  const dialog = await getDialogHarness();
  await dialog.clickConfirmButton();
  expect(opener.closedResult).toBe(true);
});
```

To change inputs during a test, use a Test Component and update its properties;
Angular will propagate the change to the component under test:

```ts
@Component({
  template: `<confirmation-dialog [data]="dialogData" />`,
})
class TestComponent {
  dialogData: ConfirmationDialogData = { title: 'Initial', message: 'message', action: 'ok' };

  changeMessage(newMessage: string) {
    this.dialogData = { ...this.dialogData, confirmationMessage: newMessage };
  }
}

it('should update the message when the input changes', async () => {
  const testComponent = bootstrap(TestComponent);
  const dialog = await getDialogHarness();
  expect(await dialog.getMessage()).toBe('message');
  testComponent.changeMessage('New Message');
  expect(await dialog.getMessage()).toBe('New Message');
});
```

A Test Component is still useful when you need to provide a complex
configuration, test how a component reacts to input changes, test a specific
use case (such as providing a template as content), or pass a template via a
signal and `viewChild`. If the component under test uses **signal inputs**, you
can change the signal directly and the component will react.

## `destroyAfterEach`

Enable `destroyAfterEach: true` in your test setup to ensure test isolation and
prevent state leaking between tests.

**Why it matters:**

- **Prevents state leaking** — without it, components and their services may not
  be cleaned up after each test, causing values from one test to persist into
  the next. This leads to order-dependent tests and difficult debugging.
- **DOM cleanup** — Angular components add elements to the DOM; without
  teardown, these accumulate and can cause conflicts or unexpected visual
  results in later tests.
- **Subscription cleanup** — when `destroyAfterEach` is true, components are
  destroyed and their subscriptions cleaned up automatically.
- **Hermetic tests** — each test runs independently in its own isolated
  environment.

Use it especially when testing components with lifecycle hooks (`ngOnInit`,
`ngOnChanges`, `ngOnDestroy`) or components that rely on stateful services.
