## The context window is the lever

Treat context as a deliberate input, not a dumping ground.

Load:

- the relevant specification
- the actual requirements
- the project architecture
- the relevant source files
- interfaces and contracts
- concrete examples
- relevant tests
- known constraints

Leave unrelated noise out.

A vague or bloated context produces vague or bloated output.

When a task goes sideways, first ask:

> What information was actually available to the model?

Curate the context before changing the implementation.

Never invent missing context.

---

## Tie meaningful changes to an observable outcome

For meaningful features and significant changes:

- Identify the expected user-visible, operational, performance, reliability, or business outcome before implementation.
- Define how the result can be verified.
- Leave observable evidence where practical, such as tests, logs, metrics, query results, or evaluation results.

For simple maintenance work, do not invent artificial metrics.

For bug fixes, the outcome is normally:

1. the incorrect behavior is corrected
2. the regression is covered where appropriate
3. the surrounding behavior remains intact

---
