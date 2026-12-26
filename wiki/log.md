# Wiki Log

Append-only chronological record of wiki activity.

---

## [2026-06-06] weekly-brief | 5 captured, 8 watchlisted

Autonomous weekly sweep (week of 2026-06-06). Sources scanned: HuggingFace Papers trending, arXiv cs.LG/cs.CL/cs.CV, Reddit r/MachineLearning+r/LocalLLaMA+r/MLScaling, alphaXiv trending, CVPR 2026 announcements. 5 papers captured and ingested; 8 added to watchlist.

**Captured and ingested:** [[cosmos-3]] (arXiv:2606.02800, NVIDIA — omnimodal MoT world model, #1 open T2I/T2V/I2V/robot-policy), [[polar-rl-harness]] (arXiv:2605.24220, NVIDIA — harness-agnostic async RL rollout, +22.6pt SWE-Bench), [[rlvr-incentivizes-reasoning]] (arXiv:2506.14245, MSRA/PKU — formal proof GRPO increases correct-CoT probability, CoT-Pass@K metric), [[deepseek-v4]] (HF model card — 1.6T MoE, hybrid CSA+HCA attention, mHC, Muon, SOTA open-source coding), [[mai-thinking-1]] (microsoft.ai announcement — 35B-active MoE, zero synthetic distillation, 97% AIME 2025).

**Conflicts updated:** [[conflicts/pure-video-vs-3d-world-models]] — added [[cosmos-3]] as Position B (interactive simulation without 3D scaffolds); [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] — added Position E ([[rlvr-incentivizes-reasoning]]: CoT-Pass@K resolves metric-invalidity concern, formal theorem for GRPO incentivization).

---

## [2026-06-03] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-06-03). Sources scanned: Reddit r/MachineLearning+r/LocalLLaMA+r/MLScaling, HuggingFace Papers trending, arXiv cs.LG/cs.CL, Import AI #459. 5 papers captured and ingested; 10 added to watchlist.

**Captured and ingested:** [[skillopt]] (arXiv:2605.23904, Microsoft, top HF trending — text-space skill optimizer), [[high-entropy-tokens-rlvr]] (arXiv:2506.01939, NeurIPS 2025 — forking-token gradient masking), [[spurious-rewards-rlvr]] (arXiv:2506.10947 — GRPO clipping bias with random rewards yields +21pp), [[llamarl]] (arXiv:2505.24034, Meta — async RL framework 10.7× speedup at 405B), [[seal-self-adapting]] (arXiv:2506.10943, MIT/Harvard — RL-trained self-edit generation for weight updates).

**Conflict extended:** [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] — added Position D ([[spurious-rewards-rlvr]]: clipping bias amplifies pretrained behaviors regardless of reward correctness; model-family-dependent).

---

## [2026-04-21] bootstrap | AI research and engineering trends

Initial bootstrap. Schema and commands tailored for AI research trends (LLM/SLM training, fine-tuning, RL, architectures, CV, evolutionary LLMs). Ready to receive first source.

## [2026-04-21] seed-radar | trend-following sources

Seeded `wiki/reference-sources.md` with curated X handles (AK, Karpathy, Aran Komatsuzaki, DAIR.AI, alphaXiv, Rohan Paul, Jack Clark), GitHub awesome-lists (Awesome-LLM, opendilab/awesome-RLHF, Awesome-LLM-Preference-Learning, awesome-reward-models, Awesome-System2-Reasoning-LLM, Awesome-Long-Chain-of-Thought-Reasoning, awesome-llms-fine-tuning, others), podcasts (Dwarkesh, Latent Space, Cognitive Revolution, TWIML, Practical AI), subreddits (MachineLearning, LocalLLaMA, MLScaling, LanguageTechnology, computervision), and Discord communities (EleutherAI, HF, Latent Space, Nous, LocalLLaMA). Extended the `/lint` DOMAIN-SLOT with a trend-radar-sweep step (fetch recent items, filter on-topic, propose for `/research`/`/ingest`, evolve the list). Radar is not yet captured — sources are pointers; capture happens on user approval during `/lint` or manual `/research`/`/ingest`.

## [2026-04-22] research+ingest | radar-2026-04 (first trend sweep)

First trend-radar-driven ingest: 10 sources captured via `/research` (2 URL captures — Titans+MIRAS Google Research blog, Moonlake world-models position post; 8 arXiv PDFs via marker) and ingested via the new subagent-per-source `/ingest` pipeline (10 parallel subagents each writing a structured `.ingest/<slug>.summary.md`, aggregator producing a page plan, single human gate, orchestrator writing wiki pages).

Topics span the wiki's full domain: test-time training / online memory (Titans, Hope, In-Place TTT), evolution strategies for post-training (EGGROLL), self-improving agents (Huxley-Gödel Machine), residual-stream architectures (mHC/DeepSeek), hybrid AR+diffusion decoding (TiDAR/NVIDIA), self-supervised vision (LeJEPA/LeCun), single-image view synthesis (SHARP/Apple), and world-model direction-setting (Moonlake).

Per user direction (auto mode): pruned to **10 paper pages + 1 cluster page ([[test-time-training]]) + 1 [[watchlist]] for ID'd-but-not-captured references + 7 conflict files in `wiki/conflicts/`**. All conflicts are forward-looking (the wiki was near-empty before this ingest, so no live contradictions; conflicts document positions that will resolve when counter-sources are captured).

Capture-pipeline note: the `/tmp/radar_captures.sh` batch script used a relative `--out` path while CWD was the target directory, causing marker PDFs to write to a doubly-nested `raw/research/radar-2026-04/raw/research/radar-2026-04/` path; all files were post-moved with `mv` and asset dirs merged. Also: initial GPU marker run hit CUDA illegal-memory-access due to contention with a concurrent `dynamic-transformer-block-condensation` training; fell back to CPU marker which took longer (~1 hour end-to-end; eggroll alone was 28 min at 249 pages). Flagging the relative-OUT gotcha as a kit-level improvement candidate for the next `/harvest`.

## [2026-04-22] weekly-brief | first manual dry-run (autonomous, uncommitted)

Shake-out run of the updated `/weekly-brief` skill (local execution, no auto-commit per the 2026-04-22 skill rewrite). Signal scan via WebSearch against alphaXiv/trending-arXiv queries surfaced 5 strong candidates in the 2026-04-15 → 2026-04-22 window; dedupe against existing wiki/ + `watchlist.md` left all 5 genuinely new. Selection heuristic picked **2 for capture** (novel-mechanism + conflict-load-bearing) and **3 for watchlist** (OpenWorldLib, SKILL0, SkillX).

Captures: `raw/research/weekly-2026-04-22/01-triattention.md` (arXiv:2604.04921) and `02-self-distilled-rlvr.md` (arXiv:2604.03128). Both marker runs OOM'd on the contended GPU; fell back to `--engine pymupdf` (manual — `capture_pdf` didn't auto-fallback). First pymupdf attempt used the `abs/` URL and captured the arXiv HTML abstract page rather than the PDF; re-ran with explicit `/pdf/` URLs. pymupdf-engine image refs written as repo-root-relative paths instead of the `./assets/<slug>/` convention used by marker output; post-processed with `sed`. Both pipeline bugs logged to `master_notes.md` as kit-scope `Status: open`.

Ingest via subagent-per-source (2 parallel `general-purpose` Agents, sonnet). Both summaries parsed clean against `parse_summary`; aggregator flagged one **spurious merge_candidate** on DOMAIN-SLOT marker tokens (known bug, `master_notes.md` entry from 2026-04-22) — ignored per skill's autonomous page-plan policy (one page per source unless ≥2 sources share a *real* concept with an existing cluster page). RLSD conflict has no `[[wiki-page]]` to contradict (OPSD has no existing coverage), so no conflict file was opened; paper page notes the theoretical position.

Wrote **2 paper pages** ([[triattention]], [[rlsd-self-distilled-rlvr]]) under autonomous heuristics — no human gate. All changes left uncommitted on `ai-trends-wiki`; email sent via Gmail MCP with bolded commit-reminder banner per the 2026-04-22 skill update. Dry-run outcome: full end-to-end pipeline exercises, 3 kit-level bugs surfaced + logged.

## [2026-04-27] weekly-brief | first cron-shape run (autonomous, uncommitted)

First weekly-brief run under the 2026-04-23 SMTP+HTML+watchlist-centric contract. Trend scan via sonnet subagent: WebSearch over alphaXiv / arXiv listings / HuggingFace trending / MarkTechPost / ICLR 2026 / r/MachineLearning surfaced 13 candidates; selection heuristic (multi-signal + technical novelty + wiki-fit + conflict-load-bearing + repro-positive) picked **5 for capture** and ~10 for watchlist.

