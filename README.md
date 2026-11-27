# Angular Standards

A personal, opinionated set of standards and best practices for building
Angular applications with TypeScript — covering coding conventions, the
TypeScript language, reactive state, testing, error messages, and a pre-submit
review checklist.

> These are working notes distilled from day-to-day Angular/TypeScript
> development and from widely-held industry best practice (the official Angular
> and TypeScript docs, and the publicly published *Testing on the Toilet*
> series). They favour **clarity, maintainability, and testability** over
> cleverness or minimal code.

## Contents

- **[Coding Standards](docs/coding-standards.md)** — Angular component design,
  file structure, CSS, content projection (`ng-content`, `ngTemplateOutlet`,
  `select`), and immutability.
- **[TypeScript Practices](docs/typescript.md)** — naming, visibility,
  immutability, types, enums, strict null checks, optional chaining / nullish
  coalescing, exhaustiveness, async, and error typing.
- **[RxJS & Reactive State](docs/rxjs-and-state.md)** — Observables, Signals,
  `toSignal` / `AsyncPipe`, subscription cleanup, operators, and multicasting.
- **[Testing Standards](docs/testing-standards.md)** — core testing principles,
  test doubles, harnesses, test components, and `destroyAfterEach`.
- **[Error Handling](docs/error-handling.md)** — throwing, catching, custom
  error types, async and RxJS error flow, and Angular `ErrorHandler`.
- **[Error Message Guidelines](docs/error-messages.md)** — specific, actionable,
  consistent error messages.
- **[Documentation Best Practices](docs/documentation.md)** — minimum viable
  docs, keeping them fresh, and comments that explain *why*.
- **[Code Review Checklist](docs/code-review-checklist.md)** — what to check
  before opening or submitting a pull request.

## Guiding principles

- Prefer **explicit, readable code** over clever abstractions.
- Keep components **self-contained**: encapsulate styling, responsiveness, and
  behaviour inside the component rather than leaking it to parents.
- Prefer **reactive, signal-based** APIs.
- Prefer **immutable** data; let change detection rely on references.
- Write tests that exercise **user behaviour**, not implementation details.

## License

These are personal engineering notes shared as reference material. Use freely.
