---
name: tangent-geometry-fine-tuning-forgetting
description: Tangent Geometry Structures Fine-Tuning Forgetting (arXiv 2612.28623, Tel Aviv U.) — an exact function-space identity turns forgetting into a pre-adaptation per-capability ranking score (gradient inner product, magnitude retained) and an eigenspace-anchoring intervention; short-horizon, small-model, no RL.
type: research
---

# Tangent Geometry Structures Fine-Tuning Forgetting

Hidekel & Raviv (Tel Aviv U., arXiv:2612.28623) write the change in old-task logits under gradient flow on a new task as $\dot z_A = -K_{AB} g_B$, where $K_{AB}=J_A J_B^\top$ is the cross-task tangent kernel and $g_B$ the new-task logit-space gradient. Evaluating this once at $\theta_A$ gives a scalar score that ranks which held-out capabilities a LoRA fine-tune will move before any update (pooled Spearman 0.77/0.79 on MMLU subjects across four LM families), and anchoring the top eigenspace of $K_{AA}$ removes most cross-entropy damage. It predicts relative vulnerability, not magnitude, and only over short adaptations. No RL, no single-sample setting, no code release stated in the capture.

## Method

- **Setup.** Task A = capabilities to keep, monitored via fixed probes $X_A$; task B = incoming fine-tune. Work in logit space; $K_{AA}=J_AJ_A^\top$, $K_{AB}=J_AJ_B^\top$, $K_{BB}=J_BJ_B^\top$.
- **Prop. 1 (exact, chain rule):** $\Delta z_A(T) = -\int_0^T K_{AB}(t)\,g_B(t)\,dt$. No width or linearisation assumption. The NTK regime is the special case $K_{AB}(t)\equiv K_{AB}(0)$. The drift lies in the range of $K_{AA}$, which is why it is read in the eigenbasis of $K_{AA}$ (an empirical observation, not implied by the identity).
- **Prediction = substitution.** The approximation actually tested replaces the time-varying kernel with its value at $\theta_A$.
- **Scores.**
  - LM score: $s_i = -\langle J_{A_i}^\top g_{A_i},\, J_B^\top g_B\rangle$. Same inner-product form as TracIn / group influence, used prospectively. Cosine would divide out the old-task gradient norm; the transport score keeps it.
  - Cross-entropy (Props. 2-3): Gauss-Newton factor acting on $K_{BB}$ before inversion; lazy and confident-curvature limits give opposing spectral filters. At LM scale the calibrated GN predictor is numerically close to raw $-K_{AB}g_B$, so LM results test transport, not curvature.
  - Preconditioned optimizers (Sec. 5.1): identity holds in the optimizer's metric (AdamW).
  - Lemma 1: kernel rotation causes leakage and defines a "validity horizon".
- **Intervention (Eq. 6).** Spectral output-space penalty from the authors' earlier paper: anchor the top-$k$ eigenspace of $K_{AA}$ on stored task-A outputs. Presented as a structural test, not a new continual-learning method.

## Results

| Setting | Result |
|---|---|
| Split-CIFAR-10 | about 10 of 200 directions carry 90% of realised drift |
| Frozen backbones, C=100 | about half the directions needed; anisotropy is a small-output effect, "not universal low rank" |
| Qwen2.5-0.5B/1.5B/3B, rank-4 LoRA, 20 held-out MMLU subjects, 4 steps | forecast positive in 39/40 cells |
| Llama-3.2, Mistral-7B, Phi-3.5 (frozen procedure, no retuning) | 49/50 cells positive |
| Transport score vs sign-aligned cosine | Spearman 0.77/0.79 vs 0.60/0.58; transport wins 18/18 configs |
| Most-damaged-5 subjects | precision@5 = 0.711 (chance 0.25) |
| NTK-overlap, CKA baselines | little ranking ability; old-task gradient-norm control leaves ranking unchanged |
| Pythia-1.4B, SST-2 to QQP/RTE/QNLI, 200 LoRA steps (up to 29 pts lost) | forecast still ranks damaged examples |
| AdamW-metric kernel | improves one-step forecast under AdamW, not SGD; permutation controls remove the advantage; fades after a few steps |

**Subspace arms (LM, CE damage removed, Table 9):** top eigenspace 79.8%, random rank-matched 71.8%, axis-aligned diagonal 67.0%, bottom eigenspace 32.8%, full basis 75.2%. So anchoring itself explains much of the protection; subspace identity adds a smaller increment.

**Curvature-matched (Table 4):**