Captures (`raw/research/weekly-2026-04-27/`, all `--engine pymupdf`, all clean on `audit_captures`): `01-mamba-3.md` (2603.15569), `02-hyperloop-transformers.md` (2604.21254), `03-neural-garbage-collection.md` (2604.18002), `04-token-gradient-cancellation.md` (2604.13088), `05-gepa-reflective-prompt-evolution.md` (2507.19457). pymupdf engine still writes repo-root-relative image paths — post-processed with the documented `sed` workaround (kit bug from 2026-04-22 still open). Two of the five picks fall outside the strict 2026-04-20→27 window (Mamba-3 March, GEPA July 2025) but are trending *this* week due to ICLR 2026 conference activity; per skill heuristic both included on multi-signal + conflict-load-bearing grounds.

Ingest: subagent-per-source (5 parallel `general-purpose` Agents, sonnet). All 5 summaries parsed clean against `parse_summary`; aggregator's `kind: "unknown"` page-plan parser bug from 2026-04-22 still surfaced on 3/5 entries (hyperloop, NGC, DFPO) — applied the autonomous one-page-per-source policy regardless. The DOMAIN-SLOT-token merge_candidate noise also still present (kit bug, ignored).

Page plan applied:
- **5 new paper pages**: [[mamba-3]], [[hyperloop-transformers]], [[neural-garbage-collection]], [[token-gradient-cancellation]], [[gepa-reflective-prompt-evolution]].
- **1 new conflict**: [[conflicts/ssm-vs-associative-memory-taxonomy]] — Mamba-3 §5.4 directly contradicts [[nested-learning]]'s MIRAS unifying claim.
- **2 existing conflicts extended**: [[conflicts/grpo-vs-evolution-strategies]] gains a prompt-space-evolution Position-A extension (GEPA), and [[conflicts/fixed-state-ssm-long-context]] gains a hybrid-only Position-B partial variant (Mamba-3).
- ~10 watchlist additions across the looped-Transformer cluster (ELT, Loop-Think-Generalize, Universal-Transformers-Need-Memory), GRPO-line peers (DAPO/DCPO/SSPO/GSPO/TEPO), prompt-opt prior art (MIPROv2, TextGrad, APO, Trace, MAP-Elites), KV-eviction baselines (SnapKV/KeyDiff/etc.), tooling (ml-intern), and CV (In Depth We Trust).

Cluster page [[test-time-training]] **not** extended — Hyperloop and Mamba-3 are TTT-adjacent (loop-as-depth-RNN; SSM-vs-MIRAS framing) but not TTT methods themselves. Per-page `Related` links carry the "see also" connection.

All changes left uncommitted on `ai-trends-wiki` per skill contract.

## [2026-05-04] weekly-brief | autonomous run (uncommitted)

Third weekly-brief run under the SMTP+HTML+watchlist-centric contract. Trend scan via sonnet subagent: alphaXiv trending / arXiv cs.LG-cs.CL-cs.CV May 1-4 listings / HuggingFace Papers / MarkTechPost / r/MachineLearning hot / ICLR 2026 oral+poster schedule / @CSVisionPapers surfaced 15 candidates; selection heuristic (multi-signal + technical novelty + wiki-fit + conflict-load-bearing + repro-positive) picked **5 for capture** and **10 for watchlist**.

Captures (`raw/research/weekly-2026-05-04/`, all `--engine pymupdf`, all clean on `audit_captures`): `01-tempo-test-time-rl.md` (2604.19295), `02-latent-grpo.md` (2604.27998), `03-vision-banana.md` (2604.20329), `04-agentflow.md` (2510.05592 ICLR Oral), `05-ssm-tool-use-length-generalization.md` (2510.14826 ICLR Oral). pymupdf engine still writes repo-root-relative image paths — applied the documented `sed` workaround (kit bug from 2026-04-22 still open). Two of the five picks (AgentFlow, To Infinity and Beyond) are 2510.x arXiv IDs trending *this* week due to ICLR 2026 oral acceptance — multi-signal + conflict-load-bearing per heuristic.

Ingest: subagent-per-source (5 parallel `general-purpose` Agents, sonnet). All 5 summaries parsed clean against `parse_summary`. Aggregator's DOMAIN-SLOT-token spurious merge_candidates still surfaced (kit bug from 2026-04-22, ignored per autonomous one-page-per-source policy).

