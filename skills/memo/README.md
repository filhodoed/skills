# memo — project memory as separate facts

Memo keeps project memory as one file per durable fact, plus a short index, `MEMO.md`, that agents load at session start.

## What it does

- writes each decision, preference, or pointer worth keeping as its own small file, typed `user`, `feedback`, `project`, or `reference`;
- updates or deletes an existing fact instead of duplicating it;
- retires closed facts, keeping only what can still change future work, and quotes each deleted fact in the report;
- keeps `project_current-state.md` short: where the work stands, next actions, blockers, and open decisions, with backlog in a separate fact;
- covers every project a session worked on, and keeps next actions left open by parallel sessions;
- maintains `MEMO.md`, one line per fact, the only file an agent needs to read first;
- skips what Git, ADRs, code, or instruction files already record.

## Load it

Point the project's instruction file at the index, for example in `CLAUDE.md`:

```markdown
@memory/MEMO.md
```

Agents read individual fact files only when the index says they are relevant.

## What it does not do

Memo keeps no session log or digest, does not update project documentation, and performs no Git operations.

## Typical prompts

```text
Save the memory for this session.
```

```text
Record what we decided and leave the next action for the next session.
```

## Portability

The skill uses the runtime context and the target project's documented paths. It does not depend on Claude Code commands, a specific workspace provider, or a model-specific tool.

## License

[MIT](../../LICENSE)
