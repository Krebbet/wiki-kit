# Master Notes

Running log of what works and what doesn't — both for this specific wiki's operation and for the collaboration generally. Append-only scratchpad for observations that might deserve to become CLAUDE.md guidance, command updates, or kit-level improvements.

During normal operation, Claude appends observations here with `Status: open`. At `/harvest` time (or whenever you review), entries are triaged: some become kit-level code or doc changes promoted to main via `/harvest`; some become this wiki's project CLAUDE.md updates; some are rejected; some stay open for more signal.

## Format

Append entries using this structure:

```
### YYYY-MM-DD — short title
**Scope:** project | interaction | kit | both
**Observation:** what was noticed
**Implication:** what this suggests for CLAUDE.md, a command, a tool, or process
**Status:** open | proposed | applied | rejected
```

**Scope guide:**
- `project` — specific to this wiki (lands in this wiki's `wiki/CLAUDE.md` or DOMAIN-SLOT content).
- `kit` — generic to wiki-kit itself (gets promoted to main via `/harvest`; every other wiki benefits).
- `interaction` — about how the user and assistant work together (may become memory or user-level CLAUDE.md).
- `both` — overlaps more than one scope.

## Notes

<!-- Entries appended during operation go below. -->

### 2026-04-21 — Raw source bodies in main context can trip the usage-policy classifier
**Scope:** kit
**Observation:** `/ingest` on `raw/research/post-training-alignment-2026/` (11 alignment/post-training papers) crashed mid-run with a Claude Code usage-policy 403. Cause: cumulative main-session context packed with safety-spec excerpts, jailbreak taxonomies, disallowed-content categories, and CoT traces reasoning about harmful requests — the concrete vocabulary a content classifier is tuned for, even though each source individually is a legitimate research paper. The next turn and `/compact` also 403'd because the flagged context was re-sent each call. Only a fresh session recovered.
**Implication:** `/ingest` must keep raw source bodies out of the main session. Design approved in `docs/superpowers/specs/2026-04-21-subagent-per-source-ingest-design.md`: subagent-per-source with coherence orchestration. Main context only ever sees distilled summaries plus the specific existing wiki pages touched by a plan. Also an input signal for `/research` tooling: the capture pipeline shouldn't feed straight into a main-session summarisation loop for topics rich in safety/alignment vocabulary.
**Status:** applied — 2026-04-22. Subagent-per-source `/ingest` shipped on ai-trends-wiki and promoted to main via `/harvest` (commit d2ddc16). Spec doc also promoted.

### 2026-04-22 — `capture_pdf` --out path resolves relative to CWD; nests when CWD is the target dir
**Scope:** kit
**Observation:** `/tmp/radar_captures.sh` was launched with `OUT=raw/research/radar-2026-04` from CWD `/home/david/code/wiki-ai-trends/raw/research/radar-2026-04`, so marker wrote all 8 PDFs to a doubly-nested `raw/research/radar-2026-04/raw/research/radar-2026-04/` path. The capture itself succeeded (real content, audit-clean once moved), but every output had to be `mv`'d into place after the batch. Asset images were split between the outer (created by my manual eggroll move) and the nested locations and had to be merged with `cp -rn`. The `audit_captures.py` tool didn't catch the misplaced output because it was given the outer dir and only saw the empty layout.
**Implication:** Either (a) `tools/capture_pdf.py` should resolve `--out` to an absolute path early and warn if it nests beyond what looks reasonable, or (b) the `/research` command should explicitly tell the user to run capture commands from the repo root, not from inside the topic dir. Probably (a) — too easy to forget on a long batch script. Could also be a single-line check in `audit_captures` for a `raw/research/<slug>/raw/research/<slug>/` doubly-nested layout.
**Status:** open

### 2026-04-22 — `tools.ingest_plan.parse_summary` quietly fails when given a string instead of a Path
**Scope:** kit
**Observation:** First validation pass in `/ingest` step 4 marked all 10 summaries `failed` with `AttributeError: 'str' object has no attribute 'read_text'`. Cause: passed `str(p)` instead of `Path(p)` to `parse_summary`. The function uses duck-typed `Path.read_text()` and explodes on str. The orchestrator block in `ingest.md` is ambiguous about types — uses `parse_summary('$TOPIC_DIR/.ingest/<slug>.summary.md')` in shell substitution, which evaluates to a str when interpolated.
**Implication:** Either (a) `parse_summary` should accept `str | Path` and convert internally, or (b) the snippet in `ingest.md` should make the `Path(...)` wrap explicit. (a) is friendlier to all future callers. Single-line fix.
**Status:** applied — 2026-04-22 ingest-smoke fixture run re-tripped the same bug. Fixed in `tools/ingest_plan.py` by widening `parse_summary`, `load_run_state`, and `save_run_state` to accept `Path | str` and coerce internally.

### 2026-04-22 — Aggregator's `merge_candidates` matches on DOMAIN-SLOT marker tokens
**Scope:** kit
**Observation:** `tools.ingest_plan.aggregate()` produced 14 spurious merge_candidates whose `shared_concepts` were words like "domain", "prompts", "slot", "takeaway" — i.e., the literal text of the `<!-- DOMAIN-SLOT: takeaway-prompts -->` markers that appear in every summary. The aggregator extracts named-concept tokens from the full body text without stripping HTML comment markers first.
**Implication:** Strip HTML comments (and ideally a small stoplist of structural words) before extracting shared-concept tokens. Otherwise every multi-source ingest produces O(N²) noise pairs that the orchestrator has to filter by hand. Single-function fix in `tools/ingest_plan.py`.
**Status:** open

### 2026-04-22 — Aggregator's `page_plan` parser misses Proposed-page-shape entries with bold-or-emphasized headers
**Scope:** kit
**Observation:** Out of 10 summaries, 9 produced `kind: "new"` correctly but 01-05-titans-miras produced `kind: "unknown"` with empty title. Cause: that summary used a `**New page**:` markdown bold prefix on its proposed-page bullets where the others used plain `New page:`. The parser regex apparently doesn't tolerate `**`/asterisk wrapping or other emphasis variants.
**Implication:** Loosen the parser to strip leading/trailing markdown emphasis (`**`, `*`, `` ` ``, etc.) before matching the `New page` / `Extend` / `MERGE` keywords. Or have the subagent prompt template show the bullets unambiguously and instruct subagents to keep that exact form.
**Status:** open

### 2026-04-22 — `/ingest` dispatch list includes fixture READMEs and any non-source *.md at top level
**Scope:** kit
**Observation:** Running `/ingest tests/fixtures/ingest-smoke/` picked up the fixture's own `README.md` as a source to dispatch — alongside `01-method-a.md` and `02-method-b.md`. The `compute_dispatch_list` contract is "every `*.md` at the top level of the topic dir", which is correct for `raw/research/<topic>/` layouts but wrong for any directory that contains sibling markdown that isn't a source (README, CHANGELOG, notes). Orchestrator had to skip it manually.
**Implication:** Either (a) exclude well-known non-source names (`README.md`, `CHANGELOG.md`, `NOTES.md`, case-insensitive) in `compute_dispatch_list`, (b) let the topic dir declare sources explicitly via a manifest file, or (c) have `/ingest` prose explicitly say "fixture READMEs won't be caught; name them `_README.md` or move them elsewhere." (a) is cheapest and most forgiving; unlikely to ever be wrong (real sources named exactly `README.md` would be unusual).
**Status:** open

### 2026-04-22 — Subagents write cross-ref candidates in free-form prose when there are no matches; parser returns empty
**Scope:** kit
**Observation:** On the ingest-smoke run, neither fixture source had a real existing wiki page to cross-reference. 01-method-a wrote `- (none) — ...` (a bulleted reason-why-not); 02-method-b wrote the whole block as a parenthesized paragraph: `(No existing wiki page covers ... — nearest tangential pages are [[eggroll]] ... neither of which is a real cross-ref.)`. The parser's `_CROSS_REF_LINE_RE` only matches `^-\s*\[\[page\]\]\s*—\s*reason$`, so in both cases returned `[]`. The subagents *did* discuss cross-refs, just not in the parser's exact form.
**Implication:** Tighten the subagent prompt template: "If no cross-ref candidates, write exactly `(none)` on its own line, nothing else. Otherwise write only `- [[page]] — reason` bullets." Optionally also broaden the parser to recognise `(none)` as an explicit empty-list marker (distinct from "couldn't parse"). The prompt tightening is the real fix — parser liberalism invites format drift.
**Status:** open

### 2026-04-22 — Conflict `contradicts_page` requires `[[page]]` brackets; empty when conflict points at another source, not a wiki page
**Scope:** kit
**Observation:** 02-method-b's conflict wrote `Contradicts: sibling fixture source 01-method-a (not read here per instructions), which ...` — no `[[...]]` because there's no existing wiki page covering Method A. Parser regex `_CONFLICT_CONTRADICTS_RE` requires `\[\[...\]\]` and returned `contradicts_page=""`. The claim + basis survived, but the contradicts field was lost. This is actually correct behaviour *in production* (conflicts must point at a wiki page) but it makes the smoke fixture partially incapable of exercising the contradicts-page plumbing until there's a real page to contradict.
**Implication:** Two options: (a) add a seed wiki page to the smoke fixture (e.g., a stub `wiki/dpo.md`) so the subagent has a real target; (b) document in the subagent prompt that greenfield topics without existing wiki coverage should write `Contradicts: (no existing wiki page yet)` on its own line, parsed as a sentinel. (a) is truer to production; (b) is cheaper. Either way, the `(none)` sentinel convention from the cross-ref finding above should apply here too.
**Status:** open

### 2026-04-22 — `raw/research/` should not be tracked by git in wiki-kit's default `.gitignore`
**Scope:** kit
**Observation:** The wiki-kit default `.gitignore` ignored only `raw/research/**/assets/` (PNGs), but continued to track the marker-rendered `.md` captures and `.ingest/*.summary.md` files. On the 2026-04-22 audit of this wiki, that amounted to 32 tracked files across three sweeps (post-training-alignment-2026, radar-2026-04, weekly-2026-04-22) — ~few MB of derived text whose source of truth is an arxiv URL already embedded in each wiki page's `## Source` section. Every weekly-brief run would add more. Wiki pages are the *product*; raw captures are staging artifacts that get bloated commit history for no query/diff value.
**Implication:** Update the wiki-kit template `.gitignore` to ignore `raw/research/` entirely (one line replaces the narrower `raw/research/**/assets/` rule) and add a comment explaining why — raw captures are always regenerable via `capture_pdf`; the wiki/ pages are the committed product. `/harvest` should promote this change to main so every future wiki spawned from the kit starts clean. This wiki's repo trimmed 32 staged deletions on 2026-04-22 after the rule change; no on-disk files were removed. Composes well with the ask-forgiveness `/weekly-brief` contract (captures live in the working tree, wiki/ diff is what gets committed).
**Status:** applied — 2026-04-22. Promoted to wiki-kit main via `/harvest` (commit 4a9a3ae).

### 2026-04-22 — `tools.capture_pdf` marker-OOM handler doesn't auto-fallback to pymupdf
**Scope:** kit
**Observation:** During weekly-brief dry-run, both `--engine marker` captures failed with GPU OOM. Tool printed "Retry with `--engine pymupdf`" and exited 0 (clean exit for an unclean outcome — no file produced). The `/weekly-brief` and `/ingest` skills both declare "fall back to pymupdf automatically" as the failure-mode guard-rail, but the tool leaves the fallback to the orchestrator. In unattended mode (Monday cron) this means the whole run drops every source on a contended GPU until marker succeeds.
**Implication:** `tools/capture_pdf.py` should catch marker OOM (or any marker RuntimeError) and automatically retry with the pymupdf backend, preserving the same output path + slug, and clearly tagging the result as `capture_method: pymupdf` in the frontmatter (already done) and optionally emitting a `fallback_reason: marker_oom` field. Exit 0 only when a capture actually lands on disk.
**Status:** open

### 2026-04-22 — `tools.capture_pdf` pymupdf engine has two sub-bugs: wrong URL handling + non-`./`-relative image paths
**Scope:** kit
**Observation:** On the same weekly-brief dry-run:
  (1) Passing `https://arxiv.org/abs/2604.04921` (the abstract URL) to `--engine pymupdf` produced a 210-line markdown rendering of arXiv's HTML abstract page, not the paper PDF. Marker resolves `abs/` → `pdf/` automatically; pymupdf does not. The `/pdf/` URL worked, so there's no missing dep — just missing URL normalisation in the pymupdf branch.
  (2) Image refs in pymupdf output were written as repo-root-relative paths (`raw/research/weekly-2026-04-22/assets/<slug>/...`) instead of the convention used by marker-produced captures (`./assets/<slug>/...`). `audit_captures` correctly flagged 6 broken image refs (resolved relative to the markdown's own dir). Orchestrator had to `sed -i 's|raw/research/weekly-.../assets/|./assets/|g'` both files.
**Implication:** In `tools/capture_pdf.py`, the pymupdf branch should:
  (a) normalise any `arxiv.org/abs/XXXX` URL to `arxiv.org/pdf/XXXX` before fetching (same shape as the marker path does implicitly).
  (b) emit image markdown refs as `./assets/<slug>/<name>.png`, identical to marker-engine output. The two engines should be substitutable — same frontmatter contract, same ref convention, only the fidelity differs.
Both fixes are single-file. If they land together with the marker-OOM auto-fallback above, the pymupdf engine becomes a genuine first-class fallback rather than a manual-recovery path.
**Status:** open

### 2026-04-22 — Gmail MCP `create_draft`-only (no `send` tool); `/weekly-brief` step 8 contract is wrong
**Scope:** kit
**Observation:** `/weekly-brief` step 8 said "Use the Gmail MCP `send` tool to <user> with the brief body." On the 2026-04-22 dry-run, the only write-capable Gmail MCP tool exposed is `mcp__claude_ai_Gmail__create_draft`. The surface also includes `list_drafts`, `create_label`, `label_*`, `search_threads`, `get_thread` — but no `send`. This appears to be a deliberate MCP design (claude.ai Gmail connector defaults to draft-only for safety). Skill's contract was aspirational.
**Implication:** Updated `.claude/commands/weekly-brief.md` step 8 to reflect reality: create a draft via `mcp__claude_ai_Gmail__create_draft`, surface the draft ID, and let the user hit send manually. Composes well with the no-auto-commit posture from the same 2026-04-22 rewrite — *both* the commit and the send stay manual, so the weekly sweep can't cause irreversible external effects without the user's hand. Added step **8b**: fire a short Telegram notification via the user's existing `remote_workstation` bot (`dispatcher/telegram.py`) so the user knows the run happened without having to check Gmail. Reminder becomes: "commit the wiki diff, then hit send on the Gmail draft."
**Status:** applied — 2026-04-22. Skill rewritten; Telegram step documented. *Superseded 2026-04-23* by the SMTP + HTML entry below — true-send path is now primary, create_draft is the fallback.

### 2026-04-22 — `/ingest` step 6 gate is heavier than it needs to be; weekly-brief shows autonomous path works
**Scope:** kit
**Observation:** `/ingest` currently blocks at step 6 for user sign-off on the full review packet (page plan, per-source emphasis, conflict rulings, retry list). `/weekly-brief` runs the same subagent-per-source + aggregate + write flow with zero human gates (see `.claude/commands/weekly-brief.md:66-82`), using simple heuristics: one paper page per source, extend existing cluster pages when ≥2 sources overlap, open conflict files only when a summary's conflict flag cites an existing wiki page. Evidence from the 2026-04-22 radar-2026-04 run and the smoke fixture is that the review packet mostly confirms what the heuristics would have produced anyway.
**Implication:** Shift `/ingest` to "ask forgiveness" mode. Default path: apply the `/weekly-brief` heuristics autonomously and commit in one shot; user corrects post-hoc via `master_notes.md`, a revert, or a manual follow-up. Keep a `--review` opt-in flag (or a keyword like "interactive") for the first run on a sensitive topic. Gates worth keeping even in autonomous mode: hard capture failures that would silently drop a source, and any conflict that would *overwrite* (not extend) an existing wiki claim. Everything else — page plan shape, emphasis, retry-vs-drop on soft parser failures — should default to the heuristic.
**Status:** open

### 2026-04-23 — `/weekly-brief` gains SMTP send + HTML email rendering + watchlist-centric shape (harvest-ready)
**Scope:** kit
**Observation:** Three user-driven iterations on the 2026-04-22 dry-run surfaced gaps worth promoting to every wiki built from the kit:
  (1) **Brief shape** — the captures-first shape (5 full paper summaries, trends as afterthought) was wrong for the "what's in our radar?" use-case. User wants watchlist-centric: industry-trend synthesis → top 3 picks (title + 1 line) → terse `title — tag` ledger of remaining watchlist items grouped by section. The watchlist is the load-bearing artifact; captures are an implementation detail in run notes.
  (2) **Email delivery** — the create_draft-only Gmail MCP path leaves a draft sitting in Gmail that never reaches an Outlook reader. Solved with `tools/send_email.py` (Gmail SMTP via app password, sourced from `remote_workstation/.env`) as the primary path; `create_draft` stays as the fallback when SMTP creds aren't configured.
  (3) **Email legibility** — raw markdown in the body is unreadable in Outlook. Solved with `tools/render_brief_html.py` (Python `markdown` lib + inline-styled template; banner + footer classes wrap the `⚠` block and the attribution). Sender now produces both plain-text (markdown) and HTML alternatives; clients pick the right one.
**Implication:** Promote to main via `/harvest`:
  - `tools/send_email.py` — generic SMTP sender, reads `GMAIL_USER` + `GMAIL_APP_PASSWORD` from env. Not wiki-specific.
  - `tools/render_brief_html.py` — markdown → styled HTML. Not wiki-specific.
  - `markdown` dependency in `pyproject.toml`.
  - `.claude/commands/weekly-brief.md` step 6 (watchlist-centric shape template + `wiki/weekly-briefs/<DATE>.md` output path) and step 8 (render-then-SMTP-with-fallback) — these are kit-level contract changes.
  - `wiki/weekly-briefs/` as a new kit convention (directory created lazily on first run).
**Wiki-specific bits that must stay project-scoped** (do not promote):
  - Recipient email (`david.hugh.mcnamee@outlook.com`) — belongs in a per-wiki memory or project CLAUDE.md, not the kit skill. Kit template should say `<RECIPIENT_EMAIL>` or source from a project env.
  - Repo path (`/home/david/code/wiki-ai-trends`) — already hardcoded in the skill from prior state; harvest candidate separately (see earlier kit-note on per-wiki path collisions).
  - Wiki branch name (`ai-trends-wiki`).
  Recommend `/harvest` templatise these as `<WIKI_ROOT>`, `<WIKI_BRANCH>`, `<RECIPIENT_EMAIL>` with a small onboarding step when a new wiki is spun up from the kit.
**Status:** applied — 2026-04-23. Promoted to main via `/harvest` (commits `1db4132` feat + `7528ac1` docs, fast-forwarded). Topic branch merged back via `5070284`. End-to-end verified on 2026-04-23 (Message-ID `<8262b43c-a865-48c8-97b2-029ddfaf530c@gmail.com>`, delivered to Outlook inbox, rendered HTML body). Templatisation of `<RECIPIENT_EMAIL>`, `<WIKI_ROOT>`, `<WIKI_BRANCH>` remains a separate follow-up item.

### 2026-05-11 — Page-writer subagent over-steps and edits meta files (index/log/revisions) when asked to write one page
**Scope:** kit
**Observation:** On the 2026-05-11 weekly-brief run, the ColaDLM page-writer subagent was asked to write `wiki/coladlm.md` only. It also modified `wiki/index.md`, `wiki/log.md`, and `wiki/revisions.md` with a "manual page write" entry for ColaDLM alone — wrong framing (this was a weekly-brief run, not a manual write), and incomplete (didn't know about the other 4 papers the orchestrator was writing in parallel). The other four page-writer subagents (reasonmaxxer, sst-v2, scalelogic, memagent) stuck to their assigned page. Probably triggered by the page-template having a stronger "Source / Related" footer than the others — or just sonnet variance.
**Implication:** Tighten the page-writer subagent prompt template to explicitly forbid touching `index.md`, `log.md`, `revisions.md`, `watchlist.md`, or conflict files — those are orchestrator-only. The current prompt says "Write a new wiki page at <path>" but doesn't *forbid* meta-file edits. Adding one explicit line — "Do NOT modify index.md, log.md, revisions.md, watchlist.md, or any file under wiki/conflicts/. The orchestrator handles those." — should close the variance. Worth adding to both `/ingest`'s page-writer template and the `/weekly-brief` skill's page-writer dispatch instructions.
**Status:** open

### 2026-05-25 — `/weekly-brief` commit-reminder tells the user to `git add raw/research/weekly-<DATE>/`, but `raw/research/` is gitignored
**Scope:** kit
**Observation:** The weekly-brief email/template commit reminder is `git add wiki/ raw/research/weekly-<DATE>/ && git commit ...`. But `.gitignore:22` ignores `raw/research/` (comment: the wiki pages are "the committed product"; re-run `capture_pdf` if raw text is needed again). So the `raw/research/weekly-<DATE>/` half of every weekly commit reminder is a silent no-op — `git add` of an ignored path does nothing without `-f`. Harmless (nothing breaks), but misleading: a user reading the reminder may believe the raw captures are being version-controlled when they are not. Confirmed this run via `git check-ignore -v` and `git ls-files raw/` (only `raw/.gitkeep`, `raw/README.md` tracked).
**Implication:** Fix the reminder text in `.claude/commands/weekly-brief.md` step 6 (the email template) and step 0/7 to read `git add wiki/` only, with a one-line note that `raw/research/` is gitignored by design. This run's brief already uses the corrected `git add wiki/` form. Kit-level: the template's reminder should not reference an ignored path. (Possible alternative if the intent is to *keep* raw captures: drop `raw/research/` from `.gitignore` — but the .gitignore comment is explicit that this is deliberate, so the doc fix is the right call.)
**Status:** open

### 2026-06-13 — `audit_captures` falsely reports broken image refs for pymupdf captures
**Scope:** kit
**Observation:** After running `capture_pdf --engine pymupdf`, the audit tool reported 15 broken image refs (3 per file, 5 files) with paths like `raw/research/weekly-2026-06-13/assets/magistral/source.pdf-0-0.png`. However, `ls raw/research/weekly-2026-06-13/assets/magistral/source.pdf-0-0.png` confirmed the files exist. The MD files reference them as relative paths (`![](raw/research/weekly-2026-06-13/assets/...)`) — correct relative to the repo root. The audit tool appears to resolve image paths relative to the capture directory (e.g., inside `raw/research/weekly-2026-06-13/`) rather than from the repo root, causing false positives. The "Suspiciously thin captures (0)" and "Markdowns without paired source PDF (0)" checks were clean — text content is fine. This is a path-resolution bug in `audit_captures`; does not affect ingest quality.
**Implication:** When `audit_captures` reports broken image refs for pymupdf captures, verify with `ls` before dropping a source. Fix: audit tool should resolve relative image paths from the repo root, not from the capture output directory. Or: the capture tool should use paths relative to the MD file's own location rather than repo root.
**Update (2026-08-22) — root cause was mis-diagnosed; now fixed.** `audit_captures` was correct all along — the wiki convention (and its own docstring) is that image refs resolve relative to the *markdown file's own location*, which is also what `capture_pdf`'s marker-engine + `_rewrite_image_refs` already assume. The actual bug was in `_convert_pymupdf` (`tools/capture_pdf.py`): it passed `image_path=str(assets_dir)` — a path relative to cwd/repo-root — straight through to `pymupdf4llm.to_markdown`, which embeds that literal string as the image ref. Since `assets_dir` already includes the `out_dir` prefix (e.g. `raw/research/weekly-2026-08-22/assets/<slug>/...`), the emitted ref was `out_dir`-relative, not md-relative — and because it already contained path separators, `_rewrite_image_refs`'s bare-filename check skipped it, so the double-prefixed ref reached the file untouched. Fixed by rewriting the pymupdf-emitted refs immediately after conversion: `text.replace(f"({assets_dir}/", f"(assets/{assets_dir.name}/")`, which strips the `out_dir` prefix and leaves the same `assets/<slug>/...` form the marker engine produces. Verified: re-ran the 3 affected captures this run (2026-08-22), `audit_captures` now reports 0 issues. This is a code fix, not just a documentation fix — safe to `/harvest` to main once confirmed stable over another run or two.
**Status:** open (fix applied on this branch, not yet harvested)

### 2026-08-01 — `capture_pdf` doesn't normalize arXiv `/abs/` URLs to `/pdf/`; ingest subagent split `Conflicts` domain-slot from required `Conflict flags` section
**Scope:** kit
**Observation:** Two small friction points in this run's automated (unattended) execution:
  (1) `capture_pdf --src https://arxiv.org/abs/2607.22529` failed with a cryptic marker error (`No module named 'weasyprint'`) because the tool downloaded the abs-page HTML as if it were a PDF and marker's own auto-detection tried an HTML→PDF conversion path. This is the same bug already logged 2026-04-22 ("pymupdf engine has two sub-bugs") but confirmed here to also break the `marker` engine, not just pymupdf. Workaround: pass `/pdf/<id>` URLs directly.
  (2) One of 5 ingest subagents (ai-agents-open-ended-research) wrote a `## Conflicts` section inside the DOMAIN-SLOT block (as instructed) but never wrote the separate top-level `## Conflict flags` section that `parse_summary` requires — likely because the two section names are easy to conflate on a quick read of the template. `parse_summary` correctly raised `SummarySchemaError`; fixed by hand-adding `## Conflict flags\n(none)` since the Conflicts prose already established there was no hard contradiction.
**Implication:** (1) Promote the arXiv abs→pdf URL normalization fix for `capture_pdf` (both engines) — this is now blocking `marker`, the default/preferred engine, not just the pymupdf fallback. (2) Consider renaming the DOMAIN-SLOT section to something less confusable with `## Conflict flags` (e.g. `## Conflicts with wiki`), or add an explicit line to the subagent prompt template noting these are two distinct required sections.
**Update (2026-08-08):** Recurred exactly the same way one week later — the `frontis-ma1-recursive-self-improvement` ingest subagent again wrote `## Conflicts` inside DOMAIN-SLOT but omitted the top-level `## Conflict flags` section, failing `parse_summary`. Two occurrences in two consecutive runs (both times the subagent *did* identify a real conflict and describe it correctly in prose — the section-naming confusion is purely structural, not a content/reasoning failure). This raises the priority of the DOMAIN-SLOT-vs-Conflict-flags rename/clarification fix from "worth considering" to "should land before the next run" — same fix (2) as above, now with two independent data points.
**Update (2026-09-05):** Fourth occurrence of sub-issue (1) — 5/5 captures this run (`arxiv.org/abs/...` passed to `--engine pymupdf`) silently captured only the abstract landing page; all 5 ingest subagents correctly flagged it, requiring a full re-capture + re-ingest cycle. Given three prior log-only occurrences (2026-04-22, 2026-08-01, 2026-08-08) without the prescribed fix ever landing, applied it directly this run instead of logging a fifth time: `tools/capture_pdf.py` now has `_normalize_arxiv_url()`, called at the top of `_resolve_source()`, rewriting any `arxiv.org/abs/<id>` to `arxiv.org/pdf/<id>` before fetching (regex-based, non-arxiv URLs and already-`/pdf/` URLs pass through unchanged). Verified against a fresh capture (LatentPress, 2609.01507) — full 18-page text now extracted instead of the 1-page abstract. Sub-issue (2), the DOMAIN-SLOT/Conflict-flags naming confusion, has not recurred in the last two runs and is left open but lower-priority.
**Status:** open (fix applied on this branch, not yet harvested)

### 2026-08-01 — `/weekly-brief`'s commit-SHA banner has an unresolvable chicken-and-egg gap that's been silently accumulating dangling diffs for 4 straight runs
**Scope:** kit
**Observation:** The brief template's banner reads "committed and pushed ... as `<COMMIT_SHA>`" — but `wiki/weekly-briefs/<DATE>.md` is itself part of the commit it's describing, so its own hash can't be known before the commit exists (the hash is a function of the committed content, including this line). Checking git history: every one of the last 4 weekly-brief commits (2026-06-06, 06-13, 06-27, 07-04) was committed with a literal `COMMIT_SHA_PENDING` placeholder, and every one of the 4 has an *uncommitted* working-tree diff where something later tried to patch the placeholder with the real hash — but that patch was never committed. All 4 diffs are still sitting there today, correctly flagged each week as "pre-existing uncommitted changes" but never actually resolved, because the fix itself isn't committable without re-triggering the same paradox one commit later.
**Implication:** Stop trying to patch the committed wiki/ copy's placeholder after the fact — that's what's been silently generating one new dangling diff per run. Two real options: (a) leave `COMMIT_SHA_PENDING` in the committed file permanently and only resolve the real SHA in the *emailed* copy (`/tmp/weekly-brief-<DATE>.md`, not git-tracked) and the Telegram ping — this is what the 2026-08-01 run did; or (b) restructure the banner to reference "this commit" / rely on `git log` rather than embedding a self-referential hash at all. (a) requires no skill-file change, just orchestrator discipline (don't `git commit --amend` or open a follow-up patch commit for the 4 legacy files without being asked — they're the user's call). (b) would be the more permanent kit-level fix — worth a `/harvest` proposal to drop the SHA from the in-repo banner text entirely and keep it only in the email.
**Status:** open

### 2026-08-29 — Two wiki sources cite the same arXiv ID with mismatched author/method descriptions
**Scope:** project
**Observation:** This week's TTPO ingest (arXiv:2608.27448) cites arXiv:2608.06296 and characterizes it as "distilling only the rollouts that disagree with the pseudo-label" (Li, Wang, Liang, Tian, Fu, Vasconcelos). The wiki's existing [[u-opsd-unsupervised-self-distillation]] page (captured 2026-08-08) cites the *same* arXiv ID but attributes it to a UCSD/Georgia Tech/UMD/ByteDance author group and describes the method as majority-vote consensus becoming the teacher's *privileged conditioning context* — closer to "distill toward consensus" than "distill only disagreements." The ingest subagent flagged this rather than silently reconciling it, and I (orchestrator) read u-opsd's existing page directly and confirmed the method descriptions do read as different framings, but did not re-fetch the primary arXiv source to adjudicate which citation is accurate. Left as an open flag on both pages rather than editing either page's factual claims.
**Implication:** Either (a) TTPO mischaracterizes the prior work, (b) u-opsd's original ingest summary was imprecise about the source, or (c) there's a genuine author-list/arXiv-ID mismatch worth a citation-metadata check against the primary PDF. Worth a manual `/query` or direct source re-read to resolve before either page's claim is relied on for a synthesis. Not a kit-level tooling issue — pure content-accuracy question.
**Status:** open

### 2026-09-05 — Reddit is now fully inaccessible to the weekly-brief's source-scan tooling
**Scope:** kit
**Observation:** This run's subreddit-scan subagent (r/MachineLearning, r/LocalLLaMA, r/MLScaling — all `active` in `wiki/reference-sources.md`) tried seven independent access methods — `WebSearch` with `site:reddit.com`, `WebSearch` with `allowed_domains: ["reddit.com"]` (rejected: "not accessible to our user agent"), direct `WebFetch` on reddit.com JSON endpoints, `WebFetch` via r.jina.ai / allorigins / libreddit-redlib mirrors, and raw `curl` with browser headers — every path returned a 403 bot-block or was rejected outright. The subagent substituted HF-trending/arXiv search as a proxy signal rather than fabricating subreddit data, which was the right call, but it means this wiki's three Reddit sources contributed zero actual signal this week despite being marked `active`.
**Implication:** This is likely an environment-wide tool limitation (WebSearch/WebFetch appear hard-blocked on reddit.com), not specific to this wiki — worth checking whether other wikis' weekly-briefs hit the same wall. If it's confirmed persistent, `/lint`'s source-health tracking should treat "tool cannot reach the source" as a distinct failure mode from "source had no signal this week" (the current `active → probation → retired` demotion path assumes the latter). Not touching `reference-sources.md` status this run per its own "ask before editing" convention — flagging here for the user/`/lint` to decide whether to demote, replace with a different access method (authenticated Reddit API token), or accept the gap.
**Status:** open

### 2026-09-05 — Agent-skill-distillation and OPD-mechanism clusters have each grown past the "loose individual pages" threshold
**Scope:** project
**Observation:** This run's ingest subagents (independently, on two different sources) both flagged the same structural gap: (1) six-plus OPD/OPSD pages ([[dopd-dual-on-policy-distillation]], [[flux-opd]], [[u-opsd-unsupervised-self-distillation]], [[anti-self-distillation]], [[rlsd-self-distilled-rlvr]], [[ttpo-test-time-policy-opt]], now [[one-shot-opd-data-efficiency]]) exist as loose entries under "Training & optimization" with no cluster-overview page analogous to [[test-time-training]]; (2) four agent-skill-distillation sources across three consecutive weekly sweeps ([[skillopt]]; [[memoharness]]/[[argus-agentic-runtime]]/[[macaron-v1]]; [[skill-self-play]]; now [[disco-arex-skill]]) have accumulated without a comparison page contrasting distillation source (RL rollouts / self-play / static repos / harness experience banks) and whether the harness itself is modified.
**Implication:** Both clusters look ready for a `[[test-time-training]]`-style overview/comparison page, but building one is a bigger structural addition than a single autonomous weekly-brief run should make unilaterally — flagging for the user to greenlight via `/research` or a direct request, rather than creating either page this run.
**Status:** open
### 2026-09-12 — Reddit inaccessibility persists into a 2nd consecutive week
**Scope:** kit
**Observation:** Follow-up to 2026-09-05. This run's subreddit-scan subagent again tried direct `WebFetch` on `old.reddit.com` for all three tracked subreddits plus `WebSearch` fallback queries; both methods again returned nothing usable (no post content, only unrelated pages). Two independent weekly runs now confirm this isn't a one-off blip.
**Implication:** Treat as confirmed-persistent, not transient. Worth deciding at the next `/lint` run whether to (a) demote the three Reddit sources to `probation`/`retired` in `reference-sources.md` since they're contributing zero signal despite `active` status, or (b) find an alternate access path (authenticated API, RSS proxy) before retiring them outright. Not acted on this run per that file's "ask before editing" convention.
**Update (2026-09-26):** Third consecutive occurrence. This run's subreddit-scan subagent tried ~15 varied WebSearch queries (site:reddit.com, /comments/ URL patterns, JSON API attempts) — zero reddit.com results across all of them, an explicit WebFetch block on the domain plus a WebSearch-backend-level exclusion, not a query-phrasing problem. The subagent reconstructed a plausible candidate list from secondary AI-news aggregators instead and correctly flagged every item as unconfirmed against real thread engagement, which is the right degradation behavior but still means zero verified signal from the three `active` Reddit sources for three straight weeks running.
**Status:** open (three-strikes threshold reached — recommend actually deciding at the next `/lint` run rather than deferring a fourth time)

### 2026-09-12 — OPD/OPSD cluster overview flag recurs (6+ pages, still no comparison page)
**Scope:** project
**Observation:** Follow-up to 2026-09-05. This run added a sixth-plus member ([[negative-self-distillation]]) to the OPD/OPSD cluster, again via an ingest subagent independently flagging the same gap unprompted. Cluster now spans at least 7 pages ([[dopd-dual-on-policy-distillation]], [[flux-opd]], [[u-opsd-unsupervised-self-distillation]], [[anti-self-distillation]], [[rlsd-self-distilled-rlvr]], [[ttpo-test-time-policy-opt]], [[one-shot-opd-data-efficiency]], [[negative-self-distillation]]) with mechanism-vs-mechanism distinctions (what's gated, what the teacher is conditioned on, what's decoupled) getting harder to track page-by-page.
**Implication:** Two independent autonomous flags on the same gap a week apart is a stronger signal than either alone — recommend the user greenlight a `[[test-time-training]]`-style OPD/OPSD comparison page at the next `/research` session rather than waiting for a third recurrence.
**Status:** open

### 2026-09-26 — Cross-session SendMessage to a subagent's own nested background child, not the subagent itself, silently misdirects the reply
**Scope:** kit
**Observation:** During this run's source-scan phase, one dispatched subagent (scanning podcasts + GitHub awesome-lists) itself spawned a nested background subagent to check the 9 probation GitHub repos, then paused waiting on it. A `<task-notification>` fired with a `task-id` — but that ID belonged to the *nested child*, not the parent subagent I had originally dispatched and needed to resume. Sending `SendMessage` to that notification's ID resumed the wrong agent (the nested child, already-completed and confused about context), which correctly refused to fabricate a report on behalf of a task it didn't own — a good failsafe, but it cost a full extra round-trip to notice the mismatch and re-send to the actual parent agent's ID (captured from the original dispatch's `agentId` return value).
**Implication:** When a dispatched subagent says "waiting on a nested background check" and a `<task-notification>` later arrives, don't assume the notification's `task-id` is the subagent to reply to — cross-check it against the *original* `agentId` returned when that subagent was first dispatched. If they differ, the notification is reporting on a grandchild task; message the original parent `agentId` (or its name) with the nested result relayed manually, not the notification's own ID. Worth a one-line callout in any skill/command doc that coaches "dispatch subagents, wait for results" patterns.
**Status:** open

## 2026-12-12 — `poetry` not on PATH for unattended runs and subagents
**Scope:** kit
**Status:** open
`/weekly-brief` and `/ingest` call bare `poetry run`; in this shell (and in ingest subagents) it is only at `~/.local/bin/poetry`, so schema checks get skipped. Commands should prepend `$HOME/.local/bin` to PATH. Also: pymupdf captures often set frontmatter title to "(untitled)" or a table header.
