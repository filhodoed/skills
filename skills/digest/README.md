# digest — one short, current project memory

Digest reads the daily files written by [`memory`](../memory/README.md) and keeps a single curated `memory/digest.md`.

```text
memory/*.md  →  digest.md  →  memory/vectors.db (optional)
daily facts     curated view    semantic retrieval
```

## What it does

- processes only sessions not yet in the digest;
- keeps decisions, durable state, learnings, and open actions, with the lesson first;
- corrects or removes items that are outdated or already in the project's instruction files;
- never rewords a valid item only to shorten it, because retrieval depends on the wording;
- merges repeats and removes resolved actions in the same pass;
- leaves unaffected items untouched, with stable IDs, hashes, and sources;
- archives items with no daily record in `memory/digest-legacy.md` before changing them;
- promotes the surviving items to semantic memory and retries earlier failures.

It never edits daily records, audits the code, or performs Git operations.

## Typical prompts

```text
Update the project memory digest.
```

```text
Compress the digest and remove resolved items.
```

## Upgrading from 0.x

`digest-refine` is now part of `digest`. Existing digests are converted on the next run, keeping their IDs, sources, and hashes.

## Semantic core

Optional. Set `SEMANTIC_CORE_HOME` once, to a trusted directory that honors the contract in [`semantic-core.md`](semantic-core.md). Without it, the digest still works and the skill warns that semantic sync is unavailable. This repository does not bundle a provider, model, or endpoint.

## License

[MIT](../../LICENSE)
