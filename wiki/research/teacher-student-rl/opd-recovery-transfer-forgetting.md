---
name: opd-recovery-transfer-forgetting
description: Cohere's controlled study of full-distribution reverse-KL OPD on two 30B-A3B MoE families - students recover ~97% of RL-expert gain in the distilled domain from ~3K prompts, transfer ~55% of the teacher's un-distilled domain (carried by teacher expertise), and show no systematic forgetting
type: research
---

# Recovery, Transfer and Forgetting with On-Policy Distillation

Cohere (arXiv:2612.13544) runs a controlled evaluation of standard on-policy distillation (OPD; student rollouts, per-token reverse KL to a frozen teacher) on two 30B-A3B MoE families (Qwen3-30B and the proprietary NMC-Base). Headline: students recover about **97%** of the RL-expert gain in the distilled domain, transfer about **55%** of the teacher's second, never-distilled domain, and show **no systematic forgetting**. Recovery needs only about 3K in-domain prompts. Not a new algorithm; an evaluation design. Not single-sample: the smallest regime tested is hundreds of prompts.

## Takeaways

- Recovery 97% of expert gain (not significantly below experts); transfer 55% (significantly above init, significantly below experts); forgetting none (mean normalised +18% above init, only 29% of points below init, TruthfulQA unchanged).
- Transfer is carried by the teacher's expertise, not the prompts: the same agentic prompts distilled from a teacher with vs without STEM expertise transfer more from the expert teacher in 13 of 14 matched pairs (+39 pts mean).
- Prompt count, not tokens, rollout length or teacher training reward, predicts data need.
- Offline distillation (CE on teacher rollouts) recovers equally (93% vs 94%) and also does not forget; OPD only wins on transfer (61% vs 39%).
- Caveats are heavy: proprietary data and model, few independent runs, no seeds, same-init teacher/student (the favourable case).

## Method

Train 3 two-domain RL experts (CISPO) on pairs of {Agentic, STEM, MT} (proprietary data, equal samples per domain) from base init $\theta_0$. Distil 6 students, each teacher distilled on only ONE of its two domains, from the same $\theta_0$ with standard OPD (Eq. 1-2). Score is the normalised share of expert gain, $(s-s_0)/(\bar e - s_0)$, with $s_0$ the student before distillation and $\bar e$ the mean of the experts on that domain (Eq. 3-5).

| Quantity | Definition |
|---|---|
| Recovery | Distilled domain |
| Transfer | The teacher's other domain (no prompts seen) |
| Forgetting | Third domain neither teacher nor data covers, plus TruthfulQA as an uncovered capability |

Statistics: bootstrap CIs, one-sample t-tests, checkpoints from step 100. Teachers are RL experts (verifiable or model-graded rewards); students are trained by dense reverse-KL with no reward.

## Results

| Setting | Recovery | Transfer | Forgetting |
|---|---|---|---|
| Standard OPD (Fig. 2) | 97% | 55% | none (+18% mean) |
| MOPD (two teachers sharing one skill, Fig. 8) | 94% | 71% (shared skill) | none |
| SFT teachers vs RL teachers, matched steps 100-200 (Fig. 9) | 75% vs 96% | 28% vs 61% | - |
| 30B to 4B cross-size (Fig. 10) | 39% | 18% | none |
| Offline CE vs OPD (Fig. 11) | 93% vs 94% | 39% vs 61% (OPD higher in 12/16 matched checkpoints) | neither forgets |

Dynamics (up to 400 steps, 3-4B tokens, Fig. 4): recovery plateaus by about 50-100 steps and stays flat; transfer grows about 5.6% per doubling of distillation tokens (the linear trend is explicitly not extrapolated, and the student is not claimed to beat the teacher); forgetting is uncorrelated with steps.

## Sample efficiency

| Finding | Number |
|---|---|
| About 3K in-domain prompts | 93-98% recovery (>90% at about 3.5K) |
| 0.4-3K prompts | about 80% |
| Zero in-domain prompts | about 30% (shared-skill transfer) |
| 90% recovery | 0.85-2.5K prompts but 2.2-20.6M tokens |
| 5% in-domain share | 55% (step 25) to 95% (step 100) |
| >=50% in-domain share | about 90% by step 25 |

Prompt count, not tokens, rollout length, or teacher training reward (difficulty), predicts data need (Fig. 5-7). Does not test one-prompt OPD.

## Concept-learning evidence

Indirect. The control-teacher analysis (Fig. 12-13) says transfer is a property of the teacher's expertise: the same agentic prompts distilled from an expert vs non-expert teacher give higher transfer from the expert in 13 of 14 matched pairs (+39 pts mean, one-sided paired t). This argues OPD moves capability (shared representation or skill access) beyond the prompt distribution. Caveats: domains are coarse (agentic/STEM/MT), and "transfer" cannot be separated from generic improvements such as instruction following (the authors' own caveat on forgetting). The authors invoke Saxe et al. 2014 (strong components fit before weak) as an untested explanation for recovery-before-transfer, and relate the result to subliminal learning (Cloud et al. 2025). No compositional or perturbation tests.