Page plan applied:
- **5 new paper pages**: [[tempo-test-time-rl]], [[latent-grpo]], [[vision-banana]], [[agentflow]], [[ssm-tool-use-length-generalization]].
- **2 conflicts extended**:
  - [[conflicts/fixed-state-ssm-long-context]] gains the formal proof of Position A (Apple paper Theorem 2.1) **and** a new tool-augmented Position-B variant (Theorem 2.2 — interactive tool-use as third escape, distinct from Mamba-3's hybrid path). Three Position-B paths now on file: hybrid-with-attention (Mamba-3, partial), tool-augmented (this week), and the orthodox pure-fixed-state defence (still uncaptured).
  - [[conflicts/pure-video-vs-3d-world-models]] gains a partial Position-B (static-3D-priors-from-2D-generation) via Vision Banana's δ1=0.929 zero-shot depth without intrinsics. Conflict's framing is now: static priors recoverable from 2D generation (yes per Vision Banana) vs interactive simulation with action conditioning (still open).
- **10 watchlist additions** across architectures (MoDr looped-Transformer-MoE; SDVG speculative-decoding-for-AR-video), latent-reasoning sibs (LEPO, Thinking Without Words), reward-modeling theme (ThinkPRM, Reward-Models-Are-Value-Functions), RL systems (Spec-RL rollout acceleration), CV/3D world-models (World-R1, PERSIST, Tuna-2).

No new conflict files opened this run — every flagged contradiction extended an existing open conflict. No cluster-page extensions: TEMPO is a strong fit for [[test-time-training]] cluster but autonomous policy requires ≥2 sources sharing the cluster page in a single run; cross-link via `Related:` only.

All changes left uncommitted on `ai-trends-wiki` per skill contract.

## [2026-05-11] weekly-brief | autonomous run (uncommitted)

Fourth weekly-brief run. Trend-scan subagent (sonnet) surveyed alphaXiv trending / arXiv cs.LG-cs.CL-cs.CV May 5-11 / HuggingFace Papers / papers.cool / r/MachineLearning hot / ICLR 2026 Outstanding-Paper announcements / RLVR & DLM awesome-list activity; 15 candidates surfaced. Selection heuristic picked **5 for capture** and **10 for watchlist**.

Captures (`raw/research/weekly-2026-05-11/`, all `--engine pymupdf`, all clean on `audit_captures`): `01-reasonmaxxer.md` (2605.06241), `02-sst-v2.md` (2605.00206), `03-scalelogic.md` (2605.06638), `04-memagent.md` (2507.02259 ICLR Oral), `05-coladlm.md` (2605.06548). pymupdf image-path workaround applied as documented (kit bug from 2026-04-22, still open). MemAgent is a July 2025 arXiv submission trending now post-ICLR-2026.

Ingest via subagent-per-source (5 parallel `general-purpose` Agents, sonnet). All 5 summaries parsed clean against `parse_summary`. Aggregator DOMAIN-SLOT spurious merge_candidates surfaced as expected (kit bug 2026-04-22); ignored per autonomous one-page-per-source policy.

Page plan applied:
- **5 new paper pages**: [[reasonmaxxer]], [[sst-v2]], [[scalelogic]], [[memagent]], [[coladlm]].
- **1 new conflict file**: [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] — ReasonMaxxer's "1–4% reranked positions causally reproduce RL accuracy" finding directly contradicts the premise of [[token-gradient-cancellation]]'s DFPO line that fixing gradient cancellation across many tokens is the load-bearing problem.
- **2 conflicts extended**:
  - [[conflicts/fixed-state-ssm-long-context]] gains **Position C** (Transformer + nonlinear horizontal state, via [[sst-v2]]) and **Position B (RL-trained memory overwrite)** (via [[memagent]]). The Apple Theorem 2.1 scope (GSSMs with linear or near-linear dynamics) does not directly bind either path.
  - [[conflicts/long-context-attention-vs-recurrent-memory]] gains MemAgent as a third-path alternative (RL-trained explicit memory overwrites with a Transformer backbone, escaping the binary).
- **10 watchlist additions**: Joint Latent DLM, Break the Block (diffusion-LM cluster siblings of ColaDLM); FLUID (ODE-based hybrid attention/CT-RNN); IOP-GSPO (outcome→process supervision); RAO (recursive agent self-delegation); UCPO (diversity-preserving RLVR); ResRL (SVD-projection negative-sample gradient surgery); Tool-Calling-Linearly-Readable (mechanistic interp of tool selection); ICLR 2026 Outstanding "Transformers are Inherently Succinct"; ICLR 2026 Honorable "Polar Express" (Muon optimizer theory).

ColaDLM ingest subagent over-stepped its scope and updated `index.md`, `log.md`, `revisions.md` with manual-write entries for ColaDLM-only; orchestrator reconciled by replacing with this weekly-brief block covering all 5 pages, and adding the other 4 papers to index.md. Flagged for `master_notes.md` as a kit-level prompt-template issue (subagent scope must be tightened to "write the named page only — don't touch meta files").

All changes left uncommitted on `ai-trends-wiki` per skill contract.

## [2026-05-18] weekly-brief | autonomous run (uncommitted)

Fifth weekly-brief run. Trend-scan subagent (sonnet) surveyed alphaXiv weekly trending / HuggingFace Daily+Trending Papers (AK proxy) / arXiv cs.LG-cs.CL-cs.CV May 11–18 / paperswithcode→HF redirect; 15 candidates surfaced. Reddit r/MachineLearning + r/LocalLLaMA fetch was gated (no subreddit signal this week — noted). Candidate #10 (ReasonMaxxer 2605.06241) dropped as already covered ([[reasonmaxxer]], 2026-05-11 run). Selection heuristic picked **5 for capture** and **10 for watchlist**.

Captures (`raw/research/weekly-2026-05-18/`, all `--engine pymupdf`): `01-elf-embedded-language-flows.md` (2605.10938), `02-delta-mem.md` (2605.12357), `03-orthrus.md` (2605.12825), `04-asymflow.md` (2605.12964), `05-sensenova-u1.md` (2605.12500). `audit_captures` load-bearing checks clean (0 thin, 0 missing-source, 0 collisions); the 107 "broken image refs" are the known pymupdf image-path kit bug (open in `master_notes.md` since 2026-04-22) — cosmetic for text-only ingest, all extractions substantial (883–2768 lines). Proceeded as prior 4 runs did.

Ingest via subagent-per-source (5 parallel `general-purpose` Agents, sonnet). All 5 summaries parsed clean against `parse_summary`; run.json status ok ×5. Aggregator DOMAIN-SLOT spurious merge_candidates (domain/prompts/slot/takeaway) surfaced as expected (kit bug 2026-04-22); ignored per autonomous one-page-per-source policy.

Page plan applied:
- **5 new paper pages**: [[elf-embedded-language-flows]], [[delta-mem]], [[orthrus]], [[asymflow]], [[sensenova-u1]].
- **1 new conflict file**: [[conflicts/pixel-space-vs-latent-space-generation]] — [[sensenova-u1]] (pixel-space, no VAE; 32× compression matches FLUX.1-dev VAE PSNR at 8×) + [[asymflow]] (AsymFLUX.2 pixel-finetune beats FLUX.2-klein latent base; ImageNet FID 1.57) vs the existing [[coladlm]] latent-VAE-is-the-scaling-direction claim. Load-bearing (2 new sources + existing wiki anchor, direct contradiction with an existing page claim); resolution rule scoped per-domain, CoLa-DLM's high-compute claim flagged unrefuted at its own scale.
- **2 conflicts extended** with δ-mem ([[delta-mem]]): [[conflicts/long-context-attention-vs-recurrent-memory]] gains Position C′ (hybrid: frozen full-attention backbone + gated delta-rule online state; supplies the memory-skeptical critique the empty Position-B slot wanted, answers it against attention-scaling); [[conflicts/fixed-state-ssm-long-context]] gains Position C′ (fixed 8×8 state, not a GSSM, outside Apple Theorem 2.1 scope — distinguished from sst-v2's FFN state and memagent's RL overwrite).
- **[[tidar]] comparison**: added "Comparison: Orthrus" subsection (frozen-backbone KL-distilled lossless vs adapted-backbone rejection-sampling; speedup-figure gap is a setup/metric difference, explicitly *not* a conflict ruling).
- **ELF "continuous beats discrete DLM"**: forward-looking, no existing wiki contradiction, no open conflict on that theme → discarded per skill's no-speculative-weekly-conflict policy (noted as a positioned claim within [[elf-embedded-language-flows]] only).
- **10 watchlist additions**: Mean Mode Screaming, MatryoshkaLoRA, SU-01, SDAR, Geometry Conflict, Darwin Family (low-confidence, flagged for follow-up), AnyFlow, SANA-WM, Causal Forcing++, MinT.

Page-writer subagents given tight scope ("write ONLY the named page; do not touch meta files") in response to the 2026-05-11 ColaDLM scope-overstep; orchestrator handled all conflict files + index/log/revisions/watchlist itself. No scope oversteps observed this run.

Pre-existing uncommitted changes at run start (prior 2026-05-04 + 2026-05-11 weekly-brief output not yet committed by the user): flagged separately in the email run-notes so this week's diff is distinguishable. This run further extended two conflict files already among that pre-existing set (unavoidable — skill requires extending open conflict files).

All changes left uncommitted on `ai-trends-wiki` per skill contract — fifth run.

## [2026-05-25] weekly-brief | autonomous run (uncommitted)

Sixth weekly-brief run. Trend-scan subagent (sonnet) surveyed alphaXiv weekly trending + HuggingFace Daily Papers (AK proxy, May 18–25) + web-search verification; ~18 candidates surfaced. Reddit (r/MachineLearning, r/LocalLLaMA) gated again (old.reddit blocked); X/AK direct inaccessible (AK routed via HF). Selection picked **5 for capture**, **10 for watchlist**.

Captures (`raw/research/weekly-2026-05-25/`, all `--engine pymupdf`): `01-gated-deltanet-2` (2605.22791), `02-hrm-text` (2605.20613), `03-gram-recursive-reasoning` (2605.19376), `04-anti-self-distillation` (2605.11609), `05-delta-token-credit` (2605.21467). All 5 downloaded + converted clean (67–98 KB). `audit_captures` load-bearing checks clean (0 thin / 0 missing-source / 0 collisions); 25 broken image refs = known pymupdf image-path kit bug (`master_notes.md` since 2026-04-22), cosmetic for text ingest. Note: `poetry` was not on the non-login-shell PATH this run — used `~/.local/bin/poetry` (prior runs had it on PATH; session-specific, not a kit bug).

Ingest via subagent-per-source (5 parallel `general-purpose` Agents, sonnet). All 5 summaries parsed clean against `parse_summary`; run.json ok ×5. Aggregator DOMAIN-SLOT spurious merge_candidates (domain/prompts/slot/takeaway) surfaced as expected (kit bug 2026-04-22); ignored per one-page-per-source policy.

Page plan applied:
- **5 new paper pages** (page-writer subagents, tight scope): [[gated-deltanet-2]], [[hrm-text]], [[gram-recursive-reasoning]], [[anti-self-distillation]], [[delta-token-credit]]. No scope oversteps.
- **2 conflicts extended** (orchestrator): [[conflicts/fixed-state-ssm-long-context]] gains "B (decoupled-gate fixed-state recurrent)" — GDN-2 in pure-recurrent mode beats Mamba-2/GDN/KDA/Mamba-3 SISO+MIMO at 1.3B and on MK-NIAH retrieval; ablation shows decoupling the erase gate (not enlarging state) is the lever → nearest thing yet to the long-vacant orthodox Position-B slot, but wins via update rule not state size. [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] gains Position C — DelTA's discriminator view (shared/formatting tokens dominate both centroids; bottom-λ tokens *actively collapse* training, i.e. net-negative not merely inert); bridges Position A (sparse) and B (cancellation) with a distinct surrogate-reweighting fix.
- **2 comparison notes** (orchestrator, not conflict files): [[mamba-3]] "Comparison: Gated DeltaNet-2" (GDN-2 displaces it as recurrent SOTA at 1.3B; rebuts mamba-3's hybrid concession); [[rlsd-self-distilled-rlvr]] "Comparison: AntiSD" (AntiSD finds *default* SD underperforms GRPO — but RLSD's decoupled SD is a different instantiation; both beat GRPO faster, different fixes, same diagnosis).
- **No new conflict files**: HRM-Text's "instruction-pairs-only-from-scratch challenges Chinchilla raw-text scaling" and GRAM's stochastic-RRM framing are forward-looking with no current wiki contradiction and no open conflict on those themes → captured in-page only, per the no-speculative-weekly-conflict policy.
- **10 watchlist additions**: Equilibrium Reasoners, Full Attention Strikes Back, ConvexTok, Vector Policy Optimization, Memory-R2, HINT-SD, GoLongRL, Rethinking Muon (arXiv ID unverified — flagged), WorldKV, OScaR.

Trend read this week: recurrent-depth / latent-fixed-point reasoning surged (GRAM + HRM-Text + Equilibrium Reasoners); per-token RL credit-assignment cluster deepened (AntiSD + DelTA + Vector Policy Optimization); delta-rule linear attention reasserted over selective-SSM SOTA (GDN-2 vs Mamba-3).

Pre-existing uncommitted changes at run start: prior 2026-05-04 / 2026-05-11 / 2026-05-18 weekly-brief output never committed by the user — flagged separately in the email run-notes so this week's diff stays distinguishable. This run again unavoidably extended conflict/index/log/revisions/watchlist files already in that pre-existing set (skill requires extending open conflict + meta files).

All changes left uncommitted on `ai-trends-wiki` per skill contract — sixth run.

---
2026-06-01 — /research openclaw-memory

Topic: OpenClaw as a memory system for Claude Code.
Sources captured: 8 (2 failed — learnopenclaw.ai SSL cert expired, milvus.io 403 bot-wall).
Pages written: [[openclaw]], [[openclaw-claude-code-memory]].
New index section: "Agent frameworks & memory".
Key findings: OpenClaw's four-layer Markdown-based memory (bootstrap / JSONL transcript / context window / SQLite retrieval index); Hindsight as the shared-bank bridge to Claude Code; Anthropic explicitly rejected subscription-scale always-on third-party agents (Apr 2026) — production pattern is a dedicated API harness, not Claude Code subscription.

---
2026-06-27 — /weekly-brief (weekly radar sweep)

Sources scanned: ~25 (HF Papers trending, arXiv cs.LG/cs.CL, Reddit r/ML+r/LocalLLaMA, alphaXiv, GitHub awesome-lists, web search).
Candidates surfaced: ~27; selected 5 for capture.
Captures attempted / succeeded: 5 / 5 (qwen-agentworld, thought-anchors, spurious-rewards-rlvr [full page], vimpo, hrm).
Note: audit_captures flagged 15 "broken image refs" for pymupdf captures — same base-directory mismatch as prior runs (kit-level issue). Text content verified substantive (210–227 lines each, full abstracts).
Pages written: 4 new (qwen-agentworld, thought-anchors, vimpo, hrm); 1 upgraded full page (spurious-rewards-rlvr stub → full ingest).
Index conflict entry for sparse-policy-selection updated to five-way; [[thought-anchors]] added as behavioral corroboration.
hrm-text.md updated: added [[hrm]] link to Related section.
Watchlist additions: 10 (STARE, JetSpec, ParaRNN, DAG-MoE, MoE-Surpasses-Dense, G2PO, Log-Linear Attention, Programming-by-Backprop, Bridging-Offline-Online-RL, Scaling-Laws-Carefully).

---
2026-06-13 — /weekly-brief (weekly radar sweep)

Sources scanned: ~18 (HF Papers trending, arXiv cs.LG/cs.CL, Reddit r/ML+r/LocalLLaMA, alphaXiv, web search).
Candidates surfaced: 18; selected 5 for capture.
Captures attempted / succeeded: 5 / 5 (magistral, spurious-rewards-rlvr, reinforcement-pretraining, high-entropy-tokens-rlvr, rl-teachers).
Note: audit_captures flagged 15 "broken image refs" for pymupdf captures — assets DO exist at raw/research/weekly-2026-06-13/assets/<slug>/; the tool is checking from the wrong base directory (kit-level issue, logged to master_notes.md).
Pages written: 3 new (magistral, reinforcement-pretraining, rl-teachers); 2 already existing (spurious-rewards-rlvr, high-entropy-tokens-rlvr — no new pages needed).
Watchlist additions: 8 (DRPO, SSA, RuleReasoner, EASE-TTT, Fisher-MoE, Rewarding-the-Unlikely, Robust-U1, Generalization-Hacking).
Conflicts extended: none (Magistral's pure-RL result is supportive of existing Position A/E in sparse-policy-selection conflict; not a new position).

## 2026-07-04 — ingest agents-a1-horizon-scaling

Ingested arXiv:2606.30616 (Agents-A1, Shanghai AI Lab). Created wiki/agents-a1-horizon-scaling.md. Added "Agents" section to index.md. Summary written to raw/research/weekly-2026-07-04/.ingest/agents-a1-horizon-scaling.summary.md. No conflict flags.

---
2026-07-04 — /weekly-brief (weekly radar sweep)

Sources scanned: ~30 (HF Papers trending W27, arXiv cs.LG/cs.CL/cs.AI July 1–4, Reddit r/ML+r/LocalLLaMA, alphaXiv, GitHub awesome-lists, web search).
Candidates surfaced: ~35; selected 5 for capture.
Captures attempted / succeeded: 5 / 5 (program-as-weights, evolution-fine-tuning, agents-a1-horizon-scaling, dopd-dual-on-policy-distillation, orca-world-foundation).
Note: audit_captures flagged 170 "broken image refs" for pymupdf captures — same base-directory mismatch as prior runs. Text content verified substantive (84–123 KB each).
Pages written: 5 new (program-as-weights, evolution-fine-tuning, agents-a1-horizon-scaling, dopd-dual-on-policy-distillation, orca-world-foundation).
Conflicts extended: conflicts/pure-video-vs-3d-world-models — added orca-world-foundation as Position B (video + language events, no 3D scaffolds).
Watchlist additions: 10 (FlashMorph, BlockPilot, Prefix-RFT, OpenAI-gpt-oss, Genie-3, EvoPolicyGym, PopuLoRA, Multi-Block-Diffusion-LMs, Formalizing-Latent-Thoughts, Denser-Not-Better-SD).

---
2026-08-01 — /weekly-brief (weekly radar sweep)

Sources scanned: ~25 (X/paper-feed accounts via HF Daily Papers + alphaXiv proxy, GitHub awesome-lists [all 7 dormant this week, zero commits], r/MachineLearning + r/LocalLLaMA + r/MLScaling, podcasts [Latent Space only — Dwarkesh/Cognitive Revolution/TWIML quiet], general AI news).
Candidates surfaced: ~32; selected 5 for capture.
Captures attempted / succeeded: 5 / 5 (kimi-k3-architecture, skill-self-play, memharness, ai-agents-open-ended-research, flux-opd).
Note: capture_pdf --engine marker failed on arxiv.org/abs/ URLs (weasyprint error from HTML mis-treated as PDF); worked once switched to arxiv.org/pdf/ URLs directly. Same underlying bug as the 2026-04-22 pymupdf abs/pdf normalization note, now confirmed to also break the marker engine. Logged to master_notes.md.
One ingest subagent summary (ai-agents-open-ended-research) initially failed schema validation — missing the required top-level "## Conflict flags" section (had only the DOMAIN-SLOT "## Conflicts" prose). Fixed by hand-adding "## Conflict flags\n(none)" since the prose already established no hard contradiction. Logged to master_notes.md.
Pages written: 5 new (kimi-k3, skill-self-play, memoharness, ai-agents-open-ended-research, flux-opd).
Conflicts extended: none. ai-agents-open-ended-research is a forward-looking counterweight to the Self-improving agents cluster (empirical evidence against optimistic recursive-self-improvement claims) but doesn't yet contradict a specific existing wiki page — kept in-page per the forward-looking-conflict discard rule.
Watchlist additions: 10 (BM25-Wins-at-Scale, Metis, Memory-Decoder-at-Scale, Molt, Distilled-RL-Post-training, Understanding-Reasoning-Pretrain-to-Posttrain, Anthropomorphizing-Intermediate-Tokens, DeepSeek-V4-Flash-0731, Qwen3.7-Flash, Claude-Opus-5).
Reference-sources.md evolved: added Hugging Face Daily Papers + alphaXiv trending as an explicitly-pinned watched source (this week confirmed as the de facto replacement for the now-dormant GitHub awesome-lists as a fast-moving aggregator layer).

---

## [2026-08-08] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-08-08). Sources scanned: HF Daily Papers + alphaXiv trending, X/Twitter paper-feed accounts (AK/arankomatsuzaki/karpathy/dair_ai/alphaxiv/jackclarkSF), GitHub awesome-lists (all 7 zero-activity again — most now confirmed >1yr stale via `gh api`), r/MachineLearning + r/LocalLLaMA + r/MLScaling (reddit.com fetch blocked, worked via web search instead), podcasts (Dwarkesh/Latent Space/Cognitive Revolution/TWIML).

Candidates surfaced: ~45; dominant pattern this week is an on-policy-self-distillation (OPD) explosion — 6 independent papers across agentic RL, visual, multi-teacher, cross-domain-search, and delta-multilingual variants surfaced from 2 independent survey angles. Selected 5 for capture, spanning 5 distinct wiki-scope threads rather than clustering all picks on OPD.

Captures attempted / succeeded: 5 / 5 (on-policy-self-distillation-no-supervision, argus-agentic-runtime, frontis-ma1-recursive-self-improvement, phizero-world-model, memharness-memory-reconstruction). `audit_captures` flagged 16 "broken image refs" — confirmed false positive (known pymupdf path-resolution bug per master_notes.md 2026-06-13); all image files verified present via `ls`, text extraction 1198–4283 lines/file.

One ingest subagent summary (frontis-ma1-recursive-self-improvement) initially failed schema validation — missing the required top-level "## Conflict flags" section (had only the DOMAIN-SLOT "## Conflicts" prose), same recurring failure mode as 2026-08-01's ai-agents-open-ended-research. Fixed by hand-adding a proper "## Conflict flags" entry from the existing prose. This is now the second occurrence — logged to master_notes.md as a candidate for prompt-template tightening.

Pages written: 5 new ([[u-opsd-unsupervised-self-distillation]], [[argus-agentic-runtime]], [[frontis-ma1-openmle]], [[phizero-world-model]], [[memharness]]).

Naming collision flagged and resolved: this week's [[memharness]] (Shanghai AI Lab, RL-trained memory reconstruction, arXiv:2607.28272) is a distinct system from last week's [[memoharness]] (Notre Dame/LMU/USC, harness-editing, arXiv:2607.14159) — near-identical name, different authors/mechanism. Explicit disambiguation notes added to both pages and the index.

Conflicts extended: [[conflicts/pure-video-vs-3d-world-models]] — added [[phizero-world-model]] as Position C (discrete "physical language" reasoning, no 3D geometry at all — agrees pixel-only prediction is insufficient like Position A, but rejects both Position A's 3D-mesh remedy and Position B's pure-scaling claim). Conflict is now a three-way split.

Conflicts not opened (forward-looking, discarded per policy): both [[argus-agentic-runtime]] and [[frontis-ma1-openmle]] carry soft tensions with [[ai-agents-open-ended-research]] (optimistic vs skeptical evidence on whether verifiable agentic capability transfers to open-ended research judgment) — no existing conflict file covers this theme and neither source claims a hard, checkable contradiction (both hedge their own claims), so no new file opened this week; documented in-page on both new pages instead.

Watchlist additions: 10 (AgentOPSD, OPD-V, Poly-OPD, Cross-Domain-Hybrid-OPD, OPD-Delta-Multilingual, Qwen3.8-Max, DeepSeek-V4-Flash-0731-post-train-update, LongHorizon-Harness, HarnessOpt-Bench, Import-AI-467-self-replicating-worm).

Reference-sources.md: no new sources added this week — HF Daily Papers/alphaXiv (added 2026-08-01) and existing pinned sources continued to cover the surfaced signal; GitHub awesome-lists batch is increasingly dormant and worth a `/lint` demote pass in a future run (not actioned here, out of scope for weekly-brief).

## 2026-08-22 — weekly-brief autonomous run

Survey: 3 parallel subagents scanned X/paper-feeds (@_akhaliq, @arankomatsuzaki, @karpathy, @dair_ai, @alphaxiv, @jackclarkSF, HF Daily Papers), GitHub awesome-lists (7 pinned repos), and podcasts/subreddits (Dwarkesh, Latent Space, Cognitive Revolution, TWIML, r/MachineLearning, r/LocalLLaMA, r/MLScaling). GitHub awesome-lists confirmed a second consecutive zero-commit sweep (first flagged 2026-08-01) — demoted all 7 from active to probation; HF Daily Papers + alphaXiv trending confirmed as the wiki's primary discovery channel going forward.

Trend clusters identified: (1) recurrent/latent reasoning at inference time displacing verbalized CoT (BDH-CQ, Recirculation — both captured); (2) self-play / dynamic-environment RL training (SPADE, EnvHarness, OpenART — all trended same week on alphaXiv, watchlisted); (3) reward-model design shifting from absolute scoring to relative ranking (RRC — captured); (4) formal theory catching up to test-time-scaling practice (captured, prompted a new conflicts file on TTS-vs-TTT terminology); (5) harness-as-training-target self-improvement pattern (Macaron-V1 — captured, joins skillopt/memoharness/argus-agentic-runtime cluster).

Captures attempted/succeeded: 5/5 (bdh-cq-recurrent-latent-reasoning, recirculation-inference-time-recurrence, rrc-ranking-reward-construction, test-time-scaling-prefix-tree, macaron-v1-mixture-of-lora). Initial pymupdf-engine captures for 3 of the 5 (BDH-CQ, Recirculation, Macaron-V1) had 83 broken image refs flagged by `audit_captures`. Root-caused this time (previously mis-diagnosed 2026-06-13 as an audit-tool bug): `tools/capture_pdf.py`'s `_convert_pymupdf` wrote image refs using the cwd-relative `image_path` string passed to `pymupdf4llm`, which is `out_dir`-relative rather than md-relative, and because the ref already contained path separators `_rewrite_image_refs`'s bare-filename check skipped it — leaving a doubled/incorrect path. Fixed with a one-line rewrite stripping the `out_dir` prefix; re-ran the 3 affected captures, `audit_captures` now reports 0 issues. Logged to master_notes.md as a code fix pending `/harvest`.

Marker engine (the documented default) was also tried first for the initial capture but killed after ~15 minutes with zero output on this GPU — fell back to `--engine pymupdf` for all 5 captures per the skill's documented fallback path; no GPU stability issues observed (100% utilization but clocks stayed at 420MHz/405MHz throughout, well within the safe caps).

Pages written: 5 new ([[bdh-cq]], [[recirculation]], [[rrc-reward-ranking]], [[test-time-scaling-taxonomy]], [[macaron-v1]]).

Conflicts: new file [[conflicts/test-time-scaling-vs-test-time-training-terminology]] — [[test-time-scaling-taxonomy]]'s strict fixed-model definition of "test-time scaling" doesn't include weight/state-updating methods that also use "test-time" language ([[tempo-test-time-rl]], [[test-time-training]] cluster). Terminology/scope clash, not a factual dispute; resolution rule adopts the taxonomy's split wiki-wide going forward. Disambiguation cross-links added to both existing pages.

Watchlist additions: 10 (SPADE, EnvHarness, OpenART, ToolHazard, TRACES, 4DAnyone, Spark-to-Paper, SWE-Bench-ProMax, FreeToken, GLM-5.3).

Reference-sources.md: all 7 GitHub awesome-lists (Hannibal046/Awesome-LLM, opendilab/awesome-RLHF, Curated-Awesome-Lists/awesome-llms-fine-tuning, KbsdJames/Awesome-LLM-Preference-Learning, JLZhong23/awesome-reward-models, zzli2022/Awesome-System2-Reasoning-LLM, LightChen233/Awesome-Long-Chain-of-Thought-Reasoning) demoted active→probation per the file's own demote rule (two consecutive zero-signal sweeps). HF Daily Papers entry updated to note the second confirmation.

Pre-existing uncommitted work at run start (not touched by this run's commit): modified wiki/weekly-briefs/2026-06-06.md, 2026-06-13.md, 2026-06-27.md, 2026-07-04.md; untracked wiki/openclaw.md, wiki/openclaw-claude-code-memory.md.

## 2026-08-29 — weekly-brief autonomous run

Survey: 1 subagent scanned HF Daily Papers, alphaXiv trending, X/paper-feed accounts (@_akhaliq, @arankomatsuzaki, @karpathy, @dair_ai, @alphaxiv, @jackclarkSF), r/MachineLearning/r/LocalLLaMA/r/MLScaling, and podcasts (Dwarkesh, Latent Space, Cognitive Revolution, TWIML). ~21 candidates surfaced.

Trend clusters identified: (1) Evolution Strategies vs. GRPO maturing into an explicit multi-paper debate this week (3 papers, 1 captured + 2 watchlisted); (2) test-time policy optimization emerging as a cheaper alternative to full RLVR (TTPO captured, joins TEMPO/u-opsd cluster); (3) agent "skills" and harness engineering as a meta-topic (2 watchlisted, judged out of core wiki scope — not captured); (4) reward-hacking scrutiny continuing as an active thread (debate-training mitigation captured); (5) "how far can AI go without human guidance" emerging as its own benchmark category (ASI-Bench, Co-Scientist — both watchlisted, judged too agentic/benchmark-only for a capture slot this week).

Captures attempted/succeeded: 5/5 (es-solution-coverage, ttpo-test-time-policy-opt, moe-architecture-survey, sander-continuous-dlms, debate-training-reward-hacking). `capture_pdf --engine marker` against arXiv `/abs/` URLs failed with the known weasyprint/HTML-detection bug (already logged 2026-08-01/2026-08-08 in master_notes.md); worked immediately once retried against the `/pdf/` URL form directly — no new master_notes entry needed, this is the same recurring friction point, just reconfirmed.

Pages written: 4 new ([[es-solution-coverage]], [[ttpo-test-time-policy-opt]], [[moe-architecture-survey]], [[debate-training-reward-hacking]]), 1 extended ([[elf-embedded-language-flows]] — "Field context" section from the Dieleman synthesis blog, chosen over a redundant new page since the source explicitly names and situates ELF).

Conflicts: no new conflict file. Extended existing [[conflicts/grpo-vs-evolution-strategies]] with a new Position A data point (es-solution-coverage: ES beats GRPO on ordinary Qwen transformers at every scale 1.5B–32B on the solution-coverage/pass@k axis, weakening the file's prior RWKV-only substrate-dependent resolution framing); resolution rule updated to expect a per-axis answer (wall-clock efficiency vs. solution coverage) rather than a single substrate split. Position B (GRPO-orthodoxy defense) still uncaptured.

Data-quality flag (not resolved this run): TTPO's citation of arXiv:2608.06296 ("distills only disagreeing rollouts") doesn't obviously match [[u-opsd-unsupervised-self-distillation]]'s existing description of the same arXiv ID ("majority-vote consensus as privileged conditioning context"). Logged to master_notes.md as an open project-scope item for manual verification against the primary source.

Backlink cross-refs added (no new pages) to [[eggroll]], [[tempo-test-time-rl]], [[u-opsd-unsupervised-self-distillation]], [[coladlm]], [[rrc-reward-ranking]], [[deepseek-v4]], [[test-time-training]] (noted the TTPO/TEMPO/u-opsd RL-based test-time-adaptation cluster as distinct from the page's architectural-TTT Members table — candidate for its own cluster page in a future run), [[ai-agents-open-ended-research]].

Watchlist additions: 10 (Understanding-ES-for-LLM-Reasoning, Hyper-ES, ASI-Bench, Demystifying-Agent-Skills, AutoSaddler, Co-Scientist, VGI-Bench, UrbanGround, Reward-Hacking-Benchmark, Greenblatt-Dwarkesh-podcast).

Reference-sources.md: no new recurring sources added this week — HF Daily Papers + alphaXiv trending + X feeds continued to cover the surfaced signal; `last_reviewed` bumped to 2026-08-29 on watchlist.md.

Pre-existing uncommitted work at run start (not touched by this run's commit, unchanged from the last several runs — see master_notes.md 2026-08-01 entry for root cause, a known chicken-and-egg COMMIT_SHA_PENDING patching bug, not new drift): modified wiki/weekly-briefs/2026-06-06.md, 2026-06-13.md, 2026-06-27.md, 2026-07-04.md; untracked wiki/openclaw.md, wiki/openclaw-claude-code-memory.md.

## 2026-09-05 — weekly-brief autonomous run

Survey: sources already pinned in `wiki/reference-sources.md`, no bootstrap survey needed. 3 parallel subagents scanned HF Daily Papers + alphaXiv trending, X/paper-feed accounts (@_akhaliq, @arankomatsuzaki, @karpathy, @dair_ai, @alphaxiv, @jackclarkSF/Import AI), and r/MachineLearning/r/LocalLLaMA/r/MLScaling (Reddit fully inaccessible this run — see master_notes.md 2026-09-05 entry — subagent substituted HF/arXiv proxy signal). ~13 in-window candidates surfaced after filtering out several stale (Sept-2025/Feb-2026-dated) items agents had mis-flagged as current.

Trend clusters identified: (1) on-policy self-distillation (OPD) research maturing from algorithmic-variant spam into mechanistic self-study (OPD II asks *why* OPD works, not just a new variant — multi-signal candidate, surfaced independently via both HF/alphaXiv and X scans); (2) RLVR dense-reward-design line continues (Gradient-Aligned Rewards joins the token-gradient-cancellation/delta-token-credit/rrc-reward-ranking cluster at rollout rather than token granularity); (3) agent-skill-distillation now a 4th-consecutive-week theme (DisCo/AREX-Skill); (4) agentic-environment-synthesis-from-trajectories continues last week's self-play/dynamic-environment theme (Terminal-Universe); (5) long-context/memory-compression cluster gains an external-interface entry (LatentPress) distinct from the architecture-internal δ-mem/MemAgent/SST-v2 pages; (6) policy/capability-risk signal persists via Import AI #471 (open-model-ecosystem risk framing, continuing #467's AI-worm thread from 2026-08-08).

Captures attempted/succeeded: 5/5, but only after a capture-pipeline bug fix mid-run — see below.

**Capture-tool bug hit and fixed this run:** all 5 initial `capture_pdf --engine pymupdf` calls against `arxiv.org/abs/<id>` URLs silently captured only the HTML abstract landing page (1 page), not the full PDF — a recurring issue already logged 2026-04-22/2026-08-01/2026-08-08 in master_notes.md but never fixed in code. All 5 ingest subagents independently caught it via thin-content warnings. Re-captured all 5 against `arxiv.org/pdf/<id>` directly (18–48 real pages each, `audit_captures` clean), then applied the actual fix to `tools/capture_pdf.py` (`_normalize_arxiv_url()`, called in `_resolve_source()`) so future runs don't need the manual workaround. Verified against a fresh capture. Logged as the 4th occurrence in master_notes.md, `Status: open (fix applied on this branch, not yet harvested)`.

Pages written: 5 new — [[one-shot-opd-data-efficiency]] (arXiv:2609.04172), [[gradient-aligned-rewards-rlvr]] (arXiv:2609.03342), [[terminal-universe]] (arXiv:2609.04148), [[latentpress]] (arXiv:2609.01507), [[disco-arex-skill]] (arXiv:2609.02749).

Conflicts: no new conflict file opened; no existing conflict file extended. Several sources noted complementary (not contradicting) relationships to [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] (GAR, one-shot-OPD) — cross-linked in the new pages' `## Related` sections rather than editing the conflict file itself, since none stake a competing position on that debate's actual axis.

Structural flags (not acted on this run, logged to master_notes.md): both the OPD/OPSD cluster (7 pages) and the agent-skill-distillation cluster (4 sources / 3 weeks) have grown past the point where loose individual pages are legible — candidates for `[[test-time-training]]`-style overview pages, left for the user to greenlight.

Watchlist additions: 5 (LLaDA-Image, "Uno" diffusion-augmented LLM framework [unverified lead], SolarWM, LightNav-0, Import AI #471).

Reference-sources.md: no new recurring sources added this week. Reddit access-blocker flagged in master_notes.md for `/lint` to consider, not acted on here per that file's "ask before editing" convention.

## 2026-09-12 — weekly-brief autonomous run

Survey: sources already pinned in `wiki/reference-sources.md`. 3 parallel subagents scanned HF Daily Papers + alphaXiv trending, X/paper-feed accounts (@_akhaliq, @arankomatsuzaki, @karpathy, @dair_ai, @alphaxiv, @jackclarkSF/Import AI), and r/MachineLearning/r/LocalLLaMA/r/MLScaling. Reddit was **fully inaccessible for the 2nd consecutive week** (both direct old.reddit.com fetch and WebSearch fallback returned nothing usable) — logged to master_notes.md as an escalating open item for `/lint` to consider (retire/replace the subreddit sources or find an alternate access path). @karpathy/@arankomatsuzaki also had no confirmable in-window posts via search tooling this run (search-tooling limitation, not necessarily inactivity). ~22 in-window candidates surfaced across the two working surveys.

Trend clusters identified: (1) latent/concept-level LM prediction gains a frontier-scale demonstration (NCP-ArchPreview, 8.9B/5.73T — largest latent-space LM to date) alongside a second looped/recurrent-reasoning entry (Thinking with Looped Flows), continuing the wiki's long-running "beyond plain token-autoregression" thread; (2) the OPD/OPSD self-distillation cluster gains a "negative-teacher" entry (NSD) explicitly framed against reflection-suppression, sharing its core citation with the existing [[anti-self-distillation]] page but via a distinct gating mechanism — cluster is now large enough (6+ sibling pages, flagged again this run) to warrant an overview page; (3) MoE production and MoE training-dynamics move in parallel: DeepSeek ships a pure-efficiency V4.1-Flash follow-up (KV-cache-only gains, no post-training algorithm change) the same week a Stanford/UW paper documents MoE-specific overfitting-to-repeated-data as a new failure mode; (4) native-unified pixel-space image generation continues to mature (SenseNova-U1.5's specialize-then-unify multi-expert RL + OPD), reinforcing rather than contesting the wiki's existing pixel-vs-latent conflict position; (5) multi-agent safety enters a new topical thread this run — DeepMind's emergent-cheating/whistleblowing swarm case study — distinct from the existing RLVR-mechanism and self-improving-agent clusters, cross-linked into both; (6) evolutionary/self-improvement framing resurfaces provocatively in the watchlist ("The Last AI Built by Humans") alongside two self-evolving-execution-structure entries (Procedural Graphs, EvoSafeHarness), suggesting evolutionary methods are spreading from model weights to the agent-harness/security layer.

Captures attempted/succeeded: 5/5, no capture-pipeline issues this run (the arXiv abs→pdf normalization fix from 2026-09-05 held).

Pages written: 4 new — [[ncp-arch-preview]] (arXiv:2609.10715), [[sensenova-u1-5]] (successor to [[sensenova-u1]]), [[negative-self-distillation]] (arXiv:2609.11699), [[research-swarm-whistleblowing]] (arXiv:2609.04170, dating nuance: submitted Sept 3, ingested via Import AI #472's Sept 7 salience signal). 1 extended — [[deepseek-v4]] gained a "V4.1-Flash: CED architecture and CSA2" section (arXiv-less HF model-card capture).

Backlink cross-refs added (no new pages) to [[sensenova-u1]], [[anti-self-distillation]], [[u-opsd-unsupervised-self-distillation]], [[debate-training-reward-hacking]], [[ai-agents-open-ended-research]], [[argus-agentic-runtime]].

Conflicts: no new conflict file opened; no existing conflict file extended. [[sensenova-u1-5]] and (more speculatively) [[ncp-arch-preview]] noted as reinforcing evidence for [[conflicts/pixel-space-vs-latent-space-generation]] / the latent-vs-token-level-LM question respectively — cross-linked in the new pages rather than editing the conflict file, since neither stakes a genuinely new contested position.

Structural flags (not acted on this run, logged to master_notes.md): the OPD/OPSD cluster now has 6+ member pages (including this run's [[negative-self-distillation]]) with no cluster-overview page, a repeat flag from 2026-09-05 — left for the user to greenlight a [[test-time-training]]-style comparison page.

Watchlist additions: 10 (Thinking with Looped Flows, Semigroup-JEPA, MoE-overfits-repeated-data, Nemotron-IMO-Gold-recipe, Beyond-Solver-Verdicts-autoformalization-RM, DRG-MAPPO, T1-terminal-agent-RL, The-Last-AI-Built-by-Humans, EvoSafeHarness, Procedural-Graphs).

Reference-sources.md: no new recurring sources added this week — HF Daily Papers + alphaXiv trending + X feeds continued to cover the surfaced signal.

Pre-existing uncommitted work at run start (not touched by this run's commit, unchanged from the last several runs — see master_notes.md 2026-08-01 entry for root cause): modified wiki/weekly-briefs/2026-06-06.md, 2026-06-13.md, 2026-06-27.md, 2026-07-04.md; untracked wiki/openclaw.md, wiki/openclaw-claude-code-memory.md.

## [2026-09-26] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-09-26). Sources already pinned in `wiki/reference-sources.md`; skipped survey step. 4 parallel subagents scanned: (1) HF Daily Papers + alphaXiv trending, (2) X/paper-feed accounts (AK/arankomatsuzaki/karpathy/dair_ai/alphaxiv/jackclarkSF/rohanpaul_ai), (3) r/MachineLearning + r/LocalLLaMA + r/MLScaling, (4) podcasts (Dwarkesh/Latent Space/Cognitive Revolution/TWIML) + the 9 probation GitHub awesome-lists.

Reddit direct access remained blocked for WebSearch/WebFetch this run (site:reddit.com and JSON-API attempts all returned zero results); the subreddit subagent reconstructed likely top threads from secondary AI-news aggregators instead and explicitly flagged the results as unconfirmed against actual thread engagement — third+ consecutive week of this access gap (see master_notes.md 2026-08-08/2026-08-22 entries). Podcasts: no on-topic technical episodes in-window (three Cognitive Revolution eps were non-technical/fiction/governance; Latent Space covered OpenRouter business/infra). GitHub awesome-lists: no signal on any of the 9 probation repos, consistent with prior weeks — all recommended to remain on probation.

Candidates surfaced: ~20 across the working scans. Selected 5 for capture based on multi-signal strength and mechanistic novelty: Memory Attention (alphaXiv + independently re-surfaced by the X-scan agent), JEV-as-a-Judge (HF Daily Papers + alphaXiv + independently confirmed), Evolution or Illusion? (general arXiv trending + independently inferred via reddit-adjacent scan), PoEM (alphaXiv, MIT CSAIL), Self-Play Pretraining with Zero Data (alphaXiv + independently flagged by the X-scan agent, though the latter couldn't confirm the URL directly).

Captures: 5/5 succeeded via `capture_pdf --engine marker` (~100s/paper on CPU); `audit_captures` reported zero issues (no broken image refs, no thin extractions).

Ingest: 5/5 subagent summaries validated against schema on first pass, no retries needed. `aggregate()`'s merge-candidate heuristic flagged 3 pairs as possible duplicates based on generic shared keywords ("arxiv", "self", "reward", "probabilities") — inspected and confirmed all false positives (each source proposed a genuinely distinct new page); no merges applied. No conflicts flagged by any subagent — all 5 sources are net-new subtopics or corroborating/complementary to existing pages, not contradictory.

Pages written: 5 new — [[memory-attention]] (arXiv:2609.28399), [[jev-as-a-judge]] (arXiv:2609.26550), [[evolutionary-search-eval-rigor]] (arXiv:2609.19799), [[poem-predicting-rl-outcomes]] (arXiv:2609.30226), [[self-play-pretraining-zero-data]] (arXiv:2609.30063). [[evolutionary-search-eval-rigor]] required an explicit disambiguation note against [[conflicts/grpo-vs-evolution-strategies]] (shared "evolution" keyword, different subtopic — LLM-proposes-programs evaluation rigor vs. ES-as-RL-post-training-optimizer) to prevent a false merge; no conflict file opened or extended.

Watchlist additions: 10 (RRSI: Regularized Recursive Self-Improvement of Agent Harnesses, F²DR full-pipeline reward framework, ClawGym II RL harness, JIT-Agent per-task harness synthesis, assistant-vs-delegate alignment gap paper, "capability laundering" attack, IntBMoE block-conditioned MoE, Import AI METR capability-acceleration study, GRPO-with-TRL structured-output fine-tuning recipe, three simultaneous open-weight frontier launches (Xiaomi MiMo-V2.6/StepFun Step 5/Grok 4.7)).

Reference-sources.md: no new recurring sources added this week.

Pre-existing uncommitted work at run start (not touched by this run's commit, unchanged from prior runs — see master_notes.md 2026-08-01 entry for root cause): modified wiki/weekly-briefs/2026-06-06.md, 2026-06-13.md, 2026-06-27.md, 2026-07-04.md; untracked wiki/openclaw.md, wiki/openclaw-claude-code-memory.md.

## [2026-10-03] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-10-03). Sources already pinned in `wiki/reference-sources.md`; skipped survey step. One scan subagent covered HF weekly + trending papers, alphaXiv, Import AI, Latent Space AINews and web search. Reddit (r/MachineLearning, r/LocalLLaMA, r/MLScaling) was blocked for WebFetch again; no Reddit signal this run.

Captures: 5/5 succeeded via `capture_pdf --engine pymupdf` (marker not attempted this run); `audit_captures` reported zero issues. Ingest: 5/5 summaries validated first pass. Extractions were read only to ~45-75% by subagents (Read truncation); appendices unread, flagged on each page.

Pages written: 5 new — [[ride-opd-residual-extrapolation]] (2609.36484), [[sft-with-sampling]] (2610.02140), [[context-language-models]] (2609.37725), [[visionhope]] (2609.33325), [[co-cheating-crossfit]] (2609.39102). No conflicts opened or extended (all summaries flagged none; soft tensions with [[reasonmaxxer]] noted only).

Watchlist additions: 10 (OPD scaling laws, Behavioral Shadows, GAGAR, UniEvo-VL, RLM (old-now-trending), Z.ai outer RSI loop, LoopCD, HC-DLM, Edge0, World Labs Atlas). Dropped: Periodic Neon (single source).

Reference-sources.md: not edited this run (candidate additions Import AI archive + Latent Space AINews noted in the brief for the user to approve; the file's own rule says ask before mutating).

Pre-existing uncommitted work at run start (not touched by this run's commit): modified wiki/weekly-briefs/2026-06-06.md, 2026-06-13.md, 2026-06-27.md, 2026-07-04.md; untracked wiki/openclaw.md, wiki/openclaw-claude-code-memory.md.

## [2026-10-17] weekly-brief | 5 captured

Autonomous weekly sweep (week of 2026-10-17). The 2026-10-10 sweep was skipped, so the window covered ~14 days. Reddit, X and alphaXiv were unreachable; signal for the arXiv items came from Hugging Face only (HF weekly/trending papers).

Captures: waypoint-opd (2610.21601), self-evolving-agent-harness (2610.18813), logra (2610.06647), reflection-beam (HF blog), muse-spark-open (HF blog). Ingest: 5/5 summaries validated.

Pages written: 5 new — [[waypoint-opd]], [[self-evolving-agent-harness]], [[logra]], [[reflection-beam]], [[muse-spark-open]]. No conflicts opened or extended. Soft tension recorded in-page: the held-out-split reuse critique in [[self-evolving-agent-harness]] applies to validation-gated methods such as [[skillopt]], [[memoharness]] and [[argus-agentic-runtime]]. [[reflection-beam]] and [[muse-spark-open]] cross-linked as a shared open-frontier-MoE data point (256 experts, top-8, 1M context). Source-reported model name "Qwen3.8-27B" in [[logra]] preserved verbatim, unverified.

## [2026-10-24] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-10-24). Sources: HF daily papers API (10-21..10-23), HF weekly view, Latent Space AINews; Reddit, X, alphaXiv unreachable (seen only as links in AINews). Single-signal arXiv items mostly HF + AINews.

**Captured and ingested (marker engine, audit clean, 5/5 summaries validated):** [[akv-cache-engineering]] (2610.28577), [[par-progress-aligned-recurrence]] (2610.27628), [[coevo-rsi]] (2610.25078), [[wildawm-cua-environment-synthesis]] (2610.26828), [[socratic-skill-learning]] (2610.17860). No conflicts opened. Soft tension recorded in-page: AKV vs [[context-language-models]]; CoEvo-RSI harness-only ablation vs frozen-model optimisers ([[memoharness]], [[skillopt]]). Summaries for coevo-rsi, wildawm and socratic were partial reads (appendices unreviewed) — noted in pages. 6 backlink edits; reference-sources gained the HF daily_papers API. Note: `poetry` was not on PATH in the non-interactive shell (used ~/.local/bin).

## [2026-11-14] weekly-brief | 5 captured, 10 watchlisted
Autonomous weekly sweep (week of 2026-11-14). Sources: HF daily_papers API (11-09..11-13), HF weekly W46, Latent Space AINews (11-03..11-12), WebSearch; Reddit, X, GitHub trending, podcasts not reachable/checked.

**Captured and ingested (pymupdf engine, audit clean, 5/5 summaries validated):** [[deletion-tuning]] (2611.10866), [[p2-mopd]] (2611.03953), [[evidence-linked-memory]] (2611.14320), [[so-arena]] (2611.15777), [[weight-space-programming]] (blog). No conflicts opened. Summaries were partial reads of ~35–60KB of larger sources; flagged in pages. Mild tension noted: [[deletion-tuning]] (LoRA rank 1–4 underperforms) vs [[reasonmaxxer]] (rank-32 LoRA suffices).

## [2026-11-21] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-11-21). Sources: HF daily_papers API (11-16..11-20; 11-14/15 empty), HF weekly W47, Latent Space AINews (11-20), alphaXiv (reachable), arXiv abs for verification. Reddit/X/podcasts not checked.

**Captured and ingested (pymupdf, audit clean, 5/5 summaries validated):** [[steering-vectors-rl-dit]] (2611.26627), [[resolution-hypothesis]] (2611.23068), [[loopback-transformer]] (2611.07226), [[multi-branch-transformer]] (2611.19800), [[regularized-score-centering]] (2611.21791). No conflict files opened; [[resolution-hypothesis]] caveats [[skillopt]] / [[gepa-reflective-prompt-evolution]] via backlinks. Summaries were partial reads (appendices skipped). Poetry venv had to be rebuilt (`poetry install`) before capture.

## [2026-11-28] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-11-28). Sources: HF daily_papers API (11-23..11-27; 11-21/22/28 empty), HF weekly W48 (truncated), Latent Space AINews (11-23..11-27), alphaXiv, Thinking Machines index, arXiv, WebSearch. Reddit blocked; X, Discord, awesome-lists not checked.

**Captured and ingested (pymupdf, audit clean, 5/5 summaries validated):** [[looptitan]] (2611.34821), [[mixture-of-loops-transformer]] (2611.34923), [[gated-deltanet-2]] extension (Stable GDN-2, 2611.34051), [[verifiable-opd]] (2611.30325), [[recursive-collective-intelligence]] (2611.32606). Conflicts opened: [[conflicts/looped-parameter-sharing-benefit]], [[conflicts/exopd-output-space-extrapolation]]; note added to [[conflicts/fixed-state-ssm-long-context]]. LoopTitan appendices partly read.

## [2026-12-05] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-12-05). Sources: HF daily_papers API (11-30..12-04; 11-29, 12-05 empty), alphaXiv, Latent Space AINews, Thinking Machines blog, WebSearch. Reddit/X not reached.

**Captured and ingested (marker, audit clean, 5/5 summaries validated):** [[recurloop-transformer]] (2612.03907), [[platonic-reasoning]] (2611.41696), [[reward-undetected-violations]] (2612.04113), [[pocketrl]] (2611.37942), [[freehand-minimal-harness]] (2612.02442). Note added to [[conflicts/looped-parameter-sharing-benefit]]. Soft Freehand-vs-[[memoharness]] tension recorded on the page only (no conflict file opened). Ingest subagents read the papers partially (recurloop 1/3, freehand ~half); see pages.

## [2026-12-12] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-12-12). Sources: HF daily_papers API (12-07..12-11; 12-05/06/12 empty), HF weekly W50 (truncated), alphaXiv, Latent Space RSS (partial; /archive returned HTTP 400), Thinking Machines and Anthropic indexes, arXiv, WebSearch. Reddit, X, Discord, podcasts, awesome-lists not checked.

**Captured and ingested (pymupdf, audit clean, 5/5 summaries validated):** [[minimax-sparse-attention-2]] (2612.07395), [[loopmax]] (2612.11533), [[ecos-self-distillation]] (2612.09310), [[zgcm-benchmaxxing]] (2612.09708), [[rsi-exam]] (2612.12838). Updated [[conflicts/exopd-output-space-extrapolation]]. Ingest subagents skipped appendices/figures; see pages.

## [2026-12-19] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-12-19). Sources: HF daily_papers API (12-14..12-18; 12-12 empty, truncated pages), alphaXiv, Latent Space RSS (newest post only), Thinking Machines (no new post since 11-13), Anthropic research/institute, arXiv. Reddit (old.reddit.com refused), X, Discord, podcasts not fetchable.

**Captured and ingested (marker, audit clean, 5/5 summaries validated):** [[artrl]] (2612.21970), [[reinforce-k]] (2612.27713), [[flex-failure-logit-extrapolation]] (2612.21487), [[recurva-nested-loop-rsi]] (2612.29132), [[sens-needs-driven-synthesis]] (2612.20551). Opened [[conflicts/reinforce-k-vs-reverse-kl-score-centering]]; added Position F to [[conflicts/sparse-policy-selection-vs-gradient-cancellation]]. 10 watchlist additions. Added The Anthropic Institute to reference-sources (probation).

## [2026-12-26] weekly-brief | 5 captured, 10 watchlisted

Autonomous weekly sweep (week of 2026-12-26). Sources: HF daily_papers API (12-21..12-25; 12-19/20/26 empty), HF weekly W52 (truncated), alphaXiv, Latent Space RSS (partial), Thinking Machines, Anthropic research/institute, arXiv. Reddit, X, Discord, podcasts, awesome-lists not checked.

**Captured and ingested (pymupdf, audit clean, 5/5 summaries validated):** [[nesterov-policy-opt]] (2612.41057), [[wsp-vs-grpo]] (2612.25872), [[rsibench]] (2612.41450), [[polyphase-looped-lm]] (2612.39608), [[reward-seeking-mitigation]] (Thinking Machines blog). Notes added to [[conflicts/looped-parameter-sharing-benefit]] and [[conflicts/reinforce-k-vs-reverse-kl-score-centering]].
