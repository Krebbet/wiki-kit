---
name: within-task-forgetting-rlvr-agn
description: Beyond Chance (arXiv 2612.11064, U. Alberta / Amii) — a sampling-error-corrected count of within-task forgetting in RLVR; forgetting appears after the accuracy plateau and scales with Adam update-noise variance, not KL or expected update; Adaptive Group Number (AGN) reallocates rollouts at fixed compute and removes roughly two thirds of forgetting at 3x default LR.
type: research
---

# Beyond Chance: Within-Task Forgetting in RLVR (AGN)

Within one RLVR run, questions the policy already solves get forgotten, and a naive count overstates this because pass rates are sampled. The paper corrects for sampling error ("beyond chance"), finds forgetting only after the accuracy plateau, shows it scales about proportionally with Adam update-noise variance (not KL, not the expected update), and proposes Adaptive Group Number (AGN): a fixed-compute rollout reallocation plus a second-moment correction that leaves about a third of the forgetting at 3x default LR. arXiv:2612.11064 (U. Alberta / Amii). Small models, math only.

## Method

- **Measurement (Sec 3).** 32 samples per validation question (500 MATH questions), pass rate $\hat p$. Solved set: $\hat p \ge 0.75$ ($\ge 24/32$). Forgotten between checkpoints $s<t$: solved at $s$ and pass rate drops by $\ge 9/32$ (margin about 0.28) at $t$. "Chance" is the expected forgotten count if answers from both checkpoints were pooled and randomly re-dealt (hypergeometric, Eq 5-6; no true pass rate needed). Forgetting beyond chance is count minus chance, with a Poisson P-value (Eq 7). Plateau $t^*$ is the first checkpoint with 95% of the accuracy gain. Learned count is defined symmetrically.
- **Diagnosis.** The Adam update is split into expected update plus update noise (Eq 8), with the second moment $v$ frozen (estimated from 20 batches at step-100 weights). 200-update continuations from step 100 vary prompts per batch, advantage noise (random $\pm$ sign factors with mean 1) and LR, to vary noise and expected update independently (Table 3).
- **AGN (Sec 5.2, Alg 1).**
  - *Switch:* fires when the smoothed per-token entropy drop over the last 20 steps is below 5% of the total drop (steps 57-89; constants untuned). Uses Cui et al.'s entropy-reward trade-off to detect the plateau.
  - *Reallocation:* round 1 "screen" gives every prompt $k=4$ answers. Prompts whose answers all agree (decided) are dropped and their unused answers pooled. Undecided prompts split the pool equally (Eq 10); total answers never exceed the base budget. Undecided advantages are rescaled by the group-size ratio to keep expected contribution, and gradient-noise variance falls by the same factor.
  - *Second-moment correction:* track the ratio of sums of squared advantages (AGN versus what the base algorithm would have had, Eq 11) and feed Adam a corrected $\hat v$ (Eq 12), so Adam renormalisation does not scale the reduced noise back up.
  - Carries to PPO (drops decided prompts from the actor loss) and DAPO (replaces dynamic sampling; about 512 vs about 2050 answers per update).
- **Setup.** Binary verifiable reward; Dr. GRPO (no KL, no entropy bonus, token-level loss with constant normaliser 2048), PPO, DAPO; on-policy, verl + vLLM. MATH-lighteval L1-3 (3,504 prompts) or L1-5 (7,498), 64 prompts x 8 answers, up to 900 updates.

## Results

