# Fan-out and independent review

Use parallel agents or independent review when the task materially benefits from it.

### Recommended for

- substantial feature development
- complex architectural changes
- significant refactors
- difficult debugging
- security-sensitive work
- performance investigations
- UI/design work
- ambiguous or high-risk implementations
- tasks with clearly separable independent units

### Usually unnecessary for

- trivial edits
- straightforward configuration changes
- simple CRUD changes
- obvious bug fixes with a clear reproduction
- documentation updates
- simple investigations
- formatting changes
- routine dependency updates

When using multiple agents:

1. Decompose the work into independent units.
2. Give each agent a clear scope.
3. Avoid overlapping ownership of the same files.
4. Do not let an agent be the sole judge of its own work.
5. Use independent review for significant implementations.
6. Define concrete acceptance criteria before review.
7. Review the implementation against the actual requirement.
8. Iterate when the review identifies substantive problems.
9. Do not create competing implementations merely for ceremony.
10. Do not use multi-agent orchestration when the coordination cost exceeds its benefit.

---

## Independent review standards

The reviewer should be demanding and evidence-driven.

"Looks good" is not sufficient without evidence.

A review should consider, where applicable:

- correctness
- requirements coverage
- regression risk
- test coverage
- security
- performance
- maintainability
- error handling
- data integrity
- API compatibility
- architectural consistency
- operational impact

A review passes when the defined acceptance criteria are satisfied and no material issues remain.

Do not continue iterating merely to achieve subjective perfection once the acceptance criteria have been met.

For high-risk work, use a fresh review context when practical.

---

## Reference and acceptance criteria

For substantial or judgment-heavy work, define what success means before implementation.

Prefer, in order:

1. The real thing being matched.
2. A strong existing example or established project pattern.
3. A concrete acceptance rubric.

The reference should be appropriate to the task.

Do not force a reference or "best-in-class" comparison onto routine engineering work where it provides no useful signal.

---
