# Changelog

All notable changes to this project are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [3.3.0] - 2026-12-26

### Added

- `memo`: closed facts are retired at closeout. What still matters moves to the fact that covers it, the rest is deleted, and the report quotes the body of each deleted fact.

### Fixed

- `memo`: a state inherited in another shape is now reshaped in the same run. 3.2.0 could report it and leave it for later.

## [3.2.0] - 2026-12-26

### Changed

- CI: `ci.yml` and `security.yml` no longer run on pushes to `dev`, which only receives code through pull requests that already run them.
- `memo`: `project_current-state.md` has a fixed shape, is rewritten instead of appended to, and the final check removes every line that does not change what the next session does.

### Fixed

- CI: Semgrep now scans. Without a token it exited with an error and the check still passed.

## [3.1.0] - 2026-12-25

### Added

- `SECURITY.md`, and a contact email (`contato@redcircuit.com.br`) in the plugin and marketplace manifests.
- README: how to install as a Claude Code plugin.
- CI: Semgrep and Gitleaks on pull requests and on pushes to `dev` and `main`.
- CI: the standard `ci.yml` from the repository template, ending in the `CI (portão)` job.
- `memo`: a session that worked on several targets now saves the memory of each one.

### Changed

- `memo`: `project_current-state.md` holds only where the work stands, next actions, blockers, and open decisions. Backlog and technical debt move to `project_backlog.md`, opened on demand.
- `memo`: the state is written last, after reading it again, so an open next action left by a parallel session is not lost.

## [3.0.0] - 2026-12-23

### Changed

- **Breaking:** `memory` is renamed `memo`, to avoid confusion with the agent's built-in memory. Install with `--skill memo`.
- **Breaking:** `memo` keeps one file per durable fact, typed `user`, `feedback`, `project`, or `reference`, plus a one-line-per-fact index, `MEMO.md`, loaded at session start. It updates or deletes an existing fact instead of duplicating it, and writes without asking for approval. Where the work stands lives in `project_current-state.md`.

### Removed

- **Breaking:** the append-only daily memory files. A session log kept facts nobody read again; a fact now earns a file or is not kept.
- **Breaking:** `digest`. Consolidating every session in bulk promoted low-value items and grew a digest that cost thousands of tokens in every session.

## [2.0.0] - 2026-12-22

### Removed

- **Breaking:** `mof`. The map was larger than the code it described and needed constant upkeep; agents find callers and blast radius in the code itself, at the moment of the change.
- **Breaking:** `digest` no longer syncs to semantic memory, and `semantic-core.md` is gone. In testing, the whole digest in context answered more questions than vector retrieval of a few items. Old `digest:sync` lines and `hash=`/`sync=` attributes are dropped on the next run.

## [1.1.0] - 2026-12-21

### Added

- `memory`: optional `Learnings` section, so a lesson no longer has to be inferred from completed work.
- `digest`: new items lead with the lesson and skip what the instruction files already say. Valid existing items are never reworded or dropped only to shorten the digest, because that loses answers in retrieval.
- `digest`: validity check against instruction files and file existence on every run, even with no new session.
- `digest`: `digest-legacy.md` preserves the original of any `digest#...` item, which has no daily record, before it is changed or removed.

## [1.0.0] - 2026-12-20

### Changed

- **Breaking:** `digest` now also curates the digest and promotes knowledge to semantic memory, replacing `digest-refine`. It edits affected items in place instead of appending dated sections. Existing digests are converted on the next run, keeping IDs, sources, and hashes.
- `semantic-core.md` moved from `skills/digest-refine/` to `skills/digest/`.

### Removed

- **Breaking:** `digest-refine`, merged into `digest`.
- **Breaking:** `compass`. In daily use, its audits rarely justified their overhead. Keep current state in the agent instruction file and use Git as the evidence.

## [0.14.2] - 2026-12-20

### Changed

- `digest`, `digest-refine`: the semantic core is located by the fixed environment variable `SEMANTIC_CORE_HOME`, set once at install time, instead of asking the user for a variable name on every run.

## [0.14.1] - 2026-12-13

### Added

- `digest-refine`: `semantic-core.md` documents the stdin/stdout contract of the semantic core (`ingest.mjs`, `refine.mjs`), which the skills named but never specified.

### Fixed

