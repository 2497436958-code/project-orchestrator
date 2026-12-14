# Capability routing

Route based on uncertainty, blast radius, and cost of an incorrect answer, not merely file count or verbosity.

| Tier | Suitable work | Examples | Required guardrail |
|---|---|---|---|
| Low | Deterministic, isolated, easy to verify | Formatting, narrow tests, inventory, mechanical edits | Clear file scope and a command or check that proves completion |
| Medium | Bounded implementation or diagnosis | A feature within an existing pattern, unit-test repair, documentation tied to code | Task brief, local tests, explicit non-goals |
| High | Ambiguous or cross-cutting engineering judgment | Architecture, concurrency, migrations, security, performance regressions, difficult debugging | Written decision, alternatives considered, integration review |

Increase a tier when requirements are ambiguous, shared interfaces are changing, data could be lost or exposed, the change has a wide blast radius, or verification is weak. Lower a tier when there is an established local pattern and a fast deterministic check.

Use high tier sparingly. A high-tier planner or reviewer can frame contracts and inspect diffs for several low- or medium-tier implementation tasks. Do not use multiple high-tier workers to independently implement the same uncertain change unless the user explicitly asks for competing approaches.

When a host exposes separate reasoning settings, apply the same tiers to reasoning intensity. When it exposes concrete model names, map the tiers to its available low-cost, balanced, and strongest models; keep host- or organization-specific mappings and budget limits outside this skill in a local overlay.
