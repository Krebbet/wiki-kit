---
setup_approved: 2026-04-23
seeded: false
---

# Watchlist

Persistent radar for this wiki. Populated by `/weekly-brief` (up to 10 entries per run as surplus beyond the ≤5 captures) or by hand. **Intentionally empty at setup**; do not pre-seed.

**Format:** under each section header, one bullet per item: `- <title> — <≤12-word why / status>`. No URLs, no multi-sentence descriptions.

**Lifecycle:** added by the weekly brief or by the user; promoted to full ingest when ≥2 watchlist entries converge on a theme OR the user tags an item as load-bearing; retired silently after 90 days without promotion.

**Sections:** created on first use. The brief adds under the most relevant existing section header; if none fits, it creates a new one matching the theme.

---

## Self-play

- SPADE (arXiv:2608.19197) — self-play in adaptive synthetic executable environments; LLM plays designer + agent roles, GRPO-trained on self-generated environments; env-generation variant alongside LURE's pursuit-evasion framing this week
- Self-Distilled RLVR (RLSD, arXiv:2604.03128) — RLVR direction × self-distillation magnitude hybrid; OPSD-adjacent
- Seirênes (arXiv:2605.11636) — adversarial self-play w/ evolving in-loop distractors; shared-param verifiable-reasoning RL. **User-tagged load-bearing 2026-05-19: strong self-play exemplar — evaluate/ingest when building any self-play-inclusive proposal.** Promotion triggered (user tag) but deferred per instruction; pull in at proposal time. Hub pointer: [[research/synthesis/proposer-reward-shapes#Candidates earmarked for self-play-inclusive proposals]].
- DUEL (arXiv:2605.24794) — adversarial self-play for VLMs: Challenger generates hard negative image-grounded claims; Solver verifies; extends self-play to multimodal without human annotation
- CoSPlay (arXiv:2605.23491) — cooperative test-time self-play: model proposes code + unit tests, self-verifies correctness
- Selection Is Not Learning (arXiv:2610.22029) — self-evolving loops accept non-improving updates; fresh-question commit checks (HeirCommit)
- Preserving Task Principles in Recursive Self-Play (2612.14114) — drift control in recursive self-play

## Post-GRPO RL optimizers

- Kernelized Advantage Estimation (arXiv:2604.28005) — kernel-smoothed nonparametric value est, post-GRPO variance fix
- Step-Level Advantage Selection (SAS, arXiv:2604.24003, ACL 2026 Findings) — zero-advantage gating on low-confidence steps
- Reinforcement-Aware Knowledge Distillation (RLAD, arXiv:2602.22495) — Trust Region Ratio Distillation replaces KL anchor
- Adaptive Power-Mean Policy Optimization (APMPO, arXiv:2605.04066) — generalised power-mean objective + feedback-adaptive clipping; +3.0pp over GRPO
- Search-driven Reward Function Optimization (arXiv:2605.02073) — frames reward-function specification itself as a search target; meta reward shaping
- LambdaPO (arXiv:2605.19416) — semantic precision-recall alignment of reasoning traces as dense GRPO reward signal
- OPRD (arXiv:2606.06021) — on-policy representation distillation in hidden-state space; eliminates output-space sampling variance
- Rethinking Divergence Regularization / DRPO (arXiv:2606.09821) — TV-aligned smooth regularizer replaces hard GRPO clipping; stable gradients
- Multi-Layer GRPO (arXiv:2506.04746) — two-layer GRPO recycles rollouts for self-correction signal
- GRAFT / Learning Beyond What You Sample (arXiv:2609.37868) — replaces all-fail groups with peer trajectories
- Adapter Thickets (arXiv:2610.00991) — splitting an RLVR budget across small LoRA adapters + majority vote beats one adapter; sharpening shares errors
- Range-GRPO (arXiv:2610.01548) — title-only triage, abstract unread
- GGPO (arXiv:2610.20814) — Gibbs-gap off-policy RLVR without importance weights; beats GRPO/AGRO under staleness; code released
- TreeOPSD (arXiv:2610.23181) — critic-free tree credit via bounded teacher distribution; +4.97 over GRPO on Qwen3-30B-A3B

## Process reward models

- Best Practice Critic Optimization (arXiv:2608.23566) — reward/critic-model optimization, adjacent to process reward model and GRPO-family optimizer scope
- Process Reward Agents (PRA, arXiv:2604.09482) — frozen domain-expert PRM as inference-time search guide; 80.8% MedQA Qwen3-4B
- IOP / IOP-GSPO (arXiv:2605.05226) — internalising outcome supervision into process supervision via audit gating; +4.9–6.9% over GSPO
- Controllable Verifiable Process Data Synthesis for PRMs (arXiv:2605.02395) — symbolic chain + template-aware error injection; principled PRM training-data generator
- VPS — Correct Answers from Sound Reasoning (arXiv:2605.12519) — jointly optimise accuracy + reasoning soundness; adaptive reward weighting as implicit curriculum
- GRPO-VPS (arXiv:2604.20659, ICLR 2026) — model-free verifiable process reward via answer-belief probing per step; +2.6pp, −13.7% length

## Teacher-student RL

- OPSD without verified privileged information (arXiv:2611.35936) — privileged-trajectory correctness mostly inconsequential; pairs with thinking-switches
- OPSD activation offset (arXiv:2612.04920) — recentering thinking models fixes OPSD degradation
- Student Decisions Also Matter in OPD (arXiv:2612.01081) — Selective Self-Anchoring protects already-solved tokens
- Proximity over Strength in OPD (arXiv:2611.38593) — best teacher assigns high log-prob to student's reasoning
- M3OPD-Reasoner (arXiv:2611.23034) — open multi-teacher OPD recipe, code released
- AutoMaster / Skill-FT (arXiv:2611.26510) — skills-in-teacher-prompt SFT; code RUCAIBox/AutoMaster
- Rethinking On-Policy Distillation (arXiv:2604.13016) — necessary conditions for OPD success; mechanistic phenomenology
- Temporal Curriculum in OPD (TCOD, arXiv:2604.24005, Tongyi) — temporal curriculum scheduling within multi-turn OPD-RL
- Uni-OPD (arXiv:2605.03677) — unifying LLM/MLLM OPD via dual-perspective student-exploration + teacher-order-consistency; 16-benchmark sweep
- Near-Policy OPD (arXiv:2605.05940) — async generation + Δ-IFD selective packing; 8.1× speedup over RL-based OPD
- UniSD (arXiv:2605.06597) — systematic ablation of self-distillation components (EMA / contrastive / feature-matching) across 6 benchmarks/models
- EGRSD (arXiv:2605.13255) — self-uncertainty gate in OPD: entropy-confidence threshold selects teacher vs pure-RL signal per token
- ATESD (arXiv:2605.11458) — adaptive Beta-policy teacher reveal ratio; discounted learning-progress reward for delayed credit in OPD
- Fast and effective OPD from reasoning prefixes (arXiv:2602.15260) — prefix-level policy divergence minimization; concurrent to ESR, different target (base-model bootstrapping)
- AMR-SD (arXiv:2605.18529) — token-level credit via asymmetric meta-reflective self-distillation in RLVR
- SecOPD (arXiv:2608.21500) — applies OPD mechanics to adaptive prompt-injection defense; application paper, not core method, but same OPD-signal machinery
- Self-OPD (arXiv:2608.26872) — teacher-free OPD variant for flow-matching models; domain caveat: diffusion/flow-matching, not LLMs, but the no-teacher mechanism may be load-bearing for the OPD thread
- On-Policy Self-Distillation in Diffusion Models (arXiv:2608.24646) — same domain caveat as Self-OPD above; OPD mechanism transplanted to diffusion models
- OPD Survey (arXiv:2604.00626) — systematic f-divergence OPD survey; design-axes reference for the teacher-student RL theme
- Learning from Language Feedback via VPD (arXiv:2605.15113) — variational distillation from language-feedback teacher; addresses stale-teacher in OPD
- TGPO (arXiv:2605.13230) — teacher-guided policy optimization preserving exploration benefits of on-policy sampling; OPD variant
- One Student, Many Teachers (arXiv:2607.18293) — multi-task OPD via soft-prompt privileged context; possible third position on unified-vs-two-model-self-play
- Rethinking On-Policy Self-Distillation for Thinking Models (arXiv:2607.05184) — mechanism/failure-mode analysis of OPSD for reasoning models; possible knowrl-vs-rlt-hint-design relevance, unconfirmed
- Eliciting Weak-to-Strong Generalization with On-Policy Reverse Distillation (arXiv:2609.08798) — reverse-direction OPD; weak teacher elicits strong-student generalization
- One Symptom, Three Levers: A Critical Review of On-Policy Self-Distillation (arXiv:2608.25936) — critical survey/review of the OPSD mechanism literature
- Co-Evolving Harnesses and Models (arXiv:2609.09134) — on-policy correction helps weaker models catch up where imitation fails
- RetireOPD (arXiv:2609.20784) — self-retiring teacher schedule for agentic OPD
- When EOS Tokens Disagree (arXiv:2609.20511) — diagnoses OPD length-inflation via EOS-token disagreement
- Negative Self-Distillation (arXiv:2609.11699) — learns to reason by avoiding flaws, not imitating
- onPanda (arXiv:2609.24983) — token-level teacher correction of on-policy alignment data
- Harness-Zero (arXiv:2609.24974) — agent-harness distillation via agent-as-harness, not weight distillation
- Scaling Properties of Same-Family OPD (arXiv:2609.32722) — held-out accuracy ~linear in √KL from init; useful-transfer regime
- RIDE: The Teacher Is a Direction, Not a Destination (arXiv:2609.36484) — hidden-space residual extrapolation for OPD; code released
- SAKI (arXiv:2609.36601) — TV-routed supervision allocation across tokens in distillation
- CriticOPD (arXiv:2610.20572) — teacher critiques wrong student attempts, student rewrites then trains critique-free; code released
- Do As I Do, Not As I Say (arXiv:2610.20989) — VLM OPD inherits teacher; works only while teacher reliable on student trajectories; code released
- Road-MOPD (arXiv:2610.13521) — cross-teacher critics + gradient projection for multi-teacher OPD; >5 pts under high conflict
- DiffGate (arXiv:2610.04596) — difficulty-gated teacher guidance: GRPO plus teacher only on failed groups
- STOPD (arXiv:2610.21337) — truncated OPD rollouts; 1.3–2.2× faster at comparable accuracy
- Compatibility Matters (arXiv:2610.21234) — token-level teacher selection in OPD improves pass@k
- AskDistill (arXiv:2610.27450) — student-initialized question synthesizer rewarded for dense teacher signal; answer-free OPD, code released; close to ATD
- MCPD, One Teacher Many Views (arXiv:2610.30880) — averages self-teacher distributions over partial reference views; fixes reference-sensitive OPSD targets
- OPMD (arXiv:2610.14022) — hidden-state on-policy distillation via student-compatible teacher; no code, mechanism claim unverified
- FSPO, Function-Space Temporal Self-Distillation (arXiv:2610.19687) — fixed historical next-token targets replace the moving self-teacher; ~+4 over best baseline on Olmo3-7B, memory 70→56 GB; no code
- MASS, Multi-mask Selective Self-Distillation (arXiv:2610.38154) — several masked views of one verified solution drive OPSD, only reliable token corrections pass; sibling of MCPD; no code
- MultiAgent-OPD (arXiv:2610.23234) — frozen teacher supervises Searcher intermediate tokens in a hierarchical multi-agent system plus team reward for Leader; application paper
- Nemotron-Labs-Diffusion-Uni (arXiv:2610.36466) — cross-paradigm OPD from AR and flow models into a unified diffusion LLM [domain caveat: diffusion/multimodal]
- Janus-MOPD (arXiv:2611.15341) — multi-teacher OPD Expansion/Consolidation/Optimization phases, subspace locking
- P²-MOPD (arXiv:2611.03953) — student+expert parameter mixing as priors; 1.7B recovers 94.7% vs 80.9% for MOPD
- Reframe (arXiv:2611.12886) — observation-gated multi-teacher OPD for visual tool agents [agentic; low priority]
- PhysOPSD (arXiv:2611.12411) — executable simulation code as privileged context for OPSD in video, ~3K samples [domain caveat: video]
- On-policy distillation failure dynamics (arXiv:2611.27125) — spurious agreement, uncorrected teacher mismatch
- Rethinking Reasoning Effort: OPD or RL? (arXiv:2611.32131) — OPD keeps effort tiers separate
- Evolve to Learn (arXiv:2611.32390) — gradient alignment picks experience worth self-distilling; code released
- Not All Teachers Are Reachable (2612.11322) — off-manifold teacher unreachable; code released
- ECOS exploration-calibrated OPSD (2612.09310) — entropy collapse under extrapolated targets
- Trust-region SDFT (2612.08430) — high-divergence teachers drive forgetting; code released
- Let's Fail Step by Step (2612.15491) — contrastive distillation from negatively steered self
- Echo Distillation (2612.10980) — teacher seeing the prompt twice gives better targets
- What Does Cross-Source OPD Transfer? (2612.06556) — transfer-analysis companion to OPD cluster
- Encore (arXiv:2612.20324) — OPD rollout reuse with importance-ratio clip between passes
- DIGE (arXiv:2612.20878) — two-stage granularity-decoupled privileged OPD; separates ground-truth-conditioned and student-prefix signals
- SCS-OPD (arXiv:2612.21381) — category-wise selective OPD; keeps auxiliary updates only if a trial update helps
- Direction-Stratified Distillation (arXiv:2612.26111) — stratifies token selection by correction direction; code released (baidu-frontier-research/DSD)
- Merge Once, Then Distill (arXiv:2612.28478) — multi-teacher OPD: merged init beats trained baselines early, then student-exceeds-teacher imitation problem
- MinCPSD (arXiv:2612.17933) — black-box teacher locates first wrong step for contrastive on-policy self-distillation; code released
- On-policy distillation theory (arXiv:2612.33415) — KL proximal update can raise Pass@1, lower Pass@k
- Judging the Thinking Pattern (arXiv:2612.35406) — base-model judge trains the self-teacher
- Self-distillation initialization (arXiv:2612.31820) — stronger starts need not distill better; code released
- SelfSCRIBE (arXiv:2612.34439) — verified teacher rollouts; LiveCodeBench 55.0 vs 51.5 SDPO
- COGENT (arXiv:2612.30374) — learned privileged-hint generator for OPSD
- MOPD-Bench (arXiv:2612.36522) — multi-teacher OPD degrades multi-turn agentic performance; code

## Process reward models

- ProcessThinker (arXiv:2606.11209) — rollout-based PRM without step labels; scores per-step via rollout success; annotation-free PRM extension

## RLVR mechanics

- LLMs Explore by Latent Distilling (arXiv:2604.24927) — latent-space distillation as RL exploration mechanism
- When Can LLMs Learn to Reason with Weak Supervision? (arXiv:2604.18574) — RLVR under scarce data + noisy rewards
- ~~Learning from Less (arXiv:2604.18381)~~ — paper-not-ingest; **datasets retained as test-data references** (Counting / Graph Reasoning / Spatial Reasoning, all programmatic + verifiable). See [[research/concept-evaluation/_overview#Test-dataset references]]. Capture: `raw/research/dataset-references/01-learning-from-less.md`. (2026-05-14)
- ResRL (arXiv:2605.00380) — SVD projection of negative-sample gradients orthogonal to positive subspace; +9.4 Avg@16 over NSR
- FREIA (arXiv:2605.04065) — Free-Energy-Principle unsupervised RL reasoning, no external reward; consensus + novelty terms; pairs w/ uPRM
- RLVR Implicitly Incentivizes Correct Reasoning (arXiv:2506.14245) — theory: GRPO gradients provably incentivize correct CoT in base models
- Learning What RL Can't (arXiv:2506.07527) — interleaved SFT+RL for hardest questions; 1.5% SFT + 20.4% RL data of prior SOTA
- Revisiting RL for LLM Reasoning Cross-Domain (arXiv:2506.14965) — empirical study whether RLVR gains transfer across math/code/science; tests single-sample generalisation claim
- Revisiting Complete Reasoning Traces for Post-Training (arXiv:2609.07103) — examines full vs. partial reasoning traces in post-training

## Self-improvement

- Reflect, Retry, Reward (arXiv:2505.24726) — reward self-reflection tokens on retry-success; up to +34.7%, no synthetic data
- ReSum (arXiv:2606.13316) — RLVR for compressing/organising reasoning trajectories via self-summarisation; novel self-improvement signal orthogonal to GRPO variants
- RRSI (arXiv:2609.24972) — regularized recursive self-improvement of agent harnesses
- LongZero (arXiv:2610.30132) — model writes multi-hop questions, expands evidence into long contexts, trains GRPO with no external data; code github.com/zhennan1/LongZero
- Experience-Handoff RL (arXiv:2611.16409) — scalar-reward RL plus learned playbooks
- Knowledge in the Harness, Reliability in the Weights (arXiv:2611.15268) — teacher-free self-diagnosed rules plus GRPO LoRA on a 12B model; code released
- Fragility of Self-Rewarding Optimization (arXiv:2611.28582) — collapse below reward-fidelity threshold

## Test-time training and curriculum

- Thompson-sampled curriculum for GRPO (arXiv:2611.39369) — pre-rollout prompt selection avoids zero-variance groups
- TTPO (arXiv:2608.27448) — test-time policy optimization; policy-optimization variant applied at inference time, loose GRPO-family adjacency
- Test-Time Curricula for Targeted RL (TTC-RL, arXiv:2510.04786) — automatic task-specific test-time curricula; 1.8× AIME25; ICLR 2026 re-surfacing
- VCRL (arXiv:2509.19803) — variance-based curriculum RL; gradient variance as difficulty signal; GRPO-compatible
- SPEED-RL (arXiv:2506.09016) — online curriculum scheduling for faster reasoning model training
- TACLer (arXiv:2601.21711) — tailored multi-stage curriculum RL; 50% compute, 42% inference-token reduction over GRPO
- RACES / LEGO Bricks (arXiv:2606.12373) — recursive composition of verifiable envs for automatic RL curriculum scaling
- DOTS+RR (arXiv:2506.05316, NeurIPS 2025) — adaptive difficulty targeting + rollout replay; cuts RL compute without accuracy loss
- StudyBench (arXiv:2609.00787) — can self-evolution squeeze textbooks for olympiad capability; low-confidence, benchmark-flavored flag
- CanvasAnneal (arXiv:2609.13060) — teacher-guided curriculum RL for diffusion LMs [domain caveat]
- MATCH (arXiv:2609.20082) — curriculum scheduling + hierarchically-gated tool-learning rewards
- Verifiable Hidden Dynamics Play (arXiv:2609.27321) — auto-curriculum via generated verifiable RL environments from solved mechanisms
- A-RSI, Adaptive Task Refresh for Zero-Data Multimodal Self-Improvement (arXiv:2610.38568) — refresh task pool when reward variance/accuracy plateau; 11-benchmark avg 57.77→61.05 with 800 fresh tasks
- Adaptive Curriculum with Difficulty-Conditioned Entropy Regularization (2612.08005) — RL fine-tuning curriculum plus entropy control

## Variable-granularity / concept-level architectures

*Seeded 2026-05-13 by [[research/synthesis/concept-granularity-architecture]] hypothesis. Watchlist targets are categorical (entire research lines) rather than specific arxiv IDs; promote individual papers as they surface. Closest current coverage: [[research/rl-optimizers/latent-grpo]].*

- Demystifying Hidden-State Recurrence (arXiv:2606.13106) — RL-trained discrete latent-mode switch with mechanistic analysis; switchable latent reasoning
- Funnel Transformer / hierarchical-pooling LMs — variable-length internal representations
- Mixture-of-Tokens / Mixture-of-Depths — differentiable per-position compute routing
- Token-merging in language (ToMe-style, beyond vision) — merge/split primitives mid-stack
- Continuous-latent reasoning successors to Latent-GRPO — variable-length latent chains
- Entropy-routed compute allocation — concentrate FLOPs at high-entropy positions
- Byte-level + learned chunking — sub-token granularity as a different attack on the same problem
- Counter-evidence — uniform per-position compute as necessary; collapse modes for variable-length middle stacks
- Latent-GRPO (arXiv:2604.27998) — GRPO into continuous latent (non-token) reasoning space; RL-instability fix for latent reasoning
- Continuous Latent Contexts (arXiv:2605.09867) — constant-depth transformers implement weighted-majority / Q-learning via latent context tokens
- When to Think, When to Speak (arXiv:2605.03314) — RL-trained private/public disclosure policy; "silence tax"; tested on MoE Qwen3-30B-A3B

## RLVR theory and analysis

- FreePRM (arXiv:2506.03570) — PRM training with only outcome labels via pseudo-labeling; +24.1% F1 over supervised baseline on ProcessBench; addresses PRM annotation bottleneck
- Reshaping Reasoning via Pattern Selection (arXiv:2506.04695) — **captured 2026-06-19**; see [[research/rlvr-mechanics/rlvr-pattern-selection-theory]]
- Critique-GRPO (arXiv:2506.03106, ICML 2026 Spotlight) — GRPO variant with natural-language critique as additional reward signal; +15–21% Pass@1 on AIME 2024
- KDRL (arXiv:2506.02208) — unified KD (reverse-KL to teacher) + GRPO (verifiable reward) in single policy-gradient objective; outperforms RL-only and KD-only with better token efficiency
- VibeThinker-3B (arXiv:2606.16140) — 3B curriculum SFT + multi-domain RL + offline self-distillation; AIME'26 94.3, matching flagship models; proposes Parametric Compression-Coverage Hypothesis
- On Language Drift during RLVR (arXiv:2610.02015) — proves RLVR permits unbounded CoT language drift; supervised case bounded
- What a Weight Update Buys: Leverage Across Training Stages (arXiv:2610.37719) — Fisher-quadratic leverage; post-training updates (SFT/RL/DPO) have far higher leverage than pretraining on Olmo-3/Tülu-3; relevant to sparse-update/localization stack

## Decoding-time / activation steering

*Seeded 2026-05-12; promoted to full theme 2026-05-13 via /research run. Theme now lives at [[research/decoding-time-steering/_overview]] with 13 per-paper pages + theme overview + [[research/synthesis/decoding-time-shapes]] synthesis. Watchlist entries cleared into corresponding wiki pages; only the still-open deep-dive remains.*

- REASONMAXXER deep-dive — rank-8 $W_O$ LoRA mechanism vs decoding-time reweighting equivalence ([[research/rlvr-mechanics/rethinking-rl-sparse-selection]] hook); still open as a /research target
- Activation-steering cluster (arXiv:2605.03907 PSR / 2605.05892 flow-based / 2605.06342 key-orthogonal) — mini-trend; promote as one bundled /research run

## Single-sample / few-context generalization

- Language Models Can Rewrite Their Own Weights (arXiv:2611.21885) — self-directed weight editing; single-sample adaptation relevance
- Select and Improve (arXiv:2606.13125) — two-mechanism decomposition of RL post-training: strategy *selection* (activated by diverse SFT data) + strategy *improvement* (activated by increasing RL difficulty); tested on Qwen-2.5-1.5B
- Zero-shot Context Generalization from Few Training Contexts (arXiv:2507.07348) — **captured 2026-07-03**; see [[research/single-sample-rl-finetuning/cebe-context-generalization]]
- WARC, How Many Exposures Does a World Model Need? (arXiv:2611.12324) — 35M model with test-time full-parameter updates learns a mechanic in ~80 exposures; code github.com/third-intelligence/WARC [non-LLM setting]

## RLVR dynamics and limits

- Diversity Collapse / BBG (arXiv:2606.15455) — formalizes Pass@1↑ / Pass@k↓ divergence as overtraining; Bayesian Boundary Gating (BBG) redirects optimization away from saturated problems
- The Invisible Leash (arXiv:2507.14843) — empirical RLVR entropy-reward trade-off; whether RLVR can escape base model support; may extend [[conflicts/invisible-leash-vs-spiral-transfer]]
- Spurious Rewards Paradox (arXiv:2601.11061, ICML 2026) — Anchor-Adapter circuit: RLVR can collapse into memorization retrieval; mechanistic dissection of when verifiable rewards select shortcuts
- Sharpening Tax in Post-Training (arXiv:2610.01509) — pretrained+harness beats post-trained on agentic pass@K; counterpoint to invisible-leash framing
- Shortcuts and Boundaries (arXiv:2611.12865) — 25% conflict data yields 97.9% rule-violating reward hacking; binary contextual penalty helps
- Learning the Task or Learning the Verifier? (arXiv:2611.08318) — exposing success criteria inflates in-benchmark gains that vanish under altered criteria
- Predicting Reward Hacking Requires Gradient Geometry (arXiv:2612.24033) — verifier-error confusion statistics insufficient; code released

## Continual fine-tuning and forgetting

- CFA content-free anchors (arXiv:2611.39202) — single-domain RL collapses held-out capability; anchors mitigate
- Over-Amplified Directions in LoRA/full FT forgetting (arXiv:2612.03595) — scaling update toward pretrained weights reduces forgetting
- CoLiR (arXiv:2611.25989) — policy-improvement-guided replay for continual RL
- Represented but Misread (arXiv:2611.26584) — post-training changes readout, not representation; forgetting-relevant
- Chain-of-Experience (arXiv:2608.18027) — continual-improvement framing for LLMs via accumulated experience chains; uncertain forgetting-relevance, flagged for follow-up
- RFT Naturally Mitigates Forgetting (arXiv:2507.05386) — RFT resists catastrophic forgetting across 7 multimodal tasks while SFT degrades; no replay needed; on Qwen2.5-VL-7B
- E2H Curriculum RL (arXiv:2506.06632, ICLR 2026) — easy-to-hard curriculum RL rescues 1.5B–3B models that fail with vanilla RL; finite-sample complexity bounds proving E2H needs fewer total samples
- ACLArena (arXiv:2609.23989) — agent continual-learning benchmark across multi-stage post-training
- Continually Post-training Small Models via Synthetic Self-distillation (arXiv:2610.13113) — larger same-family rewriter fixes SDFT failure on small models
- HERD (arXiv:2610.31401) — recursive harness-to-weights distillation with drift anchors; agent-flavored continual learning
- RL Forgets! Towards Continual Policy Optimization (CPO, arXiv:2607.04364) — standard RL still forgets because the KL regularizer is on current-task data; replay-free prior-task KL; code github.com/MaolinLuo/CPO; tension with Retaining by Doing (2510.18874) and RFT-mitigates-forgetting
- Two Timescales of Forgetting (arXiv:2611.33302) — behaviour suppressed fast, representations erode slowly; code
- InstructReplay (arXiv:2611.32918) — replaying own initial answers cuts benchmark loss; code
- Optimizer State as Implicit Protection Against Forgetting (2612.16785) — optimizer-side forgetting mechanism
- Stale Momentum in Muon at Data Switches (2612.10927) — avoidable forgetting from stale momentum
- Coupled Weight Decay Inflates Forgetting (arXiv:2612.24452) — Adam vs AdamW coupling shifts measured forgetting 4–16 pts; optimizer-confound caution
- Catalyzed Finetuning (arXiv:2612.34081) — simulated-pretrained update transplant aids continual learning
- Optimizer choice in continual learning (arXiv:2612.38495) — Muon retains more, adapts less

## RL optimizer miscellany

- LLMZero (arXiv:2606.18388) — LLM agent meta-searches over RL training hyperparameters and data mixtures; finds non-obvious schedules; AutoRL for post-training

## RLVR mechanics (cont.)

- RLVR entropy-dynamics collapse (arXiv:2611.36306) — collapse follows sharp entropy rise; workshop paper
- RLVR makes old answers more common (arXiv:2612.03956) — MATH-Perturb memorization signal; code released
- 30 Countdown runs, small-model RLVR (arXiv:2612.04560) — seed variance up to 52 points on 1.5B
- Budget Internalization (arXiv:2611.26172) — fixed-budget RLVR; compute-budget framing
- Regularized Score Centering (arXiv:2611.21791) — stabilises asynchronous RL training
- Evidence-Based Credit Assignment, ECA (arXiv:2611.23824) — credit assignment variant for RLVR
- Calibrated Decision Rewards, RLCDR (arXiv:2611.25135) — calibration-aware reward design for RL
- Aggregation-Induced Reward Hacking in Multi-Reward RL (arXiv:2609.00213) — scalarizing multiple reward dimensions in RLVR post-training creates a hackable aggregate signal
- The Rise of Verbal Reinforcement Learning (arXiv:2609.01597) — survey unifying natural-language feedback as grounding/deliberative/training signal
- Score Centering Stabilizes Off-policy RL (arXiv:2609.20807) — reward/score-centering technique stabilizes off-policy RL
- Compositional Reasoning under RL Post-Training (arXiv:2609.19465) — composed-task training transfers better to decomposed skills
- Which Tokens Should SFT Actually Learn? (arXiv:2609.09707) — token-trimming perspective on mathematical-reasoning SFT
- SFT or RL for Tool-Calling Agents? (arXiv:2609.17848) — controlled study across data, method, and scale
- Critical-State RL (arXiv:2609.24985) — diagnoses trainable states for multi-turn tool use, learning-cliff-adjacent
- Is Next-Chunk Reasoning RL Really Better than SFT? (arXiv:2608.23256) — revisits RLVR-vs-SFT training strategies under no-CoT data
- Don't Mask the Environment (arXiv:2609.20715) — observation supervision changes how agents explore under RL
- Learning to Steer, Steering to See (arXiv:2609.34344) — geometry of RLVR via trainable steering vectors; code released
- MOER (arXiv:2610.30873) — shrinking expert prefix with full-trace fallback, GRPO+SFT mix; code released; LUFFY/ExGRPO lineage
- EDEN (arXiv:2610.16105) — embedding-space perturbation rollouts for small GRPO groups; relevant to few-rollout regimes
- FORK, Eat Your Precision (arXiv:2610.33512) — precision term in rubric-RL mitigates reward hacking (HealthBench win rate 22.1%→74.1%); non-verifiable, low priority
- Amortizing Sequential Experimental Design in Reasoning LLMs (arXiv:2610.20832) — rewarding information gain trains information-gathering as a reasoning skill; loosely related to question-asking in concept learning; no code
- SPLICE, When Every Rollout Fails (arXiv:2611.34777) — local targets from all-fail groups
- CreditFilter (arXiv:2611.27227) — entropy-rank token weights over DAPO; code released
- Structure Over Scale (arXiv:2611.27148) — cold-start GRPO collapses at high LoRA rank; code
- Where Does the Entropy Go? (arXiv:2612.19194) — exact entropy-change split into within-state and state-selection terms over 8 recipes
- FORGE (arXiv:2612.27975) — policy turns its own failed prefixes into subquestions to recover signal on all-incorrect GRPO groups
- Diversity-preserving RLVR via information projection (arXiv:2612.38168) — better large-budget Pass@k
- CIPS prefix-score baseline (arXiv:2612.36549) — matches Dr. GRPO, ~25% less training time

## Process reward models (cont.)

- Small Language Models as Judges for Rubric-Based RL (arXiv:2608.30005) — small-model (in-scope size range) reward/judge design for rubric-based RL
- Beyond Solver Verdicts (arXiv:2609.11085) — generative reward models for autoformalization verification

## Data-efficient / mid-training

- General progress substitutes for specific training data (arXiv:2611.24844) — data-substitution claim; code released
- Post-Training LMs for Gold-Medal Coding Competitions (arXiv:2609.02849) — end-to-end SFT+RL post-training pipeline for competitive programming; borderline scope (benchmark-flavored) but has genuine method detail
- Knowledge Distillation During Mid-Training Favors Reasoning over Factual Recall (arXiv:2609.01532) — "Switch Distillation"; relevant to the reasoning-vs-statistical-recall distinction central to the wiki thesis
- Dynamic Important Example Mining for Reinforcement Finetuning (arXiv:2608.29252) — title suggests curriculum/data-selection relevance for RFT; content unconfirmed, low-confidence flag from this week's scan
- Mathematical Transfer Follows Reasoning Approach More Than Topic (arXiv:2610.00331) — counterbalanced 2×2: same-approach data transfers better than same-topic; bears on concept-curriculum-method
- Incentivizing Self-Learning via RL, BookNavigator (arXiv:2610.39671) — 35B textbook-proof accuracy 51.5%→79.5%; no code
- Pretraining Representation Lottery (arXiv:2611.28777) — seed geometry limits fine-tuning generalisation

## In-context learning theory

*Seeded 2026-08-07. Closest current coverage: [[research/in-context-learning-theory/icl-implicit-weight-update]].*

- ICL as Implicit Policy Gradient (arXiv:2607.23153) — theoretical bridge between in-context learning and RL policy-gradient updates
- CritICL (arXiv:2608.27455) — inference-time weak-to-strong generalization from small-model failure modes; loosely adjacent to teacher-student framing, leans "eval" more than "method"
- Thought without systematicity? (arXiv:2609.13948) — evaluates reasoning models on rule-induction tasks
- Convergent Emergence of ICL Across Modalities (arXiv:2609.14011) — ICL emergence patterns converge across modalities
- Capturing ICL Dynamics with Task Operators (arXiv:2610.01054) — per-head affine map from context-masked output; code released
- Rules Amortize, Pairings Don't (arXiv:2610.00526) — which ICL operations amortize into latent task vectors

---
- Depth growth and looping vs ICL (arXiv:2610.31421) — grown/looped models acquire and retain ICL sooner; induction heads carry over
- Heavy-Ball discovery under CoT supervision (arXiv:2610.31089) — trajectory supervision makes transformer beat its GD teacher in-context
- Conditional no-hair theorem (arXiv:2610.24133) — prompt influence decays as power law; how LMs forget their prompt

## Related

- [[weekly-briefs/2026-12-25]] — most recent weekly sweep (5 captures: EpiC OPSD, one-label majority lock-in, storage-precision forgetting, isothermal policy gradients, sparse OPD gradients; 10 watchlist additions)
- [[weekly-briefs/2026-12-04]] — most recent weekly sweep (5 captures: AbstentionOPSD, thinking-switches TRA, endogenous forgetting, OPSE, PSPO; 10 watchlist additions)
- [[weekly-briefs/2026-11-27]] — most recent weekly sweep (5 captures: rollout-replay recovery, corrupted-SFT recovery, retention-tuned SFT, VOPD, weight-space task vectors; 10 watchlist additions)

- [[weekly-briefs/2026-10-16]] — most recent weekly sweep (5 captures: OPD skill-vs-knowledge, Semi-OPD, RLVR OOD answer-format, thinking leakage, majority-vote gradient coherence; 10 watchlist additions)
- [[weekly-briefs/2026-10-02]] — most recent weekly sweep (5 captures: multi-teacher OPD pair, OPD-vs-off-policy KL direction, ATD taskless distillation, random-reward reachability probe; new forgetting conflict; 10 watchlist additions)
- [[reference-sources]] — what the weekly brief scans + local conventions for this wiki
- [[index]] — wiki-wide page catalog
- [[weekly-briefs/2026-09-25]] — most recent weekly sweep (5 captures spanning self-play/teacher-student-rl/rlvr-mechanics/ICL-theory; open conflict extended with a 5th and 6th paper; 10 watchlist additions)
- [[weekly-briefs/2026-09-18]] — prior weekly sweep (5 captures, deliberately diversified against the OPD glut; new critic-vs-critic-free conflict opened; 10 watchlist additions)
- [[weekly-briefs/2026-09-11]] — prior weekly sweep (5 captures, deliberately diversified against an OPD-mechanism glut; three independent papers converge against OPSA's teacher-free claim, extending the open conflict; 5 watchlist additions)
- [[weekly-briefs/2026-09-04]] — prior weekly sweep (5 captures, all genuinely new after dedup caught 2 already-ingested candidates pre-capture; two independent OPD-mechanism-critique papers this week; 6 watchlist additions)
- [[weekly-briefs/2026-08-28]] — prior weekly sweep (unusually conflict-dense week: 5 captures, all genuinely new; full-text ingest surfaced 3 fresh conflicts the abstract-only scan missed; 8 watchlist additions)
- [[weekly-briefs/2026-08-21]] — prior weekly sweep (moderate week: 4 genuinely new captures from 5 slots — 1 wasted on a duplicate re-discovery of the 2026-08-07 RSTG capture; 0 watchlist surplus)
- [[weekly-briefs/2026-08-14]] — prior weekly sweep (light week: 3 candidates, all captured, 0 watchlist surplus)
