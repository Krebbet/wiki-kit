# Isothermal Policy Gradients (L-IPG)

Jia, Liang and Zhang (arXiv:2612.34288) argue that token-entropy gradients are positively aligned across unrelated domains, so RLVR on one task sharpens others, and project each layer's GRPO gradient orthogonal to its entropy gradient. Over a three-task sequence L-IPG has the best mean Pass@1 on three small models. Single training seed, weak forgetting on the 3B models, a bad failure at high LR, and prose claims that overstate the paper's own Table 2.

## Method

With policy-loss gradient $d$ and fixed-prefix token-entropy gradient $e$, per layer group:

$$d' = d - \frac{\langle d, e\rangle}{\|e\|^2 + \epsilon}\, e$$

Two-sided (blocks entropy rise and fall). No replay, reference model or coefficient; one extra backward pass (+4-39% runtime, mean 24%). Motivation: radial logit-variance law $dH/d\alpha = -\mathrm{Var}_\pi(z)$ under logit scaling $\alpha z$; measured cross-domain entropy-gradient cosine +0.08 to +0.28 (random-advantage control -0.13 to +0.02).

## Results

Countdown-3 → GSM8K → ARC, MBPP held out; full-parameter BF16 GRPO, G=8, 9,600 rollouts per run.

| 3-task Pass@1 / Pass@8 | GRPO | GRPO+KL | L-IPG | BWT@1: GRPO → L-IPG |
|---|---|---|---|---|
| Qwen2.5-1.5B | 49.84 / 68.49 | 53.19 / 84.90 | 59.28 / 79.43 | -9.23 → +0.98 |
| Qwen2.5-3B | 45.18 / 79.69 | 46.48 / 74.22 | 54.95 / 82.81 | +0.00 → +3.22 |
| Llama-3.2-3B | 55.99 / 85.68 | 55.05 / 83.59 | 61.23 / 88.54 | -0.24 → -0.15 |

1.5B ablations (Pass@1): global projection 54.39, late-half layers only 46.97, one-sided 38.96, entropy bonus ($\alpha=0.01$) 24.19.

## Caveats

- **One training seed.** CIs bootstrap evaluation prompts only.
- **Gains on the 3B models are not mainly forgetting mitigation:** GRPO barely forgets there (BWT +0.00, -0.24).
- **Internal inconsistency (checked against the capture).** Section 5.4 says that at proper LR L-IPG "outperforms all baselines" on ACC@1, ACC@8, Task-1 retention, and unseen MBPP Pass@1 and KL drift. Table 2 does not support this: MBPP Pass@1 is below GRPO and GRPO+KL on both Qwen models (40.3 vs 41.1/41.6; 50.3 vs 50.9/52.2); 1.5B ACC@8 is below GRPO+KL (79.43 vs 84.90); 1.5B MBPP KL drift is above GRPO (0.079 vs 0.038).
- **High-LR failure.** Llama at 1e-5: 35.25 vs GRPO 52.96 Pass@1, BWT -23.78 vs -5.71.
- Reverse task order: BWT and Pass@8 better, Pass@1 worse (58.24 vs 62.73).
- Projection precedes AdamW preconditioning, so the first-order invariance result does not cover the actual step. Theorem 1 covers only the radial final-norm component.
- No EWC, GEM, O-LoRA, replay or Dr. GRPO baselines. No concept or single-sample test.

## Relation to the wiki

A replay-free, update-level constraint on the sharpening side of RLVR; a candidate retention primitive (not added to [[../synthesis/fine-tuning-best-practices]], which needs approval).

- [[../catastrophic-forgetting/rls-razor]] — proposes entropy spillover as a forgetting channel under on-policy RL.
- [[../catastrophic-forgetting/endogenous-forgetting-rl-replay]], [[../catastrophic-forgetting/within-task-forgetting-rlvr-agn]], [[../catastrophic-forgetting/tangent-geometry-fine-tuning-forgetting]] — other accounts of RL/update-induced forgetting.
- [[../selective-finetuning/o-lora]], [[../selective-finetuning/alphaedit]] — orthogonal-projection relatives.
- [[../rlvr-mechanics/grpo-sharpens-or-expands-exact-baselines]], [[../rlvr-mechanics/es-broader-reasoning-coverage-grpo]], [[../rlvr-mechanics/high-entropy-minority-tokens]] — sharpening, coverage and entropy in RLVR.

## Source

- `raw/research/weekly-2026-12-25/04-isothermal-policy-gradients.md` — https://arxiv.org/abs/2612.34288
- Code: https://github.com/ChaseZhang-ai/isothermal-policy-gradient

## Related

- [[_overview]] — theme overview.
- [[../catastrophic-forgetting/_overview]], [[../catastrophic-forgetting/rls-razor]], [[../catastrophic-forgetting/endogenous-forgetting-rl-replay]], [[../catastrophic-forgetting/within-task-forgetting-rlvr-agn]], [[../catastrophic-forgetting/tangent-geometry-fine-tuning-forgetting]]
- [[../selective-finetuning/o-lora]], [[../selective-finetuning/alphaedit]]
- [[../rlvr-mechanics/grpo-sharpens-or-expands-exact-baselines]], [[../rlvr-mechanics/es-broader-reasoning-coverage-grpo]], [[../rlvr-mechanics/high-entropy-minority-tokens]]
- [[../synthesis/fine-tuning-best-practices]]
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
