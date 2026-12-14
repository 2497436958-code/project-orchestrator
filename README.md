# Project Orchestrator

An open, host-agnostic [Agent Skill](https://agentskills.io/) for coordinating large, multi-part software projects through scoped subprojects, capability-aware routing, minimal-context handoffs, and deliberate integration gates.

It is a lightweight orchestration layer, not a rigid multi-agent runtime. It works with hosts that support subagents and model routing, and degrades gracefully when a host cannot switch models (records a recommended capability tier instead of claiming a route change) or lacks subagent delegation (runs scoped phases sequentially with the same brief/handoff boundaries).

## What it adds

- **Right-sized execution modes:** chooses **Direct**, **Staged**, or **Parallel** instead of parallelizing trivial work or splitting arbitrarily by horizontal layers.
- **Capability-aware routing:** maps bounded work to **Low**, **Medium**, or **High** tiers by uncertainty, blast radius, and cost of failure rather than file count.
- **Context compression by contract:** replaces transcript dumps with compact [task briefs](references/task-brief.md) and factual [handoffs](references/handoff.md).
- **Write isolation & deliberate fan-in:** keeps architecture, shared files, contracts, diff inspection, and integration gates under a single owner with bounded retry rules.

## Install

### With the Agent Skills CLI

```bash
npx skills add 2497436958-code/project-orchestrator
```

### Manual install

Clone or copy this repository into your agent's skills directory under `project-orchestrator/`:

| Host | Typical user-level skill directory | Invocation |
|---|---|---|
| Codex | `~/.codex/skills/project-orchestrator` | `$project-orchestrator` (or implicit) |
| Claude Code | `~/.claude/skills/project-orchestrator` | `/project-orchestrator` (or implicit) |
| Cursor | `~/.cursor/skills/project-orchestrator` | Implicit or `@` reference |
| Antigravity | `~/.gemini/antigravity/skills/project-orchestrator` | Implicit when task matches |

> Note: `agents/openai.yaml` is an optional metadata manifest read by Codex; other hosts ignore it cleanly.

## Usage

Invoke the skill explicitly or describe a multi-module project that benefits from staged contracts or parallel delivery:

```text
Use $project-orchestrator to add multi-tenant access control to this application.
First decide the data and API contract, then split independent implementation and test work,
and reserve the strongest review for migration safety and final integration.
```

See [examples/multi-tenant-walkthrough.md](examples/multi-tenant-walkthrough.md) for a complete example of the resulting orchestration plan, task brief, handoff, and integration gate.

## Repository layout

```text
project-orchestrator/
├── SKILL.md                              # Core orchestration protocol (kept concise for low context overhead)
├── agents/
│   └── openai.yaml                       # Optional Codex UI & invocation metadata
├── references/                           # Loaded on demand by the agent
│   ├── decomposition.md                  # Direct / Staged / Parallel boundaries & write isolation
│   ├── routing.md                        # Low / Medium / High capability tier matrix
│   ├── task-brief.md                     # Contract template for delegated workstreams
│   ├── handoff.md                        # Factual return template for completed/blocked work
│   └── integration.md                    # Fan-in checks, risk-based validation, and recovery rules
├── examples/                             # Human-facing templates and worked examples
│   ├── local-overlay.example.md          # Example org/host model-routing & policy overlay
│   └── multi-tenant-walkthrough.md       # End-to-end sample orchestration run
├── LICENSE
└── README.md
```

## Extending with a local overlay

Keep host-specific model IDs, reasoning flags, budget limits, and approval policies **outside** the core skill so this package stays portable across Codex, Claude Code, Cursor, Antigravity, and other compatible hosts.

Add a short local rule (for example in your repo's `AGENTS.md` or `CLAUDE.md`) that maps the abstract tiers:

```markdown
## Local project-orchestrator overlay
- Low tier: fast/low-cost model, low reasoning
- Medium tier: balanced coding model, medium reasoning
- High tier: strongest reasoning model, high reasoning
- Approval gate: pause before database migrations, auth changes, or external deploys
```

See [examples/local-overlay.example.md](examples/local-overlay.example.md) for a fuller copy-paste template.

## Contributing

Contributions that keep the core skill concise, portable, and free of host lock-in are welcome. Prefer tightening existing rules or adding clear examples over expanding `SKILL.md` into a heavy framework.

## License

MIT. See [LICENSE](LICENSE).
