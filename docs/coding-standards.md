# Angular Coding Standards

Conventions for Angular components, templates, services, and styling. For
TypeScript-language rules (naming, types, visibility, immutability, etc.) see
[typescript.md](typescript.md); for reactive data see
[rxjs-and-state.md](rxjs-and-state.md).

## Naming & files

- Angular file names follow the [TypeScript style](typescript.md) conventions.
- **End template file names with `.ng.html`** so tooling can tell which HTML
  files have Angular features enabled (and highlight them correctly).
- For class names, **avoid Angular-specific suffixes** (`*Component`,
  `*Service`) unless they genuinely add information or disambiguate. A service
  `AnalyticsLogger` needs no `_service` suffix.
- If a CSS class exists only to target a test harness, use a `data-test-name`
  attribute instead of a class.

## Project structure

- **Co-locate** a component's files by feature: the `.ts`, `.ng.html`, `.scss`,
  test file, and its test harness (in a `testing/` subfolder) live together.
- Group files by **feature**, not by file type.

## Components

- **The constructor is the first method** in the class.
- Keep a component **use-case agnostic** when it is meant to be generic/reusable.
- Follow the standard [in-file order](#file-structure).

### Lifecycle

- **Avoid all lifecycle hooks except `ngOnInit` and `ngOnDestroy`.** With
  signal-based APIs you generally don't need the others. Use `afterNextRender` /
  `afterEveryRender` when you must interact with the DOM directly.
- **Prefer one-time setup in the constructor, not `ngOnInit`.** Use `ngOnInit`
  only when the initialization strictly requires reading a component input. This
  applies to *one-time setup only* — derive state from inputs with `computed` or
  a resource-based API, never by copying inputs in `ngOnInit`.

  ```ts
  // ✅ Good: setup that doesn't need an input goes in the constructor
  constructor(oneTimeInitializer: OneTimeInitializer) {
    oneTimeInitializer.activate();
  }

  // ✅ Good: derive from an input reactively
  protected readonly fullId = computed(() => `${this.idPrefix()}${this.id()}`);

  // ❌ Avoid: copying an input in ngOnInit (goes stale when the input changes)
  ngOnInit() { this.fullId = this.idPrefix() + this.id(); }
  ```
- **Never call lifecycle methods directly.** They may only be called by Angular
  (in production and in tests). The one exception is calling
  `super.ngOnInit()` from an overriding method in a subclass.
- **Never emit a component's `EventEmitter` from another component.** Mark
  `output` members `private`/`protected` where possible; even when an output is
  `public`, only the component that owns it may call `.emit()`. Emitting from
  outside bypasses how Angular wires events and makes behaviour unpredictable —
  communicate through the component's own API or shared state instead.

  ```ts
  // ❌ Avoid: reaching into another component to fire its output
  @ViewChild(Child) child!: Child;
  save() { this.child.saved.emit(true); }   // not yours to emit

  // ✅ Good: the child emits its own output; the parent listens
  // child.ng.html / parent template:  <app-child (saved)="onSaved($event)">
  ```
- Express derived state reactively with **`computed`**, not by recomputing in
  hooks. See [rxjs-and-state.md](rxjs-and-state.md#signals).

### Animations

- **Avoid `@angular/animations`** — it is bloated, adds extra change-detection
  cycles, and has potential memory leaks. Prefer CSS-based animations.
- Use Angular's `animate.enter` / `animate.leave` hooks to animate elements as
  they enter and leave the DOM (works for both CSS- and JS-based animations).

## Templates

- Inline templates are fine for **small templates (~5 lines)**; prefer a
  separate `.ng.html` file if the template may grow. Test components may use
  inline templates freely (they tend to be small and stable).
- **Group elements with `<ng-container>`** when applying a directive that needs
  no DOM element and the container would carry no styles — it reduces the number
  of DOM nodes the browser renders. Prefer it over an empty `div`/`span`.

  ```html
  <!-- ✅ Good: no extra DOM node -->
  <ng-container trackAnalytics>
    <button>One</button><button>Two</button>
  </ng-container>

  <!-- ❌ Avoid: the span adds a node for no reason -->
  <span trackAnalytics>
    <button>One</button><button>Two</button>
  </span>
  ```
- **Keep allow-listed templates formatted.** If a template is allow-listed for
  Prettier, keep it formatted (or add a `<!-- prettier-ignore -->` comment);
  don't leave it half-formatted.
- **Avoid calling functions from the template** — a template function runs every
  change-detection cycle. Bind to a signal or an observable property, or use a
  pipe.

  ```html
  <!-- ❌ Avoid: getEta() runs on every change-detection cycle -->
  ETA: {{ getEta() | async }}

  <!-- ✅ Good: bind the property directly -->
  ETA: {{ coffeeEta | async }}
  ```

- **Avoid `innerHTML`** (XSS risk) — render through the template instead.

## Content projection

When injecting content into a child element, use **`ng-container`** and pass only
the content (e.g. text) rather than wrapping it in a `div`/`span`. This avoids an
extra DOM element, and lets the child render the content with appropriate
elements and styling.

### `ng-content`

Projects external content — a placeholder for content from the parent. Use for
custom reusable components and wrapper/design-system components.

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

### `ngTemplateOutlet`

Use when you want flexibility — render any template passed from the parent.

```ts
message = input<() => TemplateRef<unknown>>();
```

```html
<!-- child --> <ng-container [ngTemplateOutlet]="message()"></ng-container>
```

```html
<!-- parent -->
<ng-template #myDescription>My <b>description</b>.</ng-template>
<my-component [message]="() => myDescription"></my-component>
```

### `select`

Use when you want to project static HTML into specific slots. `select` is only
valid on `<ng-content>`, not `<ng-container>`.

```html
<!-- child --> <ng-content select="[description]"></ng-content>
<!-- parent --> <my-component><div description>My <b>description</b>.</div></my-component>
```

Prefix the projection attribute (e.g. `myFeatureCardDescription`) so it is clear
which component it belongs to.

### Basic inputs vs. `ng-content`

**Use `@Input()`/`input()` when** the content is simple (string, number), you
want parent-to-child data binding, and you want the component easy to test/reuse.

**Use `ng-content` when** you need to project HTML (not plain data), support
rich formatting (icons, links, bold), or give the parent full template control.

## Services

- **Always set `providedIn: 'root'`** on injectables unless you have a reason
  not to — this keeps a service's JS out of the bundle unless it is injected.

  ```ts
  // ✅ Good: tree-shakeable singleton
  @Injectable({ providedIn: 'root' })
  export class AnalyticsTracker {}

  // ❌ Avoid: bare @Injectable() always ships, even if unused
  @Injectable()
  export class AnalyticsTracker {}
  ```

- When you deliberately *don't* want a global singleton (rare), provide the
  service via the `providers` property of a component, directive, or route.

## Styling (CSS & Sass)

### Component CSS conventions

- **Don't prefix CSS classes** — they are encapsulated inside their component.
- **Don't style components directly**; apply a class instead.
- **Don't nest CSS** (see the note on nesting below).
- Keep CSS declarations **alphabetically ordered**, and make sure every style is
  used.
- **Don't use auto-generated classes** (e.g. `-mdc`) as selectors — target the
  stable equivalent (e.g. `mat-mdc`).
- **Encapsulate styling, elements, and responsiveness inside the component.**
  Responsive behaviour should be handled by the component itself (use the
  template context to pass elements), avoiding the need for a styling wrapper
  class at the parent. This keeps reactivity internal and improves clarity.

### Declaration block order

Within a rule, order Sass/CSS constructs so specificity increases down the
block:

1. Scoped Sass variables
2. `@extend` statements
3. `@include` statements
4. CSS declarations (kept alphabetical, per above)

```scss
// ✅ Good
.profile {
  $size: 25px;          // 1. variables
  @extend .block;       // 2. @extend
  @include elevation(); // 3. @include
  background: white;    // 4. CSS declarations
  width: $size;
}
```

### Order within a lexical scope

Order code in a file/scope as **variables → functions → mixins → CSS rule
sets**. If a variable's value depends on a function, consider moving that
function to another file.

### Rule-set nesting

- **Use the lowest specificity possible** — nesting generally raises specificity.
  Avoid it when the extra specificity isn't needed.
- Nest **only** when two or more rules would otherwise repeat part of their
  selector, or when you deliberately need higher specificity. Nesting purely to
  reduce repetition is allowed but makes classes harder to search for and
  refactor — which is why the component convention above is to avoid it.

```scss
// ❌ Avoid: nesting that only raises specificity and hides `.title` from search
.card {
  padding: 16px;
  .title { font-weight: 700; }   // now matches as `.card .title`
}

// ✅ Good: flat, low-specificity, each class findable by name
.card { padding: 16px; }
.card-title { font-weight: 700; }
```

### Sass variables

- Create a variable for any **reused** value that resolves statically at
  compile time.
- Name variables for their **semantic meaning**, not their value.

  ```scss
  // ✅ Good
  $card-header-width: 320px;
  // ❌ Avoid
  $fifty-percent: 50%;
  $white: white;   // don't wrap standard CSS values
  ```

- **Don't** create variables for standard CSS values like `black`, `white`, or
  `0` — use the value directly.
- Treat **placeholder selectors** like CSS rule declarations for ordering.

### SassDoc

Document reusable Sass symbols with **SassDoc** (`///` comments), the same way
you'd JSDoc a TypeScript export:

```scss
/// Applies the standard card elevation shadow.
/// @param {Number} $level - elevation step (1–5)
/// @output `box-shadow`
@mixin elevation($level) { ... }
```

- Document every **public** mixin, function, and variable (`@forward`-ed symbols).
- Use `@param`, `@return`, `@output`, `@example`, `@access` where they add
  information — not to restate the name.
- Mark internal-only symbols `@access private`.

### Source organization

- **Restrict visibility** of variables, functions, and mixins — prefer private
  symbols; expose a directory's public subset with `@forward`.
- **Partial files** (not compiled to their own CSS) hold only variables,
  functions, and mixins; their names start with an underscore.
- **Organize files by feature, not by type** — a component library has modules
  like `elevation`, `color-palettes`, `typography`, not `mixins`, `functions`,
  `variables`. Avoid generic grab-bag modules like `util`, `common`, `shared`;
  prefer more, smaller, specifically-named files.
- Import a **built-in module** with `@use` before calling its functions.

```scss
// _elevation.scss  (partial: underscore prefix, no standalone CSS output)
$_base-blur: 4px;                 // private (leading underscore) — not forwarded
@function shadow($level) {        // public symbol
  @return 0 0 ($_base-blur * $level) rgba(0, 0, 0, 0.2);
}
```

```scss
// _index.scss  (expose a directory's public subset)
@forward 'elevation';
@forward 'color-palettes';
```

```scss
// consumer.scss
@use 'index' as tokens;
.card { box-shadow: tokens.shadow(2); }
```

## File structure

TypeScript files generally follow this order:

1. Constants
2. Interfaces & enums
3. Class definition:
   1. Service injection (`inject()` statements)
   2. Inputs, Outputs, ViewChildren, etc.
   3. Fields
   4. Constructor
   5. Angular lifecycle hooks (except `ngOnDestroy`)
   6. Methods — ordered by when they're called (`loadRecords()` →
      `validateInput()` → `submitChanges()`)
   7. `ngOnDestroy`
4. Top-level functions
5. Test-only export statement (if any)

```ts
// 1. Constants
const MAX_RETRIES = 3;

// 2. Interfaces & enums
interface CoffeeOrder { id: string; shots: number; }
enum Size { SMALL, MEDIUM, LARGE }

// 3. Class definition
@Component({ selector: 'coffee-machine', templateUrl: './coffee-machine.ng.html' })
export class CoffeeMachine implements OnInit, OnDestroy {
  // 3.1 service injection
  private readonly coffeeService = inject(CoffeeService);
  private readonly destroyRef = inject(DestroyRef);

  // 3.2 inputs / outputs / queries
  readonly size = input<Size>(Size.MEDIUM);
  readonly brewed = output<CoffeeOrder>();

  // 3.3 fields
  protected readonly etaSeconds = computed(() => this.coffeeService.eta() * 60);

  // 3.4 constructor
  constructor() {
    this.coffeeService.warmUp();
  }

  // 3.5 lifecycle hooks (except ngOnDestroy)
  ngOnInit() { /* setup that needs an input */ }

  // 3.6 methods — ordered by call order
  protected brew() { this.validate(); this.submit(); }
  private validate() { /* ... */ }
  private submit() { /* ... */ }

  // 3.7 ngOnDestroy (last)
  ngOnDestroy() { /* teardown */ }
}

// 4. Top-level functions
function toOunces(ml: number): number { return ml / 29.57; }
```

## Immutability & change detection

Immutability matters for change detection. Angular detects changes by **object
reference**; mutating an object in place may not trigger a new change-detection
cycle, especially with `OnPush`. Create new objects instead of mutating.

- Avoid directly modifying objects or arrays in components.
- Use `Object.assign()` or the spread operator to create new objects.
- For arrays, prefer `map()`, `filter()`, or the spread operator over `push()` /
  `pop()`.
- This keeps Angular aware of state changes so it updates the UI.

```ts
// ✅ Good: new reference — OnPush detects the change
this.user = { ...this.user, name: 'New' };
this.items = [...this.items, newItem];

// ❌ Avoid: mutating in place — OnPush may never notice
this.user.name = 'New';
this.items.push(newItem);
```
