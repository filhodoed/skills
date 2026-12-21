---
name: digest
description: Consolidate daily memory records into one short, current digest and sync it to semantic memory. Use when asked to digest, consolidate, refine, compress, or update project memory.
---

# Digest

`memory` records daily facts. `digest` turns them into one curated `digest.md`: it adds new durable knowledge, merges repeats, drops what is resolved, and syncs the result to the vector database when one is configured.

Daily memory files are the source and are never edited. A vector result is never authoritative without its source reference.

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
<!-- digest:sync status=synced|unavailable|pending pending=none|hash1,hash2 -->
# Memory digest — {target name}

Daily memory is the source; this file is the compact reading layer.

## Decisions

<!-- digest:item id=decision-shared-adapter source=memory/2026-08-23-topic-memory.md#session-2026-08-23T14-20-05Z hash=... sync=approved -->
- Use the shared adapter, because both runtimes consume the same contract. Source: `memory/2026-08-23-topic-memory.md#session-2026-08-23T14-20-05Z`.

## State and changes

## Learnings

## Open actions
```

Each heading appears once; omit empty ones. Every bullet has an item marker directly above it:

- `id` is stable: it survives rewording, and new knowledge gets a new one;
- `source` is `memory/<file>#session-<ID>`, where `<ID>` is the `memory:session` ID with every `:` replaced by `-`. Keep an existing `digest#section-<ID>` source as it is. Never invent a source;
- `hash` follows [`semantic-core.md`](semantic-core.md) § Content hash and is recomputed when the wording changes;
- `sync` is `approved` once promoted, otherwise `candidate`.

**Older digests.** Accept a first line starting with `fde-digest:state`, a `digest-refine:state` line, bold subsection labels, and dated `## Digest` sections. Fold their items into the format above, keeping IDs, sources, and hashes, and drop the refine marker. A bullet with no marker gets a `legacy-<n>` ID.

## 1. Find new sessions

Process daily files dated on or after `processed-through`; with no digest, process all of them. Skip any session ID already cited as a source, since the same day's file may have grown. If a digest exists without a readable state marker, ask before writing.

With no new session, no older format to fold, and no pending hash, report that nothing changed and stop.

## 2. Curate

Read the whole digest and the new sessions in chronological order, then edit item by item. Leave untouched items byte-for-byte unchanged.

- **Add** decisions with their reasons, durable state changes, learnings that prevent repeated failure, and open actions.
- **Merge** bullets that say the same thing, keeping the fullest current version, its ID, and the most recent source.
- **Remove** superseded wording, actions shown as completed, and transient detail, only when the memory or digest itself supports it.
- **Leave out** command minutiae, unapplied proposals, secrets, and unnecessary personal data.

If two decisions conflict and the record does not show which is current, keep both with a conflict note and report it. Never settle it by guessing.

An item whose source is `digest#section-...` has no daily record to recover it from: remove it only when another item fully covers it.

## 3. Write

Before writing, keep a temporary copy of the current digest outside `{memory-path}`. Write the new version, update both header markers, and set `processed-through` to the newest source date read. Restore the copy if verification fails.

## 4. Sync semantic memory (optional)

The semantic core is located by `SEMANTIC_CORE_HOME`. Never ask for the variable name or guess a path. If it is unset, set `status=unavailable`, list the unsynced hashes in `pending`, and warn the user.

When it is set, use `{memory-path}/vectors.db` and the contract in [`semantic-core.md`](semantic-core.md):

| Item | Action |
| --- | --- |
| new, `candidate`, or pending | `ingest.mjs`, then `promote` |
| reworded, previously approved | `update` with the old hash and the new content |
| removed or merged away, previously approved | `supersede`, then `purge`, in that order in the same `actions` array |

Suggested confidence: `0.9` for knowledge merged from several sources, `0.8` for other durable items, `0.6` for open actions.

A failure here never undoes the digest. Keep every failed hash in `pending`; for a failed `update`, keep both the old and the new one. On the next run, read each pending hash against the digest:

- present in an item: ingest and promote it;
- absent from every item: it is a leftover, so `supersede` and `purge` it.

`changed: false` without `error` is fine on a retry, when the earlier run already got that far. Set `synced` only when nothing is left pending.

## 5. Verify and report

Confirm:

1. the state marker is the first line and both markers match this run;
2. no heading is duplicated and every bullet has an ID, source, and hash;
3. every item of the previous digest is present, merged, or removed for a reason you can state;
4. no daily memory file changed.

Report the sessions read, word count before and after, items added, merged, and removed, conflicts, and the sync status.

## Scope boundaries

Digest writes only `{digest}` and, through the semantic core, `{memory-path}/vectors.db`. It does not create daily memory, check the project against external truth, or perform Git operations.