**Forgetting beyond chance exists at the default LR** (verl's 1e-6, Dr. GRPO):

| Model | Forgotten per run | Chance |
|---|---|---|
| Qwen3-0.6B-Base | 6.0 (of 303 solved at $t^*$) | 0.64 |
| Qwen3-1.7B-Base | 3.4 | 0.46 |

None is detectable at 0.5x LR; at 3x LR there is more than 10x more (0.6B: 24.8 forgotten, about 1.1 pt accuracy cost; 7.0 vs 0.58 chance per 20-step window).

- **Timing.** Essentially none before the plateau; it appears and accumulates after $t^*$ (0.6B at 3x LR: accuracy 64.4 to peak 68.8 back to 64.3). At default LR the accuracy curve hides it (about 0.3 pt cost masked by about 2 pt gains elsewhere). Learned-vs-forgotten churn near the plateau (about 5.2 learned vs 5.6 forgotten per window) means a flat aggregate hides substantial turnover in which questions are solved.
- **KL is not the mechanism.** A KL penalty to the step-100 policy that is 37x smaller in KL gives only 5.6x less forgetting (5.13 to 0.91 per window), but learning falls equally (5.39 to 0.93 learned per window); accuracy is within 1 pt (Table 2). Authors: KL "does not explain forgetting beyond the fact that limiting movement limits forgetting."
- **Noise-variance law.** Forgetting scales about proportionally to update-noise variance (exponent 0.98): 0.19x variance gives 0.18x forgetting; 4.06x gives 3.59x (Table 3a). At fixed noise variance the expected update has no detectable effect on forgetting (all intervals include zero) but drives learning (2x expected update: +2.0 pts vs reference -1.2).
- **AGN at 3x LR** (5 seeds, 300 updates, paired against an unchanged run; Table 4):

| Setting | Val. accuracy unchanged to AGN | Forgetting left |
|---|---|---|
| Qwen3-0.6B, Dr. GRPO | 68.10 to 70.51 | 34% |
| Qwen3-1.7B, Dr. GRPO | 68.63 to 69.53 (not separated) | 31% |
| Llama-3.2-1B-Instruct | 46.60 to 50.35 | 39% |
| PPO | 66.83 to 70.64 | 31% |
| DAPO | 70.53 to 71.12 (not separated) | 12% |

  Update-noise variance falls to 24-35% of base.
- **Versus an idealised matched LR cut** (same noise variance; Table 5): not separated in forgetting or accuracy (the matched cut is slightly better at forgetting, 15-26% left), but AGN keeps more expected update (+0.343 / +0.197 of unchanged on 0.6B / Llama) and has higher cosine to the true expected gradient.

## Limits

- Authors: only small models (Qwen3-0.6B/1.7B-Base, Llama-3.2-1B-Instruct), math only, held-out same-kind questions only, at most 900 updates. The measurement is conservative (misses small forgetting, never-solved questions, forget-and-relearn between 20-step checks). AGN needs enough answers per prompt (k=4 screen; group size under 4 untested), and the noise cut is bounded by the fixed budget (24-35%).
- Noticed from the summary: the LR "3x default" is where gains are largest, so AGN partly repairs an over-aggressive LR (default-LR benefit untested in the main table; at default LR forgetting costs only about 0.3 pt). Gains are not separated on 2 of 5 settings. The screen loses expected update for hard prompts (keeps only 52% for $p=1/8$). Some 3x-LR 0.6B runs hit length runaways (read up to the last pre-runaway check). The noise-vs-expected-update causal test relies on a frozen $v$ (a controlled, non-live optimizer), and the halving-expected-update arm has a seed with a transient policy break. The detector fired 2-41 steps after $t^*$ in 17/25 runs and 13-91 steps before it in 8. PPO and DAPO results are a single model each. Code release is not stated in the captured text.
- Appendix A: Li et al. and Qin et al. counts flag forgetting between two evaluations of the same weights (8.4% and about 17%), which motivates the chance correction.

## Conflicts / tensions

Both are soft scope tensions, not direct refutations.

- **[[rls-razor]].** That page holds that KL to the base policy predicts forgetting and that on-policy RL is KL-minimal. Here, within one run and relative to the plateau policy, a KL penalty reduces forgetting only by throttling learning equally, and forgetting tracks update-noise variance instead (Table 2, Sec 4.2). Likely a scope boundary (cross-task vs base, versus within-task vs the run's own plateau policy). Candidate for folding into [[../../conflicts/on-policy-forgetting-vs-lr-confound]] as an extra LR/noise data point rather than a new conflict.
- **[[rft-mitigates-forgetting]] / [[rft-data-perspective]].** They attribute RFT's retention advantage to on-policy data properties (low eNTK, PPL-symmetric rollouts). This paper finds forgetting depends on update-noise variance with LR the lever (more than 10x at 3x LR, none detected at 0.5x), not on on-policy-ness per se (Sec 4.1, 4.3). Different forgetting type, so it supports the LR-confound position in [[../../conflicts/on-policy-forgetting-vs-lr-confound]] and does not refute those pages.

## Bearing on the thesis

- Not single-sample and no concept-retention or transfer evidence: "forgetting" is per-question pass-rate loss on held-out same-distribution MATH questions. Peripheral relevance to N=1 RLVR ([[../single-sample-rl-finetuning/1-shot-rlvr]]): with very few prompts, update noise per prompt is high, so the noise argument (more answers on the informative prompt, cut LR after the entropy plateau) suggests post-plateau forgetting risk and a lever *(synthesis)*.
- Evaluation caution: aggregate accuracy plateaus hide turnover in which specific items are solved, relevant to any concept-acquisition evaluation that reads only aggregate accuracy.
- Any practical best-practice note on post-plateau LR / answer-count handling should be proposed for approval, not auto-edited into the best-practices page.

## Source

- raw/research/weekly-2026-12-11/02-within-task-forgetting-rlvr-agn.md (arXiv:2612.11064)

## Related

- [[_overview]]
- [[endogenous-forgetting-rl-replay]] — closest sibling: on-policy RL erodes solved per-prompt successes within a run; there the fix is replay, here an update-noise reduction
- [[rls-razor]]
- [[rft-mitigates-forgetting]]
- [[rft-data-perspective]]
- [[tune-for-retention-sft]] — retention-aware LR/batch selection for SFT; AGN is an RLVR analogue
- [[../teacher-student-rl/opd-vs-offpolicy-kl-direction]]
- [[../rl-optimizers/dapo]] — AGN replaces its dynamic sampling post-switch and also tests it as a base
- [[../rl-optimizers/dr-grpo]] — primary base algorithm
- [[../rl-optimizers/grpo-std-identity]] — decided prompts are zero-advantage groups
- [[../rl-optimizers/mcpo]] — another handling of mastered prompts
- [[../rlvr-mechanics/deepseekmath-grpo]]
- [[../rlvr-mechanics/rl-take-off-successful-groups]]
- [[../rlvr-mechanics/what-outcome-rl-buys]]
- [[../rlvr-mechanics/wrong-votes-right-gradients]] — expected-update vs noise lens
- [[../single-sample-rl-finetuning/1-shot-rlvr]]
- [[../../conflicts/on-policy-forgetting-vs-lr-confound]]
