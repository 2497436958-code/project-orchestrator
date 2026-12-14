# Subproject handoff

Return a handoff that is useful without the original subproject transcript:

```markdown
## Result
Completed / partially completed / blocked, followed by a one-sentence outcome.

## Changes or findings
Files changed, decisions made, or research conclusions.

## Validation
Exact commands/tests run, scope covered, and observed outcome. State explicitly when validation was not run or was partially skipped.

## Contract impact
New or changed interfaces, assumptions, migrations, configuration, or compatibility effects. Say `none` when applicable.

## Risks and follow-ups
Known gaps, blockers, and the exact owner or next action.
```

Keep it factual. Never mark a result complete when a required acceptance check has not run, has failed, or passed only after weakening tests or relaxing contracts.
