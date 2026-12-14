# Local Overlay Example for `project-orchestrator`

Copy and adapt this snippet into your repository's `AGENTS.md`, `CLAUDE.md`, or personal agent rules to bind `project-orchestrator`'s portable capability tiers to your host's models and team policies.

```markdown
## Project Orchestrator Local Policy

### Capability tier mapping
- **Low:** `<your-fast-model>` (reasoning: low) — formatting, mechanical edits, focused unit tests, inventory.
- **Medium:** `<your-balanced-model>` (reasoning: medium) — scoped feature implementation within established patterns.
- **High:** `<your-strongest-model>` (reasoning: high) — schema/API contracts, security/auth reviews, migration safety, final integration.

### Workspace and concurrency
- Maximum concurrent implementation workstreams: `3`.
- Use isolated git worktrees for parallel implementation; only the integration owner merges to the target branch.
- Single-owner shared files: `package.json`, lockfiles, `src/routes/index.ts`, and `db/migrations/*`.

### Approval and escalation gates
- Pause for human confirmation before running destructive migrations, modifying auth/RBAC defaults, or publishing packages.
- Escalate after 1 failed re-brief on the same root cause.
```
