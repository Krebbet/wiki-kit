# OPSE: Zero-Data On-Policy Self-Evolution (arXiv:2612.00577)

OPSE trains a GRPO "synthesizer" (initialised from the model itself) to write math problems plus a teacher-only hint, rewarded by hint-induced teacher-student KL gated on majority-answer preservation and strengthening. It then runs on-policy self-distillation (OPSD) on the 20% of pairs with the lowest early-prefix KL. With zero external data it gains +1.5 to +3.3 avg points in one round across three model families, against at most +0.7 for zero-data baselines (R-Zero, G-Zero) and at most +0.3 for OPSD/GRPO on curated DeepMath.

Note: read from an ingest summary; appendices A.2-A.5, B.1-B.3, C.1, C.2, C.4 were not read in full. Page-7 figure images are missing from the capture and Fig. 6 panel text is garbled OCR, so Fig. 1/6 numbers come from prose and tables.

## Method

One checkpoint $\pi_{\theta_0}$ is synthesizer $G_\phi$, student, and frozen teacher. Per round:

| Stage | Detail |
|---|---|
| Synthesize | Sample (problem $x$, hint $c$); hint guides a tutor without revealing the answer |
| Reward | Frozen model draws $k=10$ student responses $\sim\pi(\cdot\mid x)$ and $k=10$ teacher responses $\sim\pi(\cdot\mid x,c)$; majority answer $\hat a$, vote share $s$ per context |
| Gates | $g_{cons}=1[c_S(\hat a_S)\ge2]\cdot1[s_T>s_S]$ (strengthening); $g_{same}=1[c_S(\hat a_T)=c_S(\hat a_S)\ge1]$ (preserving) |
| Strength | $D(x,c)$ = mean forward KL(teacher$\|$student) on union of top-$m$ ($m=16$) tokens, over first $k_D=4$ student responses |
| Reward | $R_{core}=g_{cons}\,g_{same}\,D$; full reward adds validity/completion gates and embedding-based diversity penalties |
| Synth update | GRPO, 30 steps, 8 groups x 8 outputs, clip 0.2, KL coef 0.02, lr 1e-6 |
| Bank | ~8,000 pairs after dedup and validity filter; keep the 20% (~1,600) with **lowest** mean hint-induced KL over the first $L=512$ student tokens |
| Distill | OPSD (Zhao et al. 2026): 8 rollouts/problem, frozen hinted teacher, clipped forward-KL on top-K + remainder; 200 steps, lr 1e-6; hint visible only to teacher; no reward term |
| Iterate | Best-AMC23 student becomes next $\theta_0$ and synthesizer init |

The reward favours large divergence to shape the bank; selection is conservative (low KL) because answer gates are not re-applied to bank pairs and a large KL can come from a misleading hint. Answer gates act only in synthesizer training. The only auxiliary model is a frozen text encoder.

## Results

Average@16, 3 eval seeds, checkpoint = best AMC23 (AMC23 is in Avg; AIME24/25, HMMT25 held out).

| Model | Base Avg | OPSE Avg | OPSD (DeepMath) | GRPO (DeepMath) | R-Zero | G-Zero |
|---|---|---|---|---|---|---|
| Qwen3-4B-Instruct-2507 | 55.7 | 59.0 | 55.6 | 55.2 | 55.3 | 56.0 |
| OLMo-3-7B-Instruct | 48.6 | 50.1 | 48.5 | 48.9 | 47.9 | 49.3 |
| Ministral-3-8B-Instruct-2512 | 38.7 | 40.9 | 34.2 | 38.7 | 37.6 | 39.3 |

- OPSE gains on all three held-out benchmarks for every model (largest: AIME24 Ministral +4.8, AIME25 Qwen3-4B +4.1). Exceptions: G-Zero beats OPSE by 0.5 on HMMT25 for OLMo; OPSE is 0.5 below base on Ministral AMC23.
- Three rounds on Qwen3-4B: 55.7 -> 59.0 -> 61.3 -> 62.6 (gains 3.3 / 2.3 / 1.3, diminishing).
- Reward ablation (Qwen3-4B Avg, full 59.0): no synth training 57.6; no strengthening gate 58.2; no KL reward 57.7; no preservation gate 58.3. KL term is the key component.
- Selection rule (keep 20%): random 56.7, high-KL 57.9, low-KL full response 59.6, low-KL 512-prefix 59.0 (default).
- Compatibility (OPSE data): vanilla OPSD 59.0, OPSD+EOPD 56.2, entropy-aware E^2-OPSD 60.7.
- Compute: OPSE 11.87e18 FLOPs total (31% on data production/filtering), 57.8 mean at matched solver FLOPs; R-Zero 54.8, DeepMath OPSD 56.3, G-Zero 55.8.

## Privileged-information choice (Fig. 4, Qwen3-4B, same ~1,600 problems)

