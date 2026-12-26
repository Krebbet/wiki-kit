# Wiki Log

Append-only chronological record of wiki activity.

---

## [2026-06-26] weekly-brief | 2026-06-26 sweep

Autonomous weekly sweep. 5 papers captured (RLSC arXiv:2506.06395, TAPO arXiv:2606.18844, Mechanistic Forgetting Circuits arXiv:2605.28860, Bridging Offline/Online RL arXiv:2506.21495, First-Principles Policy Optimization arXiv:2606.16733). All audited OK (2 broken image refs in first-principles paper are known pymupdf wrong-anchor false positives per master_notes 2026-05-13). 5 ingest subagents dispatched and validated. 5 wiki pages written. 5 watchlist additions. Brief written to `wiki/weekly-briefs/2026-06-26.md`.

---

## [2026-06-05] weekly-brief | 2026-06-05 sweep

Autonomous weekly sweep. 5 papers captured and ingested (Spurious Rewards RLVR, Latent Concept Disentanglement, Self-Play Theorem Proving Theory, E2H Curriculum RL, SDPG). 4 watchlist additions. Brief written to `wiki/weekly-briefs/2026-06-05.md`. Email sent to david.hugh.mcnamee@outlook.com.

---

## [2026-04-19] bootstrap | LLM fine-tuning research wiki

Initial bootstrap. Schema and commands tailored for a research wiki supporting development of a novel fine-tuning method for small LLMs (1–40B params) emphasising single-sample, concept-based learning. Ready to receive first source.

---

## [2026-04-20] research + ingest | 30-paper single-sample / concept-based LLM learning corpus

Captured 30 papers across 8 topic clusters (labelled 01–09 for the initial core plus A–H for the secondary clusters) into `raw/research/single-sample-llm-learning/`. Audit clean — all image refs resolve, all markdowns paired with a PDF, no thin captures, no cross-paper asset collisions.

Dispatched parallel synth agents (one per theme) to write per-paper pages and theme overviews under `wiki/research/`. 9 themes emerged: single-sample-rl-finetuning, rlvr-mechanics, process-reward-models, self-improvement, critique-self-correction, in-context-learning-theory, meta-learning-few-shot, test-time-training, concept-learning, plus a data-efficient-survey holding the Szep 2024 survey.

Rate-limit interruption hit during the tail of the run. Three retry agents ("Synth: critique & self-correction", "Synth: concept learning", "Synth: single-sample RL retry 2") terminated with "You've hit your limit · resets 12pm". The first two themes already had overview pages written by earlier passes; the concept-learning theme overview was written manually from the two per-paper pages. single-sample-rl-finetuning overview also already present from an earlier agent run.

Built `wiki/index.md` as a theme-grouped catalogue of all 30 per-paper pages plus 8 theme overviews and a standalone survey page.

---

## [2026-04-20] lint | broken-link + format sweep

Ran wiki lint. Capture audit clean (0 broken image refs, 0 missing paired PDFs, 0 thin captures, 0 collisions across 30 papers). Fixed 20+ broken `[[theme-name]]` links (e.g. `[[rlvr-mechanics]]`) by rewriting to `[[../theme/_overview]]`; corrected one stale `[[rl-one-training-example]]` → `[[../single-sample-rl-finetuning/1-shot-rlvr]]`; corrected three `[[../data-efficient-survey/_overview]]` → `[[../data-efficient-survey/limited-data-ft-survey]]`. Added `## Source` sections to 5 theme overviews (critique-self-correction, meta-learning-few-shot, process-reward-models, self-improvement, test-time-training). Created `wiki/conflicts/index.md` stub so the link from `wiki/index.md` resolves. Re-ran lint: 0 broken links, 0 orphans, 0 format issues.

---

## [2026-04-20] synth | candidate method skeleton

User asked for a synthesis page composing four primitives drawn from the corpus into one candidate skeleton for a concept-based, single-sample LLM fine-tuner. Wrote `wiki/research/synthesis/single-sample-concept-skeleton.md` with the four primitives (P1 RCE failure trigger, P2 Balashov sparse mask, P3 L2T Fisher info-gain reward, P4 CAI principle decomposition), pseudocode for the on-example loop, a primitive-removal table showing why each is load-bearing, mapping to existing single-sample work (1-shot RLVR / Critique FT / RCE), and explicit gaps. Marked the page as editorial synthesis at the top per `/research` rules. Created `wiki/research/synthesis/` as the home for future cross-theme synthesis pages.

Also dispatched a research agent to find candidate sources on three adjacent reward-signal threads (self-generated process supervision, Fisher-proxy rewards, verbal critique-as-reward); shortlist returned and surfaced to user for approval.

---

## [2026-04-20] research + ingest | adjacent-reward-signals (8-paper extension)

User approved 8 candidates from the shortlist: PAV (Setlur 2024), ReFT (Luong 2024), PAG / Multi-Turn Policy-Verifier (Jiang 2025), Structured Fisher LLM Optimizer (Gong 2025), EWC for Gemma2 (Šliogeris 2025), Prometheus 2 (Kim 2024), CRITIC (Gao 2023), Critic-CoT (Zheng 2024).

Captures: ran `tools.capture_pdf` on all 8 arXiv URLs into `raw/research/adjacent-reward-signals/`. First attempt failed with CUDA OOM (another process holding ~20 GiB on GPU 0). User instructed CPU-only — re-ran with `TORCH_DEVICE=cpu` and all 8 succeeded. Source PDFs downloaded in parallel via `curl` into `pdfs/`. Audit clean (0 broken refs, 0 missing pairs, 0 thin captures, 0 collisions).

Ingest: dispatched 3 parallel synth agents (3 critique papers, 3 PRM/RL papers, 2 Fisher/EWC papers). All returned successfully; 8 wiki pages written into `critique-self-correction/`, `process-reward-models/`, `single-sample-rl-finetuning/`, `self-improvement/`, `rlvr-mechanics/`, and a new `catastrophic-forgetting/` theme directory seeded with the EWC paper.

Refreshed theme overviews to list the new papers in their `## Papers` and `## Source` sections. Updated `wiki/index.md` with 8 new per-paper rows and a new "Catastrophic forgetting (seed)" section. Added `structured-fisher-llm-optimizer.pdf` to `rlvr-mechanics/_overview.md` Source PDFs.

---

## [2026-04-21] lint | schema compliance sweep

Full lint pass. Capture audit clean on both raw dirs (30 + 8 papers, 0 issues). 0 orphans, 0 real broken links (scanner hits in `log.md`/`revisions.md`/`CLAUDE.md` are prose descriptions of past rewrites and placeholder syntax, not references). 0 stale markers. 0 open conflicts. 1 real format issue: `limited-data-ft-survey.md` used `## Method taxonomy` and `## Key claims and findings` instead of the canonical `## Method` / `## Claims`. Renamed both headings; no anchor links depended on the old names. Post-fix format check passes on all 49 research pages.

---

## [2026-04-21] query | methods to explore for single-sample learning

User asked for a survey of methods worth exploring to form the single-sample concept-based fine-tuning idea. Answered from the corpus organised around the existing `[[synthesis/single-sample-concept-skeleton]]`: Tier 1 primitives already in the corpus (1-shot RLVR / CFT / ReFT / RCE / CBM / Balashov / L2T / GRPO / CAI / Self-Refine / DOTS / PAV); Tier 2 adjacent frames (ICL-as-GD, induction heads, Bayesian-ICL, function-class ICL, MAML/ProtoNets/Yu, TTT, AD, EWC, PAG, STaR/rStar-Math); Tier 3 gaps the skeleton explicitly flags (forgetting under 1-sample edits, cheap mask discovery, principle self-extraction, small-G info-gain, dense-reward composability, MDL validation pool).

Identified cross-reference gap: the synthesis skeleton composes primitives from four themes but none of those theme overviews linked back to it. Added `[[../synthesis/single-sample-concept-skeleton]]` to the `## Related` sections of `single-sample-rl-finetuning/_overview.md`, `rlvr-mechanics/_overview.md`, `concept-learning/_overview.md`, and `critique-self-correction/_overview.md`.

---

## [2026-04-21] query | textbook + repeated-exercises learning algorithm

Follow-up query describing a specific design: repeat comprehensive worked examples, inject per-iteration diversity, keep reference material (e.g. a textbook) available during the loop, test concept-understanding not memorisation, scale down to very small sample sets. Mapped user's five requirements onto corpus primitives via a comparison table (repetition → 1-shot RLVR/CFT/ReFT; diversity → entropy loss / DOTS / CAI / SELF-REFINE / Reflexion; reference-in-context → Algorithm Distillation + Bayesian-ICL but **no weight-updating method**; concept-vs-pattern → RCE MDL / CBM intervention / CoT-Pass@K / step PRM; stopping → L2T info-gain / cross-category transfer / MDL-delta).

