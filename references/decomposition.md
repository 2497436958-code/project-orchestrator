# Decomposition and dependency rules

Create a subproject only when it has a distinct outcome, bounded ownership, and a verification path. Prefer boundaries already present in the repository: packages, services, public APIs, schemas, tests, or deployment units.

Stay in **Direct** mode when the change fits cleanly in one module, coupling makes handoffs more expensive than execution, or initial discovery has not yet established stable boundaries.

Use **Staged** work when one output defines another's contract:

```text
requirements / discovery -> architecture or interface decision -> implementation -> integration validation
```

Use **Parallel** work only when simultaneous changes do not compete for the same contract:

```text
research                ─┐
isolated implementation ─┼→ integration owner → end-to-end validation
focused tests           ─┘
```

Avoid splitting by arbitrary layers when that creates artificial coordination. A small vertical slice with implementation and tests together is often a better subproject than separate frontend, backend, and test tasks.

## Write isolation and shared files

- Prefer isolated branches or git worktrees for concurrent implementation; only the integration owner merges them.
- When workstreams share a working directory, assign strictly disjoint write paths.
- Shared or generated files (`package.json`, lockfiles, barrel/index entrypoints, route tables, schema or migration sequences, shared test fixtures) must have a single owner and must never be edited concurrently across workstreams.

## Centralized ownership

The orchestrator retains ownership of: user requirements, architecture, shared contracts, dependency ordering, conflict resolution, external side effects, and final acceptance.
