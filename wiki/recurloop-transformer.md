# Recurloop Transformer: two-axis recurrence across depth and tokens

arXiv:2612.03907 (Zhongguancun Academy / PKU et al.). A looped Transformer that also feeds each token's final state to the next token (vertical depth loops plus horizontal cross-token feedback). It claims up to 2.39x FLOP efficiency over a plain Looped baseline at 113M-1.3B, and a ten-task mean of 55.65 for the 1.3B model, above Qwen3.5-2B-Base (53.60). All numbers are self-reported. The summary behind this page did not cover the entity-tracking and scratchpad-free code-execution claims in the abstract.

## Method
- Combines Prelude-Core-Coda looping (Looped Transformer / Huginn / Parcae, learned channel-wise decay) with Recycler / Full-bandwidth cross-token feedback, parallelised through K right-shifted passes.
- Naive single-stream grafting of feedback onto a looped backbone is worse than plain Looped at 113M (Val CE 2.102 / 2.118 vs 2.098).
- The fix has three parts:
  - Gated, RMS-rescaled feedback.
  - An asymmetric two-stream input `[e_t, e_t + 0.3 a_t]`, mixed by Dynamic Hyper-Connections around every sublayer. Stream 1 stays an unperturbed token pathway. Related: [[hyperloop-transformers]], [[manifold-constrained-hyper-connections]] (Recurloop uses unconstrained Dynamic HC).
  - A periodic pass schedule: seven K=2 updates, then one K=3 update. Loss on passes k>=2 only, 0.02 jitter on fed-back states, truncated BPTT over the last 4 Core iterations.
- 113M linear probes: asymmetric layout keeps token R2 at 82.8% and history R2 at 56.4%. Full-bandwidth collapses to a near-constant carrier (token R2 48.5%); Recycler erodes token identity (58.8%).
- Decoding: full-prefix with Parallel KV caching (one cache per pass, K passes batched). Costs 2x KV cache; single-pass cached decoding is also available.
- The horizontal-state idea with right-shifted two-pass training is close to [[sst-v2]].

## Results
- Scales 113M / 400M / 766M / 1.3B on 10B / 40B / 80B / 130B tokens, matched tokens and FLOPs, Dolma3 / ZGCM-1 data.
- At 1.3B, FLOP-matched, Recurloop vs Looped: CORE22 44.02 vs 35.87; Extended46 37.09 vs 27.33; GSM8K 73.24 vs 59.67; MATH 41.2 vs 35.6; HE+ 41.46 vs 32.93; MBPP+ 54.76 vs 50.53. A dense Transformer on 561B tokens gets 34.20 CORE22.
- Val CE is equal (1.30 vs 1.30). The gain is in reasoning and generation, not loss, a pattern also seen in [[hrm-text]] claims.
- Extended46 margin grows from +0.53 (113M) to +9.76 (1.3B); wins 43 of 46 tasks at 1.3B.
- FLOP efficiency: 2.39x at 400M on a fixed 84B-token set; 2.0x single-epoch at 113M; 1.64x-1.85x iso-loss H100 wall-clock. Effective dense capacity ~1.8x unique parameters vs ~1.6x for Looped.
- Attribution: Dynamic HC alone is about 1/3 of the gain over Looped; cross-token feedback is the other 2/3.
- Public bases, ten-task mean: beats Qwen3.5-2B-Base (53.60), ARLoop-1.2B (52.24), Qwen3-1.7B-Base (51.90), Huginn-3.5B (36.35), Parcae-1.3B (21.83). Trails Ouro-1.4B (66.65) and Qwen3-4B (64.96). Corpora differ across rows, so this is a system comparison, not architecture-only.
- Inference: full-prefix K=2 adds +7.6 points on four generation tasks at 1.3B; 18.9x-23.3x faster than naive recomputation; 87-93% of single-pass batch-1 decode speed.

## Applicability and caveats
- Fits fixed-parameter or data-constrained pretraining and small or on-device models. Requires training from scratch (no retrofit).
- FLOPs per token are ~2x Looped and ~5x dense, so gains hold at matched FLOPs, not matched inference wall-clock. The best decode mode needs 2x KV cache.
- Ablations are single-seed at 113M. No independent reproduction; the work is new (Dec 2026).
- Tension with [[looptitan]]: LoopTitan finds parameter revisit buys nothing in an MoE at matched params, FLOPs and KV cache. Recurloop gets large gains from reused weights, but in dense models and with added feedback, so this is a weak tension, not a contradiction. See [[conflicts/looped-parameter-sharing-benefit]]. Recurloop's baselines are FLOP-matched Looped models; it has no unshared-layer control like LoopTitan's.

## Reproducibility
Models (HF collection zgcagi/recurloop), the ZGCM-Recurloop-Data dataset and code (GitHub zgcagi/Recurloop) are released at all four scales.

## Source
- `raw/research/weekly-2026-12-05/01-recurloop.md`
- https://arxiv.org/abs/2612.03907

## Related
- [[looptitan]] - matched-budget controls on looping; contrasts on whether sharing helps.
- [[conflicts/looped-parameter-sharing-benefit]] - new dense-looped evidence.
- [[loopback-transformer]] - competing looped-residual design.
- [[mixture-of-loops-transformer]] - cross-loop KV, parallels the per-pass caches.
- [[par-progress-aligned-recurrence]] - looped recurrence with RMS state-norm anchoring.
- [[hyperloop-transformers]] - loop-level hyper-connections.
- [[manifold-constrained-hyper-connections]]
- [[sst-v2]] - horizontal latent-state cache, right-shifted two-pass training.
- [[hrm-text]] - recurrent pretraining; reasoning-over-loss pattern.
- [[recirculation]] - depth and step feedback of deep activations.
