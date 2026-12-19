# REINFORCE-K: Unclipped IS + Reverse-KL Penalty for Asynchronous RL

NVIDIA (Hu, Dong et al.) stabilizes asynchronous LLM RL with unclipped token-level importance sampling plus one reverse-KL penalty (beta = 1e-3) against the rollout engine's recorded log-probs. A ~10-line loss change, with no reference model. It matches IS+TII (trainer-inference invariance) on standard kernels, and beats an SC+reverse-KL ablation on Qwen3.5-35B-A3B (+14.7 vs +11.5 solved@1). Evidence is single-run, with no code released.

## Method
- Loss: L = -E[A·w] + beta·KL(pi_theta || mu), with w = pi_theta/mu and mu the engine-recorded token probability. No PPO/GRPO ratio clip.
- KL is estimated on sampled tokens as 1/2 (log w)^2. The penalty is token-mean, the policy term is seq-mean-token-mean, and beta = 1e-3 for every model and task (1.5B to 35B, lag 2 to 64). It needs no reference model, no mask, no extra forward pass and no vocabulary sum. Written for verl-style trainers.
- The reference is the engine that wrote the batch, not a fixed model. The penalty acts on the measured ratio, so it covers both weight lag and kernel mismatch.
- Thm. 1: for ratios in [e^-c, e^c], Var(w) is bounded by constant multiples of the penalty (0.52 and 2.08 for ratios in [1/2, 2]). IS update variance is at most (1 + psi(c)·KL)·V0. At the main-run KL of 5.3e-4 this is 1.002·V0 for weights up to 2 and 1.06·V0 up to 100.
- Tab. 1 bias/variance at one token: token cap (TIS) and token mask (IcePop) are biased with score drift; sample mask is biased by selection; score centering is biased by Cov_q vs Cov_p.

## Results
Reasoning (R1-Distill-Qwen-1.5B, MATH, lag 2, LR 3e-6, up to 10k steps; Tab. 2):

| Method | Held-out | AIME25/26 | Steps to 0.95 reward |
|---|---|---|---|
| REINFORCE-K | 56.8% | 29.2% | 1,524 |
| IS+TII | 56.6% | 27.1% | 1,529 |
| Score centering | 56.2% | 29.1% | 1,858 |
| Seq mask | 55.8% | 26.9% | 1,781 |

- IS alone: KL runs away after step 1,000. TIS collapses at step 821, IcePop at step 1,586.
- Seq mask KL is 40-70x REINFORCE-K's after step 2,000, with accuracy 6.2 points lower at step 8,000.
- KL peaks relative to the IS+TII median (Fig. 6): REINFORCE-K 3.5x, TII 4.7x, seq mask 580x, IcePop and TIS above 1000x.
- Lag 16 on standard kernels: seq mask KL is 25-40x REINFORCE-K's, which stays below 1e-3.
- Lag 64 with TII: IS+TII KL drifts to 2-7x that of the same run with the penalty, with no accuracy cost (55.8-56.9% with it vs 55.4-56.5% without).

Agents (skill2env-lite, episodes up to 65k tokens, TBLite held-out, 83 tasks x 5 attempts, a few hundred steps):
- Qwen3.5-35B-A3B at step 300: solved@1 62.2%, +14.7 over base. Seq mask +13.0, SC + reverse KL +11.5, score centering +9.1. Mean verifier reward 0.666 vs 0.651 / 0.632 / 0.609 (base 0.512).
- Qwen3.5-9B (dense, unstable): seq mask collapses to reward 0 within 10 steps. Score centering peaks at reward 0.55 and falls to 0.47 by step 110. SC + reverse KL ends at step 63 after a KL jump. REINFORCE-K runs 178 steps with flat KL, reward 0.43 to 0.61, solved@1 33.0% to 38.6% at step 100.

## Comparison to [[regularized-score-centering]]
- Both put a per-token reverse-KL to the behavior policy mu on an async RL loss. RSC (arXiv 2611.21791) adds it to score centering (optionally with TIS, beta 0.01 or 0.001) and claims best or tied-best on six agentic benchmarks (3 seeds; one seed on SWE). REINFORCE-K adds it to unclipped IS and drops the centering.
- The two rankings point opposite ways. REINFORCE-K's SC + reverse KL arm loses to it on the 35B model (+11.5 vs +14.7) and ends at step 63 on the 9B model. The tasks differ from RSC's benchmarks. The authors' SC+KL arm follows a Zhang 2026 blog recipe, so it may not be RSC's exact configuration. Treat it as a contested ranking, not a refutation. See [[conflicts/reinforce-k-vs-reverse-kl-score-centering]].
- Evidence strength differs. RSC has 3 seeds on its main table. REINFORCE-K has single short runs on the agentic comparison.
- RSC diagnoses SC as leaving the behavior advantage A^mu instead of A^pi. REINFORCE-K attributes instability to IS variance and bounds it with the penalty.

## Applicability
- Async or off-policy GRPO/PPO-style pipelines with rollout-learner mismatch ([[llamarl]], [[polar-rl-harness]]). Agentic multi-turn RL and MoE models gain most, where kernel parity is hard ([[qwen-agentworld]] is the same model family).
- Prerequisites: engine-recorded per-token log-probs and an unclipped-ratio path. Adaptive beta is future work.
- Marginal for projects already running TII, though the penalty still helped at lag 64.
- Contrast [[magistral]]: no-KL GRPO with clip-higher on async infra. The setups differ, so this is not a contradiction.

## Novelty
Recombination plus theory. The KL is not new (KL-penalized PPO, and score centering with rollout-learner KL as in the Zhang 2026 blog). New: anchoring it on engine-recorded probabilities, pairing it with unclipped IS, the variance-bound theorem, and the claim that it substitutes for TII on standard kernels. Closest prior work: REINFORCE Zero (TII, same group), FlashREINFORCE, TIS, IcePop and score centering. Token-level estimator analyses in the same area: [[token-gradient-cancellation]], [[delta-token-credit]].

## Reproducibility
- Config in Tab. 3 and App. C, loss in Alg. 1. Numerical-check scripts are said to be in the supplement. No code or weights URL in the captured text.
- Single-run reporting, no seeds or CIs, no independent reproduction. Models and data are public (Qwen3.5, R1-Distill, MATH, skill2env-lite, TBLite).

## Caveats
- Self-comparison: the authors also wrote REINFORCE Zero and FlashREINFORCE.
- The 35B comparison is a single short run per method. REINFORCE-K vs IS+TII differ by 0.2 points held-out, which the authors call within checkpoint-to-checkpoint movement. Best checkpoint is step 2,000 for REINFORCE-K vs 8,000 for IS+TII.
- LR 3e-6 was deliberately large. The accuracy-optimal LR (1e-6) was not used.
- Brand new (Dec 2026), with no external pickup.

## Source
- raw/research/weekly-2026-12-19/02-reinforce-k.md
- arXiv 2612.27713

## Related
- [[regularized-score-centering]] - closest prior work and contested ranking; see [[conflicts/reinforce-k-vs-reverse-kl-score-centering]]
- [[llamarl]] - async off-policy RL infrastructure
- [[magistral]] - no-KL async GRPO, contrasting recipe
- [[polar-rl-harness]] - NVIDIA async agentic rollout, same setting
- [[token-gradient-cancellation]] - token-level GRPO estimator analysis
- [[delta-token-credit]] - token-level surrogate reweighting
- [[qwen-agentworld]] - agentic RL environments for Qwen3.5
- [[logra]] - KL-based step control in RLVR
- [[vimpo]] - KL-regularized RL derivation
