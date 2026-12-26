---
name: memo
description: Keep project memory as one file per durable fact, plus a one-line-per-fact index that agents load at session start. Use for explicit save-memory requests or session closeout.
---

# Memo

Memo keeps what a project decided and learned as small fact files, each holding one fact, and a short index, `MEMO.md`, that agents read at the start of a session. It records nothing as a session log: a fact either earns a file or it is not kept.

## Resolve the target

Set `target-root` to the runtime `cwd`, unless the user supplies another project or area path. Identify the target from the request and current context. If the session worked on several targets, run the whole flow once for each. If it is unclear which target a fact belongs to, ask before writing.

Resolve `{memory-path}` in this order:

1. an explicit path supplied by the user;
2. an exact memory path declared in `AGENTS.md` or `CLAUDE.md` at `target-root`;
3. `{target-root}/memory/`.

Read only the instruction files at `target-root` and an exact file they explicitly point to. Do not recursively search the workspace or select a sibling directory by convention. If the allowed sources conflict, stop and ask which path is canonical. If `{memory-path}` does not exist, create it and report that.

## What becomes a fact

Read the session and keep only what a future session needs and cannot get elsewhere:

- **project**: a decision, its reason, and the constraint behind it; the state of ongoing work;
- **feedback**: how the user wants the work done, corrections and confirmed approaches, with the reason;
- **user**: who the user is when it changes how the work is done;
- **reference**: a pointer to an external resource (URL, dashboard, ticket).

Never keep:

- what Git history, an ADR, the code, or the instruction files already record;
- a step-by-step account of what happened in the session;
- trivia that matters to one session only, or a decision with no future consequence;
- a proposal or plan that was not applied, presented as fact;
- secrets and sensitive personal data. Replace a needed reference with a generic label such as `[redacted credential]`.

Convert relative dates to absolute dates. Prefer repository-relative paths.

## Write the facts

Each fact is one file, `{memory-path}/{type}_{slug}.md`, with a 2–5 word kebab-case slug:

```markdown
---
name: <slug>
description: <one-line summary, used to decide relevance>
metadata:
  type: user | feedback | project | reference
---

<the fact; for project and feedback, follow with **Why:** and **How to apply:** lines>
```

Link related facts with `[[slug]]`.

Before creating a file, read the index and check for a fact that already covers the subject. Update that file instead of creating a duplicate. When a fact is no longer true, update it or delete its file. Writing is automatic: do not ask for approval, report what changed.

## Retire closed facts

A closed fact costs every session and hides the ones that still matter. At each closeout, scan the index for facts whose work is over: a completed round, a resolved incident, a past migration. Open only those, and also judge any fact you opened for another reason that mostly narrates what was done:

- nothing in it can change future work: delete the file;
- part of it still can (a constraint, a trap, a preference, a pending date): move that part to the fact that covers it and delete the file. Only when no other fact covers it, cut the file down to that part, and update its `description` and index line to match;
- it records a rejected or paused option and why: keep it, because it stops the same proposal from coming back.

When you move or cut, keep the original meaning and reason: never add a reason or an instruction the fact did not have. If a moved line contradicts the file it lands in, resolve the conflict or report it.

Age, or the word "done", is never a reason by itself. When in doubt, keep the fact. Right before deleting, read the file again; if it changed since you opened it, leave it for the next closeout. Then remove its index line and every `[[link]]` to it.

## State and next action

`{memory-path}/project_current-state.md` holds only what decides the next session: where the work stands, the next physical actions, blockers, and open decisions. Omit it for a target with no ongoing work.

Update it at closeout, after every other fact. Read it again right before writing, because another session may have changed it. Drop what is done, and keep any open next action that this session did not finish.

Use four parts, and omit the empty ones: where the work stands (at most five short bullets), next actions, blockers, and open decisions the next session depends on. A closed issue, a shipped release, or a past fix stays only if it still constrains the next session, and then says how.

Rewrite, never append. If the state you inherit does not fit this shape, fix it in this run, even when the session changed a single fact; never report it and leave it for later. First move each durable fact that lives only in the state to the fact file that covers it, then cut. The same care applies: add no new reason, and leave no contradiction. Leave lines that already fit as they are.

Backlog and technical debt do not belong there. When no issue tracker already holds them, keep them in `{memory-path}/project_backlog.md`, an ordinary fact that is opened on demand.

## The index

`{memory-path}/MEMO.md` has one line per fact, no frontmatter and no fact content:

```markdown
- [Title](project_some-decision.md) — short hook
```

Add, update, or remove the line in the same step as the fact file. Keep the index short: it is loaded whole at session start.

## Verify

After writing, check that:

1. every fact file has valid frontmatter with `name`, `description`, and `metadata.type`;
2. every fact file has exactly one line in `MEMO.md`, and every line points to an existing file;
3. no two files cover the same fact;
4. `project_current-state.md`, when it exists, matches how this session ended, has the four-part shape, and holds only lines that help the next session act;
5. only files inside `{memory-path}` were modified.

If a check fails, fix it before reporting. Report the files created, updated, and deleted, and the recorded next action. When you cut the state or retire a fact, list what you moved, where it went, and what you deleted, with the reason. Quote the body of each deleted fact in the report: the memory may have no other copy.

## Scope boundaries

Memo writes only inside `{memory-path}`. It does not update project context, agent instructions, changelogs, or Git history, and it does not commit, push, pull, checkout, or stash.
