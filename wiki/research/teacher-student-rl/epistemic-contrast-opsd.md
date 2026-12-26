# What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast (EpiC)

Yang, Hao et al. (Tencent / Zhejiang / Tsinghua, arXiv:2612.40749) report that the pre-training teacher-student gap in reflection-marker density linearly predicts on-policy self-distillation (OPSD) outcomes ($R^2 \ge 0.97$ over nine contexts), and propose EpiC: distil a deliberative-vs-direct context contrast of one frozen model, with no solutions or verifiers. EpiC beats the matched-mode base in all 14 configurations; standard OPSD falls below base in 11. Single preprint; the law is correlational and the gains are largely in modes where the model already has a stronger thinking behaviour.

## Epistemic Contrast Law

$$\Delta\rho(c) = \rho(c) - \rho(\text{NT}), \qquad \text{Acc}(c) \approx a\,\Delta\rho(c) + b$$

$\rho$ = reflection markers ("wait", "however", "check", ...) per 1k tokens, measured on 100 training problems before any gradient step. Qwen3 1.7/4/8B, non-thinking student, 300 steps; accuracy = mean of AIME24/25 and HMMT25 (avg@12). $R^2$ = .995 / .992 / .971.

| Teacher context (Qwen3-4B) | $\Delta\rho$ | Comp. avg |
|---|---|---|
| Base (no distillation) | 0 | 18.2 |
| NT + solution | -0.02 | 16.9 |
| NT + reflective prefix | +7.23 | 33.1 |
| Thinking + 100% solution | +12.64 | 50.2 |
| Thinking + unrelated text | +15.23 | 60.8 |
| Thinking, bare | +16.05 | 61.9 |

Full reference solutions lower both contrast and accuracy (-11.7 pts vs bare thinking on 4B). Solution content is not the driver.

## EpiC

- Student samples from the clean prompt; frozen $\pi_0$ scores the rollout under deliberative $c_+$ and direct $c_-$ (thinking/non-thinking templates, or fixed prefixes where no template exists).
- Static target $\pi_\alpha \propto \pi_+ (\pi_+/\pi_-)^\alpha$, $\alpha=2$, plausibility mask $\tau=0.01$, log-ratio clip $M=3$; unclipped forward KL.
- LoRA r=64, 300 steps, batch 32, OpenThoughts-Math-30K prompts only.
- Theory: a two-KL (attract $\pi_+$, repel $\pi_-$) objective is strictly convex with optimum beyond $\pi_+$ only if $w_+ > w_- > 0$; the static target avoids iterative repulsive drift.

## Results

| Regime (math, five-benchmark avg) | Gain |
|---|---|
| NT→NT, four hybrid models, over base NT | +25.3 to +39.8 |
| T→NT over the same model's native thinking | +2.7 to +5.3 |
| T→T over native thinking | +1.1 to +3.3 |
| Instruct (Qwen3-4B / Olmo3-7B) | +7.0 / +8.1 |

NT→NT, GT-free vs published baselines: Qwen3-4B 41.0 → 71.6 (GRPO 45.9, STONE 54.2); 8B 43.6 → 74.3 (GRPO 45.4, STONE 66.3). OOD (SciBench, LogiQA, LiveCodeBench) averages improve in all 14. $c_+$ alone gives +6.3, $c_-$ alone +3.5, both +9.5.

## Caveats

- Law is correlational. Points sit roughly in two clusters (near-zero vs thinking-mode contrast), which can inflate $R^2$; marker density is confounded with mode and response length. On 8B the direct prefix ($\Delta\rho$ +3.37) scores below base.
- Non-thinking responses lengthen heavily (Qwen3-4B T→NT: 3.0k → 21.3k tokens), with truncation up to 10.7% (8B): much of the gain looks like recovery of think-mode behaviour.
- T→T competition-math CIs span zero for Qwen3-4B and 8B.
- The reflective prefix itself contains reflection markers.
- No single-sample, few-shot or concept test (~9.6k prompt presentations).

## Relation to the wiki

- **Privileged information.** Extends [[privileged-info-opsd]] (reference-free contrast recovers most gain) and [[opsd-compresses-rlvr]]; parallels [[pi-opsd-effectiveness-prediction]] as an offline predictor of OPSD gain, [[wisd-weakening-induced-opsd]] as a privileged-info-free self-contrast, [[rlcsd]] as contrastive OPSD, and [[thinking-switches-tra]] (gains via lengthened reasoning in non-thinking mode).
- **Tension, scope-limited.** [[../rlvr-mechanics/thinking-leakage-no-think-rl]] finds no-think GRPO approaches but never exceeds think-mode accuracy; EpiC T→NT exceeds it. Different training signal (contrastive distillation, not GRPO), so not a refutation.
- **Markers as evidence.** [[../rlvr-mechanics/wait-marker-provenance]] argues marker counts do not show newly acquired reflection. Here they are a pre-training teacher diagnostic, not proof of acquisition.
- Weight-level counterpart of [[../decoding-time-steering/contrastive-decoding]].
- Conflicts: [[../../conflicts/adrs-vs-opsd-compaction]], [[../../conflicts/opsa-vs-opd-pattern-transfer]].

## Source

- `raw/research/weekly-2026-12-25/01-epistemic-contrast-opsd.md` — https://arxiv.org/abs/2612.40749

## Related

- [[_overview]] — theme overview.
- [[privileged-info-opsd]], [[pi-opsd-effectiveness-prediction]], [[wisd-weakening-induced-opsd]], [[rlcsd]], [[thinking-switches-tra]], [[opsd-compresses-rlvr]]
- [[../rlvr-mechanics/thinking-leakage-no-think-rl]], [[../rlvr-mechanics/wait-marker-provenance]]
- [[../decoding-time-steering/contrastive-decoding]]
- [[../../conflicts/adrs-vs-opsd-compaction]], [[../../conflicts/opsa-vs-opd-pattern-transfer]]
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