- `digest`, `digest-refine`: the content hash had no defined input, so a hash computed locally could differ from the one the core stored and `update`/`supersede`/`purge` would silently miss the record. It is now the SHA-256 of the bullet text without the leading `- ` and the trailing `Source:` suffix — the exact `content` sent to the core.
- `digest`: source references now have one rule — the session or section ID with every `:` replaced by `-` — and the example no longer truncates the seconds.
- `digest-refine`: `supersede` then `purge` is specified as one ordered `actions` array instead of an ambiguous "same call".
- `memory`: the timestamp format no longer refers to the Compass convention, which a standalone `memory` install cannot see.
- `mof`: `visualization.md` no longer asks the agent to run the shell regression test, whose path only exists in a clone of this repository and which validates the shell, not the generated report.
- `mof`: the README described Responsibility focus, replaced by Function focus in 0.12.0, and suggested installing from the `dev` branch.
- `digest-refine`: the README still described reporting supersession instead of the supersede-and-purge behavior from 0.13.0, and repeated its pipeline summary twice.
- Marketplace description now lists the memory pipeline skills, and the repository tree no longer lists internal `.specs/` files.

## [0.14.0] - 2026-09-07

### Added

- `mof`: SOLID coverage beyond Single Responsibility. Functions now carry `nature` (concrete or abstract), `ocp_status`, and `ocp_rationale`; relationships accept `implements`/`extends` types and a `consumed_interfaces` list; cross-cutting rules accept `kind: architecture`. Only `srp:` and `ocp:` project into `impact_index` — Liskov, Interface Segregation, and Dependency Inversion are read live from records already open in the radius, so no verdict can go stale between Map runs.
- `mof`: abstract artifacts (interfaces, abstract classes, ports) are mapped as Responsibilities describing their contract, so `implements`/`extends` edges have a target and an interface change resolves a real blast radius.
- `mof`: Query traverses upstream through `dep:` for a seed whose Function is abstract, because a contract's implementors break when the contract changes.
- `mof`: the report gained the Responsibilities and Open questions panels that `SKILL.md`, `README.md`, and the visualization contract had always claimed it had. `{{ROWS_QUESTIONS}}` was documented with nowhere in the shell to go, and Responsibilities — the map's atomic unit since 0.5.0 — was reachable only through the Functions that group them.

### Fixed

- `mof`: the report shell shipped hardcoded sample content in the B-screen decision cards, so every generated report described a fictional billing system regardless of the mapped project. The cards are now a `{{DECISIONS}}` marker filled from the map.
- `mof`: printing a report emitted only the active evidence tab while hiding the tab control, silently dropping six of the seven evidence tables, and repeated the footer legend three times.
- `mof`: tab chips on screen C never received their active state, and the Select/Deselect control never reflected selection — both had styling that no code applied.
- `mof`: the `#function-results` live region was never written to, leaving the result count permanently empty.
- `mof`: row focus matched `data-refs` as a substring, so `F_0011` matched a focus on `F_001`.
- `mof`: the C-screen Functions table rendered outside `<main>` and after the footer legend.
- `mof`: selected rows were marked with a 2px outline that imitated a focus ring at 1.9:1 contrast, below the 3:1 required for a state indicator. Selection now uses a solid inset bar, and keyboard focus has its own outline, distinct from hover.
- `mof`: added the accessibility semantics the workbench claimed but never provided — `role="tabpanel"` with `aria-labelledby`, `aria-selected` and roving `tabindex` on chips, arrow-key tab navigation, `aria-sort` on sortable headers, and `aria-pressed` on the selection control.

### Changed

- `mof`: removed `mof_meta.freshness`. A map-level freshness verdict decays the moment any commit lands, while Query classifies freshness per seed; `last_updated` and `last_commit` remain as the raw evidence it derives from.
- `mof`: the visualization contract now pins the cell count and order of every row marker, the required attributes of each tab chip, and the content of each decision card. The shell regression test verifies the contract against the shell in both directions, so a documented table with no home — or a shell table with no contract — fails the build.
- `mof`: the report's footer legend sat on a bare `border-top` with no container; it now uses the same card treatment as every other section.

## [0.13.0] - 2026-08-30

### Changed

- `digest-refine`: when an approved item's content hash no longer appears among surviving items (merged, resolved, or dropped as duplicate/superseded), the skill now calls `refine.mjs` with `supersede` followed by `purge` on the same hash in one batch, instead of leaving the gap unhandled.

## [0.12.0] - 2026-08-25

### Changed

