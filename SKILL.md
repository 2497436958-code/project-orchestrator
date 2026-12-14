---
name: project-orchestrator
description: Coordinate large, multi-part software projects using scoped subprojects, capability-aware routing, minimal-context handoffs, and integration gates. Use when a request spans multiple modules, needs staged architecture-before-code delivery, or benefits from delegated workstreams; not for small, self-contained edits or quick single-file fixes.
license: MIT
metadata:
  author: 2497436958-code
  version: "0.1.0"
---

# Project Orchestrator

Turn a large request into independently verifiable work without losing architectural coherence. Act as the integration owner: preserve the user's goals, manage dependencies, and keep high-context decisions centralized.

## Start with a short orchestration plan

Before delegating, inspect the relevant repository or artifacts and state the intended outcome, constraints, likely deliverables, and decisions that must remain centralized. Do not create subprojects merely to parallelize trivial work.

Pause for user confirmation before delegating if requirements, shared contracts, or irreversible trade-offs remain open; otherwise proceed.

Choose one mode:

- **Direct:** the change is small or tightly coupled; handle it in one stream.
- **Staged:** an architectural, data, or interface decision must precede implementation.
- **Parallel:** workstreams have disjoint write scopes or stable contracts. Identify the fan-in owner and integration gate first.

If the host has no subagent delegation, execute Staged or Parallel workstreams sequentially in isolated phases using the same brief and handoff boundaries. For runs with more than three workstreams or spanning multiple turns, keep a compact status ledger (plan, active contracts, handoff states) so context compaction does not lose decisions.

Read [decomposition guidance](references/decomposition.md) when defining workstreams. Read [routing guidance](references/routing.md) whenever selecting a model or reasoning level.

## Delegate with a contract, not a transcript

Give each subproject only the files, decisions, constraints, and acceptance criteria it needs. Assign disjoint write scopes or isolated branches/worktrees for concurrent work, and designate a single owner for shared files (manifests, lockfiles, entrypoints, migrations). A subproject may not silently expand its scope or alter another workstream's interface.

Every brief must include the fields in [task brief](references/task-brief.md). Every return must include the fields in [handoff](references/handoff.md). This is the primary mechanism for context compression.

## Route effort by uncertainty and blast radius

Use the least expensive capable route. Reserve the highest-capability or highest-reasoning route for irreversible decisions, ambiguous failures, cross-module design, security-sensitive work, and final integration review. Use lower-cost routes for bounded, easily verified work.

If the host cannot choose a model or reasoning level, express routing as a recommended capability tier and continue with the available route. Do not claim that a capability change occurred unless the host confirms it.

## Integrate deliberately

Do not merge results solely because each subproject reports success. Compare handoffs against their briefs, resolve overlap centrally, inspect high-risk diffs, and run integration-level validation directly proportionate to the risk.

Read [integration guidance](references/integration.md) before fan-in, when a subproject fails, or when interfaces change. Escalate instead of repeatedly retrying if the issue depends on a missing decision, an unavailable credential, conflicting requirements, or an external action requiring authorization.

## Completion

Report the delivered outcome, validation performed, remaining risks, and any decisions deferred to the user. Keep the final report short; preserve detailed subproject evidence in their handoffs.
