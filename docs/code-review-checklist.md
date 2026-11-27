# Code Review Checklist

Run through this before opening or submitting a pull request.

## Component (`example.ts`)

Ask yourself:

- Do all variable and method **names make sense and are they clear**?
- Is **everything used**? If not, remove it.
- Do the **comments reflect** the actual usage?

Then check:

- **Specify visibility** for every function and variable:
  - Used in the template → `protected`
  - Used only inside the component → `private`

  ```ts
  private readonly api = inject(CoffeeApi);   // internal only
  protected readonly eta = computed(() => this.api.eta());   // read in template
  ```
- **Don't declare global functions** that are only used in one place.
- **Component imports should be ordered alphabetically.**
- **Add a comment** on functions and methods that are too complex.
- **Add a newline** between `inject()` statements and properties.

  ```ts
  // ✅ Good: blank line separates injection from fields
  private readonly api = inject(CoffeeApi);

  protected readonly size = input<Size>(Size.MEDIUM);
  ```
- **Remove extra `div`s** — there's no need for a parent `div` if it isn't being
  styled.

  ```html
  <!-- ❌ Avoid --> <div><coffee-card /></div>
  <!-- ✅ Good  --> <coffee-card />
  ```

## Template (`example.ng.html`)

- Make sure class names are **explicit** and represent the element.
- Remove any class name that is **not used in styling**.

## CSS

- CSS rules should be **alphabetically ordered**.
- Make sure all styles added are **needed and used**.
- Do not use auto-generated classes (e.g. `-mdc`) as selectors — use the stable
  equivalent (e.g. `mat-mdc`).

## General

- Leave **TODOs** for any actions needed later on.

## Tests

- Wrap test objects in an **immutable** wrapper so tests can't mutate shared
  data and cause order-dependent failures.

  ```ts
  // ✅ Good: frozen shared fixture — a test that mutates it fails loudly
  const BASE_ORDER: Readonly<CoffeeOrder> = Object.freeze({ id: '1', shots: 2 });
  const order = { ...BASE_ORDER, shots: 3 };   // copy, don't mutate the shared one
  ```
- Keep the **minimum setup and data** possible.
- Don't prefix harness selectors inconsistently — follow the harness naming
  convention (`get...`).
- To check whether an element exists, use explicit **`null` / `not null`**
  rather than truthy/falsy.
- Each test should contain only information **relevant to that test** and verify
  a **single fact**.
- Structure tests as **Arrange, Act, Assert**.
- Add only the **data that is being tested**.
- **Control the test data** the test depends on; don't rely on default values.
- Don't test text that isn't relevant to the feature breaking (e.g. static
  descriptions and titles) — **focus on testing user behaviour**.
