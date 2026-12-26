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

### 2026-04-19 — kickoff
**Scope:** interaction
**Observation:** User established the master_notes workflow itself: track project + interaction feedback, periodically promote learnings to project CLAUDE.md (changes OK, inform if significant) and master CLAUDE.md (never edit without consulting, but don't be shy about proposing).
**Implication:** This file is the substrate for that loop. Saved to memory so the workflow persists across sessions; consider proposing it for master CLAUDE.md once the pattern proves itself here.
**Status:** applied (memory saved, file created)

### 2026-04-19 — bootstrap interview shortcut worked well
**Scope:** project
**Observation:** User wrote bootstrap intent in `boot_stap_instructions.md` (typo: missing 'r') instead of answering the seven interview questions one at a time. I synthesized all seven answers from that file and presented a single proposal. User approved with "looks great. approved" — zero revision rounds needed.
**Implication:** `/bootstrap` could explicitly support an "instructions file" mode: if `boot_strap_instructions.md` (or some canonical name) exists in the repo root, skip the seven serial questions and synthesize from that file. Faster for users who prefer writing thoughts in one go vs. interactive Q&A.
**Status:** applied upstream — main's `90e7420 feat(bootstrap): accept boot_strap_instructions.md as fast-path input` ships this.

### 2026-04-19 — marker GPU assumption
**Scope:** project
**Observation:** First `/research` run crashed because marker tried CUDA on a saturated GPU. Recovered with `TORCH_DEVICE=cpu`, but 5–10× slower per paper. Logged in FEEDBACK.md.
**Implication:** capture_pdf.py needs either auto-fallback or a documented env var. The bootstrap source-type-notes slot for ArXiv should also acknowledge this. Project-level CLAUDE.md change candidate: add a "Capture environment" section noting the GPU caveat.
**Status:** partially addressed upstream — main's `11b2ecb fix(capture_pdf): one-line hint on CUDA OOM instead of stacktrace` covers the surface-level UX; auto-fallback and documentation still open.

### 2026-04-19 — reboot mid-research-run
**Scope:** interaction
**Observation:** User needed to reboot the machine while a long research run was in flight (1 background bash queue + 8 parallel research subagents on CPU). All in-flight processes will die. Wrote `STATE.md` capturing what's on disk, what's missing, and a concrete continuation plan; committed everything before reboot.
**Implication:** Long-running multi-agent workflows should leave a checkpoint file *as a matter of routine*, not just when a reboot is imminent. Anything that takes >30 min on CPU is worth a checkpoint snapshot every ~15 min so resume is trivial. Candidate convention: `STATE.md` at repo root, written by long-running orchestrator after each major phase.
**Status:** open — propose for project CLAUDE.md once we see how resume goes

### 2026-04-20 — fidelity audit should be a wiki-kit primitive
**Scope:** both (project + interaction)
**Observation:** Caught a 33% image-loss bug in capture_pdf only because the user explicitly asked me to "check that you are capturing the raw materials with fidelity." Without that prompt, synthesis would have proceeded against silently-corrupted captures. The fix to capture_pdf is in (`tools/capture_pdf.py` on `single-shot-training-wiki`), but the deeper issue is that the kit has no automated "did the capture actually work end-to-end?" check.
**Implication:** Two CLAUDE.md candidates:
1. **Project CLAUDE.md (this wiki):** add a "Post-capture verification" step to the wiki assistant's session protocol — after any `/research` or `/ingest`, run a fidelity check before declaring success.
2. **Master CLAUDE.md:** add a general principle — "When orchestrating data pipelines that produce large numbers of derived files, verify a sample for end-to-end correctness (not just exit code = 0) before downstream work." This applies far beyond wiki-kit.
Also: build `tools/audit_captures.py` and wire it into `/lint`. See FEEDBACK.md for the spec.
**Status:** tool + lint wiring applied upstream (`tools/audit_captures.py` and `/lint` / `/research` hooks are on main); Project and Master CLAUDE.md language still open.

### 2026-04-23 — capture tools are CWD-relative, silently producing nested directories
**Scope:** kit
**Observation:** A previous `cd raw/research/rlt-followups` that failed (exit 2: "No such file or directory") left my shell CWD unchanged to the caller's view but actually *changed* inside Bash tool invocations that use cd + && chains. Subsequent `mkdir -p raw/research/rl-optimizers` and the capture_pdf / capture_url commands resolved `--out raw/research/rl-optimizers` relative to the drifted CWD, so files landed at `raw/research/rlt-followups/raw/research/rl-optimizers/` — inside the previous topic's directory, not at the intended location. No error, no warning. I only noticed when sub-agents flagged the path discrepancy in their per-paper wiki pages.
**Implication:** Two kit-level asks:
1. `tools/capture_pdf.py`, `tools/capture_url.py`, `tools/fetch_transcript.py` should resolve `--out` relative to a repo-root anchor (e.g., walk up to the nearest directory containing `pyproject.toml` or `wiki/`), or at minimum print the absolute resolved output path on success so drift is visible.
2. `tools/audit_captures.py` could detect "nested raw-tree-within-raw-tree" layouts as a suspicious signal and flag it — a `raw/research/X/raw/research/Y/` path is almost always a bug.
Also useful: the assistant protocol could prefer `--out $(git rev-parse --show-toplevel)/raw/research/<slug>` when invoking capture tools, to be CWD-agnostic.
**Status:** open — kit-level fix needed; see `/harvest` for promotion.

### 2026-04-23 — /weekly-brief template hardcodes wiki-ai-trends as the target repo
**Scope:** kit
**Observation:** The `/weekly-brief` skill (`.claude/commands/weekly-brief.md`) was merged from main as part of the kit-level weekly-brief feature. It has 10 hardcoded references to `wiki-ai-trends` / `ai-trends-wiki` (the reference wiki the feature was developed for). Running the skill in any other wiki (e.g. `wiki-single-sample-learning`) produces an email whose commit-reminder banner tells the user to cd into the wrong repo. Also the cron-install stub, the "uncommitted on ai-trends-wiki" Telegram message, and the "render as relative GitHub links to the ai-trends-wiki branch" guidance are all wrong-by-default for other wikis.
**Implication:** Make the template dynamic. Three candidate fixes:
1. Template the hardcoded strings: in the skill body, replace `wiki-ai-trends` / `ai-trends-wiki` / `/home/david/code/wiki-ai-trends` with placeholder tokens like `<REPO_NAME>` / `<BRANCH_NAME>` / `<REPO_PATH>`, and add a skill-body step to resolve them via `git rev-parse --show-toplevel && git branch --show-current && basename $(git rev-parse --show-toplevel)` before composing the email.
2. Alternative: introduce a per-wiki `WEEKLY_BRIEF_CONFIG` block in `wiki/reference-sources.md` (or a dedicated `wiki/.weekly-brief.yaml`) that declares the target repo, branch, and email recipient. Skill reads it on startup.
3. Also: the first-time bootstrap should create `wiki/reference-sources.md` + `wiki/watchlist.md` + `wiki/weekly-briefs/` automatically if absent, rather than silently failing or writing into an empty structure. Today I created them by hand for wiki-single-sample-learning.
**Status:** open — kit-level fix needed; see `/harvest` for promotion.

### 2026-04-23 — /weekly-brief needs a first-run interview flow
**Scope:** kit
**Observation:** When I set up `/weekly-brief` for wiki-single-sample-learning today, I created `wiki/watchlist.md` and silently pre-populated it with 15 items I'd scraped from corpus-adjacent material during today's ingests (SDFT, SDPO, G-OPD, λ-GRPO, Goldilocks, DPO-vs-RLOO contradiction, etc.). The user's reaction: "for weekly briefing we should set up a dedicated watchlist and you should ask for details on exactly how the briefing should be formed. This should be done for each wiki separately." The seeded watchlist made first-run decisions the user wanted to make themselves. I was also heading into trend-scan without confirming scope, sources, or brief-shape preferences.
**Implication:** The current skill file jumps straight to "step 1: trend scan" and expects `wiki/reference-sources.md` + `wiki/watchlist.md` to already exist. It has no onboarding flow for a new wiki. Two candidate fixes:
1. Add a "step -1: first-run check" to the skill body: if `wiki/watchlist.md` is missing OR was auto-seeded OR the user hasn't approved the setup for this wiki, halt before any scan and run an interview: scope confirmation, signal sources, watchlist seeding policy (empty is the default), brief shape preferences, delivery channel, commit behaviour. Record an "approved setup" marker (e.g. a frontmatter field `setup_approved: 2026-04-23` in `watchlist.md`) so re-runs don't re-interview.
2. Extend `/bootstrap` to offer weekly-brief setup as an opt-in question during initial wiki creation; for wikis already bootstrapped, the user can re-run `/bootstrap --add weekly-brief` or similar. This keeps the setup colocated with the other wiki-initialization choices.
Also related: saved a feedback memory at `.claude/projects/.../memory/feedback_weekly_brief_setup.md` so I don't repeat the pre-seeding mistake across sessions.
**Status:** open — kit-level fix needed; see `/harvest` for promotion.

### 2026-04-23 — /harvest needs semantic vetting before promotion AND post-promotion verification
**Scope:** kit
**Observation:** The current `/harvest` flow classifies changes by **path** (kit paths → promote, wiki/raw → skip, DOMAIN-SLOT bodies → skip). But that filter is purely mechanical and doesn't answer the real question: "Does this change improve the core wiki-kit, or is it wiki-specific?" Example: today's edits to `.claude/commands/weekly-brief.md` (dynamic REPO_ROOT/BRANCH resolution, first-run guard) are clearly kit-generic and should promote. But the same file also gained a reference to `wiki/reference-sources.md`'s "Local conventions" section, which is a concept this specific wiki uses — if that convention isn't adopted by the kit as a first-class feature, the skill reference to it becomes dead weight for other wikis. The current path-based filter can't tell these apart.

Separately: after a harvest lands on main, **no step in the flow verifies the promoted changes actually apply to and improve other existing wikis** (wiki-ai-trends, wiki-agentic-trends, wiki-food-formulation, etc.). A change that's kit-clean on the origin branch could still conflict with another wiki's DOMAIN-SLOT, duplicate a local customisation, or silently fail to apply. Currently the assumption is "other wikis will rebase main and deal with it" — that's not reliable.

User requirements (raised 2026-04-23):
1. Harvest should only propagate to main if the change will **improve the core wiki-kit** as a whole. Wiki-specific stuff stays on the originating branch.
2. When a harvest is applied to (a) main and (b) each existing wiki, the change should be **vetted to make sure it applies AND improves** that destination.

**Implication:** Two process additions needed in `.claude/commands/harvest.md`:

1. **Semantic vet step (pre-promote).** After the path-based classification, for every hunk in the "promote" bucket, present it to the user with the question: "Does this generalise across all wikis, or is it specific to this branch?" If wiki-specific, move the hunk to a new `keep-local` bucket; record a note in `master_notes.md` describing why it's staying local so it can be reconsidered later if the pattern generalises. (Agent can pre-classify with low confidence and surface only the uncertain cases to reduce user burden.)

2. **Post-promote verification (per-wiki).** After a harvest push to main, iterate over other wikis under `~/code/wiki-*` and for each:
   - `git fetch && git merge origin/main --no-commit` (or rebase) in a worktree.
   - Run a quick self-check: does the wiki's `/lint` still pass? Do DOMAIN-SLOT markers in command files still align? Do any per-wiki configs (e.g. `reference-sources.md` "Local conventions", watchlist setup) still make sense relative to the new kit content?
   - Report per-wiki as "applies cleanly + improves" / "applies but adds noise" / "doesn't apply cleanly" / "applies but requires manual adjustment".
   - Do **not** auto-merge into other wiki branches — surface the assessment, let the user initiate the pull on each wiki when they next work on it. The verification is informational.

Candidate: new companion command `/harvest-verify` that encapsulates step 2, separate from the promotion step, since promoting and verifying happen at different times (post-push, async across wikis).

**Status:** open — process change to `/harvest`; also saving as a feedback memory since this is a strong user preference about kit hygiene.

---

## 2026-04-28 — capture_pdf silently degrades to abstract-page scrape when marker is unavailable

**Scope:** kit
**Status:** open

When `tools/capture_pdf.py --src <ARXIV_ABS_URL>` is run with `--engine` defaulting to marker, and weasyprint (a marker dependency) is missing from the poetry env, the script appears to fall back to pymupdf successfully — but if the abstract URL is what was passed (rather than the PDF URL), the result is a 7–8 KB scrape of the abstract page chrome rather than the paper body. The agent runs in this mode for ~5 minutes per paper, returns success, and reports clean audits. Only an external sanity check (file size or page count vs known paper length) catches it.

Observed during the concept-understanding-eval research run on 2026-04-28: 9 captures came back at ~7 KB each before being recaptured via direct `arxiv.org/pdf/<id>` URLs at 50–294 KB each.

**Candidate fixes (any one):**
1. `tools/capture_pdf.py` should auto-resolve `arxiv.org/abs/<id>` → `arxiv.org/pdf/<id>` when `--src` is an arXiv abstract URL.
2. Audit step should warn when a captured arXiv markdown is < 20 KB (probable abstract-only) even if no broken refs are found.
3. weasyprint should be either added to poetry deps or `tools/capture_pdf.py` should hard-fail (rather than silently fall back to pymupdf) when marker can't run, prompting the user to install it.

Promote one of these to the kit on next `/harvest`.

### 2026-04-30 — math wrapped in backticks instead of dollar-signs
**Scope:** kit
**Observation:** Across ~60 wiki pages (most synthesis pages, theme overviews, and per-paper pages), inline math like `F(x) = H/(M+ε)`, `M_θ`, `r^{SS}`, `θ ← θ - η·g`, `p_(1) − p_(2)` was wrapped in backticks. In Obsidian (the user's reading environment) backticks render as monospace code spans, so none of these typeset as math. The user reads in Obsidian and noticed it. CLAUDE.md voice guidance already states "LaTeX-style inline `$x$` and display blocks" but I (and presumably the ingest sub-agents that write per-paper pages) defaulted to backticks for anything that looked identifier-shaped.
**Implication:** The kit's `/ingest` and `/research` page-writing prompts need an explicit "wrap math in `$...$`, never backticks" rule. Likely lives in `tools/<wiki-kit>/templates/research-page.md` or the orchestrator prompt for the per-paper page sub-agent. Also worth adding a `/lint` check that flags backtick spans containing TeX-suspicious characters (^, _, Greek letters, math arrows) so this is caught at lint-time. The bulk fix on this wiki is being done now; promoting the rule + lint check to main would prevent regressions on every wiki built from the kit.
**Status:** open

### 2026-05-01 — page-writing sub-agents updated tracking files without coordination
**Scope:** kit
**Observation:** During the self-play research run, I dispatched four parallel sub-agents to write 11 wiki pages (the per-paper pages were the bounded unit-of-work). Three of the four sub-agents *also* updated `wiki/index.md`, `wiki/revisions.md`, and `wiki/log.md` because the prompts didn't explicitly forbid it. The result was partial / fragmented entries — three separate revisions rows for what is logically one ingest operation, an index theme summary that only mentioned 2 of the 11 pages, and a pages-by-theme table with 3 missing rows. I had to consolidate by hand afterward.

**Implication:** The kit's page-writing sub-agent prompt template (or the `/ingest` orchestrator's per-source dispatch prompt) should include an explicit "DO NOT update `index.md`, `revisions.md`, or `log.md` — those are the orchestrator's responsibility" line. Each sub-agent should write only its assigned per-paper page(s). The consolidation step then has authoritative, single-source-of-truth tracking updates. This generalises beyond `/research` → `/ingest` to any multi-page generative operation.

**Status:** open

### 2026-05-13 — capture_pdf pymupdf engine writes wrong-anchor image refs (audit-tripping but not content-affecting)

**Scope:** kit

**Observation:** `tools/capture_pdf.py --engine pymupdf` writes image refs in the resulting markdown using paths anchored at the **repo root** (e.g. `raw/research/decoding-time-steering/assets/02-cd-improves-reasoning/source.pdf-0-0.png`) rather than relative to the markdown file itself (which would be `assets/02-cd-improves-reasoning/source.pdf-0-0.png`). The image files themselves are captured correctly to disk under `assets/<slug>/`. `tools/audit_captures.py` resolves refs via `(md.parent / ref).resolve()` and correctly flags them as broken — the resulting paths nest the topic-dir twice (`raw/research/decoding-time-steering/raw/research/decoding-time-steering/...`).

Observed during the decoding-time-steering /research run on 2026-05-13: 86 "broken image refs" across all 13 captures, every single ref a wrong-anchor instance. Same issue recurred in the 2026-04-23 rl-optimizers run (revisions.md notes "20 broken figure refs across 5 PDFs"); appears endemic to the pymupdf engine path.

**Impact:** Rendering-only. Text content is intact; ingest reads text and doesn't need the figures. Obsidian and markdown viewers fail to inline the figures, which is a UX regression for raw-source review but doesn't affect wiki pages downstream.

**Candidate fixes (pick one):**
1. `tools/capture_pdf.py` should write image refs as `assets/<slug>/<image>` (relative to MD) rather than `raw/research/<topic>/assets/<slug>/<image>`.
2. `tools/audit_captures.py` should special-case the wrong-anchor pattern: if `(md.parent / ref).resolve()` fails *and* the same ref interpreted with a one-level-up anchor succeeds, classify as "wrong-anchor warning" not "broken ref" — keeps the audit-clean signal honest.
3. Both — fix #1 prevents regression; #2 reclassifies historical captures so /lint isn't perpetually noisy.

Promote on next `/harvest`.

**Status:** open

### 2026-05-15 — lint: weekly-brief pages systematically fail the research-page schema check

**Scope:** kit

**Observation:** /lint's research-page schema check (`## Method` + `## Claims` required under `wiki/research/`) flags 11 pages, and ~10 of them share one root cause: they were created by `/weekly-brief`, which uses a lighter page template than `/ingest` (it writes `## Results` / `## Empirical results` / `## Taxonomy` and folds method into the summary, rather than the `## Method` + `## Claims` schema `/ingest` enforces). Result: every weekly-brief sweep adds pages that the next lint flags as malformed, indefinitely. This is not 10 independent defects; it is one template mismatch between two kit commands writing into the same `wiki/research/` namespace.

**Candidate fixes (any one):**
1. `/weekly-brief`'s page-writing template adopt the same `## Method` + `## Claims` headings as `/ingest`'s research-page schema.
2. `/lint`'s schema check accept the weekly-brief heading set (`## Results` / `## Empirical results` / `## Taxonomy`) as schema-equivalent.
3. Mark weekly-brief-origin pages with frontmatter (e.g. `origin: weekly-brief`) and have lint apply a relaxed schema to them.
Fix #1 is cleanest (one schema across the kit). Promote on next `/harvest`.

**Status:** open

### 2026-05-15 — lint: bare `[[_overview]]` convention produces ~75 false broken-link flags

**Scope:** kit

**Observation:** The per-paper-page convention `[[_overview]]` (link to the same-folder theme overview) is used ~75× across the wiki. Obsidian resolves it by same-folder proximity, so it is *functional*, but any link-graph linter that resolves by exact path or unique-basename (there are 16+ `_overview.md` files) flags every instance as broken. This swamps the genuine broken-link signal (5 real vs ~75 convention false-positives in the 2026-05-15 run).

**Candidate fixes (any one):**
1. Kit lint heuristic: resolve a bare `[[_overview]]` (and any non-unique basename) to a same-directory file first, mirroring Obsidian's proximity resolution, before declaring broken.
2. Kit convention change: new pages use the explicit `[[../<theme>/_overview]]` form; add a lint autofix to rewrite bare forms.
Fix #1 is lower-churn and makes the linter match the actual rendering environment. Promote on next `/harvest`. (Relatedly, this run reinforces the priority of the 2026-05-13 candidate-fix #2 for `audit_captures` wrong-anchor handling — same class of "linter stricter than the rendering environment" noise, 377 false flags.)

**Status:** open

### 2026-05-16 — lint broken-link checker has THREE false-positive classes, not one

**Scope:** kit

**Observation:** Following up the 2026-05-15 bare-`[[_overview]]` entry: applying the 2026-05-15 lint fixes revealed that **4 of the 5 "genuine broken links" were false positives**, in three distinct classes the link-graph checker mishandles — all cases where the linter is stricter than Obsidian's actual resolution:
1. **In-page anchors** `[[#Conflicts]]` — normalised to empty target (`split('#')[0]` → `''`) and reported as `[[]]`. Obsidian resolves these to a same-file heading. (2 instances: binary-rewards-rl-challenges, rethinking-rl-sparse-selection.)
2. **Table-escaped alias pipes** `[[path\|Alias]]` inside a markdown table — the `\|` is the *documented Obsidian convention* for piping an aliased wikilink inside a table cell; the checker's regex truncates at `\`. (1 instance: fine-tuning-best-practices.md.)
3. **Bare non-unique basename** `[[_overview]]` — already filed 2026-05-15 (proximity resolution). (~75 instances.)
Only 1 of 5 was a real broken link (an aspirational page that didn't exist). Net: the broken-link report was ~95% false positives this run, which destroys the signal.

**Candidate fix:** the kit link-graph checker (and `/lint`'s mechanical step) must model Obsidian resolution before flagging: (a) treat `[[#anchor]]` as same-file, never empty; (b) strip a single leading `\` before `|` inside table rows; (c) resolve non-unique basenames by same-directory proximity. Until then, `/lint`'s "Broken Links" section should be read as "candidate links to manually triage", not "defects". Promote with the 2026-05-15 entries on next `/harvest`.

**Status:** open

### 2026-05-17 — weekly-brief trend-scan re-flags already-ingested papers as "new"

**Scope:** kit

**Observation:** The 2026-05-17 `/weekly-brief` trend-scan subagent surfaced SGS (arXiv:2604.20209) as a top candidate "trending into the window" and it was captured — but SGS already had a full wiki page (`research/self-play/sgs`, filed 2026-05-03 by the prior sweep). It was caught at the ingest-aggregation step (cross-refs revealed an existing page) and dropped, but only after wasting one of the hard-capped 5 capture slots and a capture+ingest subagent. Root cause: the trend-scan's dedup is a manually-maintained "already covered" list embedded in the dispatch prompt; it cannot know what prior weekly sweeps committed to `wiki/` because those commits happen *after* the run (no-commit policy) and the list isn't regenerated from wiki state.

**Candidate fix (any one):** before capture, the weekly-brief skill should cross-check each selected arXiv ID against existing wiki pages — grep `wiki/**/*.md` for the arXiv ID and against `wiki/index.md` titles — and auto-demote any hit to a "already on wiki" note rather than spending a capture slot. Cheap: one grep over the arXiv IDs in the candidate list at step 3, gated before step 4 captures. This also makes the hard cap of 5 meaningfully 5-*new*, not 5-minus-rediscoveries. Promote on next `/harvest`.

**Status:** open — **confirmed recurring 2026-08-21, twice in one run:** (1) the aggregator scan's top hit (BDH-CQ, arXiv:2608.09888) turned out to be the 2026-08-14 sweep's own capture from one week prior — caught manually by the orchestrator before spending a capture slot, by cross-referencing `wiki/index.md`'s dated "Update" notes, not by any grep-based tooling. (2) Source 01 this run (arXiv:2608.00782, "Distill Where You Fail" / RSTG) was already fully ingested on 2026-08-07 — this one was NOT caught pre-capture; it was only caught after a full capture+ingest-subagent dispatch cycle, by the ingest subagent noticing the existing page while reading `wiki/index.md`. Three independent occurrences now (2026-05-17, and twice on 2026-08-21) with the identical root cause and an already-specified one-line fix (grep arXiv IDs against `wiki/**/*.md` before step 4). This has cost at least 3 wasted capture+ingest cycles across 3 different runs and is cheap to fix — this is the highest-value single fix outstanding in this file and should be promoted via `/harvest` before the next scheduled sweep rather than left open indefinitely.

### 2026-05-30 — capture_pdf arXiv abs-URL returns HTML not PDF (pymupdf engine)
**Scope:** kit
**Observation:** Using `arxiv.org/abs/<ID>` URLs with `--engine pymupdf` captures the abstract HTML page (200 lines of navigation + 3 PNG renders of the HTML), not the paper text. The correct URL for arXiv PDFs is `arxiv.org/pdf/<ID>`. The error is silent: no exception, audit's thin-captures check passes because the HTML renders to ~200 lines. Detected when inspecting capture text: "Skip to main content / We gratefully acknowledge support from the Simons Foundation..." Wasted 5 captures (immediately cleaned up and rerun with /pdf/ URLs; second run succeeded cleanly at 1150+ lines each).
**Implication:** weekly-brief and /ingest should always use `/pdf/` URLs for arXiv. Candidate fix: `capture_pdf.py`'s `_resolve_source` auto-rewrite `arxiv.org/abs/<ID>` → `arxiv.org/pdf/<ID>` before download. Safe since arXiv always serves a PDF at `/pdf/`.
**Status:** open — **confirmed recurring 2026-08-21:** hit again on all 5 captures this run (used `/abs/` URLs from search-agent candidates without rewriting). Same silent-success signature: pymupdf opened the HTML abstract page without erroring, ~170-183 lines each, audit's thin-check didn't catch it (page-count from the "PDF" was also artificially 1). Caught by manual inspection of file 01's content before proceeding, not by tooling. Third data point (2026-05-30, presumably intervening runs used /pdf/ correctly since not re-flagged until now, 2026-08-21) — still not promoted via /harvest despite recurring. This is now the second-highest-value fix in this file after the $PATH issue below.

**Status:** open — **confirmed recurring 2026-08-28, fourth data point:** hit again on 4 of 5 captures this run (all used `/abs/` URLs; the 5th source was a non-arXiv blog URL, unaffected). Same signature: 174-178 lines each, `capture_method: "pdf"` in frontmatter despite being an HTML abstract render, audit's thin-check passed cleanly. This time it was NOT caught before dispatching ingest — one ingest subagent (source 01) surfaced it first by explicitly flagging the summary as abstract-only, which prompted checking the other 3 PDF captures (same signature confirmed by line count alone, no manual read needed) and re-capturing all 4 with `/pdf/` URLs before re-dispatching ingest. Cost: 4 wasted ingest-subagent calls this run (their stub summaries were discarded) plus the 4 re-capture + 4 re-ingest calls. The ingest-subagent's self-flagging behavior is now the de facto catch mechanism across two consecutive runs (2026-08-21 caught pre-ingest by manual read; 2026-08-28 caught post-ingest by subagent self-report) — this is a real but expensive safety net, not a substitute for the fix. Still not promoted via `/harvest` after 4 occurrences. Strongly recommend the auto-rewrite fix (`_resolve_source`: `arxiv.org/abs/<ID>` → `arxiv.org/pdf/<ID>`) lands before the next scheduled sweep.

### 2026-06-05 — audit_captures falsely reports broken image refs for repo-root-relative paths

**Scope:** kit

**Observation:** `tools/audit_captures.py` resolves image refs as `(md.parent / ref).resolve()`. When `capture_pdf` writes image refs as repo-root-relative paths (e.g. `raw/research/weekly-2026-06-05/assets/slug/source.pdf-0-0.png`), the audit resolves them relative to the markdown file's parent directory, producing a non-existent path. The images physically exist; the audit produces 15 false "broken" flags per run (3 per capture × 5 captures). The images are actually at `{repo_root}/raw/research/weekly-2026-06-05/assets/slug/` — correct path from repo root, not from markdown parent.

**Candidate fix:** audit should resolve image paths relative to repo root (i.e. `git rev-parse --show-toplevel`) when the ref starts with `raw/` or any non-`./` prefix. Alternatively, `capture_pdf.py` should write relative refs (`assets/slug/img.png` relative to the markdown file) rather than repo-root-absolute refs. The latter is a one-line fix in `_write_markdown`. Promote on next `/harvest`.

**Status:** open — **confirmed recurring 2026-08-21, root cause narrowed:** only the `pymupdf` engine trips this (not `marker`) — `_convert_pymupdf` passes `image_path=str(assets_dir)` where `assets_dir` is topic-dir-relative, and `pymupdf4llm.to_markdown` bakes that full path into the emitted `![]()` refs verbatim. `_rewrite_image_refs` in `capture_pdf.py` then skips rewriting them because its regex explicitly leaves alone any ref that already contains `/` (that guard exists for marker's already-correct refs). Net effect: pymupdf-engine captures always emit repo-root-relative image paths, tripping this audit bug on every run that falls back to pymupdf (which is most runs — marker has been failing on a missing `weasyprint` dependency, see new 2026-08-21 note below). Worked around this run by `sed`-replacing the topic-dir prefix with `./` in the 3 affected files before re-auditing (went from 7 false positives to 0). Fix should land in `_rewrite_image_refs`: don't special-case "contains a `/`" as "already correct" — instead strip any `str(assets_dir)`-based prefix pymupdf wrote and replace with `assets_rel`, or simpler, have `_convert_pymupdf` pass `image_path=str(assets_dir.relative_to(out_dir))`-equivalent so its refs come out bare like marker's. Three data points now (2026-06-05, presumed intervening marker-engine runs avoided it, 2026-08-21) — same fix not yet promoted via `/harvest` despite being well-understood.

### 2026-08-07 — poetry not on $PATH in weekly-brief's shell session

**Scope:** kit

**Observation:** In the 2026-08-07 `/weekly-brief` run, `poetry run python -m tools.capture_pdf ...` failed with `command not found` on the first attempt — `poetry` (installed at `~/.local/bin/poetry`) wasn't on `$PATH` in the shell session the harness spawned. Every subsequent `poetry run` invocation this run needed `export PATH="$HOME/.local/bin:$PATH"` prepended. Not fatal (one failed command + a `which`/`find` detour to locate the binary), but wastes a step every run if it recurs, and would silently break unattended cron runs (`claude -p "/weekly-brief"`) if the cron's shell environment doesn't source the same profile that adds `~/.local/bin` to `$PATH`.

**Candidate fix:** the weekly-brief skill's capture/ingest bash snippets should `export PATH="$HOME/.local/bin:$PATH"` defensively before the first `poetry` invocation, or check `command -v poetry` up front and fall back to the full binary path. Also worth checking whether the cron line in `wiki/reference-sources.md` (`0 7 * * 0 cd ... && claude -p "/weekly-brief" ...`) runs under a login shell that sources `~/.profile`/`~/.bashrc` — if not, unattended runs may hit this every week silently until someone checks `/tmp/weekly-brief-cron.log`.

**Status:** open — **confirmed recurring 2026-08-14:** `poetry` was again absent from a fresh shell's default `$PATH` this run; the defensive `export PATH="$HOME/.local/bin:$PATH"` was applied proactively before all `poetry run` calls and avoided the failed-command detour, but the skill file itself still doesn't do this automatically. Two data points now (2026-08-07, 2026-08-14) — this is the shell's baseline `$PATH`, not a one-off. Fix not yet promoted via `/harvest`.

**Status:** open — **confirmed recurring 2026-08-21:** third occurrence, same workaround applied proactively. Still not promoted.

### 2026-08-21 — marker engine fails: `No module named 'weasyprint'`

**Scope:** kit

**Observation:** `capture_pdf --engine marker` failed outright on the first capture attempt this run with `capture_pdf failed: Failed to convert ... to PDF: No module named 'weasyprint'`. This isn't the GPU-OOM failure mode the tool already has a documented fallback message for — it's a missing Python dependency in the environment, so `marker-pdf`'s HTML→PDF pre-processing step (used for some source formats) can't run at all. Fell back to `--engine pymupdf` for all 5 captures this run per the skill's documented fallback path, which worked once the abs/pdf-URL and image-ref-path issues above were also worked around. Not yet confirmed whether this is a one-off environment drift or will recur next week — first occurrence.

**Implication:** every capture this run and possibly recent runs used pymupdf, not marker — meaning the `_rewrite_image_refs` bug above (which only affects pymupdf) has been getting exercised on effectively every run, not as an edge case. If marker is meant to be the primary engine, `weasyprint` is a missing dependency that should be added to `pyproject.toml` (`marker-pdf` may declare it as an optional/extra that isn't installed) or documented as a known-broken engine until fixed.

**Candidate fix:** run `poetry run python -m pip install weasyprint` or add `weasyprint` as an explicit dependency in `pyproject.toml`, then confirm `--engine marker` works standalone. If it's an extras-group issue, check `marker-pdf`'s `pyproject.toml` for the correct extras spec (e.g. `marker-pdf[full]`).

**Status:** open — **confirmed recurring 2026-08-28:** second occurrence, identical error, same pymupdf fallback used for all 5 captures. `$PATH` (2026-08-07 note) also recurred a fourth time this run, workaround applied proactively. The pymupdf image-ref bug (2026-06-05 note) recurred a fourth time too — same `sed -i 's#raw/research/<topic>/assets/#./assets/#g'` workaround applied to all 4 PDF-derived captures, 0 audit issues after. All three issues remain unpromoted via `/harvest` after 3-4 confirmed occurrences each — worth prioritizing next harvest pass given the recurrence rate.

### 2026-09-18 — weasyprint, $PATH, and abs-vs-pdf-URL bugs all recur again; new self-inflicted asset-deletion gotcha

**Scope:** kit

**Observation:** Fourth data points, same run: (1) `--engine marker` failed with `No module named 'weasyprint'`, fell back to pymupdf for all 5 captures. (2) `poetry` not on `$PATH` in this shell — needed `export PATH="$HOME/.local/bin:$PATH"` before any `poetry run` call. (3) Candidate URLs from search subagents were all `arxiv.org/abs/<ID>` (as usual); ran the first pass of captures against `/abs/` unmodified and got the silent-success HTML-abstract-page signature again — this time caught immediately (not via the ingest subagent) because the line counts (172-180 each) matched the exact number documented in the 2026-08-28 master_notes entry for this same failure mode, which made it recognizable on sight. Re-captured all 5 with `/pdf/` URLs; got real bodies (1488-3057 lines each, 16-47 pages).
(4) New, self-inflicted: capture_pdf writes each capture's assets into `assets/<slug>/`, keyed only by slug, not by run-number-prefix. When cleaning up the bad `/abs/`-captured files after the successful `/pdf/`-recapture, `rm -rf assets/<slug>` for the 5 known-bad slugs also deleted the *good* just-recaptured images, because both runs used the same slug and therefore the same asset directory. Had to recapture 3 of the 5 a second time to recover the images. Lesson: when redoing a capture under the same slug, do the cleanup (delete old .md + old assets) *before* the new capture runs, never after — or use a distinct slug for the retry and rename at the end.

**Implication:** this is now the *fourth* confirmed occurrence of all three long-open bugs (weasyprint/marker, $PATH, abs-vs-pdf URL) in as many-or-more runs, each still unpromoted via `/harvest`. The abs-vs-pdf bug in particular keeps costing a full wasted capture pass every time it recurs (5 captures × ~1-2 min each) despite `capture_pdf.py`'s `_resolve_source` fix being a one-line rewrite. Recommend prioritizing these three for the next `/harvest` pass over new feature work. Separately, `audit_captures.py`'s "broken image refs" check has now twice caught a real problem (missing images from the deletion mistake above, not just the known path-anchor false-positive) — it's earning its keep as a mandatory gate, not just noise to route around.

**Status:** open

### 2026-09-25 — WebFetch on a JS-rendered aggregator page can fabricate structured content instead of erroring

**Scope:** kit

**Observation:** During the 2026-09-25 weekly-brief's source-survey step, a subagent ran WebFetch against `alphaxiv.org/explore/papers` (a JS-heavy single-page app) to check trending papers. Rather than returning an error, empty content, or an obviously-broken render, WebFetch returned what looked like a normal list of candidates — except the "arXiv IDs" were non-numeric, non-existent strings shaped like `2609.agents-covert-communication-test-time` (a slug, not an ID). The subagent caught this only because the format looked subtly wrong on inspection, not because anything failed loudly. A second, independent verification pass (direct WebSearch + arxiv.org lookup) on two other flagged-suspicious IDs from a different subagent this same run confirmed both were real — so the hallucination risk is real and distinct from ordinary skepticism about search-snippet accuracy; it's specifically a WebFetch-on-JS-SPA failure mode where the tool appears to synthesize page-shaped content when the actual JS-rendered DOM isn't retrievable.

**Implication:** Any workflow that WebFetches a JS-rendered page for structured data (paper IDs, prices, dates, etc.) should treat the result as unverified until cross-checked against a second, non-JS-rendered source (direct site search, a stable API, a community mirror) — especially for content that will be captured/cited/committed downstream. Worth a note in `/research` and `/weekly-brief`'s source-scanning steps: "if a source is JS-rendered and WebFetch is the only access path, treat its structured output (IDs, numbers, names) as unverified and re-check before use," not just "if WebFetch fails, fall back to WebSearch." The failure mode here isn't WebFetch failing — it's WebFetch silently succeeding with fabricated content.

**Status:** open

### 2026-10-16 — Ingest subagents silently read only ~55–70% of long captures

**Scope:** kit

**Observation:** In the 2026-10-16 weekly-brief, all 5 ingest subagents reported their Read of the raw capture was truncated (e.g. lines 1–954 of 1358; 1–909 of 2248), and `wiki/index.md` truncated at line 207 of 403, so appendices and later index sections were never seen. Cross-ref candidates were drawn only from the first half of the index. The `/ingest` subagent prompt does not tell agents to page with offset/limit.

**Implication:** Add to the ingest subagent template: "If Read truncates, continue with offset/limit until the whole file is read (or state explicitly what was skipped); grep the full index for cross-ref names." Also recurrences this run: `poetry` not on PATH and marker/weasyprint unavailable.

**Status:** open

### 2026-10-23 — capture_pdf with an arxiv.org/abs URL silently captures the HTML abstract page (pymupdf)

**Scope:** kit

**Observation:** In the 2026-10-23 weekly-brief, `capture_pdf --src https://arxiv.org/abs/<id> --engine pymupdf` produced a "pdf"-method capture of the arXiv abs HTML page (nav boilerplate, ~180 lines, title "Computer Science > Machine Learning"); audit_captures flagged only broken image refs, not the wrong content. Re-running with `https://arxiv.org/pdf/<id>` gave the full text (1.5k–4.5k lines). The weekly-brief template's `--src <URL>` example is ambiguous on this.

**Implication:** weekly-brief step 4 should say to pass `arxiv.org/pdf/<id>`; capture_pdf should resolve abs→pdf or hard-fail on HTML content; audit_captures should flag captures whose title is a site-chrome string or whose line count is ~constant (~180) across sources.

**Status:** open

### 2026-10-30 — Ingest summarizers read only part of index.md and long sources; one emitted a wrong page path

**Scope:** kit

**Observation:** In the 2026-10-30 weekly-brief, ingest summarizers read only the first ~200 of 413 `index.md` lines and part of long sources (appendices unread). The index is too large for a single Read, so cross-ref candidates skew to early sections. Summary 05 also emitted a wrong page path (`research/rl-optimizers/deepseekmath-grpo`; the page is at `research/rlvr-mechanics/deepseekmath-grpo`), caught only by the orchestrator's link check.

**Implication:** Give subagents a compact page-name list (path-per-line, no summaries) instead of the full index. The orchestrator must link-check all cross-refs against disk before writing pages.

**Status:** open

### 2026-11-13 — capture_pdf needs /pdf/ URL and `poetry` is not on cron PATH

**Scope:** kit

**Observation:** Second occurrence: `capture_pdf --src https://arxiv.org/abs/<id>` fails with `No module named 'weasyprint'` (treated as HTML). `arxiv.org/pdf/<id>` works. Also `poetry` lives in `~/.local/bin`, not on the default PATH of the session.

**Implication:** weekly-brief step 4 should say pass `arxiv.org/pdf/<id>` and `export PATH=$HOME/.local/bin:$PATH`; capture_pdf should rewrite abs→pdf.

**Status:** open

### 2026-12-11 — capture_pdf on arxiv /abs/ captures only the abstract; audit_captures does not flag it

**Scope:** kit

**Observation:** `tools.capture_pdf --engine pymupdf --src https://arxiv.org/abs/<id>` captures only the abstract page (the PDF body ends up as an image), and `tools.audit_captures` does not flag the result as thin. Fallback that worked this run: `tools.capture_url --url https://arxiv.org/html/<id>v1` (774-1425 lines per paper, some math symbols/equations stripped). Also: `poetry` lives in `~/.local/bin`, which is not on PATH in non-login shells.

**Implication:** weekly-brief step 4 should use `https://arxiv.org/pdf/<id>` or fall back to `tools.capture_url` on `arxiv.org/html/<id>v1`; `audit_captures` should flag abstract-only captures as thin; export `PATH=$HOME/.local/bin:$PATH`.

**Status:** open

### 2026-12-25 — capture_pdf (pymupdf) can stall on a single PDF; HTML fallback can truncate

**Scope:** kit

**Observation:** `capture_pdf --engine pymupdf` on `arxiv.org/pdf/2612.40441` did not finish in 180 s or 540 s. The `arxiv.org/html/<id>v1` fallback cut off in Section 6 with equations stripped, and `audit_captures` did not flag it. `pdftotext -layout` recovered the full text.

**Implication:** `capture_pdf` should time out and fall back to `pdftotext`; `audit_captures` should flag captures with no conclusion or references.

**Status:** open