- `mof`: domain splitting is ownership-first, with a root domain registry and the complete `impact_index` retained in `docs/MOF.md`.
- `mof`: the technical report workbench is being migrated to a self-contained EN-US A/B/C flow with Function-only focus.

## [0.11.0] - 2026-08-23

### Added

- `memory`: initial portable contract for append-only daily session records, without Claude- or workspace-specific dependencies.
- `digest`: initial portable contract for incremental, sourced consolidation of daily memory records.
- `digest-refine`: initial portable contract for digest curation and approved semantic-memory promotion.

## [0.10.0] - 2026-08-23

### Changed

- `mof`: Query now treats `mof_meta` and `impact_index` as the first traversal projection, then opens only the relevant source sections needed for relationship, entity, event, workflow, impact-rule, and cross-cutting analysis.
- `mof`: Function mapping now records the artifact role, distinguishes independent reasons for change from delegated calls, and preserves `srp_rationale` plus `unverified` status when evidence is insufficient.
- `mof`: the technical report shell now provides persistent section navigation, global search, Responsibility focus, cross-section references, entities, events, workflows, cross-cutting rules, and explicit SRP decision fields.
- `mof`: fixed the HTML report navigation selecting an apparently random section after clicking a left-rail item by making active-section resolution deterministic.
- `mof`: the HTML report now activates the last navigation section when the viewport reaches the bottom of the document, even when that section cannot reach the header.

## [0.9.0] - 2026-08-22

### Changed

- `compass`: narrowed the default documentation scope to five explicit files, added canonical project context and append-only audit history, UTC session and timestamp metadata, approval-gated file creation, Git and no-Git workflows, per-file hashes, collision handling, separate change and audit commits, and rollback references.

## [0.8.0] - 2026-08-22

### Added

- `compass` skill: audits a project's context documentation, agent instruction file, and README against real evidence (git log, decision records, session notes), and fixes drift only with explicit approval, one finding at a time.

## [0.7.1] - 2026-08-16

- `mof`: generated reports now occupy the viewport, preserve filter and status chips on one line, and filter repeated files from explicit function `code_ref` values.
- `mof`: relationship search now composes with active filters, while relation, function, and impact filters inspect only their respective table columns.
- `mof`: status badges now use rounded chip styling.
- `mof`: repeated-file filtering now normalizes class, method, and line suffixes to the physical file path.
- `mof`: relationship result changes now announce their count, searches debounce, and table headers declare their scope.

### Changed

- `mof`: the Functions table now exposes `File` as a separate column next to `Function`.
- `mof`: Coupling and Criticality values in the Relationships table now render as status chips.
- `mof`: Impact Rules now separates change type from risk in dedicated columns.
- `mof`: Impact Rules IDs and change types now remain on one line.

## [0.7.0] - 2026-08-16

### Added

- `mof`: responsive HTML report layouts for desktop, tablet, mobile, and print.
- `mof`: clickable filters for functions, technical relationships, and impact rules, including dynamic domain filters.
- `mof`: repeated-file, SRP, risk, relationship, and impact-type segmentation in the report.
- `mof`: footer legend for the abbreviations used by the report.

### Fixed

- `mof`: visualization instructions now require a structural post-generation check for the new filter controls, responsive shell, and abbreviation legend.

## [0.6.0] - 2026-08-15

### Added

- `mof`: evidence-based freshness metadata with commit and timestamp support, deterministic Query evidence states, explicit split-map ownership, and a native HTML technical report with domain-aware relationship tables, local search, and print styles.
- Documentation for Claude Code, Codex, and Gemini CLI usage of the portable Agent Skills core.

### Removed

- Mermaid and CDN loading from the optional HTML report.

## [0.5.0] - 2026-08-08

### Changed

- `mof` skill: **`Responsibility` (`RESP_<DOMAIN>_<NNN>`) replaces `Function` as the atomic unit.** A Responsibility is a single verb-object capability with one reason to change; a `Function` now only groups the Responsibilities sharing a `code_ref`, carrying a computed `srp_status: ok | violation` — one Responsibility per Function is healthy, two or more is a Single Responsibility Principle violation, visible without a separate audit step. `relationships[]`, `entities[]`, `events[]`, `workflows[].sequence`, and `impact_rules[].trigger` all key on Responsibility ids now, not Function ids.
- `mof` skill: **five operating modes collapsed into three** — Map (merges the former Bootstrap and Maintenance modes, since both did the same discover/update work at different scope), Query (unchanged in spirit, now traverses Responsibilities and additionally flags shared-code exposure from `srp_status: violation` siblings), Visualize (absorbs the SOLID checkup — the Functions table's `srp_status` column and each violating Function's dashed-red subgraph border already are the audit; there is no separate report to generate).
- `skills/mof/visualization.md`: the Mermaid diagram nests Responsibility nodes inside a subgraph per Function; a Function with `srp_status: violation` gets a `⚠` in its subgraph label plus a dashed red border — the label is what keeps it from being mistaken for the existing risk-colored node borders, which reuse the same red.
- `skills/mof/mof-shell.html`: Functions table gains an SRP column; legend gains the violation swatch.

### Breaking

- Every existing `docs/MOF.md` written against the previous template is out of date: `functions[]` no longer carries `side_effects` or `state` directly (they moved onto the new `responsibilities[]`), and every id-bearing field elsewhere in the document now expects `RESP_` ids in place of `F_` ids. Run Map to decompose existing Functions into Responsibilities before the next Query.

## [0.4.0] - 2026-08-05

Impact queries got cheaper, and three real bugs came out with them. The document format changed to make that possible.

### Added

- `mof` skill: **Impact Index** — a one-line-per-function projection at the top of `docs/MOF.md` carrying everything a blast-radius traversal needs (domain, `code_ref`, upstream/downstream ids, entities touched with read/write marks, events published/consumed, impact-rule ids). Mode B now reads the index alone and opens a function's full block only once that function is inside the computed radius. It never splits when the map splits by domain, so a cross-domain traversal still costs one file read.
- `mof` skill: `skills/mof/mof-shell.html` — the Mode D page is now a fixed asset, copied and filled at five markers, instead of a template retyped out of `visualization.md` on every run. Mermaid is pinned to an exact version, so a future release can't silently change already-generated pages.
- `mof` skill: Mode B fans out through shared state — a function that *writes* an entity pulls in that entity's readers, and a function that *publishes* an event pulls in its consumers. These are impact paths the call graph cannot see, and they were previously recorded but never consulted.
- `mof` skill: Mode B checks affected workflows and cross-cutting rules explicitly, and reports the traversal depth it reached.
- `skills/mof/README.md`: a "Make it fire automatically" section — the reliable trigger is a line in the project's own `CLAUDE.md`, not the skill description, which can only ever be a hint.

### Fixed

- `mof` skill: Mode B's freshness check was unexecutable in the order it was written — it compared `last_updated` against `git log` over "touched paths" that only become known a step later. In practice that meant either skipping the check or running `git log` repo-wide, which reports stale after any commit anywhere and triggers a Mode A rebuild the task doesn't need. Locating the functions now comes first, and the check is scoped to their `code_ref` paths.
- `mof` skill: Mode C never updated `mof_meta.last_updated` — the exact field Mode B's freshness check reads. Every query distrusted maps that were actually current. Mode C now updates it, and `version` when the change is structural, as an explicit step.
- `mof` skill: **diagram labels were unreadable in dark mode** in every `docs/MOF.html` generated since 0.2.0. Mermaid 11 wraps each label in a `<p>` inside a `foreignObject`, so the page's generic `p { color: var(--text-secondary) }` rule painted diagram text in dark-mode secondary ink over a card that deliberately stays light. The `.nodeLabel`/`.cluster-label` overrides never reached it, because the `<p>` sits inside them. Regenerate any existing `MOF.html` to pick up the fix.
- `mof` skill: blast-radius traversal had no stop rule beyond "until exhausted", which in a dense graph converges on "the whole system is affected" — expensive to read and useless as an answer. Traversal is now bounded at depth 2, extended only along edges marked `criticality: critical`, and a radius that swallows most of the map is reported as a query to narrow rather than a result.

### Changed