| Teacher sees | Outcome |
|---|---|
| Idea-level hint | Peaks 59.0 (step 140); leads at 19/20 checkpoints |
| Majority answer only | Peaks 58.2 |
| Full solution ending in majority answer | Degrades 55.7 -> 53.5 (step 200), below base on every benchmark |

Authors' account: a full solution commits the teacher to one route; a hint can be applied to the student's partial solution. Prop. D.1: final-answer reweighting (TTRL/R-Zero style) can only shift answer marginals, while a hint changes relative odds of different traces with the same answer, which token-level distillation conveys. Writing-vs-solving asymmetry is the premise: the synthesizer picks the key idea first and builds the problem around it.

## Takeaways

- Self-written, answer-withheld hints are better privileged information than reference solutions or even answers; OPSD on curated DeepMath solutions is flat or harmful (Ministral -4.5).
- Proposer matters: even with no synthesizer training the pipeline gives +1.9 (57.6), beating every Qwen3-4B baseline; training adds +1.4 more. Supports the proposer-quality framing.
- New proposer-reward shape: consensus-gated hint-induced divergence, label-free, verifier-free (majority-vote proxy).
- Gains are reliability, not reach: pass@256 83.6 vs base 82.7; OPSE leads baselines at k=1-8 by about 2 pp, under 1 pp at k=128. On AIME25 maj@128, a correct answer appears on more problems than base (84.2 vs 81.5) but wins the vote on fewer (62.1 vs 65.9).
- Single-sample relevance is indirect: ~1.6k synthetic problems plus a hinted self-teacher suffice; it manufactures the queries that one-shot OPD ([[one-shot-opd]]) assumes.

## Limitations

- Needs checkable final answers; math only; three 4-8B instruct models.
- Majority answer can form around a wrong answer; the gate measures strengthening of consensus, not correctness.
- Checkpoint selection on AMC23, which is also in Avg, inflates Avg; held-out Avg reported only for the 3-round Qwen3-4B run (45.8 -> 53.5).
- n=3 seeds; baselines reproduced by authors, and G-Zero targets open-ended generation so the math comparison is off-distribution.
- Contamination check finds 0 covered eval problems (max coverage 0.17).

## Source

- `raw/research/weekly-2026-12-04/04-opse-zero-data-self-evolution.md`
- arXiv:2612.00577 (UIUC / HKUST / WashU / PSU, preprint 2026-12-02)

## Related

- [[opsd-compresses-rlvr]] — soft tension: OPSD as compaction-not-correction vs real gains from self-generated hinted OPSD; small pass@256 gain (+0.9) is consistent with compaction/reliability
- [[privileged-info-opsd]] — reference-value findings; OPSE Fig. 4 and Ministral OPSD -4.5 parallel them
- [[opsa-teacher-free-self-adaptation]] — "teacher-free" without external teacher, but gains depend on the hinted self-teacher
- [[opst-data-free-self-training]] — closest sibling: synthesized question plus privileged info, consensus gate, on-policy self-distillation
- [[one-shot-opd]] — data-efficiency context; OPSE manufactures the queries
- [[knowrl]] — minimal sufficient hint design; OPSE adds hint vs answer vs solution comparison
- [[rlcsd]] — alternative control for privilege-induced drift
- [[esr-early-stopping-opd]] — early-prefix scoring rationale echoes OPSE's 512-token selection
- [[sgsd-skill-gated-distillation]] — also removes trusted reference answers for OPSD-style distillation
- [[soar-edge-of-learnability]] — teacher-as-synthesizer meta-RL precedent; OPSE swaps student-gain reward for a label-free proxy
- [[../self-play/_overview]] — zero-data proposer family (AZR, R-Zero, G-Zero)
- [[../self-play/r-zero]] — baseline; falls below base in this paper's reproduction
- [[../synthesis/proposer-reward-shapes]] — reward-shape catalogue this extends
- [[../single-sample-rl-finetuning/rlsc-self-confidence]] — label-free consensus signals; OPSE argues answer reweighting is insufficient
- [[../rlvr-mechanics/wrong-votes-right-gradients]] — majority-vote self-labels; vote can form around a wrong answer
- [[../rlvr-mechanics/deepseekmath-grpo]] — GRPO used for the synthesizer
- [[../test-time-training/tempo]] — TTRL majority-answer reward lineage
- [[../self-improvement/_overview]] — zero-data self-evolution lineage
- [[../../conflicts/opsa-vs-opd-pattern-transfer]] — data point: hinted self-teacher gives useful signal without an external teacher
- [[../../conflicts/adrs-vs-opsd-compaction]] — data point on whether privileged self-distillation adds capability
- [[../../conflicts/knowrl-vs-rlt-hint-design]] — idea-level hint beats full solution
- [[../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep
