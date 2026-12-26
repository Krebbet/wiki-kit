---
name: teacher-student-rl-overview
description: Theme overview — RL-optimised teachers and teacher-for-student-learning methods. Spans Fan et al. 2018 (canonical L2T), Saha 2023 (inference-time teacher), Ho 2023 (distillation), TRICE (latent-variable CoT), SOAR (bilevel meta-RL), Sakana RLT (student-likelihood reward), PM4GRPO (teacher-alignment reward). The unifying question: can a gradient from student feedback flow back into teacher parameters, and what feedback works best?
type: research
---

# Teacher-Student RL & Teaching-as-Optimisation

Theme covering methods where the *teacher* is optimised — or at least engineered — so that a *student* model produces better answers. This is the explicit-training analogue of David's informal goal "give the model a comprehensive example and grade whether it got the concept, not just the pattern". The unifying shape: a teacher generates some signal (data, rationale, explanation, curriculum), the student conditions on it, and the teacher is updated based on how well the student did. Methods differ along four axes: *who produces what*, *what the student feedback is*, *whether the teacher is trained*, and *whether the teacher sees the answer in its prompt*.

## Pages

- [[fan-learning-to-teach]] — Fan, Tian, Qin, Li, Liu (ICLR 2018). Canonical L2T: teacher RL agent outputs data / loss / hypothesis-space actions; REINFORCE on student validation accuracy. Halves data, transfers MNIST→CIFAR-10.
- [[saha-teacher-explanations]] — Saha, Hase, Bansal (NeurIPS 2023). Inference-time LLM teacher intervenes with natural-language explanations for a weaker student; Theory-of-Mind mental models for *when* (Intervention Function / Expected Utility) and *how* (personalisation) to intervene; multi-round teaching generalises to unexplained data.
- [[ho-reasoning-teachers]] — Ho, Schmid, Yun (ACL 2023). Fine-tune-CoT. GPT-3 175B teacher generates Zero-shot-CoT rationales; filter by answer; fine-tune small student. *Diverse reasoning* (multiple temperature-sampled rationales per question) is the critical extension.
- [[trice-cot-latent-variable]] — Phan, Hoffman et al. (NeurIPS 2023). Rationales as latent variables; maximise marginal log-likelihood of correct answer over rationales via MCMC-EM with control-variate variance reduction. Learns from incorrect rationales; beats STaR.
- [[soar-edge-of-learnability]] — Sundaram et al. (MIT/Meta FAIR, Feb 2026). Bilevel meta-RL; teacher generates synthetic Q–A pairs, student trains on them with RLVR, teacher rewarded by student's improvement on the real hard dataset. Escapes 0/128 plateaus. Structural quality beats answer correctness.
- [[sakana-rlt]] — Cetin, Zhao, Tang / Sakana AI (2025). Reinforcement-Learned Teachers. Teacher given (Q, A), rewarded by student log-prob of correct solution conditioned on teacher think-tokens, with a KL regulariser keeping explanations plausible from the student's no-solution perspective. 7B RLT beats DeepSeek-R1-scale distillation pipelines.
- [[pm4grpo]] — Lee, Park, Sim, Bae (Jan 2026). TACReward. Student-side: process-mining alignment between student and teacher reasoning traces produces a dense reward in $[0, 1]$; drops into RLOO/GRPO/GSPO without architectural change; GSPO + TACReward: +89.2% relative accuracy average.
- [[rlt-followups-2026]] — landscape note tracking post-RLT work (2025-Q4 → 2026-Q2): On-Policy Distillation (Qwen3 / MiMo / GLM-5 commercial adoption, Thinking Machines' Tinker), self-distillation with privileged info (OPSD, SDFT, SDPO), explanatory probes (ExGRPO), and systematic log-prob rewards (Kwiatkowski). **Finding: no captured follow-up directly cites RLT — the dense-teacher-signal family is advancing through OPD siblings rather than RLT's reference-in-prompt framing.**

### OPD saga pages (2026-05 to 2026-09, added via weekly-brief, not yet folded into the axes/tables above)

- [[knowrl]] — atomic knowledge-points + Constrained Subset Search for minimal-sufficient hint design; no KL loss; 1.5B SOTA.
- [[co-evolving-policy-distillation]] — CoPD: alternating GRPO + bidirectional mutual on-policy distillation across parallel branches; surpasses every single-expert ceiling on Qwen3-VL-4B.
- [[opsd-compresses-rlvr]] — founds the "compaction-not-correction" position: OPSD cannot create new reasoning states the student doesn't already support (−29% length, ~0 Δaccuracy, correct-only).
- [[mad-opd]] — multi-agent debate ensemble breaks the single-teacher OPD ceiling via task-adaptive divergence.
- [[esr-early-stopping-opd]] — diagnoses Off-policy Teacher Decay at late rollout positions; truncating to first N tokens gives 24× wall-clock speedup and beats full-rollout OPD.
- [[sgsd-skill-gated-distillation]] — replaces trusted reference answers with a polarity-gated skill bank of reasoning principles + mistake patterns.
- [[zppo-teacher-in-prompts]] — teacher knowledge lives in prompts, not gradients (Vygotsky ZPD framing); distillation *degrades* generalization at small scale where ZPPO improves it.
- [[rlcsd]] — contrastive self-distillation subtracts wrong-hint KL from correct-hint KL to cancel privilege-induced style drift in OPSD.
- [[sg-opd]] — phased teacher sampling + sign-consistency gate; +7.50 per-question over vanilla OPD.
- [[tapo-error-trajectory-distillation]] — explicit micro-reflective trajectory construction from the model's own erroneous prefixes; argues the bottleneck is explicit error diagnosis, not the privileged target.
- [[rstg-selective-negative-group-distillation]] — gates OPD+SFT exclusively onto GRPO's zero-variance (all-fail) groups (3.63% of data); naive full-set OPD *regresses* math.
- [[gc-opd-group-calibrated]] — calibrates dense teacher-likelihood against a task verifier; reinforces the compaction-not-correction claim.
- [[adrs-self-distilled-reward-shaping]] — folds self-distilled reward shaping directly into GRPO/GiGPO's advantage (in-loop, not post-hoc); +11.9pp unseen-split transfer — opens [[../../conflicts/adrs-vs-opsd-compaction]].
- [[opdvr-verifiable-reward]] — ReLU-gated OPD+RLVR hybrid, formally proven never anti-aligned with the RLVR gradient; exceeds the teacher on AIME24.
- [[opd-dual-nature-generalization]] — "Every Coin Has Two Sides": OPD transfers reasoning *patterns* not answers; same-origin teacher/student generalizes broadly, cross-origin narrowly; multi-teacher routing produces a mixture-dependent capability seesaw.
- [[opsa-teacher-free-self-adaptation]] — argues sampled-token OPD's gains require no teacher at all (suppressing the student's own low-logp tokens reproduces them under maximally-noisy supervision) — conflicts directly with opd-dual-nature-generalization's teacher-origin claim, opens [[../../conflicts/opsa-vs-opd-pattern-transfer]].
- [[privileged-info-opsd]] — AMPLE-MATH: builds a 6-view answer-matched benchmark to isolate what a genuine teacher reference adds over a reference-free control; finds the added value is small/model-dependent and reverses sign with the student's training-rollout mode — complicates both positions in [[../../conflicts/opsa-vs-opd-pattern-transfer]] rather than resolving it.
- [[ida-opd-entropy-influence]] — fixes the same sampled-token estimator's diversity collapse via entropy-influence-gated advantage shrinkage; student pass@16 matches/exceeds teacher.
- [[one-shot-opd]] — "Rethinking OPD II": one-shot OPD (single query, hundreds of steps) recovers 62–89% of full-data OPD's gain via state coverage, not query count; direct single-sample-thesis extension; >2× RLVR's validation gain on the same query.
- [[sequential-opd-then-rl]] — OPD-then-RL hard switch beats 9 joint OPD+RLVR combination methods; OPD expands teacher-bounded pass@k coverage, RL sharpens within it; both plateau at the teacher's own pass@1 until continual RL breaks the ceiling.
- [[tgopd-verify-before-distill]] — prompt-level teacher-reliability gate (idle-teacher probe rollouts, verifier-scored) routes each prompt to dense OPD or GRPO fallback; surpasses the teacher on code where every non-gated baseline regresses.
- [[uecr-grpo-entropy-calibrated-credit]] — UECR-GRPO unifies GRPO verifier reward + OPD teacher preference into one pre-normalization utility, then redistributes credit via an entropy-calibrated, sign-preserving token projection; diagnostic finding that raw teacher preference conflicts with verifier correctness on 39–51% of pairs bears directly on the OPSA-vs-OPD conflict.
- [[ier-gradient-reliability-opd]] — IER (information-efficiency ratio): Fisher-geometry signal-to-noise reliability axis for OPD token selection, orthogonal to usefulness; 0.1%–1% token budgets match/exceed full OPD when combined with usefulness selectors. Third independent mechanistic account for OPD's sparse-token sufficiency.
- [[mopd-gradient-diagnosis]] — (2026-10-02) gradient/Adam/BF16 diagnosis of multi-teacher OPD; averaging rule flips the estimator comparison.
- [[dn-mopd-domain-normalized]] — (2026-10-02) per-domain feedback-spread normalisation for routed multi-teacher OPD; the Members/comparison table of multi-teacher OPD designs (MAD-OPD, routed MOPD, DN-MOPD) lives there.
- [[opd-vs-offpolicy-kl-direction]] — (2026-10-02) rollout policy not central; KL direction and LR dominate; opens [[../../conflicts/on-policy-forgetting-vs-lr-confound]].
- [[atd-active-taskless-distillation]] — (2026-10-02) one-word-per-prompt taskless capability transfer from a shared ancestor.