Identified three new gaps the query surfaced (not previously captured on the synthesis skeleton page): (1) reference-material-in-context during weight updates — no corpus method fits; (2) small-curriculum band N≈10–100 between single-shot and training-scale; (3) LLM-side math concept probing (RCE/CBM are vision-first, RCE's LLM numbers projected). Recorded these as new §Gaps entries on `single-sample-concept-skeleton.md` and added four matching `/research` capture priorities (retrieval-augmented / long-context FT; curriculum & textbook synthesis; reference-grounded RL; LLM math concept probing).

---

## [2026-04-21] research + ingest | teacher-student RL theme (7 papers)

User asked for the paper they'd read where a teacher model is optimised to produce reasoning traces such that another model predicts the correct answer using the trace. Identified Sakana RLT (Cetin, Zhao, Tang 2025, arXiv:2506.08388) as the exact match. Presented shortlist of 7 papers spanning the vein: Fan et al. "Learning to Teach" (ICLR 2018) as the canonical pre-LLM ancestor; Saha, Hase, Bansal "Can Language Models Teach Weaker Agents" (NeurIPS 2023) as the inference-time LLM predecessor; Ho et al. "Large Language Models Are Reasoning Teachers" (ACL 2023) as the classical distillation baseline; TRICE (Phan, Hoffman et al., NeurIPS 2023) as the probabilistic latent-variable reframing; SOAR (Sundaram et al., MIT/Meta FAIR 2026) as the bilevel meta-RL variant; PM4GRPO (Lee et al., Jan 2026) as the student-side process-mining reward. User approved all 7.

Captures: ran `tools.capture_pdf` on all 7 arXiv / ACL URLs into `raw/research/teacher-student-reasoning-rl/`. CPU-only (`TORCH_DEVICE=cpu`) to avoid the CUDA OOM pattern observed in prior runs. All 7 completed successfully in parallel (marker engine); audit clean — 0 broken image refs, 0 missing paired PDFs, 0 thin captures, 0 collisions.

Ingest: created new theme directory `wiki/research/teacher-student-rl/` with 7 per-paper pages plus a theme overview. The overview synthesises four cross-cutting axes: (a) action space (data/curriculum vs rationale/explanation), (b) student feedback signal (validation accuracy / per-token log-prob / improvement delta / trace alignment / downstream accuracy), (c) whether the teacher is trained or frozen, (d) whether the teacher's prompt sees the ground-truth answer. Also noted that none of these methods directly tests concept-installed-vs-pattern-matched and that no paper composes SOAR-style curriculum generation with RLT-style per-problem explanation.

Updated `wiki/index.md` with a new theme row + full section listing the 7 pages.

---

## [2026-04-22] synth | proposed-method implementation roadmap

User asked for a summary article outlining components, flow, and pre-implementation reading list for the method they are designing. Wrote `wiki/research/synthesis/proposed-method.md` — sibling to `single-sample-concept-skeleton.md` but implementation-oriented rather than primitive-focused.

Components documented: **R** (Sakana RLT $r^{SS} - \lambda r^{KL}$ as the gradient-of-record — replaces the skeleton's L2T info-gain P3 because the textbook supplies ground-truth solutions), **P1** (RCE failure trigger), **P2** (Balashov sparse mask), **P4** (CAI principle decomposition, optional), **C** (reference-text-in-context — the novel piece with no corpus method fitting cleanly), **V** (RCE MDL test on held-out siblings), **F** (EWC Fisher anchor), **S** (L2T info-gain as stopping diagnostic), **G** (entropy + group size diversity injection).

Flow: one-time setup (EWC Fisher, Balashov mask, freeze student + base), per-exercise loop (trigger → G rollouts → RLT reward → GRPO advantage → masked + KL-leashed + EWC-anchored step → MDL sibling validation → stopping check).

Reading list: Tier 1 (7 must-read — Sakana RLT, GRPO, 1-shot RLVR, RCE, Balashov, EWC-Gemma2, skeleton), Tier 2 (5 before extending — SOAR, L2T, CFT-one-problem, CAI, TRICE), Tier 3 (3 theory — Bayesian-ICL, ICL-as-GD, RLVR-incentivizes-reasoning). Known gaps explicitly enumerated: cheap mask-discovery, small-G variance, sibling-set construction, reference-in-context-during-RL unmeasured, student-choice instability, LLM-math concept-probe metric, exercise ordering.

Updated `revisions.md` and `index.md`.

---

## [2026-04-23] query | RLTTTS summary accuracy-check

User submitted a plain-English summary of Sakana RLT asking for gap-filling. Verified against existing `wiki/research/teacher-student-rl/sakana-rlt.md`; summary was mostly correct but missed three non-trivial details: (1) the student does NOT answer the question during training — it is scored on log-prob of the given solution; (2) the reward has a KL regulariser preventing the teacher from leaking the solution; (3) the student is frozen during teacher training. No wiki update warranted — all content already present.

---

## [2026-04-23] research + ingest | RLT follow-ups and adoption 2025-Q4 → 2026-Q2

Captured 6 sources in `raw/research/rlt-followups/`: Kwiatkowski likelihood rewards (arXiv:2602.03979, Meta FAIR + UvA), ExGRPO (arXiv:2603.19266, ASU/UVA/UNC), *Rethinking On-Policy Distillation* (arXiv:2604.13016, Tsinghua et al., April 2026), OPSD (arXiv:2601.18734, UCLA/HKU/Meta), Thinking Machines Lab *On-Policy Distillation* blog (Oct 2025), Amy Sheng *OPD Research Survey 2026* (Feb 2026). Audit: 5 broken figure refs in 2 PDFs (pymupdf extraction misses) — text content intact. No retry since pages are text-synthesis only.

Created one new wiki page: `wiki/research/teacher-student-rl/rlt-followups-2026.md` — landscape synthesis with per-source traceable summaries, commercial-adoption signals (Qwen3/MiMo/GLM-5/Thinking Machines via OPD, not RLT), and cross-source themes. Updated `sakana-rlt.md` with a `## Follow-ups and adoption` section and added the new page to Related. Updated theme overview with a landscape-note bullet.

**Key finding: none of the captured 2025-Q4–2026-Q2 sources directly cites Sakana RLT (2506.08388).** Grep confirmed zero hits for "Sakana"/"Cetin"/"2506.08388"/"RLT" across the captured files. The dense-teacher-signal paradigm is advancing via OPD and self-distillation-with-privileged-info (OPSD, SDFT, SDPO, G-OPD) rather than via RLT's reference-in-prompt framing. RLT remains a paradigmatic peer rather than a cited ancestor.

---

## [2026-04-23] query | 1-shot RLVR variance clarification

User asked what "variance" means in the 1-shot RLVR paper. Answered from existing wiki pages: it's the *historical variance of per-epoch training accuracy* used as a selection heuristic, and its effectiveness traces to [[research/single-sample-rl-finetuning/data-efficiency-rft]] Theorem 1 on within-group reward variance $p(1-p)$. Added a one-line bridge on `1-shot-rlvr.md` connecting the two concepts and noting the full-pool 500-step calibration caveat.

---

## [2026-04-23] research + ingest | RL optimisers complete picture (PPO/DPO/GRPO family)

User asked for complete coverage of GRPO, DPO, PPO, and complementary methods. Wiki already covered GRPO via `deepseekmath-grpo.md`. Captured 8 additional canonical papers to `raw/research/rl-optimizers/`: PPO (Schulman 2017, 1707.06347), InstructGPT (Ouyang 2022, 2203.02155), DPO (Rafailov 2023, 2305.18290), RLOO/Back-to-Basics (Ahmadian 2024, 2402.14740), KTO (Ethayarajh 2024, 2402.01306), DAPO (ByteDance 2025, 2503.14476), Dr. GRPO/R1-Zero-critique (Liu 2025, 2503.20783), GSPO (Alibaba Qwen 2025, 2507.18071).

Audit flagged 20 broken figure references across 5 PDFs — pymupdf figure-extraction misses. Text content intact in all 8 captures. Acceptable for text synthesis.

**Path-nesting bug encountered and fixed.** An earlier failed `cd raw/research/rlt-followups` left my shell CWD inside that subdirectory; subsequent `mkdir -p raw/research/rl-optimizers` and `capture_pdf` commands therefore created files under `raw/research/rlt-followups/raw/research/rl-optimizers/`. Fixed by `mv` to the correct path after capture. Four of the sub-agent-generated wiki pages initially contained the nested raw-path in their `## Source` sections; fixed by `sed` replace. This is a general working-directory-drift hazard worth flagging.

Dispatched 8 parallel sub-agents (sonnet), one per paper, to produce per-paper wiki pages following the `sakana-rlt.md` template. All 8 completed successfully. Wrote the theme overview (`_overview.md`) from captured content — family tree diagram, method-comparison tables keyed on (importance-sampling × baseline × KL placement × distinctive move) and sample-efficiency, cross-cutting synthesis (critic-free convergence, IS unsettled axis, KL-placement split, length-bias convergent finding from DAPO/Dr. GRPO/GSPO, preference-vs-RLVR subtree).

**Surface-level open contradiction:** [[research/rl-optimizers/dpo]] reports PPO failing to beat Pythia-2.8B base on HH while DPO wins; [[research/rl-optimizers/rloo]] reports RLOO beating both PPO and DPO across TL;DR and HH. The two papers disagree about DPO's performance. Resolving this requires close reading of experimental protocols (base model, RM, KL budget); not attempted in this pass.

Master-notes entry planned: working-directory drift from failed `cd` into capture tooling is a recurring foot-gun — capture scripts should probably resolve `--out` relative to a fixed repo-root rather than CWD, or at least print the absolute resolved output path on success. Will log to `master_notes.md` with scope: kit.

---

## [2026-04-23] synth | concept-curriculum-method (third method proposal)

User sketched a new method idea in conversation: a hierarchical concept-curriculum approach where a strong teacher model decomposes a goal topic into a concept DAG, materialises (Q, E, A, textbook) packets per concept, and a small student is trained bottom-up with a test-fail-train loop per node. Captured and elaborated as `wiki/research/synthesis/concept-curriculum-method.md`.

Structured the page as: roles table (teacher/student axes), detailed step (a)–(f) breakdown, per-step strengths/weaknesses/unknowns/challenges, overall assessment, and a comparison table against [[research/synthesis/single-sample-concept-skeleton]] and [[research/synthesis/proposed-method]]. Final section lists five open questions the project must answer to turn the sketch into an implementation plan — most critical: is this a competing method to [[research/synthesis/proposed-method]] or do they compose (curriculum outer loop, single-sample RLT inner loop)?

Key editorial observation flagged to the user in the page: **this proposal is the most teacher-heavy and the least single-sample of the three method pages**. The project's stated goal is "single-sample, concept-based learning" ([[wiki/index]]). This curriculum proposal is arguably concept-based but not single-sample. A scope decision is surfaced in the page's open-questions section.

Catastrophic forgetting explicitly flagged by the user; traced in the page to candidate counters from the corpus ([[research/catastrophic-forgetting/ewc-gemma2-cpt]] Fisher-weighted EWC anchor, [[research/rlvr-mechanics/rl-sparse-subnetwork]] Balashov sparse mask), with the caveat that both are applied *once* in their source settings; repeat application across a curriculum is untested.

Updated `index.md`, `revisions.md`.

---

## [2026-04-23] weekly-brief | first run against seeded reference-sources

Manual invocation of `/weekly-brief` after setup interview. Runtime values resolved: `REPO=wiki-single-sample-learning`, `BRANCH=single-shot-training-wiki`, `RUN_DATE=2026-04-23`. Pre-existing dirty tree: none.

**Trend scan** (alphaXiv trending, HF papers, r/ML, targeted arXiv). Podcasts skipped per setup. Initial candidate pool ~10 papers; narrowed to 4 captures + 5 surplus not auto-promoted (per interview's no-auto-seed watchlist rule).

**Captures (4):** MCPO (arXiv:2604.16972, April 18), KnowRL (arXiv:2604.12627, April 2026), CBRL (arXiv:2603.18953, March 19), MASPO (arXiv:2602.17550, Feb 2026). Audit: 11 broken figure refs from pymupdf; text intact.

**Ingest via subagent-per-source:** 4 parallel `general-purpose` agents wrote `.ingest/*.summary.md`. Aggregated via `tools.ingest_plan.aggregate`; `run.json` persisted. Autonomous page plan: MCPO → `rl-optimizers/mcpo`, MASPO → `rl-optimizers/maspo`, KnowRL → `teacher-student-rl/knowrl`, CBRL → `single-sample-rl-finetuning/cbrl`. 4 more parallel agents wrote full wiki pages from the summaries + raw sources.

**Three conflicts surfaced** (strong, from the summaries' `## Conflict flags`):
1. MCPO vs Dr. GRPO — std-removal alone doesn't kill the $p(1-p)$ weight residual.
2. MCPO vs DAPO — Dynamic Sampling discards mastered prompts, which MCPO shows causes ~5% regression.
3. KnowRL vs Sakana RLT — minimal-sufficient hints + no KL vs maximal context + plausibility regularisation.

Conflict files written to `wiki/conflicts/`; `conflicts/index.md` updated.

**Brief composed** at `/tmp/weekly-brief-2026-04-23.md` and `wiki/weekly-briefs/2026-04-23.md`. Per local convention, empty sections are omitted — no "Other watchlist references" section (watchlist was empty at start of run). Every trend bullet includes explicit thesis-relevance clause.

**Delivery:** HTML rendered via `tools/render_brief_html.py` (needed to `pip install markdown` — the package was declared in pyproject but not actually installed in the venv; small kit-level gap). SMTP send succeeded; Message-ID `<aef351ce-077e-4413-ba50-ebb5743593a4@gmail.com>` delivered to `david.hugh.mcnamee@outlook.com`. Telegram ping delivered (message_id 85).

**Not committed** per skill policy — 12 uncommitted files await user commit on next login.

Kit-level gap worth flagging: per-wiki poetry environment may not have `markdown` installed even when `pyproject.toml` declares it; fresh clones likely need `poetry install` before first weekly-brief run. Worth adding to skill preflight or the first-run guard.

---

## 2026-04-28 — Recursive Concept Learning (RCL) synthesis page + concept-understanding-eval research run

**Synthesis.** New page `wiki/research/synthesis/recursive-concept-learning.md` — fourth method proposal. Captures and refines the failure-driven interactive DAG expansion variant from concept-curriculum-method into a standalone method:

- Algorithm with `Identity(c)` cycle protection, `MAX_DEPTH` termination, children-pass-parent-fail direct-train fallback, snapshot/rollback on inner-loop failure.
- Three teacher roles separated: Decomposer M, Evaluator V, Trainer B. A1 deliverable = verifier independence.
- 13 components (E1–3 evaluation, D1–2 decomposition, T1–4 training/forgetting, R1 retest branch, G1–2 budget/compositional retest, A1 verifier independence) with per-component failure modes.
- 15 numbered gaps split across "inherited from variant" and "new to RCL framing".
- 13-row deliverables table; 4-tier 27-entry research roadmap including the captured-but-pending concept-understanding-eval batch (Tier 3) and a Tier 4 list of corpus-external topics (knowledge tracing, prereq graphs, HRL, curriculum theory, compositional benchmarks, concept identity).

§Variant in concept-curriculum-method marked as elevated to RCL with a forward link, content preserved for context.

**Research run (in flight).** Background agent dispatched to capture 9 arXiv sources into `raw/research/concept-understanding-eval/`: GSM-Symbolic, MATH-Perturb, Counterfactual Tasks, Skill-Mix, CheckList, Contrast Sets, Causal Abstraction, Hewitt&Liang Control Tasks, Embers of Autoregression. Audit + fallback handling delegated to the agent. Ingest pending agent completion.

---

## 2026-04-28 — concept-evaluation theme: 9 papers ingested

**Phase transitions completed.** Captures (re-run with direct PDF URLs after first run grabbed abstract pages only) → 9 pymupdf summaries → 9 wiki pages + theme `_overview.md`. Total 10 new pages in `wiki/research/concept-evaluation/`.

**Theme synthesis (5 evaluation modalities):** symbolic perturbation (GSM-Symbolic, MATH-Perturb), counterfactual variation (Counterfactual Tasks), local-boundary contrast (Contrast Sets, CheckList INV/DIR), compositional combination (Skill-Mix), internal-representation probe (Hewitt&Liang selectivity, Causal Abstraction IIA), with Embers of Autoregression as cross-cutting diagnostic prior.

**Wiki integration:**
- `wiki/index.md` — new theme row + 10-row pages-by-theme table
- `wiki/research/synthesis/proposed-method.md` — gaps #3 and #6 updated with concrete corpus answers (gap #3 closed by contrast-sets)
- `wiki/research/synthesis/recursive-concept-learning.md` — Phase-0 workstream-B references corrected to point at `../concept-evaluation/`; Tier-3 reading list re-anchored; "(pending ingest)" markers removed
- Per-paper Related sections include backlinks to RCL **E1** (eval battery axis), proposed-method gaps where applicable, concept-learning theme cross-refs, sibling papers within the theme

**Capture-side note worth flagging.** marker engine fell back to pymupdf because weasyprint is not in the env. Text extraction is solid; image refs are 47 broken (cosmetic). Should log to master_notes.md as Scope: kit — the kit's `tools/capture_pdf.py` should either install weasyprint via poetry, or detect-and-skip marker when the dep is missing rather than silently degrading to abstract-page scrape on the *first* attempt (which is what happened in the initial agent run before redirecting to the direct PDF URL). Marking as todo for next /harvest pass.

---

## 2026-04-29 — curriculum-and-decomposition theme: 9 RCL-gap-filler papers ingested

**Phase transitions completed.** Captures (direct PDF URLs + pymupdf, building on the lesson logged 2026-04-28) → 9 ingest summaries → 9 wiki pages + theme `_overview.md` under `wiki/research/curriculum-and-decomposition/`.

**Theme synthesis (4 sub-fields):**
- Knowledge tracing — DKT (Piech 2015), Auto-KC-generation (2025)
- Prereq-graph learning — LectureBank (Li et al. 2018), PREREQ (Lawrence et al. 2019)
- Hierarchical RL — Sutton-Precup-Singh options framework (AIJ 1999)
- Curriculum learning — Bengio canon (ICML 2009), Soviany IJCV 2022 survey, Portelas ACL DRL 2020 survey, POET (Wang Lehman Clune Stanley 2019)

**RCL gap-closures:**
- **D1** (Decompose) — auto-kc-generation is the strongest signal that LLM teacher can do diagnostic decomposition (LLM KCs beat human-written labels on KT, AUC 0.816 vs 0.797). Failure-trace-conditioned variant of D1 still untested.
- **E3** (Identity) — LectureBank + PREREQ provide concrete prereq-pair operationalisation; auto-kc-generation gives the LLM-based recipe.
- **D2** (learnability filter) — ACL DRL survey catalogues LP, ALP-GMM, teacher-student bandits as canonical filters; POET gives minimal-criterion + novelty filtering.
- **Gap #1** (curriculum-level credit assignment) — Sutton-Precup-Singh intra-option learning is the closest theoretical tool; POET transfer-attempt is the empirical analogue. Still open at LLM curricula scale.

**Wiki integration:**
- `wiki/index.md` — new theme row + 10-row pages-by-theme table
- `wiki/research/synthesis/recursive-concept-learning.md` — Components table updated with concrete corpus answers; Gap #1 updated with options-framework + POET; Tier 4 reading list rebuilt to reference the new theme; Tier 5 reduced to 2 remaining open topics
- Per-paper Related sections cross-link within the theme + to RCL components, concept-evaluation, teacher-student-rl, RCE, etc.

**Net effect on RCL design:** four "no corpus method" gaps now have concrete prior art. The remaining deepest gap is *failure-trace-conditioned* LLM decomposition — auto-kc-generation generates KCs from problem text, not from observed errors. This is the next thing to research or just empirically validate during Phase 0/1.

---

## 2026-04-30 — query: next-tier inner-loop reading list

**Question:** "I have read the first tier papers. Now looking for the next set of papers I should read to further my research. Mostly thinking about the inner loop training. Best way to set up the data set, reward signal etc."

**Answer shape:** Re-cut of the existing Tier-2/3 reading lists in `proposed-method.md` and `recursive-concept-learning.md` by *inner-loop concern* (reward signal vs dataset setup vs theoretical anchors) rather than by component (R/P1/P2/...). Same papers, different key.

**Reward-signal cluster (10 papers):** L2T info-gain, KnowRL atomic knowledge-points, PAV process advantage, Math-Shepherd auto-step labels, TACReward (PM4GRPO), TRICE marginal-LL, Critic-CoT, PAG (multi-turn-policy-verifier), Dr. GRPO, MCPO.

**Dataset-setup cluster (11 papers):** critique-FT-one-problem, Ho fine-tune-CoT, ReFT, data-efficiency-RFT (DOTS), CBRL, SOAR, Contrast Sets, GSM-Symbolic, MATH-Perturb, Counterfactual Tasks, Skill-Mix.

**Theoretical anchors:** ICL-Bayesian (per-token-info theorem → C), ICL-as-GD (rank-1 update), RLVR-incentivizes-reasoning (CoT-Pass@K diagnostic).

**Wiki update:** Added "Inner-loop reading order — alternative cut by reward vs dataset" section to `proposed-method.md`. Minimum-useful change (preferred over a new page since the underlying corpus is unchanged). No `index.md` update needed (no new pages, no summary changes).

**Open gaps the answer surfaced (already noted in proposed-method.md):**
- RLT $r^{SS}$ behaviour under long-context reference document (gap #4 — unmeasured).
- Failure-trace-conditioned LLM decomposition at curriculum scale (Tier-5 item 32 of RCL — open).

---

## 2026-04-30 — math-formatting sweep

**Trigger.** User reading wiki in Obsidian noticed that math-shaped content (e.g. `F(x) = H/(M+ε)`, `M_θ`, `θ ← θ - η·g`, `r^{SS}`) was wrapped in backticks and rendering as monospace code spans rather than typeset math. Asked for a full sweep.

**Approach.** Saved the rule as feedback memory (`feedback_math_formatting.md`); flagged the underlying issue as a kit-level concern in `master_notes.md` (ingest sub-agent prompt + a `/lint` check for backtick-wrapped TeX-suspicious spans); partitioned the 60 candidate files into 6 batches and dispatched parallel `general-purpose` sub-agents with a tight conversion spec (CONVERT rules, LEAVE rules, ASCII→LaTeX table, fenced-block exclusion, judgment guidance for multi-letter superscripts via `\text{...}`, display-equation promotion to `$$...$$`).

**Coverage.** Roughly 30 pages modified across:
- Synthesis: `single-sample-concept-skeleton.md` (~12), `proposed-method.md` (already in `$...$`), `concept-curriculum-method.md` (clean), `recursive-concept-learning.md` (clean — just `Evaluate → Train → Re-evaluate` flow notation kept as code).
- RLVR mechanics: `deepseekmath-grpo.md` (~25; GRPO objective promoted to `$$...$$`), `learning-to-think.md` (~10; process-reward formula promoted to `$$...$$`), `_overview.md`, `rl-sparse-subnetwork.md` (~12).
- Concept learning: `concept-bottleneck-models.md` (~20), `_overview.md` (~12), `recursive-concept-evolution.md` (~30).
- ICL theory: all four pages (~5–7 each).
- Process-reward, self-improvement, curriculum-and-decomposition, meta-learning-few-shot, critique-self-correction: 0–10 conversions per page.
- Concept-evaluation, conflicts/, weekly-briefs/, log.md, revisions.md: spot fixes; most already in `$...$`.

**Judgment calls (consistent across batches).**
- File paths, shell commands, Python identifiers, HTML/XML literals (`<think>...</think>`, `<question, solution>`), markdown header literals (`## Hint`), pseudocode function-call references (`Evaluate(S, c)`, `LearnConcept(p)`, `MAX_DEPTH`) — left as backtick code.
- Multi-letter superscripts (`r^{SS}`, `r_k^prg`) → `\text{...}` in superscript.
- Real-vector spaces `R^d` → `\mathbb{R}^d` only when context made it unambiguous.
- Display-line equations promoted from inline backticks to `$$...$$` blocks.
- Bare-prose unicode math (no backticks) left untouched per scope discipline — out of scope for this sweep.

**Verification.** Re-greppedfor likely math-in-backticks; remaining hits are all legitimate code (file paths, pseudocode names, HTML-tag literals, markdown-syntax literals).

**Followups for `/harvest`.** Master-notes entry promotes:
1. Rule into `tools/<wiki-kit>/templates/research-page.md` (or the ingest orchestrator prompt).
2. New `/lint` check: backtick spans containing `^`, `_`, Greek letters, math arrows, etc. flagged as likely-math.

**Wiki updates:** `revisions.md` row appended.

---

## 2026-04-30 — self-play theme pages (SPIN + SPPO)

Created `wiki/research/self-play/spin.md` and `wiki/research/self-play/sppo.md` from `.ingest/04-spin.md` and `.ingest/05-sppo.md`. Both pages use the canonical schema (frontmatter / citation+TL;DR / Method / Claims / Why not load-bearing / Source / Related). Relevance section renamed to "Why this is *not* load-bearing for single-sample concept learning" per upstream review-packet ruling. Index updated with theme row + per-page section. No `_overview.md` created (two pages, limited relevance; can be added if the theme grows).

## 2026-04-30 — self-play theme pages (SPELL + AlphaZero + Debate)

Created three medium-depth pages in `wiki/research/self-play/`: `spell.md`, `alphazero.md`, `debate.md`. Sources: `.ingest/11-spell.md` + `11-11-spell.md`, `.ingest/01-alphazero.md` + `01-01-alphazero.md`, `.ingest/03-debate.md` + `02-03-debate.md`. Each follows the canonical schema with math in `$...$`/`$$...$$`. Honest relevance-to-wiki assessments: SPELL is load-bearing via its role decomposition and Gaussian difficulty reward; AlphaZero is a structural template only (closed-domain, extreme sample cost); Debate is a contrast case (eval-time honesty, not train-time skill installation). Index and revisions updated.

---

## 2026-05-01 — self-play research run (consolidation)

**Trigger.** /research query: *"introducing some self-play to induce better learning... for something more conceptual the idea of self-play or maybe more accurately playing with the concept is a little less determined."*

**Captures (11 sources, all arxiv PDFs via tools.capture_pdf pymupdf).** AlphaZero (1712.01815), Asymmetric Self-Play / Sukhbaatar (1703.05407), Debate / Irving-Christiano-Amodei (1805.00899), SPIN (2401.01335), SPPO (2405.00675), SPAG (2404.10642), SQLM (2508.03682), SPICE (2510.24684), SPIRAL (2506.24119), Understanding Self-play (2510.27072), SPELL (2509.23863). All under `raw/research/self-play-concept-learning/`. Audit clean on structural checks; broken-figure-refs pattern familiar from prior pymupdf runs (text intact).

**Ingest.** 11 parallel sub-agents → structured summaries in `.ingest/`. Then 4 parallel page-write sub-agents producing 11 wiki pages tiered by relevance to the wiki's small-LLM single-sample-concept-learning frame:
- *Tier-1 (deep):* SPAG, SQLM, SPICE, Understanding-Self-play, Asymmetric Self-Play, SPIRAL.
- *Tier-2 (medium):* SPELL, AlphaZero, Debate.
- *Tier-3 (brief, "not load-bearing"):* SPIN, SPPO.

**Theme synthesis.** New _overview.md covering three subtrees, six proposer-reward shapes, role-decomposition axis, information-asymmetry axis, online-vs-offline signal axis, and the open questions the corpus does not answer (single-sample regime, reference-grounded RL with weight updates, concept identity, forgetting protection across concept episodes).

**Cross-theme synthesis.** New `wiki/research/synthesis/proposer-reward-shapes.md` — dedicated comparison table for Sukhbaatar / SOAR / SQLM / SPICE / SPELL / SPAG reward formulas, what each commits to, and where they plug into the proposed-method's components.

**Conflict.** `wiki/conflicts/invisible-leash-vs-spiral-transfer.md` (status: open). Position A is Understanding-Self-play's bound (solver only re-weights base-model probability mass); Position B is SPIRAL's +10.5% reasoning transfer from games. Compatible if "within base-model capacity" includes "non-trivially extractable", but the framings have different practical implications and the tension is best surfaced explicitly.

**Cross-theme back-edits.**
- `multi-turn-policy-verifier.md` (PAG) → forward-link to SPELL (three-role generalisation) and the new self-play overview.
- `soar-edge-of-learnability.md` (SOAR) → forward-link to SQLM (cheaper LLM analogue), Asymmetric Self-Play (pre-LLM precursor), and the proposer-reward-shapes synthesis.
- `proposed-method.md` gap §4 updated — [[../self-play/spice]] gives the structural-asymmetry alternative to RLT's $r^{KL}$ soft leakage penalty; structural-vs-soft head-to-head still open.
- `recursive-concept-learning.md` gap #1 (curriculum-level credit assignment) updated — [[../self-play/spiral]]'s RAE and [[../self-play/sqlm]]'s Goldilocks gate are new corpus anchors; both flat-curriculum, lift-to-DAG remains open.

**Headline finding for the user's "play with concept" question.** [[../self-play/understanding-self-play]] formalises the Invisible Leash: in LLM self-play, the solver only re-weights base-model probability mass; the proposer is the critical component. This means "play with a concept" reduces structurally to "what prompts the proposer to generate questions that activate the concept in the solver's existing capacity" — directly justifying [[../curriculum-and-decomposition/auto-kc-generation]] and elevating proposer-quality as the central engineering decision. [[../self-play/spice]] gives the cleanest structural template (information asymmetry); [[../self-play/sqlm]] gives the cheapest LLM-analogue (Goldilocks gate); [[../self-play/spag]] gives the strongest empirical concept-game-induces-reasoning result.

**Outstanding.** Master_notes harvest checkpoint pending — see entry below.

---

## 2026-05-01 — self-play single-sample + quality-extraction research run

**Trigger.** /research query: *"do another /research round trying to find anything in the single sample regime and quality optimization regime"*. The user had previously made three rulings (structural information asymmetry over soft penalty; quality-optimization framing for the Invisible Leash debate; self-play as a multiplier on single-sample optimization rather than a substitute for data) — saved to memory.

**Captures (8 sources).** Invisible Leash (arXiv:2507.14843), Yue RLVR-boundary (arXiv:2504.13837 — the canonical >120-cite empirical paper), AZR (arXiv:2505.03335, NeurIPS 2025), R-Zero (arXiv:2508.05004), Language Self-Play (arXiv:2509.07414), Two-Stage Dynamic View (arXiv:2510.04028), rStar (arXiv:2408.06195 — test-time multiplier predecessor of rStar-Math), Info-Gain self-play (arXiv:2603.02218). All under `raw/research/self-play-quality-extraction/`. Audit clean structurally.

**Ingest.** 8 parallel sub-agents → structured summaries in `.ingest/`. Then 3 parallel page-write sub-agents (3+3+2 split). Page-writers explicitly instructed NOT to update tracking files (per the master_notes lesson from the prior run); coordination went smoothly this time.

**Headline findings.**

1. **Invisible Leash is now formally proven AND empirically grounded.** Theorem C.1 ($\text{supp}(\pi_\theta) \subseteq \text{supp}(q)$) + Yue's pass@k inversion + 2:1–3.6:1 shrinkage:expansion ratio. SFT/DAPO contrast (positive vs negative NSCR on identical data) isolates the effect to the RLVR objective itself.

2. **Two-Stage Dynamic View resolves (refines) the Invisible-Leash conflict.** Position A is **Stage-1-scoped**, not universal. Stage 1 (exploitation): $\mathbb{E}[\Delta z_v] \propto \pi(v)$, gradient only flows to already-sampled tokens; standard GRPO traps here. Stage 2 (exploration): high-reward tokens saturate, suboptimal tokens get sampled. GRPO-N reaches Pass@256=100% with held-out entropy *exceeding* base. Training duration + entropy preservation become load-bearing hyperparameters.

3. **AZR's three reasoning modes** (deduction/abduction/induction over $(p,i,o)$ triplets) is genuinely new for the wiki — concept-mode taxonomy, not concept-prereq decomposition. +15pp OOD math from code-only training. Removing induction hurts most. [[info-gain-self-play]] quantifies why: induction epiplexity is 3–4× higher.

4. **rStar is the cleanest match for Ruling 3** ("self-play as multiplier on single-sample optimization"). 32 MCTS rollouts × 5 actions over a single $(Q,A)$ seed, frozen weights, peer-discriminator agreement-check. LLaMA2-7B GSM8K 12.51% → 63.91% **without fine-tuning**. The drop-in template for component G of the proposed method.

5. **Stabiliser presence > architectural separation.** R-Zero claims unified-model self-play collapses (Appendix D); AZR/LSP/SQLM/SPICE all run unified-model successfully. Each working method has a distinct stabiliser (mode diversity / quality reward / hard Goldilocks floor / structural asymmetry). New conflict file [[../../conflicts/unified-vs-two-model-self-play]]; resolution-candidate is stabiliser-presence-as-load-bearing-axis.

6. **Engineering test for self-play (epiplexity).** $S_{C,T}(X)$ — minimum description cost for a bounded observer. Self-play evolves only when this rises monotonically across iterations. Algorithm 1 prequential MDL audit becomes the pre-flight check before any inner-loop self-play training.

**Synthesis updates.**

- [[proposer-reward-shapes]] extended 6→9 entries (AZR asymmetric Goldilocks, R-Zero symmetric+diversity, LSP general-sum quality).
- [[proposed-method]] gap §4 closed — structural asymmetry locked per user ruling; RLT $r^{KL}$ dropped from default loss; training duration + entropy preservation now hyperparameters of record. Component G updated with epiplexity pre-flight.
- [[recursive-concept-learning]] D1 flagged with AZR three-mode decomposition as candidate for non-prereq concept partition.
- [[invisible-leash-vs-spiral-transfer]] refined (status: open, refined); SPIRAL's gains consistent with Stage-2 dynamics.

**Theme structure.** [[../research/self-play/_overview]] now organised around **four subtrees** (foundation / preference-alignment / reasoning-and-concept / RLVR-bound + zero-data), nine reward shapes, four-stabiliser axis, structural-asymmetry decision locked. Total self-play pages: 19.

**Tracking updates.** revisions.md row appended; conflicts/index.md updated; index.md theme summary refreshed + 8 new pages-by-theme rows added.

**Outstanding.** No new master_notes harvest entry warranted — page-writing sub-agents respected the "don't touch tracking" rule this time. The kit-level fix (already logged 2026-05-01) is the only outstanding harvest item.

## 2026-05-03 — weekly-brief autonomous sweep

**Window.** 7-day trend scan (2026-04-26 → 2026-05-03). Two parallel trend-scan subagents (aggregators + curators/labs) returned ~22 candidates; selection rules per `wiki/reference-sources.md` (technical novelty over volume; conflict-resolving; wiki-fit; reproducibility; multi-signal). Skipped Wang et al. arXiv:2504.20571 (already wiki'd as [[../research/single-sample-rl-finetuning/1-shot-rlvr]]). Earlier-April papers (RLSD, AsymGRPO, ThinkTwice, RAGEN-2) routed to watchlist.

**Captures (5 sources).** TEMPO (arXiv:2604.19295), SGS (arXiv:2604.20209), Co-Evolving Policy Distillation (arXiv:2604.27083), Tsallis Loss Continuum (arXiv:2604.25907), Latent-GRPO (arXiv:2604.27998). All under `raw/research/weekly-2026-05-03/`. Engine: pymupdf (avoiding marker abstract-degradation per master_notes 2026-04-28). Audit: 20 broken figure refs (figure-only PNG extraction misses) — text bodies 47–102 KB, well above abstract-only threshold. Ingest summaries validated via `tools.ingest_plan.parse_summary` (5/5 ok).

**Headline findings.**

1. **TEMPO reframes TTT-RL as EM.** Prior methods (TTRL, EMPO) are M-step-only degenerate variants; reintroducing the labelled-set E-step tightens the ELBO and unlocks scaling beyond ~100 steps. OLMO3-7B AIME24 33→51%; Qwen3-14B 42→66%. Pass@k preserved; baselines collapse. Cost: 2× compute (actor + critic) and a maintained $D_L$.

2. **SGS achieves clean plateau-escape on Lean4 with proposer fix only.** 7B beats 671B pass@4 after 200 rounds. Frozen-LLM Guide (relevance + elegance scoring) prevents Conjecturer reward-hacking collapse. Tenth proposer-reward shape (extends [[../research/synthesis/proposer-reward-shapes]] beyond the existing nine). Notably uses REINFORCE$^{1/2}$ — grouped objectives (CISPO) cause Solver entropy collapse and starve the Conjecturer; entropy preservation as Stage-2 prerequisite per [[../research/self-play/two-stage-dynamic]].

3. **CoPD is the cleanest empirical challenge to fixed-teacher MOPD orthodoxy yet.** Pilot study: top-$k$ overlap explains 79% of post-OPD gain variance ($r=0.89$). Static OPD operates at low overlap → low absorption efficiency. Alternating GRPO + mutual on-policy KL keeps overlap above 0.90 and surpasses every single-expert ceiling on Qwen3-VL-4B. Cross-link added against [[../research/teacher-student-rl/rlt-followups-2026]].

4. **Tsallis $\mathcal{J}_Q$ gives single-sample / sparse-success a mechanistic foundation.** Loss family interpolates RLVR ↔ log-marginal-likelihood via gradient amplification $P_\theta^{-q}$. Cold-start escape rates differ exponentially: $\Omega(1/p_0)$ at $q=0$ vs $\Theta(\log(1/p_0))$ at $q=1$. GARL ($q=0.75$) escapes cold-start where GRPO and all $q\leq 0.5$ yield 0%. **TRICE EM E-step ([[../research/teacher-student-rl/trice-cot-latent-variable]]) is recovered as PAFT at $q=1$**; STaR is its hard-acceptance limit; VeriFree / RB-REINFORCE is GARL at $q=0$. Most directly load-bearing fix to date for the regime [[../research/single-sample-rl-finetuning/_overview]] inhabits.

5. **Latent-GRPO documents a new RLVR mechanics failure mode** (Latent Mixture Non-Closure) and produces 3.31× shorter chains at +4.27 Pass@1 on AIME / Math500 vs. explicit GRPO. Open question: does latent-space training expand pass@k beyond base-model upper bound? Paper does not test — unresolved against Invisible Leash. Cross-link against [[../research/self-play/yue-rlvr-boundary]].

**Wiki updates.**

- 5 new pages (paths above). Each carries `[[../weekly-briefs/2026-05-03]]` provenance back-link per local conventions.
- `wiki/index.md` — added 5 rows (TTT theme, self-play theme, teacher-student-rl theme, rl-optimizers theme); updated theme-summary lines for self-play (10 proposer-reward shapes, was 9), test-time-training (3 pages, was 2), teacher-student-rl (now includes co-evolution).
- `wiki/watchlist.md` — first-time seeding by agent: 10 surplus candidates added under sections `Self-play`, `Post-GRPO RL optimizers`, `Process reward models`, `Teacher-student RL`, `Test-time training`. Cap respected (≤10/run).
- `wiki/conflicts/index.md` — no new conflicts opened. Existing `invisible-leash-vs-spiral-transfer` and `unified-vs-two-model-self-play` flagged as touched-but-not-resolved by SGS evidence (Stage-1-compatible).

**Tracking discipline.** Page-writing done by orchestrator (not subagents) per master_notes 2026-05-01 lesson — single-source-of-truth tracking updates this run.

**Outstanding.**
- Latent-GRPO base-bound test left as flagged tension; not promoted to a conflict file (no contradictory wiki claim yet).
- Tsallis vs. MASPO Signal-Reliability axis check left for next /lint or harvest.
- No new master_notes entry warranted this run.

**Delivery.** Brief at `wiki/weekly-briefs/2026-05-03.md` and `/tmp/weekly-brief-2026-05-03.{md,html}`. Email + Telegram per local conventions. Diff uncommitted on `single-shot-training-wiki` (per local convention; no dedicated weekly branch).

## 2026-05-10 — weekly-brief autonomous sweep

**Window.** 7-day trend scan (2026-05-04 → 2026-05-10). Two parallel trend-scan subagents (aggregators + curators/labs) returned ~17 candidates with strong overlap on a single coherent pattern: **the OPD/RLVR-as-selection cluster consolidating into a thesis** — RL is selection-not-learning at the token level (Rethinking-RL), OPSD is compression-not-correction post-RLVR, KL-RLVR has a closed analytical form (BOLT) and a structural collapse mechanism (Binary-Rewards), and multi-teacher debate breaks the OPD ceiling (MAD-OPD). Selection per `wiki/reference-sources.md` (technical novelty > conflict-resolving > wiki-fit > reproducibility > multi-signal).

**Captures (5 sources).** Rethinking RL Sparse Selection (arXiv:2605.06241), OPSD Compresses RLVR (arXiv:2605.06188), Binary Rewards Fundamental Challenges (arXiv:2605.02375), BOLT (arXiv:2605.02469), MAD-OPD (arXiv:2605.01347). All under `raw/research/weekly-2026-05-10/`. Engine: pymupdf (per master_notes 2026-04-28 marker-degradation policy). Audit: 1 broken thumbnail ref (page-0 PNG metadata; not body content); text bodies 56–141 KB, well above abstract-only threshold. Ingest summaries validated via `tools.ingest_plan.parse_summary` (5/5 ok).

**Headline findings.**

1. **Rethinking-RL operationalises Invisible Leash at the token level.** Across GRPO/PPO/RLOO and three model families: 1.0–4.1% positions reranked, **0% shifted outside base top-5**, mean promoted rank 2.14–2.39 (Eq. 3, Table 2). Oracle intervention exclusively at reranked positions exactly recovers RL pass@1; random substitution does not (Fig. 2). KL-LoRA distillation (Eq. 4): rank-32 LoRA with 0.27–0.49% params matches RL teacher; rank-8 $W_O$-only at 0.04% params lags by 1 point (Fig. 3, Table 4). **REASONMAXXER** — entropy-gated contrastive on ~50 problems — matches/exceeds full RL at $4–25 vs $200–$103k (Table 3, ~3 orders of magnitude cost reduction).

2. **OPSD compacts what RLVR teaches; it does not correct.** Correct-only OPSD: −29% length, ~0 accuracy change. Incorrect-only OPSD: −7 to −10 pp accuracy across seeds, models, divergence variants, mid-trace reinjection, richer teacher contexts, up to 500 steps. Pipeline: **SFT → RLVR → OPSD**. RLVR expands reachable trajectories; OPSD compacts. OPSD cannot create new reasoning states the student's distribution doesn't already support — separate diagnostic for the same Invisible-Leash boundary.

3. **Dymetman gives the formal collapse mechanism.** Binary-reward filtered model $p^* = a(\cdot|\mathcal{Y}_1)$ is the I-projection of base $a$ onto the valid set. KL-RLVR converges to $p^*$ in *forward* KL as $\beta \to 0$, but $\text{KL}(p^\beta \| p^*) = +\infty$ for every finite $\beta$ (Theorem 3.1d) — reverse KL toward $p^*$ is structurally impossible. Eq. 10 shows that under model misspecification, small $\beta$ amplifies the validity term and drives the optimiser to parametrically-easy near-Dirac policies. Toy bigram: $\lambda=10$ → 97% mass on one sequence vs $p^*$ entropy ≈ 2.0. **Position A in [[../conflicts/invisible-leash-vs-spiral-transfer]] now has a structural account of pass@k inversion**.

4. **BOLT closes the analytical picture for KL-regularised RLVR.** Theorem 3/4: the **unique** reference-sampled weighted-SFT objective matching the Boltzmann target $\pi^*$ is the prompt-normalised density-ratio weight $w^\star = \exp(r/\beta)/Z(x)$. Theorem 6: finite one-shot saturation gap $\beta\log(1/\pi^*(S_N|x))$ — extra SFT epochs cannot remove it. Theorem 7: coverage–ESS frontier $N \gtrsim 1/p_\gamma$. Theorem 11: iterative BOLT with sampler refresh = KL policy mirror descent; after $K$ rounds $\pi_{\theta_K} \propto \pi_{\theta_0}\exp(Kr/\beta)$. Empirically BOLT matches/exceeds GRPO at 75–85% less wall-clock and 18–31% less peak memory (single-run, directional). **Companion to Tsallis $\mathcal{J}_Q$ at the un-regularised end** — together they cover both endpoints of the RL/SFT continuum.

5. **MAD-OPD breaks the single-teacher OPD ceiling.** $K=2$ teachers debating $R=2$ rounds; debate transcript as privileged context; softmax-confidence-weighted token-level supervision (Eq. 8). 4B student trained under 14B+8B debate **exceeds the 14B teacher alone** on LCB-v6 by +4.26% pass@1 / +10.29% BoN@16. Task-adaptive divergence derived from gradient analysis: JSD for agentic (Lemma 1 — bounded gradient under privileged $p$–$q$ gap), reverse KL for code (Lemma 2 — coherent code path mode-concentration). MT-OPD (naive multi-teacher averaging) underperforms single-teacher OPD on code in 4/6 configs — multi-model alone is not the answer; **stabiliser (debate transcript) is the load-bearing axis**. OPAD step-level agentic extension.

**Cross-source pattern.** Findings 1–4 are mutually reinforcing: Rethinking-RL gives the token-level fact (0% shifted), Binary-Rewards gives the structural reason (forward/reverse KL asymmetry to $p^*$ + misspecification-driven collapse), BOLT gives the closed-form static analogue (one-shot gap = $\beta\log(1/\pi^*(S_N|x))$, coverage–ESS frontier $N \gtrsim 1/p_\gamma$), and OPSD-compresses-RLVR confirms the boundary on the post-RL side (cannot create new states). The **RL-as-selection-not-learning** thesis crystallised significantly this week.

**Wiki updates.**

- 5 new pages (paths in revisions row). Each carries `[[../weekly-briefs/2026-05-10]]` provenance back-link per local conventions.
- `wiki/index.md` — added 5 rows; theme summaries refreshed for `rlvr-mechanics` (sparse-selection + binary-rewards), `teacher-student-rl` (OPSD compaction + MAD-OPD debate), `rl-optimizers` (BOLT KL-RLVR analytical closure).
- `wiki/conflicts/invisible-leash-vs-spiral-transfer.md` — sharpened Position A with token-level (Rethinking-RL) and formal (Binary-Rewards) backing.
- `wiki/conflicts/unified-vs-two-model-self-play.md` — extended with MT-OPD failure-mode adjacent data point (multi-teacher without stabiliser < single-teacher; consistent with stabiliser-presence-as-axis editorial reading).
- `wiki/conflicts/index.md` — both conflicts updated with 2026-05-10 status notes.
- `wiki/watchlist.md` — 10 surplus entries added (Uni-OPD, Near-Policy, IOP/IOP-GSPO, Reflect-Retry-Reward, ResRL, TTC-RL, UniSD, Controllable-PRM-data, APMPO, Search-driven-reward). Cap respected.

**Tracking discipline.** Page-writing done by orchestrator (not subagents) per master_notes 2026-05-01. Single-source-of-truth tracking updates this run.

**Pre-existing dirty state at run start.** ~36 modified files (`master_notes.md`, multiple `wiki/research/*` pages, `wiki/conflicts/index.md`, `.claude/commands/weekly-brief.md`) + 1 untracked (`wiki/conflicts/invisible-leash-vs-spiral-transfer.md`). These are prior in-progress work, not from this sweep — flagged in the email under Pre-existing uncommitted changes.

**Outstanding.**
- BOLT ↔ Tsallis $\mathcal{J}_Q$ unification — both unify weighted-SFT family at different ends; a synthesis page tying them to MASPO's induced-target taxonomy is overdue.
- MAD-OPD's task-adaptive-divergence framework may apply to CoPD's alternating GRPO+mutual-KL — left for next /lint or harvest.
- Watchlist now has 4 distinct OPD entries (Rethinking-OPD, TCOD, Uni-OPD, Near-Policy, UniSD, also CoPD on-wiki + OPSD on-wiki + MAD-OPD on-wiki) — promotion threshold (≥2 converging entries) is satisfied for an OPD landscape page next week.
- No new master_notes entry warranted this run.

**Delivery.** Brief at `wiki/weekly-briefs/2026-05-10.md` and `/tmp/weekly-brief-2026-05-10.{md,html}`. Email + Telegram per local conventions. Diff uncommitted on `single-shot-training-wiki` (per local convention; no dedicated weekly branch).

---

## 2026-05-11 — Query: RL-as-selection-not-learning thesis

User asked for elaboration on the "RL-as-selection-not-learning" thesis from the 2026-05-10 weekly brief.

**Sources used.** [[research/rlvr-mechanics/rethinking-rl-sparse-selection]], [[research/rlvr-mechanics/binary-rewards-rl-challenges]], [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]], [[research/teacher-student-rl/opsd-compresses-rlvr]], [[conflicts/invisible-leash-vs-spiral-transfer]], [[research/rlvr-mechanics/_overview]].

**Answer.** Comparison table of the four 2026-05-10 papers (token-level / information-geometric / closed-form static / post-RL), prose on why they form one thesis rather than four observations, closed-form bounds the cluster newly supplies (BOLT Theorem 6/7), conflict status (Position A in [[conflicts/invisible-leash-vs-spiral-transfer]] is now token-level-sharp and structurally grounded; residual gap on SPIRAL opponent-adaptation remains open), and practical implications for [[research/synthesis/proposed-method]] (high-$p_\gamma$ pre-flight check, entropy-gated rank-8 $W_O$ LoRA concept probe, capacity expansion needs non-RLVR mechanisms).

**Wiki update.** Added "RL-as-selection-not-learning" as a cross-cutting section in [[research/rlvr-mechanics/_overview]] with four-bullet decomposition + single-sample implications; added the two new same-theme pages (rethinking-rl-sparse-selection, binary-rewards-rl-challenges) to the page list (previously only mentioned in `index.md` and individually). The overview had not yet absorbed the 2026-05-10 cluster; this closes that gap.

---

## 2026-05-11 — Query: SFT-RL pairing for capacity expansion

User asked whether the RL-as-selection-not-learning thesis implies that pairing RL teacher learning with rounds of SFT specifically designed to embed required information could enable capabilities in a target region.

**Sources.** [[research/self-play/yue-rlvr-boundary]], [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]], [[research/teacher-student-rl/opsd-compresses-rlvr]], [[research/single-sample-rl-finetuning/deepseek-r1]], [[research/rl-optimizers/instructgpt]], [[research/single-sample-rl-finetuning/reft]], [[research/single-sample-rl-finetuning/cbrl]], [[research/teacher-student-rl/knowrl]], [[research/teacher-student-rl/co-evolving-policy-distillation]], [[research/self-improvement/star]], [[research/self-play/spice]], [[research/synthesis/proposed-method]], [[research/synthesis/concept-curriculum-method]].

**Answer.** Yes — the thesis is consistent with the wiki and has multiple instantiated recipes (R1, InstructGPT, ReFT, CBRL, KnowRL, CoPD, STaR). Yue's "distillation uniquely expands capacity" finding + BOLT Theorem 7's coverage wall ($N \gtrsim 1/p_\gamma$) supply the theoretical case: SFT lifts $\pi^*(S|x)$ in the target region; RL then concentrates within the lifted support. OPSD-compresses-RLVR is the boundary — SFT must come before or alongside RL, not as a post-RL corrective on failed rollouts.

**Wiki update.** Added an "Extension: parametric SFT to lift $p_\gamma$ in the target region (2026-05-11)" section to [[research/synthesis/proposed-method]]. Distinguishes a new design axis **C_w** (weight-update reference) from existing **C** (in-context reference); names four corpus-grounded design constraints (pre-RL or interleaved; minimal-sufficient; anneal the scaffold; forgetting protection composes) plus a fifth from BOLT (target the support-lifting requirement quantitatively); flags the open experimental question — no captured paper has done parametric SFT on a textbook *body* before a per-concept RLT loop at single-concept granularity.

---

## 2026-05-12 — Query: BOLT intuition + weighted SFT explanation

User asked for the intuition behind BOLT's main idea and an explanation of "weighted SFT" in BOLT's specific sense.

**Sources.** [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]], [[research/rlvr-mechanics/binary-rewards-rl-challenges]], [[research/rl-optimizers/tsallis-loss-continuum]], [[research/self-play/invisible-leash]], [[research/single-sample-rl-finetuning/1-shot-rlvr]], [[research/self-improvement/star]], [[conflicts/invisible-leash-vs-spiral-transfer]].

**Answer.** KL-RLVR's optimal solution $\pi^*(y|x) \propto \pi_\text{ref}(y|x)\exp(r/\beta)$ is a tilted reference policy. BOLT's central move: hit this target without an RL gradient via one-shot weighted cross-entropy on samples from $\pi_\text{ref}$, with per-example weights $\hat{w} = \exp(r/\beta)/\hat{Z}_N(x)$ — the prompt-normalised Boltzmann density-ratio. Theorem 4 makes this weight uniquely correct; other choices (raw reward, filtered-positive, advantage) miss $\pi^*$ by an irreducible Corollary-5 gap. What RL still buys: support expansion (Theorem 6 cap), sampler refresh (Theorem 11 = KL-PMD).

**Wiki update.** Added a 4-paragraph "Intuition" section to [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] between the summary and the Source/Method blocks. The page previously jumped straight from the dense summary to theorem statements — the "$\pi^*$ is tilted $\pi_\text{ref}$, so weighted-SFT-from-$\pi_\text{ref}$ recovers it" step was implicit. The new section makes it explicit and contrasts BOLT's Boltzmann weight against alternatives (STaR/ReST filtered-positive, raw reward, advantage) by way of Corollary 5's quantifiable gap.

---

## 2026-05-12 — Query: iterative reference-refresh BOLT vs RLVR gap

User asked whether updating the reference model to the newly weighted-SFT-trained policy and repeating would alleviate the gap between RLVR and BOLT.

**Sources.** [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (Theorem 11, Corollary 12), [[research/self-play/invisible-leash]], [[research/rlvr-mechanics/rethinking-rl-sparse-selection]], [[research/rlvr-mechanics/binary-rewards-rl-challenges]], [[research/self-play/yue-rlvr-boundary]], [[research/self-play/two-stage-dynamic]], [[conflicts/invisible-leash-vs-spiral-transfer]], [[research/synthesis/proposed-method]] (component **C_w**).

**Answer.** Yes — Theorem 11 says exactly this, and Corollary 12 says it closes the static-vs-online gap exponentially in $K$ when $p_0(x) > 0$. After $K$ rounds, $\pi_{\theta_K} \propto \pi_{\theta_0}\exp(Kr/\beta)$ — KL policy mirror descent. *However:* this only alleviates the *static* gap. The deeper support-inclusion bound (Invisible Leash Theorem C.1) applies to the iterate too — $\pi_{\theta_0}\exp(Kr/\beta)$ stays on $\text{supp}(\pi_{\theta_0})$. Sharpening by $K$ at fixed $\beta$ equals $\beta_\text{eff}=\beta/K$, which worsens Dymetman near-Dirac collapse under misspecification. Iterative BOLT *is* RL on the gradient side, so it inherits RL's selection-not-learning bound. Capacity expansion needs distillation from a teacher with support outside $\pi_{\theta_0}$ (Yue) or an entropy-preserving Stage-2 mechanism (Yao), not more BOLT rounds on the same base.

**Wiki update.** Extended the BOLT page's Intuition section: the sampler-refresh bullet now explicitly mentions the reference-refresh equivalence and Corollary 12, and a new paragraph makes the iterative leash-inheritance explicit (previously the page only connected one-shot BOLT to Invisible Leash via Theorem 6). Closes a loophole where an attentive reader could conclude iterative refresh escapes the support wall.

---

## 2026-05-12 — Query: how BOLT's weighting scheme works

User asked for the mechanics of BOLT's weighting scheme.

**Sources.** [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (Algorithm 1, Eq. 10, Theorems 3/4, Corollary 5, Table 1/2), [[research/rlvr-mechanics/binary-rewards-rl-challenges]], [[research/self-improvement/star]].

**Answer.** Per-prompt softmax over $N$ verifier-scored rollouts at temperature $\beta$, with per-prompt normaliser $\hat{Z}_N(x) = \frac{1}{N}\sum_n \exp(r/\beta)$. Within-prompt ratio depends only on reward differences; across-prompt, $\hat{Z}_N(x)$ cancels difficulty bias. $\beta \to 0$ collapses to rejection-sampling on the top rollout; $\beta \to \infty$ collapses to uniform SFT; iterative refresh sharpens to $\beta_\text{eff}=\beta/K$. Theorem 4 makes this weight uniquely correct when sampling from $\pi_\text{ref}$; alternative weights (raw, globally normalised, filtered-positive, advantage) miss $\pi^*$ by Corollary-5 gap.

**Wiki update.** Added a "Weighting scheme — mechanical view" section to [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] after the Intuition block. Consolidates the per-prompt softmax framing, the $\beta$ limits, and a side-by-side table of alternative weight choices. Closes the gap where the page had Eq. 10 + theorems but not the concrete softmax mechanics in one place.

---

## 2026-05-12 — Query: two-stage prime + exercise/commentary method proposal

User proposed a refined two-stage method: **Stage 1** (Concept Priming) SFT on a curated textbook-chapter body; **Stage 2** per-exercise inner loop split into **(a)** BOLT/GRPO-style RL on the exercise (rollouts, verifier, optimise) and **(b)** *per-rollout* teacher-commentary-generated, appended, and SFT'd; outer loop identifies concept gaps. Asked for strengths/weaknesses and how it fits the current approach.

**Sources.** [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (Theorems 6/7/11), [[research/self-play/yue-rlvr-boundary]], [[research/self-play/invisible-leash]], [[research/self-play/two-stage-dynamic]], [[research/single-sample-rl-finetuning/deepseek-r1]], [[research/rl-optimizers/instructgpt]], [[research/single-sample-rl-finetuning/reft]], [[research/single-sample-rl-finetuning/cbrl]], [[research/teacher-student-rl/knowrl]], [[research/teacher-student-rl/co-evolving-policy-distillation]], [[research/teacher-student-rl/opsd-compresses-rlvr]], [[research/self-improvement/star]], [[research/single-sample-rl-finetuning/critique-ft-one-problem]], [[research/teacher-student-rl/trice-cot-latent-variable]], [[research/teacher-student-rl/sakana-rlt]], [[research/critique-self-correction/critic-cot]], [[research/in-context-learning-theory/icl-bayesian-inference]], [[research/synthesis/proposed-method]] (C_w extension), [[research/synthesis/recursive-concept-learning]].

**Answer.** Stage 1 = component **C_w** (already captured in proposed-method's 2026-05-11 extension); motivated by BOLT Theorem 7 ($N\gtrsim 1/p_\gamma$) and Yue's distillation-only-expands-support finding. Stage 2(a) = the existing inner loop with BOLT substituted for Dr-GRPO ([[research/rl-optimizers/bolt-kl-rlvr-boltzmann]]; same target, 75–85% less wall-clock). Stage 2(b) — per-rollout commentary + SFT — was *not* yet a named component: corpus-attested in three separate forms (STaR rationalization, critique-FT-one-problem amplification, TRICE wrong-rollout salvage; CoPD interleave existence proof) but never composed at per-rollout granularity. Outer loop = RCL verbatim, sitting on the deepest captured corpus gap (failure-trace-conditioned D1 decomposition; Tier 5 item 32).

Key constraints surfaced: (i) [[research/teacher-student-rl/opsd-compresses-rlvr]] forbids SFT-after-RL as corrective at both the Stage 1↔2 boundary *and* recursively inside the (a)→(b) per-rollout boundary — both must be pre-RL or interleaved, not post-hoc; (ii) STaR temperature ablation requires trace-level filtering in (b); (iii) KnowRL pruning paradox warns Stage 1 textbook-body magnitude is not monotonically beneficial; (iv) Bayesian-ICL tension between **C_w** and **C** — Stage 1 partially competes with the 2026-05-01 structural-asymmetry locked design; (v) Two-Stage-Dynamic regime constraint — entropy preservation hyperparameter discipline needed for (a) to escape Invisible-Leash bound; (vi) simultaneous-per-rollout RL+SFT is uncharacterised — captured methods alternate (CoPD) or filter-then-SFT (STaR), not both gradients per rollout.

**Wiki update.** Added a "Sub-extension: per-rollout commentary-SFT (Stage 2(b) variant)" section to [[research/synthesis/proposed-method]] under the existing C_w extension, naming **component C_b**. Captures the three independent corpus attestations (STaR/critique-FT/TRICE), the OPSD-derived ordering constraint recursively applied to (a)→(b), STaR's trace-level filtering requirement, the composition with R/V/C_w/G, and four open experimental questions (per-rollout vs per-exercise SFT, teacher source for commentary, BOLT iteration × per-rollout-SFT coherence, Stage 2(b) at $G=1$ baseline). No new page created; extension lives where the existing **C_w** extension does.

---

## 2026-05-12 — Query: refinement of textbook synthesis + format guard + offline logit-reweight hypothesis

User added three follow-on thoughts on the two-stage method: (1) Stage 1 could be a chunked-SFT + RLVR-on-summary loop, with a bounded reward; (2) a format/fluency guard mechanism is missing from the current proposal; (3) hypothesised that one could offline-reweight logits using a subject-matter prior to put the model into the right solution space — asked what else in the corpus works on this hypothesis.

**Sources.** [[research/teacher-student-rl/sakana-rlt]] (RLT $r^{SS}$ as bounded summary-reward — wiki's strongest answer), [[research/rlvr-mechanics/learning-to-think]] (L2T Fisher info-gain), [[research/self-play/info-gain-self-play]] (epiplexity), [[research/self-improvement/self-rewarding-lm]] (rubric self-judge + math/reasoning caveat), [[research/process-reward-models/math-shepherd]], [[research/teacher-student-rl/trice-cot-latent-variable]]; for format guard: [[research/single-sample-rl-finetuning/1-shot-rlvr]] (gibberish-trace at 1.4k steps), [[research/rl-optimizers/mcpo]] §4.1 Fig 2 (unanchored mastered-prompt drift mechanism), [[research/rl-optimizers/dr-grpo]], [[research/rl-optimizers/dapo]] (Overlong Reshape), [[research/rl-optimizers/instructgpt]] (ptx), [[research/single-sample-rl-finetuning/reft]] (KL leash); for offline reweight: [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] (0%-shifted-outside-base-top-5 + REASONMAXXER rank-8 $W_O$ LoRA at 0.04% params), [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (closed-form static target), [[research/rlvr-mechanics/binary-rewards-rl-challenges]] (filtered-model I-projection), [[research/in-context-learning-theory/icl-bayesian-inference]] (theoretical underpinning), [[research/test-time-training/algorithm-distillation]] (frozen-weights limit case), [[research/concept-learning/concept-bottleneck-models]] (test-time intervention), [[research/test-time-training/tempo]] (E-step verifier recalibration), [[research/self-play/rstar]] (12.51% → 63.91% pure decoding-time).

**Answer.** (1) Strongest bounded-reward shape for chunk-summary RLVR is RLT $r^{SS}=\log\pi_s(s\mid t, q)$ with chunk-derived held-out QA as the eval set — summary plays the role of teacher think-tokens $t$, bounded by log-prob normalisation, with $r=0.89$ correlation to student gain. Six total shapes tabulated. (2) Format guard tools exist scattered across proposed-method's F/P2/S and the inline KL leash — should be elevated to a named composite primitive. Key corpus signal: 1-shot RLVR's training-trace gibberish at ~1.4k steps is mechanistically caused by unanchored drift on mastered prompts (MCPO §4.1 Fig 2 isolates the mechanism); at $N=1$, DAPO Dynamic Sampling is a no-op; MCPO hinge-KL is the corpus's specific response. (3) Offline-reweight hypothesis has strong corpus support — Rethinking-RL Sparse Selection is the closest direct attestation (0% shifted outside base top-5, oracle intervention at reranked positions exactly recovers RL pass@1, rank-8 $W_O$ LoRA at 0.04% params suffices via REASONMAXXER), and BOLT is the closed-form static analogue. Real gap: classical decoding-time family (contrastive decoding, DEXPERTS, GeDi, FUDGE, PPLM, classifier-free guidance, activation steering, ITI, DoLa) is absent from the wiki via grep.

**Wiki update.** Three changes to [[research/synthesis/proposed-method]]: (a) new named **component L** (format/fluency guard composite — KL leash + EWC + Balashov mask + Dr-GRPO length-fix + DAPO Overlong Reshape + MCPO hinge-KL + InstructGPT ptx); failure-mode row added to per-primitive table. (b) New sub-extension **C_w⁺** (chunked SFT + RLVR-on-summary) under the C_w block with six bounded-reward shapes tabulated. (c) New sub-extension **R_w** (offline logit-reweight from a subject-matter prior) consolidating all corpus support for the user's hypothesis. **Watchlist update:** new "Decoding-time / activation steering" section seeded with 9 entries (Contrastive Decoding, DEXPERTS, GeDi, FUDGE/PPLM, Classifier-free guidance, Activation steering / RepE, ITI, DoLa, REASONMAXXER-deep-dive) for next weekly brief or /research promotion.

---

## 2026-05-13 — New hypothesis: concept-granularity middle layers

User surfaced an architectural hypothesis from the REASONMAXXER / Rethinking-RL findings: if only 1-4% of tokens carry the decision-of-record signal, internal representations should operate on variable-granularity concept-units (merge filler, split decision points) rather than the fixed per-token grid.

**Sources cited inline.** [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] (primary motivation), [[research/rlvr-mechanics/rl-sparse-subnetwork]], [[research/in-context-learning-theory/icl-as-gradient-descent]], [[research/in-context-learning-theory/icl-bayesian-inference]], [[research/in-context-learning-theory/induction-heads]], [[research/concept-learning/recursive-concept-evolution]], [[research/concept-learning/concept-bottleneck-models]], [[research/rl-optimizers/latent-grpo]] (closest existing corpus result), [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (speculative coverage-wall connection), [[research/concept-evaluation/causal-abstraction]] (candidate concept-unit probe).

**Page created.** [[research/synthesis/concept-granularity-architecture]] under `research/synthesis/` matching existing editorial-proposal convention. Initial sketch only per user request: one-paragraph hypothesis, motivation, ASCII flow diagram, supporting mechanisms table (with status column flagging what's not yet captured), gaps list (7 items), watchlist targets, promotion criteria for moving from hypothesis to design.

**Index + watchlist updated.** Added a row to `wiki/index.md` under Synthesis. Added "Variable-granularity / concept-level architectures" section to `watchlist.md` with 7 categorical targets (Funnel Transformer, MoT/MoD, ToMe-style language token-merging, Latent-GRPO successors, entropy-routed compute, byte-level + learned chunking, counter-evidence).

**Promotion criteria.** Hypothesis stays as initial sketch until: (1) at least one captured corpus paper demonstrates a working merge or split primitive at the language-model middle-layer level, (2) a concrete differentiable loss formulation for the merge/split routing has been empirically tried, (3) a failure-mode catalogue comparable to Latent-GRPO's Latent Mixture Non-Closure exists.

---

## 2026-05-13 — Research run: decoding-time / activation-steering theme

User requested a /research scan of the gaps surfaced by the recent R_w hypothesis ("the information is already in the base model; an offline reweighting prior can put it into the right solution space" — 2026-05-12 query). Watchlist had a 9-entry "Decoding-time / activation steering" section seeded but unpopulated.

**Sources captured (13):** PPLM 1912.02164, GeDi 2009.06367, DEXPERTS 2105.03023, FUDGE 2104.05218, Contrastive Decoding 2210.15097, CD-for-Reasoning 2309.09117, DoLa 2309.03883, CFG-LM 2306.17806, ITI 2306.03341, ActAdd 2308.10248, CAA 2312.06681, RepE 2310.01405, Linear Representation Hypothesis 2311.03658. All to `raw/research/decoding-time-steering/`. Audit: 86 wrong-anchor image refs (kit-level pymupdf bug, master_notes 2026-05-13), but text content intact.

**Key cross-source finding.** All 13 papers converge on a single mechanistic claim: **the relevant information is already in the base model; an offline reweighting prior — logit-space or activation-space — suffices to put the model into the right solution space without weight updates.** Unusual unanimity across a 4-year arc. No source contradicts.

**Most direct empirical support for R_w:**
- ITI: 40% probe–generation gap on LLaMA-7B; TruthfulQA 32.5% → 65.1% via head-level shift; ~40–81 contrast pairs
- RepE: concept-reading beats few-shot prompting on 5 QA benchmarks; LAT + reading vector + control operators; umbrella for ITI/ActAdd/CAA
- DoLa: +12–17pp TruthfulQA via single-model layer contrast — no auxiliary needed
- CD-for-Reasoning: LLaMA-65B + CD beats PaLM-540B on GSM8K (math regime)
- CFG-LM: structural Boltzmann-tilt analogue ($\propto P\exp(\gamma \cdot \text{prompt-direction})$); LAMBADA SoTA at 7B
- ActAdd: $n=1$ contrast pair = causally effective direction
- Linear Representation Hypothesis (Park, Choe, Veitch ICML 2024): formal warrant — Theorem 2.5 proves adding the embedding direction increases concept probability while leaving causally-separable concepts unchanged

**Wiki update.** New theme `wiki/research/decoding-time-steering/` (13 per-paper pages + _overview). New synthesis page `wiki/research/synthesis/decoding-time-shapes.md` (companion to proposer-reward-shapes; tabulates the 13 methods + 3 structural patterns + Bayesian-vs-Boltzmann correspondence). **R_w extension in proposed-method updated** with concrete anchor table replacing the prior categorical references. Backlinks added to 6 existing wiki pages (concept-learning/_overview, icl-bayesian-inference, rethinking-rl-sparse-selection, bolt-kl-rlvr-boltzmann, invisible-leash, single-sample-rl-finetuning/_overview). Watchlist cleared from 9 entries to 1 (REASONMAXXER deep-dive still open). Index updated with theme row + 13-page section + synthesis row.

**Harvest checkpoint.** Filed a kit-level entry to `master_notes.md`: capture_pdf's pymupdf engine writes wrong-anchor image refs (paths anchored at repo root, not file-relative). 86 audit "broken image refs" across this run, same pattern as 2026-04-23 rl-optimizers run; image files exist on disk but Obsidian/markdown rendering fails. Two candidate fixes (capture_pdf rewrite OR audit_captures special-casing). For `/harvest` promotion.

**Coverage gap that did NOT close.** Failure-trace-conditioned LLM concept decomposition (RCL D1 / Tier 5 item 32) — web search surfaced only *agent* failure attribution (MAST, Who&When, AgenTracer 2025) which is a different problem class. Did not capture borderline-relevant sources. RCL Tier-5 item 32 remains open.

---

## 2026-05-13 — Query: is REASONMAXXER just targeted RL?

User asked: "for reasonmaxxer, it seems like in the end this is just a much more targeted RL algorithm. Basically identify the specific tokens that are the decision points and only apply the advantage to those tokens, otherwise just apply KL divergence. Am I missing something?"

**Sources.** [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] (primary), [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]], [[research/rl-optimizers/tsallis-loss-continuum]], [[research/rl-optimizers/mcpo]], [[research/rl-optimizers/dapo]], [[research/rl-optimizers/maspo]].

**Answer.** Substantively right on the partition (advantage at high-entropy positions, KL anchor at low-entropy positions — Eqs. 5–7 literally implement that). Four nuances make it not just a re-targeted on-policy RL: (1) offline-sampled from $\pi_\text{base}$, not on-policy; (2) contrastive CE, not policy-gradient — positive-only ablation drops 0.440→0.398; (3) per-position gate via $H_t > \tau$, finer than MCPO's per-prompt hinge or DAPO's per-prompt filter; (4) the "RL gradient" is replaced with weighted contrastive CE on a fixed dataset, not approximated online — same family move as BOLT for KL-RLVR. Open design slot: no captured paper does the on-policy analogue (per-token entropy-gated advantage + KL anchor at low-entropy).

**Wiki update.** Added "Reading REASONMAXXER as targeted weighted-SFT" section to [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] with comparison table (BOLT × Tsallis $\mathcal{J}_Q$ × REASONMAXXER, columns: sampler / where the update fires / weight). Closes a framing gap: the paper's existing description gave the algorithm but didn't slot it into the offline-weighted-SFT family or call out the open online-analogue slot.

---

## 2026-05-13 — Query: roll REASONMAXXER's entropy-gating into DAPO

User asked whether entropy-gating could be rolled into DAPO (or another on-policy method) and asked for speculation on effectiveness.

**Sources.** [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] (REASONMAXXER ablation, entropy-thresholded gating), [[research/rl-optimizers/dapo]] (Clip-Higher / Dynamic Sampling / Token-Level PG Loss), [[research/rl-optimizers/mcpo]] (hinge-KL on mastered prompts, ~5% regression), [[research/rl-optimizers/dr-grpo]] (std-removal), [[research/rl-optimizers/maspo]] (Gradient-Utilization axis), [[research/self-play/two-stage-dynamic]] (Stage-1 gradient flow + Stage-2 entropy preservation), [[research/self-play/info-gain-self-play]] (epiplexity pre-flight), [[research/self-play/invisible-leash]] (Theorem C.1), [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (Theorem 7 coverage wall), [[research/rlvr-mechanics/binary-rewards-rl-challenges]] (near-Dirac collapse), [[research/synthesis/proposed-method]] component **G**.

**Answer.** Composition is well-motivated and the slot is already named in the wiki. Five corpus findings bear: (1) Stage-1 alignment is constructive — gating concentrates gradient where the optimiser actually moves; (2) Stage-2 needs entropy preservation — aggressive gating may collapse the gate itself; (3) low-entropy KL anchor subsumes MCPO at token level; (4) REASONMAXXER's contrastive contribution doesn't transfer directly — positive-only ablation lost 0.440→0.398, and on-policy negative samples come from drifting policy; (5) hard bounds (Invisible Leash, BOLT coverage wall) unchanged. Per-knob design choices: entropy source (base vs current — risk of self-destructive collapse), KL target, Clip-Higher composition, std-handling, Dynamic-Sampling-redundancy. Per-knob speculation: $\pi_\text{base}$-computed gate likely safer; modest gains over plain DAPO probable; 3-orders-of-magnitude cost reduction will *not* transfer (came from offline-sampling not the gate). Best-bet measurement: three-way ablation plain DAPO / offline REASONMAXXER / entropy-gated DAPO with $\pi_\theta$ gate.

**Wiki update.** Added "Design choices for an on-policy entropy-gated variant" subsection to [[research/rlvr-mechanics/rethinking-rl-sparse-selection]] under the existing open-design-slot note. Wiki-sourced content only (the five findings, the knob table, the ablation plan). Pure effectiveness speculation kept in the /query conversation, not promoted to wiki.

---

## 2026-05-13 — Query: how is REASONMAXXER's loss contrastive, differentiated from other RL?

User asked to expand on the "contrastive" claim and check the intuition that the contrast lives in the advantage's sign.

**Sources.** [[research/rlvr-mechanics/rethinking-rl-sparse-selection]], [[research/rl-optimizers/bolt-kl-rlvr-boltzmann]] (Theorem 4 — Boltzmann weight uniquely non-negative), [[research/rl-optimizers/ppo]], [[research/rlvr-mechanics/deepseekmath-grpo]], [[research/rl-optimizers/dpo]], [[research/rl-optimizers/tsallis-loss-continuum]], [[research/self-improvement/star]].

**Answer.** User's intuition is substantively correct: the contrast comes from $A_i$'s sign — per-problem mean-zero normalisation forces a push-up/push-down balance at gated positions. *But the signedness is shared with REINFORCE/PPO/GRPO*, so it doesn't differentiate REASONMAXXER from on-policy RL on its own. The differentiator is the combination: offline sampling (no importance ratio) + per-token gate + dropping clip. Most apt analogue: **offline REINFORCE with per-token gating and per-problem mean-zero advantage**. The "DPO than PPO" framing in the earlier edit was misleading — REASONMAXXER has neither pairwise structure nor sigmoid-margin. The deeper structural distinction in the offline-weighted-CE family is signed (REASONMAXXER) vs non-negative (BOLT, Tsallis $\mathcal{J}_Q$, STaR, ReST-filtered-positive); BOLT's non-negativity is *uniquely* enforced by Theorem 4.

**Wiki update.** (1) Replaced "Contrastive, not policy-gradient... Closer in shape to DPO than PPO" with a tightened bullet correctly placing REASONMAXXER as offline REINFORCE with gating + mean-zero advantage, and naming the signed/non-negative axis as the underlying organising distinction. (2) Annotated the comparison table's Weight column with signed/non-negative tags for BOLT, Tsallis, and REASONMAXXER. Closes a framing error introduced in the previous query update.

---

## 2026-05-13 — New synthesis page: fine-tuning best practices

User requested a practitioner-oriented best-practices page covering both SFT and RLVR — when to use, how to implement, recent trends.

**Page created.** [[research/synthesis/fine-tuning-best-practices]] under `research/synthesis/`.

**Structure.** One-paragraph framing → SFT (when / how / trends) → RLVR (when / how / trends) → SFT×RLVR pairing rules → project-frame defaults table → failure-mode catalogue.

**Key framing decisions baked in.**
- **SFT installs support, RLVR concentrates within it** — Yue's distillation-uniquely-expands + 2026-05-10 RL-as-selection cluster.
- **Order: SFT → RLVR → optional OPSD compaction** — OPSD-compresses-RLVR shows the reverse degrades.
- **Recent trends section captures the 2026 cluster**: RL-as-selection-not-learning four-paper crystallisation, weighted-SFT-replaces-RL (BOLT + Tsallis), token-level entropy gating (REASONMAXXER), two-stage dynamic, OPD landscape (CoPD, MAD-OPD, OPSD).
- **Project-frame defaults table** gives concrete recommendations for the single-sample concept-based 1-40B-LLM frame: GRPO + Dr. GRPO + DAPO Clip-Higher; RLT $r^{SS}$ reward when teacher-with-solution available; $G \geq 8$; difficulty $p\approx0.5$; pre-flight coverage and epiplexity checks; Balashov mask + EWC + KL leash for forgetting; correct-only OPSD for length compression; rank-32 LoRA over QKVO.
- **Failure-mode catalogue** consolidates pass@k inversion, near-Dirac collapse, post-saturation gibberish, MCPO drift, MT-OPD averaging, incorrect-only OPSD degradation, zero-variance prompts, length collapse, GRPO length bias, hint over-injection.

**Index.** Added row under Synthesis section in `wiki/index.md`.

**Cross-refs.** Page links to [[proposed-method]] as the component-level implementation roadmap that builds on these defaults; links to [[single-sample-concept-skeleton]], [[concept-curriculum-method]], [[recursive-concept-learning]] as composable companions.

---

## 2026-05-13 — Research run: selective fine-tuning / behaviour-isolation theme

User requested a /research scan on selective SFT — how to add new data signal without degrading response style; isolate reward signals to specific parts of network; apply gradient selectively. Three coherent clusters surfaced + one bridging cluster.

**Sources captured (15):** Knowledge Neurons 2104.08696, FF-as-KV-Memories 2012.14913, ROME 2202.05262, MEMIT 2210.07229, MEND 2110.11309, AlphaEdit 2410.02355, Skill-Localization 2302.06600, LIMA 2305.11206, Surgical-FT 2210.11466, PackNet 1711.05769, HAT 1801.01423, O-LoRA 2310.14152, DoRA 2402.09353, PIT 2402.12847, Knowledge-Editing-Survey 2310.16218. All to `raw/research/selective-finetuning/`. Audit shows the recurring pymupdf wrong-anchor image-ref bug; text content intact.

**Key cross-source finding (editorial, in [[research/selective-finetuning/_overview]] and the [[research/synthesis/proposed-method]] R_w extension update).** All 15 captures plus three existing wiki anchors converge on a single mechanistic claim: **behaviour is *isolable* in identifiable parameters / subspaces / layers / neurons**. The localisation scale spans:

- Skill-Localization (Panigrahi 2023): **0.01% of params** carry **>95% of fine-tuned skill** via grafting
- REASONMAXXER ([[research/rlvr-mechanics/rethinking-rl-sparse-selection]]): **rank-8 $W_O$ LoRA at 0.04% params** matches RL
- Balashov ([[research/rlvr-mechanics/rl-sparse-subnetwork]]): RL touches **5–30% of weights** spontaneously
- ROME / MEMIT / Knowledge-Neurons: **one MLP layer + rank-one update** per fact
- O-LoRA / DoRA / PackNet / HAT: per-task subspaces or masks, structurally isolated

This is the *training-time / weight-modification* counterpart to the unanimous "info is in there" finding from the 2026-05-13 [[research/decoding-time-steering/_overview]] run. Together they triangulate R_w from three independent corpus directions (decoding-time, SFT-skill, RL-emergent).

**Wiki update.** New theme `wiki/research/selective-finetuning/` (15 per-paper pages + _overview organised by four sub-families + ordering + survey). **R_w extension in proposed-method expanded** with a weight-level anchor table (12 primary + 3 background papers) and an editorial composition recipe (PIT ordering → Skill-Localization mask → O-LoRA orthogonal subspace → ROME edit → AlphaEdit null-space projection — none of the captured papers tests this composition). Backlinks added to 6 existing wiki pages (rl-sparse-subnetwork, rethinking-rl-sparse-selection, ewc-gemma2-cpt, concept-learning/_overview, single-sample-rl-finetuning/_overview, decoding-time-steering/_overview). Index updated with theme row + 15-page section.

**Coverage gap that did NOT close.** Failure-trace-conditioned LLM concept decomposition (RCL D1 / Tier-5 item 32) remains open. The selective-finetuning theme is structurally adjacent but does not provide a trace-conditioned decomposition mechanism — it provides surgical *modification* once the target is identified, not the identification itself.

**Harvest checkpoint.** Image-ref bug recurs — same kit-level entry already in master_notes 2026-05-13. No new harvest items this run.

---

## 2026-05-14 — New synthesis: test-time scaling

User asked "what is test-time scaling and how is it being used?" via /query. Wiki had ~10 pages of scattered TTS content across 5 themes (self-play/rstar, process-reward-models/*, critique-self-correction/*, decoding-time-steering, single-sample-rl-finetuning/deepseek-r1) but no unified anchor. Proposed two options for closing the gap (small section in TTT overview vs full synthesis page); user approved Option B.

**Page created.** [[research/synthesis/test-time-scaling]] under `research/synthesis/`.

**Structure.** One-paragraph summary → TTS vs TTT boundary → 5-modality comparison table (length / sample+verifier / search / iterative refinement / decoding-time+activation steering) → 6 documented use patterns → integration with proposed-method (components G + R_w) → hard limits table → TTS × training composition → watchlist categories.

**Key load-bearing claims (all wiki-sourced).**
- Strongest single-method TTS multiplier in corpus: [[research/self-play/rstar]] (LLaMA2-7B GSM8K 12.51% → 63.91% MCTS-only).
- Strongest trained TTS surface: [[research/single-sample-rl-finetuning/deepseek-r1]] (R1-Zero emergent long-CoT).
- TTS inherits the support bound: [[research/self-play/invisible-leash]] Theorem C.1 applies at inference too — TTS selects within base support, doesn't expand it.
- Tools beat self-only refinement: [[research/critique-self-correction/critic-tool-interactive]] CRITIC +10pp; self-only degrades.
- Length scaling peaks then declines without process supervision: [[research/rlvr-mechanics/learning-to-think]] L2T Sec 3.2.

**Cross-link added.** [[research/test-time-training/_overview]] now opens with a TTT-vs-TTS distinction disclaimer pointing to the new synthesis page.

**Index.** Added row under Synthesis section.

---

## 2026-05-15 — Lint run (first persisted)

Full health check. Mechanical link-graph + format via script; capture fidelity via tools.audit_captures ×15 dirs; semantic checks via 3 parallel theme-cluster subagents. Report: `wiki/lint-reports/2026-05-15.md`.

Headline: 0 orphans; 5 genuine broken links; 1 HIGH conflict (rlvr-incentivizes-reasoning miscited/inverted across index + 3 self-play pages + conflict file — verified against the page's own Source: it is Wen et al. 2506.14245 arguing *against* Position A, not Shao et al. supporting it); 3 MED conflicts (OPSD name collision; PRM-overview ORM/PRM-RL conflation; proposer-reward-shapes re-litigating the 2026-05-01 component-C lock). Coverage gaps: catastrophic-forgetting single-seed-treated-as-theme (+ a broken `[[../catastrophic-forgetting/_overview]]` link introduced 2026-05-13); self-improvement & critique-self-correction overview synthesis tables omit listed pages; α-DPG/forward-KL diversity-collapse fix uncaptured. Capture fidelity: 377 flagged, 100% the documented pymupdf wrong-anchor bug, text intact. No un-ingested raw sources (learning-from-less intentionally noted-not-ingested per 2026-05-14 user ruling). Fixes deferred to user direction.

---

## 2026-05-16 — Research run: RLVR skill-stacking forgetting + MoE-delta-LoRA (MoERA)

User question: does RLVR skill-stacking just reallocate optimization (zero-sum)? + the user's personal MoERA technique (MoE via delta-LoRA experts). 13 captures, two clusters.

**Answer to the skill-stacking question (in catastrophic-forgetting/_overview).** No — RLVR is a constrained, locality-preserving update, not free reallocation. Three nested RL-locality constraints: support-preservation ([[research/self-play/invisible-leash]] C.1) ⊃ KL-minimality ([[research/catastrophic-forgetting/rls-razor]]) ⊃ off-principal sparsity ([[research/catastrophic-forgetting/path-not-taken]] Three-Gate Theory). Behaviourally confirmed: 7-task continual post-training shows SFT catastrophically forgets, RFT retains ([[research/catastrophic-forgetting/rft-mitigates-forgetting]]). Caveat (Path-Not-Taken): off-principal capacity is a shared finite pool — better-than-zero-sum, not free.

**MoERA literature (moe-adapters theme).** LoRAMoE is the closest published analogue (frozen backbone + routed LoRA experts + localized balancing constraint) and the cross-theme bridge (it's a forgetting-mitigation method). Lineage Sparse-Upcycling → BTX → LoRAMoE → MoV/MoLORA → Self-MoE → MoLE → MoRAM (router-free). Architectural-avoidance answer to interference: separately-trained additive experts don't share a gradient so can't reallocate against each other.

**Trichotomy (now in proposed-method R_w extension).** Implicit (catastrophic-forgetting / RL's-Razor) | Explicit (selective-finetuning / O-LoRA, AlphaEdit) | Architectural (moe-adapters / LoRAMoE, BTX). Complementary, not competing. Open: RLVR-trained experts × router composition (the untested MoERA design question — RLVR experts would be KL-minimal/off-principal per RL's Razor).

**Wiki update.** catastrophic-forgetting expanded 1→8 pages (resolves the 2026-05-15 lint single-seed gap + the broken `[[../catastrophic-forgetting/_overview]]` link auto-fixed by the file now existing). New moe-adapters theme (8 pages). Index + revisions updated. Captures used absolute --out paths → CWD-drift bug avoided this run. mechanistic-forgetting model-scale verified against source.

**Next:** proceeding to apply ALL 2026-05-15 lint fixes (task 9).

## 2026-05-16 — Lint fixes applied (all of 2026-05-15 report)

All actionable items from the 2026-05-15 lint report fixed. Headline: the HIGH rlvr-incentivizes-reasoning miscitation (paper cited as support for the thesis it refutes, wrong author) corrected across index + 3 self-play pages + conflict file. Key meta-finding: 4 of 5 "genuine broken links" were lint-script false positives (3 distinct classes: in-page `[[#anchor]]`, Obsidian table-escaped `[[x\|y]]`, non-unique basename) — sharpened kit flag in master_notes 2026-05-16; the broken-link report is ~95% false-positive until the checker models Obsidian resolution. Weekly-brief↔ingest schema mismatch (12 pages) left to /harvest, not per-page-patched, per the report's own disposition. Resolution log appended to wiki/lint-reports/2026-05-15.md.

## 2026-05-17 — Weekly sweep (autonomous /weekly-brief)

Trend scan 2026-05-10→05-17 (alphaXiv/HF/Reddit/AK/Aran/Interconnects + arXiv listings). 15 candidates surfaced; 5 captured, 4 ingested, 1 dropped as duplicate. Theme of the week: **annotation-free / implicit process supervision** consolidating (uPRM unsupervised PRM; EP-GRPO implicit policy-divergence process signal; both join L2T/PAV as label-free process-reward family) and **the SFT-data floor for demonstration-guided RLVR collapsing** (FEST: 128 random traces, with a tuned-RL-baseline conflict). New pages: single-sample-rl-finetuning/fest, process-reward-models/uprm, rl-optimizers/ep-grpo, in-context-learning-theory/icl-conceptual-belief-space. Conflict opened: fest-tuned-rl-vs-demonstration-necessity. SGS (2604.20209) re-capture dropped — already on wiki since 2026-05-03 (trend scan mis-flagged as newly-trending). 8 watchlist additions (GRPO-process cluster, self-play, latent-reasoning, activation-steering cluster). All wiki + raw changes uncommitted on single-shot-training-wiki per no-commit policy; awaiting user commit on next login. Email + Telegram dispatched.

## 2026-05-27 — /research: Vector Policy Optimization

Captured arXiv:2605.22817 (VPO, MIT Improbable AI / Sakana AI). User trigger: flagging the paper for experiment proposals on reward weighting across concepts.

**Capture:** `raw/research/vector-policy-optimization/01-vpo-paper.md` — 89KB, full paper, clean audit (0 broken image refs, 0 thin captures).

**Pages written/updated:**
- `wiki/research/rl-optimizers/vpo.md` (new) — full page: algorithm, non-collinearity condition, pass@1 tension, empirical results, wiki relevance
- `wiki/research/rl-optimizers/_overview.md` — added VPO to pages list
- `wiki/research/synthesis/proposed-method.md` — P4 row updated with VPO objective flag (2026-05-27)
- `wiki/research/synthesis/parked-ideas.md` — P3 added (experiment-proposal: VPO stochastic scalarization for P4)
- `wiki/index.md` — VPO entry added

**Key finding:** VPO helps when on-policy reward components are non-collinear ($\bar\rho < {\sim}0.8$); degrades pass@1 by design. Non-collinearity of concept sub-principles on textbook exercises is the open empirical question before applying to P4.

- `wiki/research/synthesis/concept-curriculum-method.md` — added §Experimental tracking dimensions (11 dimensions, 2026-05-29). Dims 7–11 (concept installation fidelity, prior coverage, behavioral interference, reward hacking rate, format drift) extend the initial 6 to cover memorization vs generalization, RLVR coverage wall, cross-concept behavioral effects, reward gaming, and format degradation.

---

## [2026-05-30] ingest | CorVer (arXiv:2605.29648)

Ingested CorVer — corpus-grounded sentence-level factuality reward for GRPO. Source: `raw/research/weekly-2026-05-30/05-corver-verifiable-rewards-factual.md`.

**Pages written/updated:**
- `wiki/research/process-reward-models/corver-verifiable-rewards-factual.md` (new) — full page: pipeline, reward formula, ablations, gain attribution analysis, cost comparison, practical findings, limitations
- `wiki/research/process-reward-models/_overview.md` — added CorVer to papers list
- `wiki/index.md` — CorVer entry added to process-reward-models section

---

**2026-05-30 — Ingest: SCRL (arXiv:2605.22074)**

Ingest of SCRL (Subproblem Curriculum Reinforcement Learning) from Tsinghua/LeapLab. Source: `raw/research/weekly-2026-05-30/02-scrl-curriculum-credit-assignment.md`.

**Page written:** `wiki/research/curriculum-and-decomposition/scrl-curriculum-credit-assignment.md`

Key contributions captured: subproblem decomposition from reference solutions (offline, external LLM), subproblem-level normalization (per-position group normalization), progress-aware correction (consecutive-prefix gate on reward vector), mixed-group training. Theoretical metric-recovery result (Fisher–Rao lifted manifold, Ω(1/δ) recovery ratio). Empirical results on 7 math benchmarks across Llama3.2-3B / Qwen3-4B / Qwen3-14B.

**Index and revisions:** updated.

---

## [2026-05-30] ingest | ESR (arXiv:2605.27028)

Ingested ESR — Early Stopping Rollout for On-Policy Distillation. Source: `raw/research/weekly-2026-05-30/01-esr-early-stopping-opd.md`.

**Pages written/updated:**
- `wiki/research/teacher-student-rl/esr-early-stopping-opd.md` (new) — full page: Off-policy Teacher Decay diagnosis, ESR loss formulation, results table, efficiency numbers, Cascading Alignment + Sub-mode Commitment analysis, comparison to concurrent work
- `wiki/index.md` — ESR entry added to teacher-student-rl section
- `wiki/revisions.md` — entry added

**Conflict check:** Consistent with *Rethinking OPD* (arXiv:2604.13016) late-token instability finding already in rlt-followups-2026.md. No conflicts.

---

## [2026-05-30] ingest | METIS (arXiv:2605.11235)

Ingested METIS — Internalizing Curriculum Judgment for LLM Reinforcement Fine-Tuning. Source: `raw/research/weekly-2026-05-30/03-metis-curriculum-judgment.md`.

**Page written:** `wiki/research/curriculum-and-decomposition/metis-curriculum-judgment.md`

Key contributions: ICL over K=3 calibration memory of recent prompt–reward-variance pairs replaces external curriculum selectors; self-supervised calibration reward ($\lambda=0.01$) jointly optimized with task loss; up to 67% wall-clock reduction vs PCL baseline; 3.9% per-step overhead. Index and revisions updated.

---

## [2026-05-30] ingest | SGSD (arXiv:2605.28791)

Ingested SGSD — Skill-Conditioned Gated Self-Distillation for LLM Reasoning. Source: `raw/research/weekly-2026-05-30/04-sgsd-skill-gated-distillation.md`.

**Page written:** `wiki/research/teacher-student-rl/sgsd-skill-gated-distillation.md`

Key contributions: skill bank replaces trusted reference answers (principles + mistake patterns); polarity-gated distillation filters uncertain signals; +6.2 pp GRPO on Qwen3-1.7B math under strictly weaker supervision assumption. Code released. Index and revisions updated.

---

## [2026-05-30] weekly-brief | 2026-05-30 sweep

Autonomous weekly sweep. 5 papers captured and ingested (SCRL, METIS, ESR, SGSD, CorVer). 7 watchlist additions. Brief written to `wiki/weekly-briefs/2026-05-30.md`. Email sent to david.hugh.mcnamee@outlook.com.

---

## [2026-06-12] ingest | RLCSD (arXiv:2606.11709)

Ingested RLCSD — Reinforcement Learning with Contrastive On-Policy Self-Distillation. Source: `raw/research/weekly-2026-06-12/02-rlcsd.md`.

**Page written:** `wiki/research/teacher-student-rl/rlcsd.md`

Key contributions: diagnoses privilege-induced style drift in OPSD (teacher's correct-hint distribution shifts toward shorter outputs, KL signal lands on style not task tokens); fix: compute teacher–student KL under both correct and wrong hints, subtract to isolate task signal. Drop-in modular; improves cross-model OPD. Third position in the KnowRL vs RLT hint-design debate. Index and revisions updated.

---

## [2026-06-12] ingest | FlowTracer (arXiv:2606.10646)

Ingested FlowTracer — How Does Reasoning Flow? Tracing Attention-Induced Information Flow for Targeted RL in LLMs. Source: `raw/research/weekly-2026-06-12/03-reasoning-flow.md`.

**Page written:** `wiki/research/rlvr-mechanics/flowtracer-attention-credit.md`

Key contributions: attention-induced DAG with flow conservation; prunes to answer-region paths; per-token throughput shapes RL reward. Identifies hub/aggregation-checkpoint tokens as concept-learning mechanistic bottlenecks. ICML 2026. Contributes to invisible-leash-vs-spiral-transfer operationalisation.

---

## [2026-06-12] ingest | RREDCoT (arXiv:2606.06475)

Ingested RREDCoT — Segment-Level Reward Redistribution for Reasoning Models. Source: `raw/research/weekly-2026-06-12/05-rredcot.md`.

**Page written:** `wiki/research/process-reward-models/rredcot.md`

Key contributions: RUDDER-adapted return-decomposition for CoT MDP; optimal redistribution = Q-value difference between consecutive segments; estimated via importance-sampling over reference-solution bank; no extra model, no step labels. AIME24 90.8% on Qwen3-4B (+5.8 pp over GRPO).

---

## [2026-06-12] ingest | GRAIL (arXiv:2606.04889)

Ingested GRAIL — Gradient-Reweighted Advantages for Reinforcement Learning with Verifiable Rewards. Source: `raw/research/weekly-2026-06-12/06-grail.md`.

**Page written:** `wiki/research/rl-optimizers/grail.md`

Key contributions: replaces GRPO's uniform per-token advantage with gradient-activation saliency weights; +3.60 pp accuracy, +3.05 pp Pass@3 over GRPO across 5 model families; orthogonal to std-normalization (DR-GRPO) and sampling fixes (DAPO). Adds a nuance to the mcpo-vs-dr-grpo-std-fix conflict.

---

## [2026-06-12] ingest | SG-OPD (arXiv:2606.09304)

Ingested SG-OPD — Sign-Gated On-Policy Distillation via Sign-Consistency Gating and Phased Teacher Sampling. Source: `raw/research/weekly-2026-06-12/07-sg-opd.md`.

**Page written:** `wiki/research/teacher-student-rl/sg-opd.md`

Key contributions: two failure modes in OPD (trajectory misalignment, non-uniform token reliability); two fixes (phased teacher sampling at cold-start, sign-consistency gate per token); +1.98 per-sample / +7.50 per-question over OPD. Weakly corroborates KnowRL selective-trust framing.

---

## [2026-06-12] weekly-brief | 2026-06-12 sweep

Autonomous weekly sweep. 5 papers captured and ingested (RLCSD, FlowTracer, RREDCoT, GRAIL, SG-OPD). 10 watchlist additions. Brief written to `wiki/weekly-briefs/2026-06-12.md`. Email sent to david.hugh.mcnamee@outlook.com.

---

## [2026-06-19] ingest | rlvr-pattern-selection-theory (arXiv:2506.04695)

Ingested "Reshaping Reasoning in LLMs: A Theoretical Analysis of RL Training Dynamics through Pattern Selection" (Chen, Li, Zou). Source: `raw/research/weekly-2026-06-19/01-rlvr-pattern-selection-theory.md`.

**Page written:** `wiki/research/rlvr-mechanics/rlvr-pattern-selection-theory.md`

Key contributions: first formal theoretical account of RL-as-selection at reasoning-pattern level; patterns have stable success rates, RL shifts which patterns are used; two RLVR convergence regimes gated by base model quality; RLIF degrades with continued training. Added 2026-06-19 update to [[conflicts/invisible-leash-vs-spiral-transfer]] — Position A now has empirical (token), information-geometric (structure), and pattern-distribution (theory) accounts.

---

## [2026-06-19] ingest | adaback-adaptive-rationale (arXiv:2506.18110)

Ingested "RL for Reasoning by Adaptively Revealing Rationales" (AdaBack). Source: `raw/research/weekly-2026-06-19/02-adaback-adaptive-rationale.md`.

**Page written:** `wiki/research/curriculum-and-decomposition/adaback-adaptive-rationale.md`

Key contributions: per-sample adaptive hint curriculum via rationale prefix revealing; curriculum axis is hint-level not task-difficulty; solves tasks where both SFT and pure RL fail (hard-explore parity tasks); hybrid RL + teacher-student framing.

---

## [2026-06-19] ingest | concept-aware-finetuning (arXiv:2506.07833)

Ingested "Improving Large Language Models with Concept-Aware Fine-Tuning" (CAFT). Source: `raw/research/weekly-2026-06-19/03-concept-aware-finetuning.md`.

**Page written:** `wiki/research/single-sample-rl-finetuning/concept-aware-finetuning.md`

Key contributions: multi-token concept-spanning sequences as fine-tuning unit (not individual tokens); first post-training instantiation of concept-unit loss; directly relevant to the wiki thesis's concept-level training primitive gap. Code: https://github.com/michaelchen-lab/caft-llm

---

## [2026-06-19] ingest | hierarchical-reasoning-model (arXiv:2506.21734)

Ingested "Hierarchical Reasoning Model" (HRM; Wang et al.). Source: `raw/research/weekly-2026-06-19/04-hierarchical-reasoning-model.md`. New theme directory `wiki/research/variable-granularity/` created.

**Page written:** `wiki/research/variable-granularity/hierarchical-reasoning-model.md`

Key contributions: two-module recurrent architecture (slow/abstract + fast/detailed) achieves near-perfect Sudoku/maze with 1000 training samples and 27M params; no pre-training, no CoT; outperforms larger models on ARC. Conflict flag: architectural counter-argument to CoT-based approaches; different regime from large pre-trained backbone assumption.

---

## [2026-06-19] ingest | high-entropy-minority-tokens (arXiv:2506.01939)

Ingested "Beyond the 80/20 Rule: High-Entropy Minority Tokens Drive Effective Reinforcement Learning for LLM Reasoning" (Wang et al., NeurIPS 2025). Source: `raw/research/weekly-2026-06-19/05-high-entropy-minority-tokens.md`.

**Page written:** `wiki/research/rlvr-mechanics/high-entropy-minority-tokens.md`

Key contributions: top-20% entropy tokens carry all effective RLVR gradient signal; entropy-gated gradient restriction matches Qwen3-8B full-gradient and +4.79/+11.04 on 14B/32B (AIME'24/25); strong positive scaling trend; drop-in gradient mask. Complementary prescriptive counterpart to rethinking-rl-sparse-selection (post-hoc → prospective).

---

## [2026-06-19] weekly-brief | 2026-06-19 sweep

Autonomous weekly sweep. 5 papers captured and ingested (rlvr-pattern-selection-theory, adaback-adaptive-rationale, concept-aware-finetuning, hierarchical-reasoning-model, high-entropy-minority-tokens). 5 watchlist additions (new "RLVR theory and analysis" section). Brief written to `wiki/weekly-briefs/2026-06-19.md`. Conflict file updated: invisible-leash-vs-spiral-transfer gains 2026-06-19 Position A update. New wiki theme: variable-granularity/.

---

## [2026-07-03] weekly-brief | 2026-07-03 sweep

Autonomous weekly sweep. 5 papers captured and ingested (icl-implicit-weight-update, curriculum-beyond-base-model, relex-rank1-trajectories, zero-shot-context-gen-few-contexts, zppo-teacher-in-prompts). 10 watchlist additions (3 new sections: single-sample/few-context generalization, RLVR dynamics and limits, continual fine-tuning and forgetting).

**Pages written:**
- `wiki/research/in-context-learning-theory/icl-implicit-weight-update.md` — arXiv:2507.16003: ICL = rank-1 MLP weight patch; extends von Oswald et al. to nonlinear transformers; Thought Patches generalize from K≈10–25 examples
- `wiki/research/rlvr-mechanics/curriculum-boundary-aware-rl.md` — arXiv:2606.22317: zero-advantage collapse diagnosis; boundary-aware curriculum + teacher injection solves 42% of unsolvable problems; counter-evidence to Invisible Leash scope
- `wiki/research/rlvr-mechanics/relex-rank1-extrapolation.md` — arXiv:2605.21468: RLVR weight trajectories near-rank-1/linear; RELEX matches full RLVR from 15% training via SVD + linear extrapolation
- `wiki/research/single-sample-rl-finetuning/cebe-context-generalization.md` — arXiv:2507.07348 (NeurIPS 2025): CEBE formally proves single-context RL approximates multi-context Q-function to O(‖c−c₀‖²) error
- `wiki/research/teacher-student-rl/zppo-teacher-in-prompts.md` �� arXiv:2606.18216 (NVIDIA): ZPPO teacher in prompts not gradients; BCQ+NCQ+graduation-gated replay; distillation degrades small-scale generalization while ZPPO improves all families

**Conflict updated:** invisible-leash-vs-spiral-transfer.md — 2026-07-03 update added (curriculum-boundary-aware-rl counter-evidence)

## [2026-07-31] weekly-brief | 2026-07-31 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found only 2 in-scope, in-window trending candidates — a quiet week industry-wide for this wiki's scope; 0 watchlist surplus (nothing else cleared the wiki-fit bar). Brief written to `wiki/weekly-briefs/2026-07-31.md`.

**Pages written / extended:**
- `wiki/research/self-play/skill-self-play.md` (new) — Skill Self-Play (Huang et al., arXiv:2607.22529): proposer + solver + dynamic skill controller co-evolving via GRPO; gated Goldilocks reward ($1-2|v_\text{solve}-0.5|$ × binary structural-validity gate) mediated by a persistent, evolving skill library (induce/prune/refine). Rescues weak backbones that can't bootstrap unguided self-play (Ministral-3-8B tool-call: 20.7% → 63.6%, +42.9 pp); Unguided SP can't bootstrap ZebraLogic at all. Added as tenth proposer-reward shape (proposer-reward-shapes.md); partial-complication cross-ref added to understanding-self-play.md (evaluator-role vs trained-solver-support distinction).
- `wiki/research/teacher-student-rl/rlt-followups-2026.md` — extended with a 2026-07-31 addendum on **Inkling-Small** (Thinking Machines Lab blog): named, dated OPD-lineage instance (student 276B/12B active surpasses teacher Inkling 975B/41B active on HLE/SWEBench after OPD + 2 weeks agentic-coding RL). Soft, unresolved tension with `opsd-compresses-rlvr`'s compaction-not-correction claim flagged in-page — not elevated to a formal `wiki/conflicts/` entry since the source gives no OPD-vs-RL ablation to adjudicate.

Recapture note: the first `skill-self-play` capture (`--src https://arxiv.org/abs/2607.22529`) grabbed only the arXiv abstract landing page (170 lines, no method content) rather than the paper — `capture_pdf` needs a `/pdf/` URL, not `/abs/`. Re-captured successfully from `https://arxiv.org/pdf/2607.22529` (2140 lines, full 30-page paper). Known false-positive broken-image-ref audit warnings (path-anchor bug, logged in `master_notes.md`) observed on both PDF captures — ignored per existing guidance, text content intact.

## [2026-08-07] weekly-brief | 2026-08-07 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators+labs, labs group 2, code/release proxies) found a cluster of 5 in-scope candidates all converging on the open GRPO-family conflict debate (mcpo-vs-dr-grpo-std-fix, mcpo-vs-dapo-mastered-prompts, knowrl-vs-rlt-hint-design) — hit the 5-capture cap. 3 watchlist additions (in-context-learning theory new section; teacher-student RL section extended).

**Pages written:**
- `wiki/research/rl-optimizers/grpo-std-identity.md` — arXiv:2607.00152: exact finite-group identity, GRPO/Dr.GRPO/DAPO as three operations on group-std $\sigma$; group-size law + silent-group rate closed forms; reframes mcpo-vs-dr-grpo-std-fix as a tradeoff between two valid objectives rather than a bug/fix pair.
- `wiki/research/teacher-student-rl/rstg-selective-negative-group-distillation.md` — arXiv:2608.00782 (Tianjin U/Meituan LongCat): RSTG gates OPD+SFT distillation exclusively onto GRPO's all-fail zero-variance groups (3.63% of data), confidence-weighted + high-entropy-token-masked; naive GRPO+OPD regresses math, RSTG's selective activation beats full-set distillation.
- `wiki/research/rl-optimizers/grpo-length-invariance-impossibility.md` — arXiv:2607.23364 (Alibaba/Tsinghua): formal impossibility theorem — no length-weighting is simultaneously unbiased and length-invariant under outcome-only reward; GRPO/Dr.GRPO are the two forced Pareto extremes; explicitly orthogonal to the std-normalization axis (names arXiv:2601.08521 as covering that axis instead).
- `wiki/research/rl-optimizers/cue-grpo-rarity-credit.md` — arXiv:2608.03467: rarity-weighted credit redistribution among already-normalized positive advantages; inherits GRPO's zero-gradient collapse on mastered prompts unchanged.
- `wiki/research/rl-optimizers/ice-instruction-conditioned-exploration.md` — arXiv:2608.02087 (Southampton): same-parameter instruction-conditioned self-distillation; +5.0% pass@1 at Qwen3-1.7B (fails at 4B); restores pass@256 coverage lost to vanilla RL. Verified this is NOT a two-model teacher/student setup despite the framing — does not bear on unified-vs-two-model-self-play.

**Conflicts updated:** mcpo-vs-dr-grpo-std-fix.md, knowrl-vs-rlt-hint-design.md, mcpo-vs-dapo-mastered-prompts.md — each given a 2026-08-07 dated addendum; all three sharpen/reframe rather than resolve. conflicts/index.md inline summaries updated to match.

Tooling note: `poetry` was not on `$PATH` in this shell session (binary at `~/.local/bin/poetry`, not in default `$PATH`); had to `export PATH="$HOME/.local/bin:$PATH"` before every `poetry run` invocation this run. Worth checking whether this is session-specific or a recurring environment gap — flagging to `master_notes.md`.

## [2026-08-14] weekly-brief | 2026-08-14 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found only 3 in-scope, in-window trending candidates — a light week, no item surfaced across multiple independent sources (each single-signal). All 3 captured (under the 5-cap), 0 watchlist surplus.

**Pages written:**
- `wiki/research/rl-optimizers/3po-parameter-exploration.md` — arXiv:2608.09805 (Venkatkrishna, Daheim, Gurevych, INSAIT/UKP Darmstadt): Perturbed Parameter Policy Optimization — sample policy weights from an IVON variational posterior instead of/alongside temperature scaling for RLVR exploration. Best variant (C3PO) beats GRPO + 3 action-space exploration baselines at near-identical FLOPs; nets more zero-advantage GRPO groups rescued than lost during training, where action-space baselines net-lose. Added as a fourth axis (prevention via policy diversity) to the open `mcpo-vs-dapo-mastered-prompts` conflict — dated addendum + Related link added.
- `wiki/research/process-reward-models/exprl-mid-training.md` — arXiv:2606.17024 (Xiang, Setlur, Blagden, Haber, Kumar): RL-based mid-training stage that hides reference solutions from the policy, using them only to build LLM-judge grading rubrics for dense outcome/process rewards. Better primes subsequent sparse-reward RL than SFT (catastrophic AIME25 pass@1 collapse 46.46%→6.00%), sparse GRPO, or self-distillation. Amrith Setlur co-authorship links it to the existing `pav-rewarding-progress` page — same "process advantage" concept, prover-policy vs. reference-conditioned-judge mechanisms.
- `wiki/research/in-context-learning-theory/bdh-cq-recurrent-latent-reasoning.md` — arXiv:2608.09888 (Engdahl, Kosowski, Chorowski et al., Pathway/Bielik/NYU): 150M-param system combining recurrent-memory ICL (explicit evolving state, fixed weights) with iterative latent-space reasoning (no verbalized CoT). New ARC-AGI-1 cost-efficiency SOTA (29.5% pass@2 at $0.0007/task, ~57× cheaper than GPT-5.6 Luna; independently reproduced by a black-box audit). Added as a fourth mechanistic ICL account alongside induction-heads/GD/Bayesian in `_overview.md`. Controlled generalization ladders give genuinely mixed concept-acquisition evidence (strong compositional transfer on some operators, strict layout-dependence on others) — documented in full rather than oversold.

**Conflicts updated:** `mcpo-vs-dapo-mastered-prompts.md`, `conflicts/index.md` — 2026-08-14 dated addendum for 3PO's fourth (prevention) axis; sharpens, does not resolve.

No tooling issues this run — the `$PATH` gap flagged 2026-08-07 did not recur (checked: `poetry` still not on default `$PATH` in a fresh shell, so `export PATH="$HOME/.local/bin:$PATH"` was applied proactively before all `poetry run` calls this run, per the prior week's flag).

## [2026-08-21] weekly-brief | 2026-08-21 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found a moderate week: strongest aggregator hit (BDH-CQ) turned out to be a **duplicate of the 2026-08-14 sweep's own capture** — excluded before capture-slot allocation. First capture attempt also hit a duplicate: source 01 (arXiv:2608.00782, "Distill Where You Fail" / RSTG) was already fully ingested during the 2026-08-07 sweep — caught only after capture + ingest-subagent dispatch, not before. Net: 4 genuinely new pages from 5 capture slots (1 wasted on the RSTG duplicate). 0 watchlist surplus this run (all trending candidates found either converged on the 4 captures or were judged out-of-scope/too-thin to watchlist).

**Tooling notes (all logged to `master_notes.md`, all recurring/confirmed, none yet promoted via `/harvest`):**
- `capture_pdf --engine marker` failed outright with `No module named 'weasyprint'` — first occurrence of this specific failure; fell back to `--engine pymupdf` for all 5 captures, as documented.
- Recurrence of the known `arxiv.org/abs/<ID>` vs `/pdf/<ID>` capture_pdf bug (2026-05-30) — used `/abs/` URLs from the search agents' candidate list without rewriting; all 5 initial captures silently captured the HTML abstract page instead of the paper. Caught by manual inspection before proceeding to ingest, not by tooling (audit_captures' thin-check doesn't catch it). Redid all 5 with `/pdf/` URLs.
- Recurrence + root-cause narrowing of the known audit_captures false-broken-image-refs bug (2026-06-05) — confirmed it's pymupdf-engine-specific (marker engine's refs are unaffected); worked around with a `sed` path fix on the 3 affected captures rather than blocking the run.
- Recurrence of the known `poetry` not on `$PATH` issue (2026-08-07, 2026-08-14) — third data point.
- **New this run:** duplicate-capture risk confirmed as a real, recurring failure mode, not just the theoretical gap already logged 2026-05-something. Source 01 this run and BDH-CQ (excluded pre-capture) are two independent instances in the same run.

**Pages written:**
- `wiki/research/teacher-student-rl/gc-opd-group-calibrated.md` — arXiv:2608.19181 (Tsinghua/BUPT/OpenBMB): GC-OPD, a 14th OPD variant, calibrates dense teacher-likelihood token advantages against a task verifier via a group-normalized signed residual + bounded relative-advantage token credit (RACA); motivated by teacher–verifier disagreement rising from 40%→64% as context grows to 32–64K tokens. Reinforces opsd-compresses-rlvr's compaction-not-correction claim.
- `wiki/research/process-reward-models/cedar-grpo-abductive-reasoning.md` — arXiv:2608.14791 (Sharif U/U. Tehran): CEDAR-GRPO adds LLM-judged trace-level process rewards (evidence coverage + directionality) to GRPO; abductive-reasoning gains transfer to 11 held-out tasks; unrewarded process metrics improve as a side effect while correctness-only GRPO suppresses them — corroborates spurious-rewards-rlvr's shortcut-convergence pattern.
- `wiki/research/self-play/legal-reasoning-competitive-ablation-negative-result.md` — arXiv:2608.01559 (Kim): controlled negative result isolating self-play's competitive component (live adversary + verifiable survival reward) from curriculum/data; no benefit across four tests + a strengthened-adversary pilot. First theme entry from a non-math/code domain.
- `wiki/research/teacher-student-rl/adrs-self-distilled-reward-shaping.md` — arXiv:2608.03223 (USTC/Alibaba): ADRS folds return-gated, token-level self-distilled reward shaping directly into GRPO/GiGPO's advantage; SOTA on ALFWorld/WebShop/Search-QA, +11.9pp unseen-split transfer. Opens a new conflict against opsd-compresses-rlvr's compaction-only claim.

**Conflicts opened:** `wiki/conflicts/adrs-vs-opsd-compaction.md` (new) — does privileged self-distillation only compact existing capability (OPSD, math, post-hoc stage) or can it also transfer new capability (ADRS, agentic, in-loop reward shaping)? Reciprocal link added to `opsd-compresses-rlvr.md`'s Conflicts section. `wiki/conflicts/index.md` updated.

**Duplicate-detection gap (logged to `master_notes.md`, confirmed recurring):** the candidate-fix already on file (cross-check each selected arXiv ID against existing wiki pages before spending a capture slot) is still not implemented. This run wasted one full capture+ingest-subagent cycle on a paper already on the wiki. Should be promoted via `/harvest` — this is now a repeat-cost issue, not a one-off.

## [2026-08-28] weekly-brief | 2026-08-28 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found a rich week for the teacher-student-rl and self-play themes, quiet on lab blogs (Sakana, DeepSeek, Qwen, ByteDance Seed, SAIL, Meta FAIR, AI2, Qualcomm all silent in-window) and on code/release proxies (no tracked-repo activity, no conflict-resolving papers found by targeted search). Hugging Face Daily Papers date-pages (`huggingface.co/papers/date/YYYY-MM-DD`) proved the most reliable aggregator source this run — X/Twitter search for @_akhaliq / @arankomatsuzaki is rate-limited via WebSearch and was substituted with HF Daily Papers as a proxy (their curation feed mirrors AK's X posts).

**Tooling notes (all logged to `master_notes.md`, all recurring/confirmed, none yet promoted via `/harvest`):**
- 4th recurrence of the `arxiv.org/abs/<ID>` vs `/pdf/<ID>` capture_pdf bug. All 4 PDF captures this run initially came back abstract-only (174-178 lines, `capture_method: "pdf"` despite being an HTML render) — NOT caught pre-ingest this time; surfaced only when the first ingest subagent (source 01) explicitly flagged its summary as abstract-only. Cost: 4 wasted ingest-subagent calls (discarded stubs) plus 4 re-captures + 4 re-ingests. Full-text re-capture with `/pdf/` URLs succeeded cleanly for all 4 (1146-3095 lines each).
- 4th recurrence of `poetry` not on `$PATH` — defensive `export PATH="$HOME/.local/bin:$PATH"` applied proactively.
- 2nd recurrence of `capture_pdf --engine marker` failing with `No module named 'weasyprint'` — fell back to `--engine pymupdf` for all 5 captures.
- Recurrence of the pymupdf image-ref-path bug (2026-06-05) — same `sed` workaround applied to all 4 PDF-derived captures (0 audit issues after).
- Pre-ingest duplicate-check (grep arXiv IDs / title keywords against `wiki/**/*.md`) run proactively this time per the 2026-08-21 lesson — confirmed none of the 5 selected candidates were already in the wiki.

**Pages written:**
- `wiki/research/teacher-student-rl/opdvr-verifiable-reward.md` — arXiv:2608.24696 (LeapLab Tsinghua): OPDVR repairs sampled-token OPD's mis-signed implicit reward with a hyperparameter-free ReLU gate; composes with GRPO (GRPD); beats OPD on six math benchmarks; formally proven never anti-aligned with the RLVR gradient; exceeds the teacher on AIME24 (36.9 vs 36.0).
- `wiki/research/teacher-student-rl/opd-dual-nature-generalization.md` — arXiv:2608.16647: OPD transfers reasoning patterns, not answers (teacher-unsolved problems equally useful); same-origin teacher/student pairs generalize broadly, cross-origin pairs stay narrow; prompt-routed multi-teacher OPD produces a mixture-dependent capability seesaw.
- `wiki/research/rlvr-mechanics/es-broader-reasoning-coverage-grpo.md` — arXiv:2608.27351: Evolution Strategies, trained on the same verifier-reward objective as GRPO, exceeds base-model Pass@16/32 by diversifying rather than sharpening the policy population; large but functionally sparse parameter drift; disputes Abdi et al. 2026's ES-forgetting claim. First ES entry in the wiki.
- `wiki/research/self-play/lure-pursuit-evasion.md` — arXiv:2608.21871: LURE reframes zero-data self-play as pursuit-evasion (RL-trained evader positions tasks at capture frontier, dense verifier-progress credit for the pursuer); beats R-Zero/GRPO at 80% of R-Zero's rollout budget; own audit finds R-Zero's ZebraLogic gains were largely gold-answer leakage.
- `wiki/research/rlvr-mechanics/revisql-verified-data-reward-shaping.md` — Thinking Machines Lab / UIUC blog, ReViSQL-K2.6: RLVR on expert-curated BIRD-Platinum text-to-SQL data + two reward-shaping fixes reaches super-human accuracy without agentic scaffolding; 32.8% false-positive execution-match rewards measurably hurt training.

**Conflicts opened/extended:**
- `wiki/conflicts/adrs-vs-opsd-compaction.md` — extended with OPDVR as a third data point (formal + empirical student-exceeds-teacher result via a different mechanism).
- `wiki/conflicts/invisible-leash-vs-spiral-transfer.md` — extended with the ES paper's method-class scope challenge to Theorem C.1.
- `wiki/conflicts/lure-vs-r-zero-challenger-mechanism.md` (new) — LURE's related-work characterization of R-Zero's challenger (pure post-hoc rejection filtering) disputed against the wiki's own r-zero.md, which documents a Goldilocks-reward GRPO-trained challenger.
- `wiki/conflicts/revisql-vs-spurious-rewards-noise-robustness.md` (new) — ReViSQL's reward-noise-sensitivity finding vs. Spurious Rewards' random-reward-robustness finding.

**Watchlist:** 8 additions (SPADE, TTPO, CritICL, Best Practice Critic Optimization, SecOPD, Self-OPD [flow matching], On-Policy Self-Distillation in Diffusion Models, Chain-of-Experience). See `wiki/watchlist.md` for details.

## [2026-09-04] weekly-brief | 2026-09-04 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found two independent papers this week attacking sampled-token on-policy distillation's mechanism from different angles (OPSA: no-teacher-needed; IDA-OPD: entropy-influence-gated diversity fix) — the OPD literature is trending toward mechanism interrogation. Lab blogs and code/release proxies were quiet (all 11 tracked labs silent, no tracked-repo activity beyond doc-only OPSD commits).

**Duplicate-detection check applied proactively this run** (per the recurring 2026-05-17/2026-08-21 lesson in `master_notes.md`): grepped all 13 raw candidate arXiv IDs against `wiki/**/*.md` before capture. Caught 2 already-ingested duplicates pre-capture for the first time (ES-vs-GRPO arXiv:2608.27351 and LURE arXiv:2608.21871, both from the 2026-08-28 sweep, resurfaced by this week's aggregator subagent) — no wasted capture/ingest cycle this run. Also caught 2 items (TTPO, CritICL) already sitting on the watchlist from prior weeks, excluded from re-adding.

**Tooling notes (both logged to `master_notes.md` as recurring, neither promoted via `/harvest`):**
- 5th recurrence of `capture_pdf --engine marker` failing with `No module named 'weasyprint'` — skipped straight to `--engine pymupdf` for all 5 captures this run (no wasted attempt).
- 5th recurrence of the pymupdf image-ref-path bug (repo-root-relative paths) — same `sed` workaround applied to all 5 captures, 0 audit issues after.

**Pages written:**
- `wiki/research/teacher-student-rl/opsa-teacher-free-self-adaptation.md` — arXiv:2608.31046: OPD's gains come from suppressing low-logp student tokens, not real teacher distillation; teacher-free/noisy supervision matches standard OPD.
- `wiki/research/teacher-student-rl/ida-opd-entropy-influence.md` — arXiv:2608.29846: entropy-influence-gated advantage shrinkage fixes sampled-token OPD's diversity collapse; student exceeds teacher on several pass@16 benchmarks.
- `wiki/research/process-reward-models/cliff-first-mistake-credit.md` — arXiv:2609.02817: LLM-judge first-mistake prefix/suffix decomposition for process-reward credit, no extra reward model; +15% over OPD.
- `wiki/research/curriculum-and-decomposition/pac-progress-augmented-curriculum.md` — arXiv:2608.30528: Bayesian Thompson-sampling rollout-budget curriculum for GRPO multi-task RL.
- `wiki/research/data-efficient-survey/sft-rl-budget-allocation.md` — arXiv:2609.01573: near-optimal SFT/RL annotation-budget-ratio framework; explicitly out of scope below 5k samples.

**Conflicts opened:** `wiki/conflicts/opsa-vs-opd-pattern-transfer.md` (new) — OPSA's no-teacher-needed finding vs. opd-dual-nature-generalization's teacher-origin-pattern-transfer claim. Reciprocal link added to opd-dual-nature-generalization.md's Related section (page has no dedicated Conflicts section). `wiki/conflicts/index.md` updated.

**Watchlist:** 6 additions (Aggregation-Induced Reward Hacking, Verbal RL survey, Small LMs as Judges, Gold-Medal Coding Competitions post-training, KD Mid-Training Favors Reasoning, Dynamic Important Example Mining [low-confidence]). See `wiki/watchlist.md` for details.

## [2026-09-11] weekly-brief | 2026-09-11 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, code/release proxies) found a strong OPD-mechanism-glut week (7+ new OPD-lineage papers surfaced across aggregators and curators) plus one genuinely different signal (NCP-ArchPreview, a frontier-scale concept-level pretraining architecture). Lab blogs and code/release proxies were quiet for in-scope content (Sakana Fugu, Meta FAIR RPMs, AI2 BenchMIRT all flagged out of scope by the surveying subagents themselves — orchestration/tooling products, not post-training method detail; one minor OPSD training-pipeline commit noted but not watchlist-worthy).

**Selection deliberately diversified against the OPD glut** per reference-sources.md's priority #1 (technical novelty over volume): of ~13 OPD-lineage candidates surfaced, only 3 were captured (the most mechanistically distinct), with 1 concept-architecture pick and 1 curriculum/RLVR-mechanics pick rounding out the 5-capture cap, to avoid the wiki accumulating five reframings of the same finding in one week.

Dedup check applied proactively (per the recurring 2026-05-17/2026-08-21/2026-09-04 lesson in `master_notes.md`): grepped all 15 raw candidate arXiv IDs against `wiki/**/*.md` before capture — no duplicates found this run.

**Pages written:**
- `wiki/research/teacher-student-rl/one-shot-opd.md` — arXiv:2609.04172: one-shot OPD (single query, hundreds of steps) recovers 62–89% of full-data OPD's gain via state coverage; extends the wiki's single-sample thesis to the OPD objective family; >2× RLVR's validation gain on the same query.
- `wiki/research/teacher-student-rl/sequential-opd-then-rl.md` — arXiv:2609.04108: OPD-then-RL hard switch beats 9 joint OPD+RLVR combination methods; OPD expands teacher-bounded coverage, RL sharpens within it; both plateau at the teacher's own pass@1 until continual RL breaks the ceiling.
- `wiki/research/teacher-student-rl/tgopd-verify-before-distill.md` — arXiv:2609.02998: prompt-level teacher-reliability gate (idle-teacher probe rollouts) routes to OPD vs. GRPO fallback; surpasses the teacher on code where every non-gated baseline regresses.
- `wiki/research/rlvr-mechanics/datpo-difficulty-adaptive-tree-rlvr.md` — arXiv:2609.08650: difficulty-adaptive tree rollouts + sentence-entropy forking + sibling-diversity advantage bonus expand pass@k coverage; Jensen-gap variance-penalty theorem for why easy-heavy rollout budgets hurt hard-problem pass@k.
- `wiki/research/variable-granularity/ncp-arch-preview.md` — arXiv:2609.10715: 8.9B-param latent-space LM with a joint Next-Concept-Prediction objective over a product-quantized vocabulary; matches OLMo-3-7B's loss at 51.3% of tokens. First frontier-scale concept-level pretraining existence proof, but fixed-grid (k=4), not variable-granularity — added to concept-granularity-architecture.md as a scope-boundary marker, not a confirmation.

**Conflicts extended:** `wiki/conflicts/opsa-vs-opd-pattern-transfer.md` — three independent papers this week (one-shot-opd, sequential-opd-then-rl, tgopd-verify-before-distill), none citing each other on this point, all bear evidence hard to reconcile with OPSA's teacher-content-independent account. Added a dated "Extension (2026-09-11 weekly sweep)" section rather than three separate conflict files, since all three sharpen the same existing open tension. `wiki/research/teacher-student-rl/_overview.md`'s arc summary and `wiki/index.md`'s theme-summary rows updated to reflect the convergence.

**Watchlist:** 5 additions (Reverse Distillation for Weak-to-Strong Generalization, "One Symptom, Three Levers" OPSD critical review, Co-Evolving Harnesses and Models, Revisiting Complete Reasoning Traces, StudyBench [low-confidence]). Excluded from either capture or watchlist: a safety-refusal self-distillation paper, an off-policy-GRPO compact reranker paper, an active-learning sample-switching paper, and a single-sample training-data-attribution paper — all judged too weak a wiki-fit (task-specific or benchmark-flavored rather than method-general) per reference-sources.md's Scope exclusions. See `wiki/watchlist.md`.

## [2026-09-18] weekly-brief | 2026-09-18 sweep

Autonomous weekly sweep. Source survey (3 parallel subagents: aggregators, curators, lab blogs/GitHub) found: alphaXiv + HF papers trending gave a strong signal (18 in-scope candidates), the curator scan hit a new failure mode (X/Twitter now 402s on both `@_akhaliq` and `@arankomatsuzaki` — first occurrence, see `reference-sources.md`) and fell back to direct arXiv topic search, and lab blogs/GitHub star-activity were quiet for in-scope content this week (Sakana, Thinking Machines, Anthropic, DeepMind, Meta FAIR, AI2 all posted product/policy/orchestration content, not post-training method detail). r/MachineLearning was unreachable a third consecutive run — dropped from active scan per the 2026-09-11 note's own threshold.

**Dedup check caught 2 already-ingested candidates before spending a capture slot**: "Rethinking On-Policy Distillation II: One Training Example" (arXiv:2609.04172, already `[[research/teacher-student-rl/one-shot-opd]]`) and NCP-ArchPreview (arXiv:2609.10715, already `[[research/variable-granularity/ncp-arch-preview]]`) — both independently surfaced as strong candidates by scan subagents unaware of prior ingests. Grepped all ~34 candidate arXiv IDs against `wiki/**/*.md` before finalizing selection.

**Selection diversified against the OPD glut** per reference-sources.md's priority #1 (technical novelty over volume): of the candidates, several OPD/teacher-student papers (RetireOPD, When-EOS-Tokens-Disagree, Negative-Self-Distillation) went to watchlist rather than capture, keeping only the one paper directly load-bearing for the open `opsa-vs-opd-pattern-transfer` conflict (priority #2, conflict-resolving) in the capture set.

**Tooling issue, caught and fixed inline:** all 5 initial `/abs/`-URL captures returned arXiv's HTML abstract page, not the PDF body — 5th recurrence of the documented `capture_pdf` abs-vs-pdf bug (see `master_notes.md`). Caught immediately this run (not post-ingest) because the line counts (172–180 each) exactly matched the count documented in the 2026-08-28 master_notes entry for this same failure signature. Recaptured all 5 with `/pdf/` URLs (1488–3057 lines each, real bodies). A second, self-inflicted issue: cleaning up the bad captures' asset directories *after* the good recapture (same slug ⇒ same asset path) deleted 3 of the 5 recaptures' extracted images; recovered by recapturing those 3 a second time. Both logged to `master_notes.md` with a new dated entry.

**Pages written:**
- `wiki/research/teacher-student-rl/privileged-info-opsd.md` — arXiv:2609.20612: AMPLE-MATH benchmark isolates what a genuine teacher reference adds to OPSD beyond a reference-free control; mode-reversal result (same teacher/reference, only training-rollout mode changes) flips gains to losses, complicating both positions in `opsa-vs-opd-pattern-transfer`.
- `wiki/research/rlvr-mechanics/grpo-secretly-prm.md` — arXiv:2509.21154 (ICML 2026): Theorem 1 proves GRPO-with-outcome-reward is exactly equivalent to a Monte-Carlo PRM objective; λ-GRPO fixes a resulting process-set-frequency exploration/exploitation defect; first formal bridge between rlvr-mechanics and process-reward-models.
- `wiki/research/catastrophic-forgetting/composing-cl-anchors-long-horizon.md` — arXiv:2609.06986: no single classic CL mechanism prevents forgetting across 100 sequential SFT tasks, but composing replay+distillation+importance-regularization+LoRA-merging raises retention 28× (1.2%→34.9%), super-additively; first explicit-anchor-composition entry in the theme.
- `wiki/research/curriculum-and-decomposition/mfc-monotone-frontier-curriculum.md` — arXiv:2609.13997: converts pass@64=0 "unsolvable" problems into training signal via teacher partial-trace hints + success-side-ratchet curriculum; 128 such problems match/exceed GRPO on 2,000 (~16× fewer, matched steps); soft tension with `yue-rlvr-boundary` noted.
- `wiki/research/rlvr-mechanics/ppo-critic-value-flattening.md` — arXiv:2609.18708: diagnoses Value-Flattening (terminal-only reward ⇒ implicit variance penalty flattens the PPO critic); SP³O sparse-critic-supervision fix beats both PPO and GRPO in controlled comparisons; first critic-side entry in rlvr-mechanics, opens new conflict against the wiki's critic-free-trend framing.

**Conflicts:** extended `wiki/conflicts/opsa-vs-opd-pattern-transfer.md` (fourth data point, complicating rather than siding with either position). Opened `wiki/conflicts/sp3o-critic-repair-vs-critic-free-trend.md` — SP³O's controlled critic-based win over GRPO vs. the wiki's "critic is optional" cross-cutting theme in `rl-optimizers/_overview.md`.

**Watchlist:** 10 additions (RetireOPD, When-EOS-Tokens-Disagree, Negative-Self-Distillation, Score-Centering-Off-policy-RL, Compositional-Reasoning-RL-Post-Training, Beyond-Solver-Verdicts, CanvasAnneal, MATCH, Thought-without-systematicity, Convergent-Emergence-ICL). See `wiki/watchlist.md`.

## [2026-09-25] weekly-brief | 2026-09-25 sweep

Autonomous weekly sweep. Source survey (4 parallel subagents: aggregators, curators, lab blogs, GitHub/HF release signals) found: HF date-pages + a community DailyArXiv GitHub digest gave the strongest signal this week; the aggregator agent hit a new failure mode — WebFetch on `alphaxiv.org/explore/papers` (JS-heavy) fabricated non-numeric, non-existent "arXiv IDs" on its first pass, discarded except one paper independently re-verified via WebSearch (see `master_notes.md`). X/Twitter's 402 paywall on `@_akhaliq`/`@arankomatsuzaki` persisted a second consecutive week (first noted 2026-09-18); direct arXiv topic search substituted. Lab blogs were quiet for in-scope content (Sakana's two Sept posts were personnel/org announcements, not method detail — watchlist-declined). GitHub tracked-repo activity and HF org releases were both clean "nothing notable" this week, confirmed via direct commit-history/models-by-date checks rather than search snippets.

**Dedup check caught 4 already-ingested candidates before spending a capture slot**: "What Does Privileged Information Add to On-Policy Self-Distillation?" (arXiv:2609.20612, already `[[research/teacher-student-rl/privileged-info-opsd]]`), "Scaling Near-Optimal SFT-RL Annotation Budget Allocation" (arXiv:2609.01573, already `[[research/data-efficient-survey/sft-rl-budget-allocation]]`), "Sequential Beats Joint: On-Policy Distillation and RLVR" (arXiv:2609.04108, already `[[research/teacher-student-rl/sequential-opd-then-rl]]`), and NCP-ArchPreview (arXiv:2609.10715, already `[[research/variable-granularity/ncp-arch-preview]]`) — all four were flagged by the curator/aggregator scan subagents unaware of prior ingests, three of them present verbatim in the still-open `opsa-vs-opd-pattern-transfer` conflict file. Grepped all ~26 candidate arXiv IDs against `wiki/**/*.md` (excluding weekly-brief archives) before finalizing selection.

**Verification pass on two flagged-suspicious candidates:** the curator subagent flagged "When and Where to Trust the Teacher" (arXiv:2609.28385) as possibly hallucinated because its arXiv sequence number looked high for a Sept-23 submission relative to the run date; the aggregator subagent's own alphaXiv scrape produced confirmed-fabricated IDs on unrelated candidates in the same run. Both flagged IDs (2609.28385 and 2609.30063) were independently re-verified via direct WebSearch against arxiv.org before capture — both real. Treating "flagged as possibly hallucinated" as a hold-not-discard signal, not an auto-reject, was the right call here.

**Selection** (priority order per reference-sources.md): 3 of 5 picks are conflict-load-bearing extensions to the open `opsa-vs-opd-pattern-transfer` conflict (UECR-GRPO, IER) or the "RL is selection not learning" thesis (Context-Grounding), the other 2 are high-novelty theory/mechanism papers spanning self-play and ICL-theory (Self-Play-Zero-Data, ICL-Bayesian-Unification) — no single theme dominates the capture set.

**Pages written:**
- `wiki/research/self-play/self-play-pretraining-zero-data.md` — arXiv:2609.30063: zero-natural-data UTM-program self-play pretraining; preconditioned gradient-alignment reward against the learner's own parameter trajectory; universal cross-modal zero-shot power-law scaling; emergent zero-shot ICL on held-out algorithmic tasks with zero gradient updates. 13th proposer-reward-shape entry.
- `wiki/research/teacher-student-rl/uecr-grpo-entropy-calibrated-credit.md` — arXiv:2609.28385: UECR-GRPO unifies GRPO verifier reward + OPD teacher preference into one pre-normalization utility (PUU), redistributes credit via entropy-gated, sign-preserving token projection (ECR); Fig. 1 quantifies teacher/verifier disagreement at 39–51% of pairs.
- `wiki/research/teacher-student-rl/ier-gradient-reliability-opd.md` — arXiv:2609.24432: information-efficiency ratio (IER), a Fisher-geometry signal-to-noise reliability axis for OPD token selection, orthogonal to usefulness; 0.1%–1% token budgets match/exceed full OPD when combined with usefulness selectors.
- `wiki/research/rlvr-mechanics/context-grounding-mechanism-reuse.md` — arXiv:2609.00925: causal head-knockout + base-estimated steering direction across 5 GRPO variants, 3 SFT arms, and DPO; gains (including DPO's near-ceiling gain) reuse pre-existing machinery; extends the reuse-not-installation thesis beyond RLVR to SFT/DPO for the first time in this wiki.
- `wiki/research/in-context-learning-theory/icl-sft-rl-bayesian-unification.md` — arXiv:2609.05111: fifth ICL-theory mechanistic account, unifying ICL/SFT/KL-regularized-RL as Bayes/Gibbs-posterior-then-forward-KL-projection; explicitly subordinates the "ICL as implicit weight update" account rather than extending it.

**Conflicts:** extended `wiki/conflicts/opsa-vs-opd-pattern-transfer.md` with a fifth-and-sixth-paper section (UECR-GRPO, IER) — six independent papers across five sweeps now bear on this conflict from six angles, none siding cleanly with either original position.

**Watchlist:** 10 additions (onPanda, Harness-Zero, Which-Tokens-Should-SFT-Actually-Learn, SFT-or-RL-for-Tool-Calling-Agents, Critical-State-RL, Is-Next-Chunk-Reasoning-RL-Really-Better-than-SFT, ACLArena, RRSI, Verifiable-Hidden-Dynamics-Play, Dont-Mask-the-Environment). See `wiki/watchlist.md`.

**Tooling:** pymupdf image-ref path-anchor false positive recurred again (6th+ occurrence across weekly sweeps) — same `sed 's#raw/research/<topic>/assets/#./assets/#g'` workaround applied to all 5 captures, 0 audit issues after. New failure mode this week: alphaXiv's `/explore/papers` WebFetch (JS-rendered page) returning fabricated, non-existent arXiv-ID-shaped strings rather than an error — logged to `master_notes.md` as a kit-level gotcha (scraping a JS SPA via WebFetch can hallucinate structured-looking content instead of failing loudly).

---

## [2026-10-02] weekly-brief | 2026-10-02 sweep (ingest step)

Autonomous ingest of 5 captures from `raw/research/weekly-2026-10-02/`. All five captures are arXiv abs-page captures (abstract only, no full-text body); pages are abstract-level and flagged as such. Pages written: `teacher-student-rl/mopd-gradient-diagnosis` (2610.02179), `teacher-student-rl/dn-mopd-domain-normalized` (2609.35347, paired with prior; multi-teacher OPD comparison table lives there), `teacher-student-rl/opd-vs-offpolicy-kl-direction` (2609.35259), `teacher-student-rl/atd-active-taskless-distillation` (2609.29233), `rlvr-mechanics/random-reward-reachability-probe` (2610.01066). New conflict `conflicts/on-policy-forgetting-vs-lr-confound` (2609.35259 vs RL's Razor / RFT forgetting accounts). Capture notes: ATD abstract text garbled mid-sentence in the pymupdf capture; page-0 image refs are the known pymupdf artifact, ignored. Index, conflicts index, and the teacher-student-rl and rlvr-mechanics overviews updated.

## [2026-10-16] weekly-brief | 2026-10-16 sweep

Autonomous sweep (window ~14 days since 10-02; no 10-09 run). 5 captures from `raw/research/weekly-2026-10-16/`, full text via pymupdf: `teacher-student-rl/opd-skill-vs-knowledge-transfer` (2610.09639), `teacher-student-rl/semi-opd-offline-student-rollouts` (2610.11291), `rlvr-mechanics/rlvr-ood-gain-answer-format` (2610.20639), `rlvr-mechanics/thinking-leakage-no-think-rl` (2610.14270), `rlvr-mechanics/wrong-votes-right-gradients` (2610.20898). Two existing conflicts extended (opsa-vs-opd-pattern-transfer, revisql-vs-spurious-rewards-noise-robustness); no new conflicts. 10 watchlist additions. Ingest subagents saw only the first ~55–70% of each capture (Read truncation); appendices unsummarised.

## [2026-10-23] weekly-brief | 2026-10-23 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-10-23/` (full text via pymupdf; appendices unread in most summaries): `teacher-student-rl/reverse-kl-distillation-guarantees` (2610.30844), `gift-gradient-informed-filtering` (2610.30796), `bsd-bridged-self-distillation` (2610.26397), `pi-opsd-effectiveness-prediction` (2610.22512), `rlvr-mechanics/wait-marker-provenance` (2610.30882). 10 watchlist additions. Extended opsa-vs-opd-pattern-transfer conflict; updated teacher-student-rl and rlvr-mechanics overviews. Note: first capture used arxiv.org/abs URLs (HTML abstract page); redone with arxiv.org/pdf.

## [2026-10-30] weekly-brief | 2026-10-30 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-10-30/` (full text via pymupdf; appendices unread in most summaries): `teacher-student-rl/wisd-weakening-induced-opsd` (2610.38681), `fin-sd-hindsight-self-distillation` (2610.36082), `opst-data-free-self-training` (2610.32770), `rlvr-mechanics/what-outcome-rl-buys` (2610.34894), `s3ac-actor-critic-reasoning` (2610.35518). 10 watchlist additions. Extended five conflicts (opsa-vs-opd-pattern-transfer, adrs-vs-opsd-compaction, knowrl-vs-rlt-hint-design, sp3o-critic-repair-vs-critic-free-trend, invisible-leash-vs-spiral-transfer) and both overviews. Link-check fixed one wrong cross-ref path (rl-optimizers/deepseekmath-grpo -> rlvr-mechanics/deepseekmath-grpo). HF date pages worked again; arXiv-ID+keyword WebSearch surfaced a relevant older paper they missed.

## [2026-11-13] weekly-brief | 2026-11-13 sweep

Autonomous sweep (window 11-06→11-13; no 11-06 run). 5 captures from `raw/research/weekly-2026-11-13/` (marker; appendices mostly skimmed): `teacher-student-rl/opd-mismatch-tolerance` (2611.11450), `teacher-student-rl/topsd-teachable-prefixes` (2611.08179), `rlvr-mechanics/dense-rewards-grpo-matched-compute` (2611.13560), `selective-finetuning/deletion-tuning` (2611.10866), `catastrophic-forgetting/capability-drift-multilingual-post-training` (2611.15717). 10 watchlist additions. Extended 5 conflict pages and 4 theme overviews. Brief: `wiki/weekly-briefs/2026-11-13.md`.

## [2026-11-20] weekly-brief | 2026-11-20 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-11-20/` (full text via pymupdf from /pdf/ URLs; appendices partly unread in the summaries): `rlvr-mechanics/rl-take-off-successful-groups` (2611.26084), `teacher-student-rl/agentic-opd-react-patterns` (2611.19244), `rlvr-mechanics/blind-spots-travel-judge-rewards` (2611.25191), `teacher-student-rl/mrpd-replay-consolidation` (2611.24059), `catastrophic-forgetting/curvdelta-curvlora` (2611.24654). 10 watchlist additions. Extended 3 conflict pages and 3 theme overviews. Notes: `poetry` was not on PATH in the non-interactive shell and the venv had to be rebuilt via `poetry install` with ~/.local/bin on PATH; first attempt captured /abs/ pages instead of PDFs and was redone. Brief: `wiki/weekly-briefs/2026-11-20.md`.

## [2026-11-27] weekly-brief | 2026-11-27 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-11-27/` (full text via pymupdf; some references/appendices skipped in summaries): `rlvr-mechanics/rl-recovered-from-rollouts` (2611.33102), `rlvr-mechanics/rl-recovers-corrupted-sft` (2611.26756), `catastrophic-forgetting/tune-for-retention-sft` (2611.34579), `teacher-student-rl/vopd-verifiable-opd` (2611.30325), `in-context-learning-theory/weight-space-programming-task-vectors` (2611.26841). Extended `on-policy-forgetting-vs-lr-confound` and `fest-tuned-rl-vs-demonstration-necessity` (both stay open). 10 watchlist additions; 1 source added to reference-sources.

## [2026-12-04] weekly-brief | 2026-12-04 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-12-04/` (pymupdf full text; appendices partly unread in summaries; 2 captures have broken figure refs): `teacher-student-rl/abstention-opsd` (2611.36016), `teacher-student-rl/thinking-switches-tra` (2611.38946), `catastrophic-forgetting/endogenous-forgetting-rl-replay` (2611.35529), `teacher-student-rl/opse-zero-data-self-evolution` (2612.00577), `rlvr-mechanics/pspo-proper-scoring` (2611.37158). Two open conflicts extended (opsa-vs-opd-pattern-transfer, adrs-vs-opsd-compaction); soft tensions with opsd-compresses-rlvr and wrong-votes-right-gradients noted in page text only. 10 watchlist additions.

## [2026-12-11] weekly-brief | 2026-12-11 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-12-11/`: `self-play/grsp-generalization-rewarded-self-play` (2612.09570), `catastrophic-forgetting/within-task-forgetting-rlvr-agn` (2612.11064), `teacher-student-rl/opd-recovery-transfer-forgetting` (2612.13544), `teacher-student-rl/teacher-mistakes-imitation-vs-selection` (2612.11691), `teacher-student-rl/hintfork-privileged-info-experiments` (2612.09090). Captures were initially abstract-only (pymupdf on `/abs/` URLs) and were re-captured as full text from `arxiv.org/html/<id>v1` via `tools.capture_url` (some math symbols/equations stripped). Four open conflicts extended (opsa-vs-opd-pattern-transfer, on-policy-forgetting-vs-lr-confound, invisible-leash-vs-spiral-transfer, knowrl-vs-rlt-hint-design). 10 watchlist additions; 1 reference-sources note; kit gotcha logged in master_notes.md.

## [2026-12-18] weekly-brief | 2026-12-18 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-12-18/` (pymupdf, text only; 10 missing figure refs): `curriculum-and-decomposition/matched-outcome-paradox-credit-assignment`, `teacher-student-rl/safer-saturation-aware-self-distillation`, `rlvr-mechanics/grpo-sharpens-or-expands-exact-baselines`, `teacher-student-rl/scout-opd-student-capability`, `catastrophic-forgetting/tangent-geometry-fine-tuning-forgetting`. Scan: arXiv pastweek cs.LG/CL/AI (~3,000 titles → 267 keyword hits → ~37 abstracts). 10 watchlist additions; 5 conflicts extended (no rulings).

## [2026-12-25] weekly-brief | 2026-12-25 sweep

Autonomous sweep. 5 captures from `raw/research/weekly-2026-12-25/`: `teacher-student-rl/epistemic-contrast-opsd` (2612.40749), `single-sample-rl-finetuning/label-to-identify-majority-lock-in` (2612.37014), `catastrophic-forgetting/storage-precision-forgetting` (2612.39602), `rl-optimizers/isothermal-policy-gradients` (2612.34288), `teacher-student-rl/sparse-opd-gradient-analysis` (2612.40441). The 2612.40441 HTML capture was truncated; a `pdftotext` of the PDF was added alongside it. Four open conflicts extended (adrs-vs-opsd-compaction, opsa-vs-opd-pattern-transfer, on-policy-forgetting-vs-lr-confound, invisible-leash-vs-spiral-transfer); no rulings, no new conflict files.
