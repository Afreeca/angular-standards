# Error Message Guidelines

How to write error messages that help whoever hits them. These are general
best practices for user- and developer-facing errors.

## Be specific

- Name the **offending value** when the error involves something the caller can
  change (input, setting, parameter). It makes debugging possible even when only
  the response is logged, not the request.
- Disclose long values **progressively** — don't dump huge payloads, but give
  enough to identify the problem.

```text
# Weak
Funds can only be transferred to an account in the same country.

# Specific
Sender account's country (UK) does not match the recipient account's
country (Canada). Funds can only be transferred to an account in the
same country.
```

## Be actionable

- Point toward a **solution or next step**, or state clearly that **no action is
  needed**.

```text
# Weak
The form you completed contains errors.

# Actionable
Enter your email address in the format: name@example.com
```

## Be consistent

- Use a consistent **voice, tense, and format** across the codebase so messages
  are predictable.
- Prefer a stable structure: what happened, which value caused it, and what to
  do next.

```text
# Inconsistent: three different shapes for the same kind of failure
Bad timeout value.
The retry count you gave (-1) isn't allowed.
ERROR: batchSize=0

# Consistent: <what happened> (<value>). <what to do>.
Invalid timeout (-5). Use a value between 1 and 300 seconds.
Invalid retry count (-1). Use a value of 0 or greater.
Invalid batch size (0). Use a value of 1 or greater.
```

## Context by audience

- **End users:** plain language, no stack traces or internal identifiers, a
  clear next step.
- **Developers/operators:** include the specific values, identifiers, and
  context needed to diagnose, since they can act on them.
