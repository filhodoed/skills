# memory — daily session record

Memory records factual project-session outcomes in one append-only daily file, the source that `digest` later consolidates.

## What it does

- creates one `YYYY-MM-DD-<slug>-memory.md` file for the day, or appends to the existing file;
- separates completed work, decisions, learnings, and open actions, while keeping unapplied discussion out;
- gives every session a stable ID for digest provenance and retry;
- includes relevant commits made that day when a Git repository is available;
- verifies the file, entry count, daily uniqueness, and append-only behavior;
- writes only to the target's documented or explicitly supplied memory directory.

## Two steps

1. `memory` records daily facts, decisions, learnings, evidence, and open actions;
2. [`digest`](../digest/README.md) curates them into one short digest and optionally syncs it to semantic memory.

## What it does not do

Memory does not generate a digest, update project documentation, or perform Git operations. A digest is a separate workflow that consumes daily memory files.

## Typical prompts

```text
Save the memory for this session.
```

```text
Record what we decided and leave the next action for the next session.
```

```text
Consolidate today's work into the project's daily memory.
```

## Portability

The skill uses the runtime context and the target project's documented paths. It does not depend on Claude Code commands, a specific workspace provider, a personal PARA layout, or a model-specific tool.

## Status

Memory is a portable daily-session record skill for Claude Code, Codex, and Gemini CLI.

## License

[MIT](../../LICENSE)
