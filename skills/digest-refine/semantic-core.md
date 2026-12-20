# Semantic core contract

The CLI contract `digest-refine` expects from the semantic core it reaches through `SEMANTIC_CORE_HOME`, the directory holding `ingest.mjs`, `refine.mjs` and `query-semantic.mjs`. Set it once, when the core is installed (for example in the agent's environment settings). The core is not bundled with this repository; any runtime that honors this contract works.

Every script reads one JSON object from stdin and writes one JSON object to stdout. Build every input with `jq -n --arg`; never interpolate digest text into a JSON literal.

## Content hash

A record's `contentHash` is the lowercase hex SHA-256 of the exact UTF-8 `content` string sent to the core. For a digest bullet, `content` is the bullet text without the leading `- ` and without the trailing `` Source: `...`. `` suffix. The `hash=` value in a `digest:item` marker must be computed from that same string, so a hash computed locally while the core is unavailable matches the one the core computes later. A changed character produces a different hash, and `update`, `supersede`, and `purge` silently miss a record whose stored hash differs from the one sent.

## Source references

`sourceRef` uses the same value as the item's `source=`: `memory/<file>#session-<ID>` or `digest#section-<ID>`, where `<ID>` is the marker ID with every `:` replaced by `-` (`2026-08-23T14:20:05Z` becomes `session-2026-08-23T14-20-05Z`). Keep any `-n` suffix.

## `ingest.mjs` — create candidates

```json
{ "dbPath": "<memory-path>/vectors.db",
  "blocks": [{ "content": "<bullet text>", "sourceRef": "<source ref>", "scope": "<decision|state|learning|open>" }] }
```

Returns `{ "results": [{ "content_hash": "...", "inserted": true }] }`, one result per block, in order. Every record is created as `candidate`. `inserted: false` without `error` means a record with that hash already exists, in any status. A result with `error` (for example, the embedding was unavailable) is a failure: keep its hash pending.

## `refine.mjs` — curate

```json
{ "dbPath": "<memory-path>/vectors.db",
  "actions": [{ "type": "promote", "contentHash": "...", "confidence": 0.8 }] }
```

| `type` | Fields | Effect |
| --- | --- | --- |
| `promote` | `contentHash`, `confidence` | `candidate` → `approved` |
| `reject` | `contentHash` | `candidate` → `rejected` |
| `supersede` | `contentHash` | `approved` → `rejected` |
| `purge` | `contentHash` | deletes a record that is already `rejected` |
| `update` | `oldHash`, `content` | replaces the content, hash, and embedding of a `candidate` or `approved` record, keeping its status |

Actions run in array order under one lock, so `supersede` followed by `purge` on the same hash in one `actions` array retires and removes an approved record in one step. Each action returns `{ "type": "...", "changed": true }`, plus `newHash` for `update`. `changed: false` without `error` means no record with that hash was in the status the action requires. Report it, because it usually means the stored hash drifted from the digest. A result with `error` is a failure: keep the hash pending.

## `query-semantic.mjs` — retrieve

Not called by these skills. It returns only `approved` records and is consumed by whatever hook or agent reads memory back.
