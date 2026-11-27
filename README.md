# Angular Standards

A personal, opinionated set of standards and best practices for building
Angular applications with TypeScript. These notes cover coding conventions,
component design, content projection, testing, and a pre-submit review
checklist.

> These are working notes distilled from day-to-day Angular/TypeScript
> development. They favour **clarity, maintainability, and testability** over
> cleverness or minimal code.

## Contents

- **[Coding Standards](docs/coding-standards.md)** — naming, types,
  component design, file structure, and content projection
  (`ng-content`, `ngTemplateOutlet`, `select`).
- **[Testing Standards](docs/testing-standards.md)** — test structure,
  mocks vs. spies, harnesses, test components, and `destroyAfterEach`.
- **[Code Review Checklist](docs/code-review-checklist.md)** — what to check
  before opening or submitting a pull request.

## Guiding principles

- Prefer **explicit, readable code** over clever abstractions.
- Keep components **self-contained**: encapsulate styling, responsiveness,
  and behaviour inside the component rather than leaking it to parents.
- Prefer **reactive, signal-based** APIs.
- Write tests that exercise **user behaviour**, not implementation details.

## License

These are personal engineering notes shared as reference material. Use freely.
