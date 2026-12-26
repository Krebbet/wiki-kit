# Nesterov Policy Optimization (NPO): anchored off-policy RL without importance ratios

arXiv:2612.41057 (Microsoft Research). Ratio-free policy-mirror-descent objective with a lookahead-EMA anchor; claims no collapse and near-zero perplexity drift under async, FP4-mismatched rollouts. Single run per configuration.

## Method
- Token loss `-A_i*h(s,a_i) + 1/2 E_{v~mu}[h(s,v)^2]`, `h` = mu-centered `log(pi_theta/pi_anchor)`; `A_i` group-mean-centered reward.
- Anchor: EMA `m <- beta*m + (1-beta)*theta`, then `phi = alpha*theta + (1-alpha)*m`; defaults beta 0.99, alpha 0.90.
- Gradient is score centering (SC) with an anchor-adjusted advantage. Needs sampler top-128 logprobs plus a tail bucket, and an FP32 anchor average.

## Results
Qwen3.6-35B-A3B, W4A16 FP4 rollouts synced every 32 updates. Peak step (dPPL = perplexity change vs base):

| Task | NPO (dPPL) | Best baseline (dPPL) |
|---|---|---|
| Countdown Pass@1 | 83.98 (-0.04) | GSPO 68.16 (-0.02) |
| AIME 24-26 Pass@1 | 51.67 (-0.05) | TIS-SC 48.33 (+0.65) |
| Agentic (ALFWorld/Sokoban/WebShop) | 85.81 (+0.04) | BPO 63.15 (+0.68) |

Final step: NPO 82.42 / 51.67 / 85.81 vs best baselines 32.52 / 31.25 / 48.96.

## Caveats
- One run per configuration; peak step picked on the small evaluation set; FP4 mismatch is simulated.
- No EMA-only-anchor arm, so lookahead's value over plain EMA is not isolated.
- No reverse-KL baseline ([[regularized-score-centering]], [[reinforce-k]]).
- Code linked (github.com/callsys/NPO, not checked).

## Source
- `raw/research/weekly-2026-12-26/01-nesterov-policy-opt.md`
- https://arxiv.org/abs/2612.41057

## Related
- [[regularized-score-centering]]
- [[reinforce-k]]
- [[conflicts/reinforce-k-vs-reverse-kl-score-centering]]
- [[vimpo]]
- [[llamarl]]