**The arc in one line:** opsd-compresses-rlvr (05-10) founded "compaction only"; seven months of successive papers (mad-opd, esr, sgsd, rstg, gc-opd, adrs, opdvr, opd-dual-nature, opsa, ida-opd, one-shot-opd, sequential-opd-then-rl, tgopd) kept probing *why* OPD works rather than proposing new applications, and the mechanism is still contested — two conflicts open, neither resolved: [[../../conflicts/adrs-vs-opsd-compaction]] (does privileged self-distillation add real capability, or only compact?) and [[../../conflicts/opsa-vs-opd-pattern-transfer]] (does OPD even need a teacher? — three independent 2026-09-11 papers now bear evidence against OPSA's teacher-free account).

## Cross-cutting synthesis

**The bilevel structure is shared; what changes is the action space and the student-feedback signal.** Every method except Ho (frozen teacher) and PM4GRPO (frozen teacher, student trained) fits the same bilevel shape: outer loop optimises the teacher, inner loop updates or evaluates the student, and a *reward* from the inner loop flows back to the outer. Fan 2018 established the shape; LLM-era methods inherit it.

**Does the teacher see the answer in its prompt?** This is the single sharpest axis. Methods split:

| Teacher sees the answer | Methods |
|---|---|
| Yes (teacher "connects the dots") | [[sakana-rlt]] (Q + solution in prompt), [[soar-edge-of-learnability]] (teacher generates both Q and A), [[trice-cot-latent-variable]] (initial rationales from a guide that conditions on $y$), [[ho-reasoning-teachers]] (answer-filter after Zero-shot-CoT — weaker form) |
| No (teacher solves from scratch) | [[fan-learning-to-teach]] (teacher outputs data/loss, no answer), [[saha-teacher-explanations]] (teacher solves the problem then explains), [[pm4grpo]] (teacher is a frozen reference whose trace is used for alignment — answer is implicit in the trace) |

The "yes" side corresponds to a much denser gradient and avoids RL's exploration problem. Sakana's framing makes this explicit: RLT turns on its head the traditional "solve from scratch" setup and gets dense feedback immediately. For the project's textbook-with-exercises setting, this is the natural match — the textbook *has* the solutions.

**What is the student's feedback signal to the teacher?**

| Signal | Methods | Density |
|---|---|---|
| Held-out validation accuracy | [[fan-learning-to-teach]] | Sparse, once per inner-loop epoch |
| Student's conditional log-prob of the correct answer | [[sakana-rlt]] ($r^{SS}$), [[trice-cot-latent-variable]] (marginal LL) | Dense, per-token |
| Student's improvement on a fixed hard dataset | [[soar-edge-of-learnability]] | Dense per candidate curriculum, sparse per student step |
| Student's prediction correctness (explicit answer) | [[saha-teacher-explanations]] (Expected Utility of Intervention) | Sparse, per test point |
| Process-mining alignment between student and teacher traces | [[pm4grpo]] (TACReward) | Dense, structural |
| Student's answer accuracy on future data (diverse CoT SFT loss) | [[ho-reasoning-teachers]] | Downstream only — no gradient back to teacher |

The density progression parallels the density progression in [[../process-reward-models/_overview]]: outcome → step → internal-signal. Sakana RLT's per-token log-prob is the densest per-gradient signal in the theme.

**Diversity in the rationale set is load-bearing everywhere.**

- [[ho-reasoning-teachers]]: multiple temperature-sampled rationales per question ("diverse reasoning") is what enables 0.3B students to beat the 175B teacher.
- [[sakana-rlt]]: 16-rollout analysis shows reward-ranked trace quality correlates $r = 0.89$ with student downstream performance.
- [[soar-edge-of-learnability]]: teacher-generated synthetic Q–A diversity is what lets a base LM unable to solve hard problems produce useful stepping stones.
- [[trice-cot-latent-variable]]: marginal likelihood *is* averaging over rationales; training-time MCMC over rationales is the mechanism.

This mirrors the "diversity and exploration are load-bearing" finding in [[../single-sample-rl-finetuning/_overview]] — single-sample methods that work all have an explicit diversity mechanism.

**Teacher quality beats teacher size.** Sakana RLT's main result: a 7B RL-trained teacher beats distillation from 670B+ teachers that lack the student-in-the-loop objective. SOAR's "grounded rewards beat intrinsic proxies" is the dual — *what you reward the teacher for* matters more than how big the teacher is. Both point at the same conclusion: the student's measured improvement is a stronger supervisor than scale or self-assessment.

**Answer-filter is a weak proxy for rationale correctness.** Flagged by [[ho-reasoning-teachers]] (especially on multiple-choice); addressed by [[trice-cot-latent-variable]] (explicit rationale posterior) and [[sakana-rlt]] ($r^{KL}$ plausibility term). Any textbook-loop design needs to decide how to detect "got the answer for the wrong reason".

**Teacher-as-curriculum vs teacher-as-explanation.** Two orthogonal action spaces:
- *Curriculum* ([[fan-learning-to-teach]] data-teaching, [[soar-edge-of-learnability]]) — teacher expands / reorders the problem distribution.
- *Explanation* ([[saha-teacher-explanations]], [[ho-reasoning-teachers]], [[sakana-rlt]], [[trice-cot-latent-variable]]) — teacher densifies the per-problem signal.
No paper composes the two. A SOAR-generated curriculum with RLT-style explanations per problem is an obvious-but-untried combination.

## Method comparison

| Paper | Teacher trained? | Teacher sees answer? | Student feedback | Scale of student | Distinctive design choice |
|---|---|---|---|---|---|
| [[fan-learning-to-teach]] | Yes (REINFORCE) | No (chooses data, not solutions) | Held-out val accuracy | MLP/CNN/RNN (image + text) | Generalises across action spaces (data/loss/hypothesis) |
| [[saha-teacher-explanations]] | No (prompted) | Teacher solves, then explains | Student prediction correctness, pre- vs post-intervention | LLaMA-7B to 65B, Flan-T5 | Expected-Utility of Intervention as few-shot student model |
| [[ho-reasoning-teachers]] | No (frozen 175B) | Weak: filter by answer | Student downstream accuracy (no gradient to teacher) | 0.3B to 6.7B | Diverse reasoning: multiple rationales per question |
| [[trice-cot-latent-variable]] | N/A (rationale is latent of same model) | Yes via hinted guide | Marginal log-likelihood of correct answer | Google LM (unspecified size) | MCMC-EM with control variate; learns from wrong rationales |
| [[soar-edge-of-learnability]] | Yes (RLOO) | Teacher generates both Q and A | Student improvement on $\mathcal{D}_{\text{train}}$ | Llama-3.2-3B-Instruct | Bilevel without BPTT; grounded rewards avoid diversity collapse |
| [[sakana-rlt]] | Yes (GRPO) | Yes (Q + solution in prompt) | Student $\log \pi_s(s_i \| t_{o_i}, q_i)$ + KL regulariser | 7B & 32B students from Qwen2.5 | $r^{SS} - \lambda r^{KL}$ dense reward; teacher "connects the dots" |
| [[pm4grpo]] | No (frozen reference) | — (teacher is a reference trace) | Student-teacher trace alignment | Math RL (GRPO/GSPO) | Process-mining alignment as label-free dense reward |

## Open questions

- **Can SOAR-style curriculum generation + RLT-style explanations compose?** SOAR expands the problem set; RLT densifies the per-problem reward. Both train teachers, but at different action spaces. No paper runs both in the same loop.
- **What is the minimum teacher–student capability gap for RLT-style dense reward to work?** Sakana trains the 7B teacher with a 7B student; scaling down student capability likely degrades the log-prob signal.
- **Does Sakana's $r^{KL}$ regulariser survive when the reference text is a textbook, not a curated solution?** The term forces explanations to be plausible under "student sees only the question" — load-bearing for reference-grounded variants. Untested.
- **How do TRICE's MCMC-EM guarantees translate to a setting where the "rationale" conditions on a large external reference document?** TRICE assumes rationale and answer are both latent of the same LM. Extending to "rationale conditioned on textbook chapter $T$" changes the posterior structure.
- **Can PM4GRPO's process-mining alignment work if the teacher trace comes from a textbook worked-solution rather than a frozen LM?** The paper assumes teacher traces come from a mature policy; worked solutions are a stronger form of reference but structurally different.
- **Concept-probe test.** None of these methods directly tests whether the student has installed the *concept* vs memorised the pattern. [[../concept-learning/recursive-concept-evolution]]'s MDL test is the closest hook; composing it with teacher-RL is unexplored.
- **Does the intervention-utility estimator (Saha RQ2) generalise from prompted few-shot mental models to trained Intervention Functions?** Worth testing: the Saha result that Expected-Utility intervention enables weaker teachers to teach stronger students would be significant if it survives scaling.

## Relation to the project skeleton

Relative to [[../synthesis/single-sample-concept-skeleton]]:

- **P1 trigger (RCE failure score).** [[saha-teacher-explanations]]'s Intervention Function is an inference-time analogue — a few-shot mental-model prediction of whether intervention will help. Both decide "act on this example?" without back-prop.
- **P2 sparse mask.** No teacher-student paper here touches the subnetwork question. Orthogonal.
- **P3 dense reward.** [[sakana-rlt]]'s $r^{SS}$ is a direct competitor to L2T's Fisher info-gain reward — per-token log-prob of the student recovering the correct answer vs per-episode Fisher trace. Both densify the signal. The RLT reward is *external* (requires a student LM); the L2T reward is *internal* (requires only the teacher's own Fisher). For a reference-grounded training loop, external-via-student-LM is the natural choice.
- **P4 principle decomposition.** [[saha-teacher-explanations]]'s Personalisation prompt conditions on "useful" human explanations — a soft form of principle decomposition. [[pm4grpo]]'s activity taxonomy (Formulate Strategy, Apply Formula, Verify Answer) is another.

The theme's load-bearing contribution to the skeleton: **the student's conditional log-probability on the correct answer is a cheap, dense, annotation-free reward signal for grading whether a specific explanation taught the concept.** That is the "stopping signal" slot the skeleton left open.

## Source PDFs

- `../../../raw/research/teacher-student-reasoning-rl/01-fan-learning-to-teach.md`
- `../../../raw/research/teacher-student-reasoning-rl/02-saha-teacher-explanations.md`
- `../../../raw/research/teacher-student-reasoning-rl/03-ho-reasoning-teachers.md`
- `../../../raw/research/teacher-student-reasoning-rl/04-soar-edge-of-learnability.md`
- `../../../raw/research/teacher-student-reasoning-rl/05-sakana-rlt.md`
- `../../../raw/research/teacher-student-reasoning-rl/06-pm4grpo.md`
- `../../../raw/research/teacher-student-reasoning-rl/07-trice-cot-latent-variable.md`

## Related themes

- [[../single-sample-rl-finetuning/_overview]] — downstream regime; RLT traces feed directly into 1-shot / small-N RLVR
- [[../rlvr-mechanics/_overview]] — base optimisers (GRPO, RLOO); L2T's info-gain reward is the internal-signal counterpart
- [[../process-reward-models/_overview]] — step-level dense rewards; PM4GRPO is the teacher-aligned variant
- [[../self-improvement/_overview]] — STaR is the teacher-less ancestor TRICE generalises
- [[../critique-self-correction/_overview]] — teacher-as-critic flavour; principle decomposition in CAI is adjacent to Saha RQ3 personalisation
- [[../synthesis/single-sample-concept-skeleton]] — project skeleton; theme provides the dense-reward slot candidate via Sakana RLT

## Update 2026-10-16 (weekly-brief)

- [[opd-skill-vs-knowledge-transfer]] (Tang & Yang, 2610.09639): reverse-KL OPD installs compositional skill, driven by student rollouts, but not new factual knowledge (needs forward KL or a hybrid); extends the support-bounded reuse thesis from RLVR to distillation. Read OPD pass@k coverage expansion as skill-type only, and the few-sample regime ([[one-shot-opd]]) as skill-installing; evidence is synthetic.
- [[semi-opd-offline-student-rollouts]] (2610.11291): adds a rollout-freezing axis and a cheap Overlap@64 diagnostic. Low-overlap pairs favour frozen initial-student rollouts, high-overlap pairs (~89%) favour OPD/FastOPD; tempers ESR-style truncation ([[esr-early-stopping-opd]]) since full-trajectory coverage matters. OPD-variant gains measured on poorly aligned pairs may be overstated.
- [[../../weekly-briefs/2026-10-16]] — brought in by the 2026-10-16 weekly sweep

## Update 2026-10-23 (weekly-brief)

- [[reverse-kl-distillation-guarantees]] (2610.30844): first minimax theory for reverse-KL distillation; full-distribution feedback is exponentially cheaper than action-only, offline trajectories can match online, standard local refitting provably fails. Worst-case, no LLM experiments, so it qualifies rather than refutes the empirical on-policy-superiority framing
- [[gift-gradient-informed-filtering]] (2610.30796): joint OPSD+GRPO with gradient-geometry token filtering and coverage annealing claims +1.59 pp over sequential OPSD-then-GRPO; soft tension with [[sequential-opd-then-rl]] (different models/teachers)
- [[bsd-bridged-self-distillation]] (2610.26397): teacher-agnostic (cross-tokenizer, closed API) privileged self-distillation gated by verifier sign; no matched trace-less control, so a weak data point in [[../../conflicts/opsa-vs-opd-pattern-transfer]]
- [[pi-opsd-effectiveness-prediction]] (2610.22512): offline KL metrics pre-screen which privileged information helps; mismatched PI roughly halves performance, so gains are not purely teacher-free
- [[../../weekly-briefs/2026-10-23]] — brought in by the 2026-10-23 weekly sweep

## Update 2026-10-30 (weekly-brief)

- [[wisd-weakening-induced-opsd]] (2610.38681): privileged-info-free OPSD; distills the original-vs-quantized/pruned self contrast on cached rollouts, +4.0/+5.5 pp avg on five reasoning models. Teacher-free data point, but untuned-baseline and length effects are not excluded
- [[fin-sd-hindsight-self-distillation]] (2610.36082): localize the first faulty step, distill a hint-conditioned self-copy for 100 tokens; a placebo hint matches the informative hint and a self-writer matches a 120B writer, so supervision site matters more than hint content (wide, overlapping CIs)
- [[opst-data-free-self-training]] (2610.32770): topic-seeded synthetic questions + privileged rationale, EMA self-teacher, +10.2 MMLU on Gemma 4 E2B; placebo-PI ablation (40.2 vs 47.7 full) shows sample-specific PI matters
- [[../../weekly-briefs/2026-10-30]] — brought in by the 2026-10-30 weekly sweep

## Update 2026-11-13 (weekly-brief)

- [[opd-mismatch-tolerance]] (2611.11450): OPD stays stable to >200x standard-engine rollout mismatch where RL breaks at 12-60x; model-specific budget with offline admission check — de-risks FP8/async stacks for OPD/OPSD
- [[topsd-teachable-prefixes]] (2611.08179): Teacher Drift — a reference-conditioned self-teacher follows student errors as the prefix grows; supervise only teachable early prefixes. A failure-mode datapoint for the OPSD privileged-info debate
- [[../../weekly-briefs/2026-11-13]] — brought in by the 2026-11-13 weekly sweep
- [[agentic-opd-react-patterns]] (2611.19244): agentic OPD transfers ReAct patterns incl. negative transfer; signed-Delta token selection
- [[mrpd-replay-consolidation]] (2611.24059): ordered expert-log replay plus dense reverse-KL matches MOPD at ~1/3 cost

## Update 2026-11-27 (weekly-brief)

- [[vopd-verifiable-opd]] (2611.30325): verifier-teacher correlation sets OPD extrapolation strength; ~1 pt over ExOPD, most groups fall back
- [[../../weekly-briefs/2026-11-27]] — brought in by the 2026-11-27 weekly sweep

## Update 2026-12-04 (weekly-brief)

- [[thinking-switches-tra]] (2611.38946): thinking-switch account of OPSD. Clip-OPSD is gradient-equivalent to forward-KL toward a student-biased target, so it moves the student away from the teacher and lengthens reasoning; TRA ($r \propto p^2/q$) makes this explicit, +27 to +47 pp AIME24 Avg@16 on Qwen3 non-thinking mode at 3.8-5.6x length. Irrelevant privileged solutions give the same shifts, so privileged content acts as a control signal. A further angle on the OPD/OPSD mechanism debate alongside [[privileged-info-opsd]] and [[opsa-teacher-free-self-adaptation]]
- Soft tension with [[opsd-compresses-rlvr]] on length direction: Clip-OPSD lengthens and improves accuracy, only unclipped forward-KL compresses. Likely a setting difference (non-thinking base vs post-RLVR; clipped vs unclipped); no ruling. Caveats: Fig. 1 vs Table 4 numbers disagree, single seed, checkpoint selection on eval, no length-control baseline
- [[../../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep

## Update 2026-12-11 (weekly-brief)

- [[opd-recovery-transfer-forgetting]] (2612.13544): controlled reverse-KL OPD on two 30B-A3B MoE families. ~97% of the RL-expert gain recovered in the distilled domain from ~3K prompts, ~55% of the un-distilled domain transferred, no systematic forgetting. Transfer is carried by teacher expertise (expert beat control teacher in 13/14 matched pairs, +39 pts mean), which favours Position B of [[../../conflicts/opsa-vs-opd-pattern-transfer]]. Caveat: RL expert training and OPD share prompts.
- [[teacher-mistakes-imitation-vs-selection]] (2612.11691): imitation imports a teacher's wrong procedures the student never made (weight $1-p$); selection is closed at $p=0$ but entrenches mistakes the student already partly gives. Also leans Position B (teacher content is imported).
- [[hintfork-privileged-info-experiments]] (2612.09090): privileged premises as experiment designer, third use beside target (OPSD) and prompt (KnowRL); no-premises ablation costs 2.1-3.0 OOD points. Not single-sample.
- [[../../weekly-briefs/2026-12-11]] — brought in by the 2026-12-11 weekly sweep

## Update 2026-12-18 (weekly-brief)

- [[safer-saturation-aware-self-distillation]] (2612.23791): SDPO-style self-distillation saturates its own supervision; most dense budget lands on inert student-restating positions. Mass-preserving reallocation fixes this at 1.7B–8B.
- [[scout-opd-student-capability]] (2612.21617): sparse (~0.004% of tokens), continuation-estimated, outcome-corrected end of the OPD lineage beside GC-OPD, OPDVR and TGOPD.
- [[../../weekly-briefs/2026-12-18]] — brought in by the 2026-12-18 weekly sweep

## Update 2026-12-25 (weekly-brief)

- [[epistemic-contrast-opsd]] (2612.40749): pre-training reflection-marker gap predicts OPSD outcomes; solution content is not the driver; EpiC distils a deliberative-vs-direct contrast with no labels. Correlational law; much of the gain looks like think-mode recovery.
- [[sparse-opd-gradient-analysis]] (2612.40441): top 5% of tokens by gradient norm carry >90% of the net full-OPD gradient; NormProxy $|A_t|(1-p_S)$ picks them without backprop. No seeds; one pair per task.
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