## RL connection

On-policy data plus reverse KL is cited (Chen et al. 2026; Shenfeld et al., RL's Razor) as the mechanism behind low forgetting, but the paper does NOT ablate this beyond offline-CE vs OPD, which shows no forgetting difference (neither forgets). RL teachers beat SFT teachers on both recovery and transfer, but RL expert training and OPD share prompts, which confounds the comparison.

## Limitations

Authors state: transfer is defined only for two orthogonal-domain experts (overlapping domains and single-domain generalist experts untested); the teacher-not-stronger-than-student case is only anecdotal (the student inherits negative properties too); transfer may carry teacher biases or unwanted behaviour into the student (flagged, not analysed); transfer scaling is unexplained theoretically; at most about 4B tokens.

Unstated or noticed: proprietary data and one proprietary model, not releasable; same-init teacher/student is the favourable case (cross-size recovery only 39%); only 3 domains and about 6 student-teacher configs, so CIs rest on few independent runs and checkpoints within a run are autocorrelated (Pearson/t-tests across checkpoints overstate significance); few forgetting benchmarks (a third domain plus TruthfulQA, which no teacher moves), and "no forgetting" partly reflects benchmarks close to the training domains (students end above init); recovery is capped by normalisation to the expert mean, so students beating teachers are not highlighted; no seeds reported.

## Conflicts / tensions

Both are soft, not hard contradictions.

- **Teacher identity vs [[opsa-teacher-free-self-adaptation]].** The control-teacher result (Section 4.2, Fig. 12-13) says transfer of un-distilled expertise comes from the teacher's skills, so teacher identity matters, while OPSA says sampled-token OPD gains come from suppressing low-logp student tokens and that noisy-only or teacher-free supervision matches standard OPD. Scope differs (full-distribution reverse KL and cross-domain transfer here, versus in-domain pass@k there), and no teacher-free or noisy-teacher control is run for in-domain recovery. Extends the existing [[../../conflicts/opsa-vs-opd-pattern-transfer]] (leans Position B, teacher-origin transfer) rather than opening a new conflict.
- **Offline arm also does not forget vs [[opd-vs-offpolicy-kl-direction]] and the on-policy forgetting accounts.** RL's Razor and the RFT data-perspective predict on-policy data is the protective factor, yet the off-policy arm shows zero forgetting here (Section 7.4, Fig. 11). Same-init, shared-base conditions and small forgetting benchmarks may explain it. Log as a soft tension on [[../../conflicts/on-policy-forgetting-vs-lr-confound]]; it modestly supports the LR-confound side, though no LR ablation is done.

## Source

- arXiv: [2612.13544](https://arxiv.org/abs/2612.13544), Cohere, "Recovery, Transfer and Forgetting with On-Policy Distillation"
- Captured via 2026-12-11 weekly sweep: `raw/research/weekly-2026-12-11/03-opd-recovery-transfer-forgetting.md`

## Related

- [[opsa-teacher-free-self-adaptation]] - teacher-free account; see conflict note
- [[../../conflicts/opsa-vs-opd-pattern-transfer]] - transfer conflict this paper bears on
- [[../../conflicts/on-policy-forgetting-vs-lr-confound]] - offline arm also shows no forgetting
- [[opd-dual-nature-generalization]] - teacher expertise transfers beyond distillation prompts; cross-size transfer is weaker here
- [[one-shot-opd]] - contrast in data regime: about 3K prompts here vs one query via state coverage
- [[sequential-opd-then-rl]] - OPD recovers about expert level, not above
- [[opsd-compresses-rlvr]] - recovery about 97%, not above 100%, compatible with compaction framing
- [[opd-vs-offpolicy-kl-direction]] - offline CE vs OPD: equal recovery, OPD better transfer
- [[mopd-gradient-diagnosis]] and [[dn-mopd-domain-normalized]] - MOPD result here is a benign counterpoint to their seesaw/failure accounts (shared base, balanced domains, same-init)
- [[mrpd-replay-consolidation]] and [[opd-mismatch-tolerance]] - other multi-expert consolidation and OPD-robustness entries
- [[atd-active-taskless-distillation]] - subliminal-learning-style transfer, here at expertise level with real prompts
- [[../catastrophic-forgetting/rls-razor]] - theoretical backdrop for low forgetting
- [[../catastrophic-forgetting/rft-mitigates-forgetting]] - on-policy-flavoured retention, extended to distillation
- [[../catastrophic-forgetting/_overview]] - OPD as another route where forgetting is measured and absent
- [[../single-sample-rl-finetuning/_overview]] - sample-efficiency data (3K prompts), not single-sample
- [[../synthesis/fine-tuning-best-practices]] - practitioner guidance on prompt count and RL-over-SFT teachers (proposed edit only)
- [[../synthesis/proposed-method]] - teacher-supplied dense signal with transfer beyond the prompt
