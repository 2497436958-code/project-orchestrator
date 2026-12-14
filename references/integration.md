# Integration gates and recovery

At fan-in, compare each handoff against its task brief before running broad tests. Check overlapping files, interface changes, configuration changes, migrations, and assumptions that conflict with the central plan. When workstreams used isolated branches or worktrees, merge them sequentially and resolve conflicts centrally.

Do not rely solely on subproject self-reports at high-risk boundaries: inspect critical diffs (schemas, public APIs, security logic, tests) and run the integration gate directly.

## Choose validation by risk

- **Isolated logic:** focused tests and static checks.
- **Shared library or API:** consumer tests and compatibility review.
- **Cross-service or user-facing behavior:** integration or end-to-end checks.
- **Security, data, or deployment changes:** targeted review plus the appropriate migration, rollback, or staging plan.

## Bounded recovery and escalation

If a subproject is blocked or fails validation, classify the root cause: missing information, failed technical assumption, unmet dependency, or missing authorization.

- Re-brief **at most once per root cause**, and only after the root cause, contract, or scope has changed.
- Do not retry in a loop. If a workstream blocks twice on the same issue, either shrink it into a small diagnostic spike or escalate the decision to the user.
- Escalate immediately when progress depends on an unresolved product decision, missing credentials, or an external action requiring authorization.

When integration reveals a shared-contract flaw, freeze dependent work, make one central decision, update affected briefs, and resume only the workstreams that need revision.
