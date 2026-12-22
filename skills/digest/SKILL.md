---
name: digest
description: Consolidate daily memory records into one short, current digest. Use when asked to digest, consolidate, refine, compress, or update project memory.
---

# Digest

`memory` records daily facts. `digest` turns them into one curated `digest.md`: it adds new durable knowledge, merges repeats, and drops what is resolved, outdated, or already documented.

Daily memory files are the source and are never edited. The digest is meant to be read whole: agents load it at session start, for example with `@memory/digest.md` in `CLAUDE.md`.

## Resolve the target

Set `target-root` to the runtime `cwd`, unless the user supplies another project or area path. Resolve `{memory-path}` in this order:

1. an explicit path supplied by the user;
2. an exact memory path declared in `AGENTS.md` or `CLAUDE.md` at `target-root`;
3. `{target-root}/memory/`.

Read only instruction files at `target-root` and exact files they explicitly point to. Do not recursively search the workspace or infer a sibling directory. If allowed sources conflict, ask which path is canonical.

`{digest}` is `{memory-path}/digest.md`. If there is no `*-memory.md`, report that there is nothing to digest and do not create an empty file.

## File format

```markdown
<!-- digest:state last-run=YYYY-MM-DDTHH:MM:SSZ processed-through=YYYY-MM-DD -->
# Memory digest — {target name}

Daily memory is the source; this file is the compact reading layer.

## Decisions

<!-- digest:item id=decision-shared-adapter source=memory/2026-08-23-topic-memory.md#session-2026-08-23T14-20-05Z -->
- Use the shared adapter, because both runtimes consume the same contract. Source: `memory/2026-08-23-topic-memory.md#session-2026-08-23T14-20-05Z`.

## State and changes

## Learnings

## Open actions
```

Each heading appears once; omit empty ones. Every bullet has an item marker directly above it:

- `id` is stable: it survives rewording, and new knowledge gets a new one;
- `source` is `memory/<file>#session-<ID>`, where `<ID>` is the `memory:session` ID with every `:` replaced by `-`. Keep an existing `digest#...` source as it is. Never invent a source.

**Older digests.** Accept a first line starting with `fde-digest:state`, a `digest-refine:state` line, bold subsection labels, dated `## Digest` sections, and a `digest:sync` line or `hash=`/`sync=` attributes from the old semantic sync. Fold their items into the format above, keeping IDs and sources, and drop the refine marker, the `digest:sync` line, and any `hash=` or `sync=` attribute. A bullet with no marker gets a `legacy-<n>` ID.

## 1. Find new sessions

Process daily files dated on or after `processed-through`; with no digest, process all of them. Skip any session ID already cited as a source, since the same day's file may have grown. If a digest exists without a readable state marker, ask before writing.

Check the existing items against § 2, Existing items, on every run. With no new session, no older format to fold, and nothing to correct, report that nothing changed and stop.

## 2. Curate

Read the whole digest and the new sessions in chronological order, then edit item by item. Leave untouched items byte-for-byte unchanged.

**New items.** Add decisions with their reasons, durable state changes, learnings that prevent repeated failure, and open actions. Skip what the instruction files at `target-root` already say. Write each one so it is understandable on its own: the rule or fact first, then the reason, then when it applies, in the words someone would use to ask about it. When an event taught something, lead with the lesson and keep the fact that proves it.

- Event only: `Fixed the installer: the old entry guard never ran on Node 20.`
- With the lesson: `Do not use import.meta.main as an entry guard: before Node 24.2 the block never runs. This left the installer silently idle on Node 20.`

**Existing items.** Never reword, merge, or drop a valid item only to shorten the digest or improve its style: measured, shortening loses answers. Change one only when it is:

- **outdated**: an instruction file, a newer daily record, or a missing file contradicts it. Check that each file it presents as current still exists in `target-root` or the documented Git path. Correct it from the instruction file or a daily record, keeping its ID; remove it when nothing in it is still true. When neither source shows what is true now, keep it and report it;
- **already documented**: the instruction files at `target-root` say all of it, including the reason. Remove it;
- **repeated or resolved**, by the rules below.

- **Merge** bullets that say the same thing, keeping the fullest current version, its ID, and the most recent source.
- **Remove** superseded wording, actions shown as completed, and transient detail, only when the memory, the digest, or the check above supports it.
- **Leave out** command minutiae, unapplied proposals, secrets, and unnecessary personal data.

If two decisions conflict and the record does not show which is current, keep both with a conflict note and report it. Never settle it by guessing.

An item whose source is `digest#...` has no daily record to recover it from. Before rewording, merging, or removing it, append its marker and original text to `{memory-path}/digest-legacy.md`. That file is an archive: never read it as current knowledge.

## 3. Write

Before writing, keep a temporary copy of the current digest outside `{memory-path}`. Write the new version, update the state marker, and set `processed-through` to the newest source date read. Restore the copy if verification fails.

## 4. Verify and report

Confirm:

1. the state marker is the first line and matches this run;
2. no heading is duplicated and every bullet has an ID and source;
3. every item of the previous digest is present, merged, or removed for a reason you can state;
4. every removed item was outdated, already documented, repeated, or resolved, and any lesson still valid in it survives;
5. every reworded, merged, or removed `digest#...` item is in `digest-legacy.md`;
6. no daily memory file changed.

Report the sessions read, word count before and after, items added, merged, corrected, and removed with the reason, and conflicts.

## Scope boundaries

Digest writes only `{digest}` and `{memory-path}/digest-legacy.md`. Its validity check is limited to instruction files and file existence; it does not audit the code. It does not create daily memory or perform Git operations.