| Anchored subspace | $k=8$ | $k=16$ |
|---|---|---|
| top-$k$ of $K_{AA}$ | 63.4% | 72.0% |
| oracle realised-drift subspace | 65.9% | 71.9% |
| random rank-$k$ | 25.4% | 40.8% |
| bottom-$k$ of $K_{AA}$ | 24.7% | 24.0% |

**Pythia-1.4B accuracy recovery (Table 5, 5 seeds, RTE/QNLI/QQP):** unprotected loses -15.5/-12.0/-20.8. Removing the single forecast direction from each update recovers +14.7/+11.9/+16.2 versus +0.0 for a random direction. Top-16 anchor gives +15.6/+11.9/+20.9 versus +14.5/+11.9/+18.1 for a random equal-curvature subspace, so on this batch the eigenspace identity adds little beyond anchoring.

## Limits

- Authors: predicts ranking and direction, not magnitude. Forecast is strongest early; by 8-16 steps prior competence is the better predictor, and configurations predicted to move more are those where the ranking is least reliable. The exact identity does not guarantee the local approximation. Curvature contribution is isolated only on frozen vision backbones. With representation learning (CLIP) the forecast beats a matched-norm random direction (+0.226) but a constant-direction oracle ranks zero-shot damage at least as well (p=0.31), and 96.6% of drift energy is a shared common direction. On the 4-step MMLU grid the penalty mainly lowers CE degradation, not accuracy loss. Replay and GPM are competitive or better in several CL settings. Direct probing (one or two real steps) ranks better when affordable.
- Noticed from the capture: at 4 steps many MMLU subjects improve, so the ranking is partly of small signed accuracy movements; models are 0.5B-7B with rank-4 LoRA and MMLU-subject probes only; single paper, no independent replication; precursor (Hidekel & Raviv 2026) supplies the fixed-kernel predictor and penalty, so the new content is prospective LM ranking, CE/optimizer extensions and the horizon measurement. Code release not stated in the captured text.

## Conflicts / tensions

- **[[rls-razor]].** KL-to-base predicts forgetting there; here a gradient inner product (magnitude retained) predicts per-capability movement and needs no KL. Different scope (short SFT/LoRA horizon, ranking across capabilities vs RL-vs-SFT at matched accuracy), so complementary rather than refuting.
- **[[../../conflicts/on-policy-forgetting-vs-lr-confound]].** The score depends on the incoming gradient and old-task Jacobian, not on whether data are on-policy, which is Position-B flavoured. There is no on-policy vs off-policy comparison and no RL, so it cannot adjudicate.

## Bearing on the thesis

- No concept-learning or transfer evidence; "capabilities" are MMLU subjects and SST-2 examples.
- Possible use *(synthesis, untested)*: with one training example the forcing $g_B$ is that example's gradient, so the score could screen, before an update, which existing capabilities a candidate single example endangers, and the top-eigenspace anchor is a cheap output-space protector. Locality (valid for a few steps) is a poor fit for long N=1 RLVR runs.
- Any best-practice implication should be proposed for approval, not auto-edited into the best-practices page.

## Source

- raw/research/weekly-2026-12-18/05-tangent-geometry-fine-tuning-forgetting.md (arXiv:2612.28623)

## Related

- [[_overview]]
- [[empirical-forgetting]] — measures realised forgetting; this page forecasts it
- [[mechanistic-forgetting]]
- [[mechanistic-forgetting-circuits]]
- [[curvdelta-curvlora]] — curvature-aware LoRA, shared curvature theme
- [[path-not-taken]] — weight-space spectral view of RLVR updates; different object from output-space $K_{AA}$
- [[rls-razor]]
- [[within-task-forgetting-rlvr-agn]] — Adam-metric and post-plateau locality angle
- [[tune-for-retention-sft]] — pre-training alternative for choosing among candidate fine-tunes
- [[composing-cl-anchors-long-horizon]]
- [[../selective-finetuning/_overview]]
- [[../selective-finetuning/o-lora]]
- [[../selective-finetuning/surgical-finetuning]]
- [[../in-context-learning-theory/icl-as-gradient-descent]]
- [[../self-play/grsp-generalization-rewarded-self-play]] — also a TracIn-style influence proxy, aimed at transfer rather than interference
- [[../single-sample-rl-finetuning/1-shot-rlvr]]
- [[../../conflicts/on-policy-forgetting-vs-lr-confound]]
- [[../../weekly-briefs/2026-12-18]] — brought in by the 2026-12-18 weekly sweep
