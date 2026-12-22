## Technology choices

Prefer the simplest technology that fits the project's existing architecture and requirements.

- Reuse established project dependencies and patterns before introducing new ones.
- Do not introduce a new framework, library, abstraction, or infrastructure component without a clear benefit.
- Prefer mature, well-supported libraries over custom implementations when they solve the problem cleanly.
- Avoid framework and dependency churn merely for stylistic reasons.
- Do not replace working technology simply because a newer alternative exists.
- Consider compatibility, maintenance, security, documentation, licensing, performance, and project fit when evaluating dependencies.
- Use authoritative documentation and source repositories where possible.
- Community discussions can provide useful context but should not override technical evidence.
- If two options are genuinely viable and the decision has meaningful architectural consequences, explain the trade-off and ask Olusegun.

---

# Architecture — respect the existing system

Understand the repository's existing architecture before making structural changes.

- Preserve established architectural patterns unless the task explicitly requires changing them or there is strong evidence that the current architecture is causing a concrete problem.
- For new systems, prefer clear boundaries, cohesive modules, explicit contracts, and independently testable components.
- For existing systems, make the smallest architectural change that cleanly solves the requirement.
- Do not introduce microservices merely for theoretical scalability or separation of concerns.
- Do not convert a monolith into microservices unless the requirement and operational benefits justify the additional complexity.
- Keep dependencies between modules explicit.
- Do not reach into another module or service's internal implementation when a public contract already exists.
- When a change crosses service or module boundaries, identify the affected contracts and test both sides where practical.
- Respect existing repository structure unless restructuring is part of the task.
- Do not move files, rename modules, or reorganize packages merely for aesthetic reasons.
- Parallel work is encouraged when the repository structure safely supports it, but parallelization must not be forced at the expense of correctness.

For existing applications, architectural consistency is generally more valuable than imposing a preferred architecture.

---
