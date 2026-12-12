# MiniMax Sparse Attention 2 (MSA2)

MiniMax (arXiv:2612.07395) redesigns its two-branch block-sparse attention around GPU matrix-unit and special-function limits and ships it in every layer of the 2.74T-param MiniMax-M4. Claims 4x less per-token per-layer KV than M3, and 4.48x / 8.00x FP8 prefill / decode sparse-attention TFLOP/s over MSA (kernel-level, not end-to-end).

## Method
- **Main branch:** shared-KV MQA, 128 query heads, one 256-d vector per token serving as both K and V; RoPE on 64 dims, value drops the rotary slice. 128-token blocks, top-16 (2048 tokens).
- **Index branch:** 16 query heads, one 128-d key head; block score = max over raw logits (no exp/softmax at inference), trained by grouped per-head KL with a shared cross-head normalizer.
- **Softmax Pool:** learned probe pools every 4 index keys into one.
- **2-layer lookahead:** layer n's indexer reads layer n-2's residual, so block selection and KV fetch overlap earlier layers; full KV offload during decode.
- Lookahead and pooling can be switched on mid-pretraining.

## Results
Ablations are small-scale, without seeds.
- KV sharing costs quality at head dim 128 (MMLU 48.0 -> 46.8, GSM8K 35.2 -> 31.6); the penalty vanishes at 256.
- Lookahead switched on without retraining drops RULER-32K MK 81.8 -> 70.2-74.8; recovers with continued training.
- 4x Softmax Pool matches the uncompressed indexer on RULER-24K; average pooling collapses (MK 17 vs 79).
- Reusing another layer's Top-k collapses retrieval, as does reuse across query tokens (contrasts with IndexCache-style index sharing).
- Uncompressed indexer is 66% of prefill time at 1008K.

## Caveats
- No M4 benchmarks, quality comparison against dense attention, or serving throughput in the sections read (kernel and appendix sections partly skipped).
- Single-token-key needle at 128K falls 94.5% -> 74.5% with compression; keeping 5 indexer layers uncompressed restores 93.4%.

## Source
- `raw/research/weekly-2026-12-12/01-minimax-sparse-attention-2.md`
- https://arxiv.org/abs/2612.07395

## Related
- [[deepseek-v4]] - shared-KV sparse attention predecessor.
- [[kimi-k3]] - hybrid linear attention route to 1M context.
- [[triattention]] - training-free KV cost reduction.
- [[conflicts/long-context-attention-vs-recurrent-memory]] - attention-side data point, not a head-to-head.
