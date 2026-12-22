# digest — one short, current project memory

Digest reads the daily files written by [`memory`](../memory/README.md) and keeps a single curated `memory/digest.md`.

```text
memory/*.md  →  digest.md
daily facts     curated view, read whole at session start
```

## What it does

- processes only sessions not yet in the digest;
- keeps decisions, durable state, learnings, and open actions, with the lesson first;
- corrects or removes items that are outdated or already in the project's instruction files;
- never rewords a valid item only to shorten it, because that loses answers;
- merges repeats and removes resolved actions in the same pass;
- leaves unaffected items untouched, with stable IDs and sources;
- archives items with no daily record in `memory/digest-legacy.md` before changing them;

It never edits daily records, audits the code, or performs Git operations.

## Typical prompts

```text
Update the project memory digest.
```

```text
Compress the digest and remove resolved items.
```

## Upgrading from 0.x

`digest-refine` is now part of `digest`. Existing digests are converted on the next run, keeping their IDs and sources.

## Loading the digest

The digest works best read whole. Import it from the agent instruction file, for example `@memory/digest.md` in `CLAUDE.md`. Retrieving only a few items by similarity answered fewer questions in testing than reading the whole file.

## License

[MIT](../../LICENSE)