- `mof` skill: every section of the document template now has a named consumer in Mode B, and that is a stated principle. `entities[]`, `events[]`, `workflows[]`, and the cross-cutting rules were previously written by Mode A and read by nothing; they now drive real steps of the impact query. `cross_cutting` gained `kind` and `applies_to` so a query can tell which rules bind a function without parsing prose.
- `mof` skill: the discovery inventory is session scratch and is no longer written to `docs/MOF.md`. It used to be paid for three times — written, superseded by `functions[]`, then re-read by every future query forever. Concepts that resist classification go to `open_questions` instead.
- `mof` skill: an edge is stored once, in `relationships[]`. It previously lived in three places — each endpoint's `boundaries`, plus the relationship record — with nothing keeping them in sync. `boundaries` is gone from function blocks and reaches Mode B through the index.
- `mof` skill: dropped `functions[].type` and `mof_meta.owners` / `external_dependencies` — taxonomy and metadata with no consumer in any mode.
- `mof` skill: the domain-split threshold moved from ~500 to ~800 lines. At the old template's verbosity, 500 lines was about 20 functions, so any real project fragmented almost immediately and paid extra file reads for it.
- `mof` skill: grepping the map instead of loading it whole is no longer conditional on the file being "large" — a size judgment the agent had no reason to resolve in favor of the cheaper path. It is now simply the flow.
- `mof` skill: trimmed the description again; "map an existing project or codebase" restated the create/update/consult branch.
- `skills/mof/README.md`: the copy-without-installing snippet fetches `mof-shell.html` too, loops over the file list instead of repeating `curl`, and runs in a subshell so it no longer leaves your shell inside `.claude/skills/mof`.

## [0.3.0] - 2026-07-31

### Changed

- `mof` skill: trimmed the description's trigger list — several quoted phrases just restated branches already covered in plain language; collapsed to one mention per branch.
- `mof` skill: Mode D's translation rules, palette, and full HTML template moved out of `SKILL.md` into `visualization.md`; the `docs/MOF.md` document template moved into `mof-template.md`. Keeps `SKILL.md` short for the common case — Mode B (impact query, the skill's most frequent trigger) no longer pulls in ~300 lines of HTML/palette it never uses.
- `mof` skill: the color palette is now the skill's own, no longer sourced from the `dataviz` skill — drops an external dependency the skill had no reliable way to re-validate against.
- `skills/mof/README.md`: "Try it without installing the plugin" now fetches `mof-template.md` and `visualization.md` alongside `SKILL.md`, since the skill is no longer a single file.

## [0.2.0] - 2026-07-31

### Added

- Per-skill `README.md` (starting with `skills/mof/README.md`), so each skill documents itself in its own directory as more skills join the repo.
- `mof` skill: **Mode D — Visualization**, on request only. Turns the MoF's YAML into `docs/MOF.html`: a Mermaid graph grouped into one subgraph per domain, function nodes colored by risk where an impact rule triggers on them, and two reference tables (Impact Rules, Functions) below the diagram. Clicking a node scrolls to and highlights its table row; a fixed "↑ Diagram" button returns to the top. Opens automatically in the default browser once written.
  - Colors come from the `dataviz` skill's validated palette — categorical hues for domain identity, the status palette for risk — never picked by hand.
  - The diagram card is pinned to a fixed light surface regardless of the page's dark/light mode, since live-recoloring a Mermaid SVG via CSS variables isn't reliable across browsers.
  - Text color and weight are set through `mermaid.initialize`'s `theme`/`themeVariables`, not page CSS alone — Mermaid's own default theme otherwise wins with an `!important` page CSS can't beat.
  - All scrolling (click-to-table and the return button) is instant (`behavior: 'auto'`), not animated — smooth-scroll animations can silently stall in a throttled background tab.
  - Tables use `table-layout: fixed` and `overflow-wrap: anywhere` so a long unbroken string (an ID list, say) can't force the table wider than the rest of the page.

### Changed

- Root `README.md` is now a repo-purpose overview and skill index, linking out to each skill's own README instead of describing skills inline.
- `mof` skill:
  - Clarified that a MoF is not a navigation map (e.g. `docs/MOC.md`) — the two must stay decoupled.
  - Defined a collision-safe ID scheme: functions use `F_<DOMAIN>_<NNN>`, other item types use `<PREFIX>_<NNN>`; always grep for the next free number before assigning one.
  - Added a domain-split strategy for `docs/MOF.md` past ~500 lines (`docs/mof/<domain>.md` per domain, root file becomes an index).
  - Mode B now checks MoF freshness against the latest relevant commit before trusting it, skips the impact-query flow for purely cosmetic changes, and favors grepping the MoF over loading it whole when identifying a function.
  - Revision History template gained a `Commit` column.

## [0.1.0] - 2026-07-28

### Added

- `mof` skill: Map of Functions — models a system's functions, responsibilities, relationships, and blast radius so agents can plan changes with full context.
- Marketplace manifest (`.claude-plugin/plugin.json`) and repo scaffolding.
