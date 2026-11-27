# Documentation Best Practices

> "Say what you mean, simply and directly." — Brian Kernighan

## Minimum viable documentation

A small set of **fresh and accurate** docs beats a large pile of documentation
in various states of disrepair. Write short, useful documents; cut everything
unnecessary — out-of-date, incorrect, or redundant information. Keep docs alive
but **frequently trimmed, like a bonsai tree**.

## Update docs with the code

Change documentation in the **same pull request** as the code change. This keeps
docs fresh and gives you a natural place to explain to your reviewer what you're
doing. Docstrings, header comments, and `README` files should be updated
alongside the change that affects them.

## Delete dead documentation

Dead docs misinform, slow people down, and set a precedent for leaving messes
behind. If your docs are in bad shape, don't try to fix everything at once:

- Take it slow — doc health accumulates gradually.
- First delete what you're **certain** is wrong; ignore what's unclear.
- Get the whole team involved; scan each doc and make a simple keep-or-delete
  call.
- When migrating, default to deleting/leaving behind — stragglers can be
  recovered from history.
- Iterate.

## Prefer the good over the perfect

Documentation is an art — there is no perfect document, only proven methods and
prudent guidelines. Don't let perfect be the enemy of good.

## Documentation is the story of your code

Writing excellent code doesn't end when it compiles or hits 100% coverage.
**Write for humans first, computers second.** Engineering documentation spans a
spectrum:

1. **Meaningful names** — good naming lets the code convey information that would
   otherwise need a comment, at every level (locals, classes, files,
   directories).
2. **Inline comments** — explain what the code itself cannot: *why* it's there,
   not *what* it does.

   ```ts
   // ✅ Good: explains WHY
   // Retry once: the upstream service drops the first request after a cold start.
   await retry(fetchData, 1);

   // ❌ Avoid: restates WHAT the code already says
   // Retry fetchData one time.
   await retry(fetchData, 1);
   ```
3. **Method & class comments** — the header/docstring API documentation that says
   what a method does and how to use it. This is the **contract of how your code
   must behave**, aimed at future callers.
