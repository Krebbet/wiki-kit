# LoopMax: speculative decoding for looped Transformers

NUS (arXiv:2612.11533). Drafts with a shallow pass of the looped target itself and verifies several blocks in one full-depth pass. Claims lossless 9.90x over autoregressive decoding (greedy), 1.85x over DFlash and 2.82x over LoopSpec, on Ouro-1.4B/2.6B and Huginn-3.5B.

## Method
- Drafter shares the frozen target's backbone; only copied attention projections are trained (403-892M params). 16-token parallel block.
- Drafter reads the target's final-loop KV cache (+18-48% speedup over first-loop KV).
- Verification runs d < R loops; after >= 8 consecutive matches another block is drafted, then saved states resume through the remaining loops. (d,R) = (1,4) Ouro, (8,32) Huginn.
- Training: ~1.4M target-regenerated conversations, one epoch on 8x H200.

## Results
- 7 benchmarks, batch 1: mean acceptance length 16.3 tokens vs DFlash 5.9; nucleus sampling 7.67x.
- SGLang serving: peak 10.1-14.3x at concurrency 1, falling to 5.1-5.5x at concurrency 16.

## Caveats
- DFlash baseline uses a different training loss (CE only vs 0.1 CE + 0.9 L1), so architecture and loss are confounded.
- No drafter/KV memory footprint; code and weights linked, not checked.
- Not evaluated on larger looped models (GLM-5.4, Inkling 2 Mini are only cited).

## Source
- `raw/research/weekly-2026-12-12/02-loopmax.md`
- https://arxiv.org/abs/2612.11533

## Related
- [[mixture-of-loops-transformer]] - cross-loop KV reuse.
- [[loopback-transformer]]
- [[hyperloop-transformers]]
- [[recurloop-transformer]]
- [[orthrus]] - trainable diffusion drafting on a frozen backbone.
- [[tidar]]
