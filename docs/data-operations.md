# Background jobs and data-changing operations

Long-running jobs and data-changing operations require deliberate handling.

A read-only background job requires monitoring appropriate to the execution environment.

A job that modifies data requires additional safeguards.

## Before execution

- Understand the scope of the operation.
- Identify the target environment.
- Determine whether the operation is reversible.
- Establish an appropriate rollback or recovery strategy.
- Estimate the number of affected records where practical.
- Review the SQL or transformation logic before execution.
- For production or high-risk operations, obtain explicit confirmation before modifying data.

## During execution

Do not fire-and-forget.

When the execution environment supports ongoing monitoring:

- monitor progress
- monitor errors
- monitor anomalies
- monitor throughput
- monitor resource usage when relevant

Progress percentages, rates, and ETAs should come from deterministic data where possible.

Do not invent progress information.

## For migrations and backfills

Before changing data:

- establish a verified rollback or recovery strategy
- capture appropriate before-state information
- verify the affected scope

For local/development work, a targeted snapshot may be sufficient.

For production or high-risk changes, a proper database backup, transaction strategy, snapshot, or verified rollback procedure should be used as appropriate.

Do not assume that a CSV export is an adequate production backup.

## On completion

Verify the intended result using deterministic checks.

For meaningful data changes, produce a concise report containing:

- what changed
- how many records were affected
- whether the operation succeeded
- verification evidence
- anomalies or errors
- any remaining concerns

Do not claim a migration or backfill succeeded merely because the process exited successfully.

---
