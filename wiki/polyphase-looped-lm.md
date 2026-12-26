# Polyphase Looped Language Models

arXiv:2612.39608. Looped LM that averages next-token distributions from K phase-shifted copies of the final loop state; lower loss than Parcae at matched parameters and tokens (140M-1.3B), at 30% more total layer applications.

## Method
- After R rounds, shift h(R) by K equally spaced phases of two learned directions, run the loop block once more on each (batched), and minimise -log of the mean distribution (loss of the average, not average of losses).
- Default (R,K,P) = (4,4,1); drops Parcae's stabilizers.

## Results
- Val loss -0.058 (140M) to -0.037 (1.3B) vs Parcae; LAMBADA +4.2-4.4 pts.
- At 370M, extra Parcae rounds add nothing (11 rounds 2.6186 vs 8 rounds 2.6150); polyphase 2.5676.
- GSM8K 19.7 vs 12.7 (370M), 42.8 vs 39.4 (1.3B); worse than Parcae at 140M.
- Single-sequence latency 23-27% lower (H200).
- Sequential form (last K rounds): average of losses 2.6214 vs loss of average 2.5779. It reaches 2.5532 in another configuration, at higher latency.

## Caveats
- Single seed except two at 370M; small scale only. Code linked (not verified).
- Large BBH gains in the paper's Table 2 use non-default shapes and older eval code.

## Source
- `raw/research/weekly-2026-12-26/04-polyphase-looped-lm.md`
- https://arxiv.org/abs/2612.39608

## Related
- [[loopback-transformer]]
- [[hyperloop-transformers]]
- [[recurloop-transformer]]
- [[looptitan]]
- [[conflicts/looped-parameter-sharing-benefit]]
