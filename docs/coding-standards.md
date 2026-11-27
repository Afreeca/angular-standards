# Coding Standards

General conventions for Angular components and TypeScript code.

## Naming

- **Variable names must mean something.** Avoid redundant suffixes that add no
  information — e.g. `tooltipData` usually adds nothing over `data`.
- **Keep strings together** (e.g. grouped constants) so they are easier to
  search for.
- If a CSS class name exists only to target a test harness, use a
  `data-test-name` attribute instead of a class.

## TypeScript

- **Always add return types** to functions and methods.
- Use **`readonly`** for any value that is assigned once and never reassigned.
- Prefer **`private`** / **`protected`** visibility for functions and
  variables. Use `protected` for members accessed from the template, `private`
  for members used only inside the component.
- **Do not use type or non-nullability assertions** (`x as SomeType`, `y!`).
  Both only silence the compiler and insert no runtime check, so they can cause
  a crash at runtime. Trailing non-null casts are banned — prefer a dedicated
  "exists" check.
- Errors should start out typed as **`unknown`**. Instead of repeatedly casting
  the error, write a
  [user-defined type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards).
- **Don't mix `await` and `.then()`** promise-chaining styles in the same flow.
- **Keep `try` blocks focused** — limit the amount of code inside a `try` block
  where it can be done without hurting readability.
- **Prefer `for...of` over `forEach`.**
- **Don't create member variables that are only used in the constructor.** If a
  value is only used during construction, scope it to the constructor body.
  This makes the class more stateless and easier to reason about.

## Angular components

- **The constructor should always be the first method.**
- Keep components **use-case agnostic** when they are meant to be generic.
- **Always clean up observables** by unsubscribing from them.
- Use **signal-based inputs**:
  - `@Input()` has no automatic reactivity.
  - `readonly value = input<number>()` returns a `Signal<number | undefined>`
    that is automatically reactive.
- Know the reactive primitives:
  - **`viewChild`** — get a reference to a template or component from within
    another component.
  - **`signal`** — a reactive primitive that tracks changes in values and
    triggers effects.
  - **`effect`** — run a function whenever a signal it reads changes.
- **Avoid calling functions from the template.** Assign the result to a signal,
  use a pipe, or move the text into the template directly.
- **Avoid `@for` loops for rendering UI components when dynamic content is
  minimal.** If only a small amount of data (e.g. a count or a visibility flag)
  is dynamic, define each component instance explicitly in the HTML. This
  favours clarity and maintainability over minimal code repetition.
- **Avoid `innerHTML`.**
- **Encapsulate responsiveness inside the component.** Responsive changes should
  be handled by the component itself. Use the template context to pass
  elements. This keeps reactivity internal, minimises re-computations, and
  improves clarity.
- **Encapsulate styling and elements inside the component.** Ideally styling is
  part of the component, avoiding the need for a styling wrapper class at the
  parent when injecting or passing text to a child.

## CSS

- **Don't prefix CSS classes** — classes are encapsulated inside their
  component.
- **Don't style components directly**; apply a class instead.
- **Don't nest CSS.**
- Keep CSS rules **alphabetically ordered**.
- Make sure every style added is actually **needed and used**.
- **Don't use auto-generated classes** (e.g. `-mdc`) as selectors — target the
  stable equivalent (e.g. `mat-mdc`) instead.

## File structure

TypeScript files generally follow this structure:

1. Constants
2. Interfaces & enums
3. Class definition:
   1. Service injection (`inject()` statements)
   2. Inputs, Outputs, ViewChildren, etc.
   3. Fields
   4. Constructor
   5. Angular lifecycle hooks (except `ngOnDestroy`)
   6. Methods — generally ordered by when they are called, e.g.
      `loadRecords()` → `validateInput()` → `submitChanges()`
   7. `ngOnDestroy` lifecycle hook
4. Top-level functions
5. Test-only export statement (if any)

## Content projection

When injecting content into a child element, use **`ng-container`** and pass
only the content (e.g. text) rather than wrapping it in a `div` or `span`. This
avoids adding an extra element to the DOM, and lets the child component render
the content with the appropriate elements and styling.

### `ng-content`

**Purpose:** projection of external content — a placeholder for content coming
from the parent component.

**Use cases:**

- Custom reusable components that allow insertion of custom content.
- Building design systems and wrapper components.

```html
<!-- my-card.component.html -->
<div class="card">
  <ng-content></ng-content>
</div>
```

```html
<!-- usage (parent) -->
<my-card>
  <p>This content will be projected inside the card</p>
</my-card>
```

```html
<!-- result in DOM -->
<div class="card">
  <p>This content will be projected inside the card</p>
</div>
```

### `ngTemplateOutlet`

Use when you want **flexibility** — render any template passed from the parent.

```ts
// child component
message = input<() => TemplateRef<unknown>>();
```

```html
<!-- child template -->
<ng-container [ngTemplateOutlet]="message()"></ng-container>
```

```html
<!-- parent -->
<ng-template #myDescription>
  My <b>description</b>.
</ng-template>
<my-component [message]="() => myDescription"></my-component>
```

### `select`

Use when you want to **project static HTML or elements** from the parent into
specific slots. The `select` attribute is only valid on `<ng-content>`, not
`<ng-container>`.

```html
<!-- child -->
<ng-content select="[description]"></ng-content>
```

```html
<!-- parent -->
<my-component>
  <div description>My <b>description</b>.</div>
</my-component>
```

When using `ng-content` with `select`, prefix the attribute so it is clear
which component it belongs to (e.g. `myFeatureCardDescription`), as it can
otherwise be confusing.

### Basic inputs vs. `ng-content`

**Use `@Input()` (ordinary inputs) when:**

- The content is simple — a string title, description, or number.
- You want parent-to-child **data binding**, not DOM content.
- You want to keep the component easy to test and reuse.

**Use `ng-content` when:**

- You need to project **HTML content**, not just plain data.
- You want rich formatting — icons, links, bold text inside the
  title/description.
- You want to give the parent full template control.

## Immutability & change detection

Immutability matters in Angular, particularly for change detection. Angular
uses object references to detect changes in component state. If an object is
mutated directly, Angular may not detect the change — especially with the
`OnPush` change detection strategy, which relies on reference changes. By
creating a new object rather than mutating an existing one, Angular can
properly detect that state has changed.

In practice:

- Avoid directly modifying objects or arrays in components.
- Use `Object.assign()` or the spread operator to create new objects.
- For arrays, prefer `map()`, `filter()`, or the spread operator instead of
  mutating with `push()`, `pop()`, etc.
- This ensures Angular is aware of state changes and updates the UI accordingly.
