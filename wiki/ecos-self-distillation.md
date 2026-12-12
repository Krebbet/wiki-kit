# ECOS: Exploration-Calibrated On-Policy Self-Distillation

Alibaba Amap / UNSW / CSIRO (arXiv:2612.09310). Reward-extrapolated on-policy self-distillation (ExOPSD) can suffer "exploration collapse" (completion entropy and length drop toward zero). ECOS predicts each target's first-order effect on completion entropy and tilts only the over-aggressive targets, at +1.5% wall-clock.

## Method
- Teacher is an EMA of the student that sees the verified answer; loss is forward KL.
- Extrapolated target: q ∝ p_T^(1+w) p_s^(-w), w in 0.05-0.30 (w = 0 is plain OPSD).
- Entropy-flux estimate per trajectory; if the predicted change exceeds the teacher-relative budget, apply an exponential tilt found by bisection.

## Results
| 5-task average (3 seeds) | OPSD | ExOPSD | ECOS |
|---|---|---|---|
| Qwen3 1.7B | 57.0 | 60.2 | 62.5 |
| 4B | 65.8 | 67.5 | 69.1 |
| 8B | 69.2 | 67.1 | 70.3 |
- 10 of 13 uncalibrated extrapolated Physics-1.7B runs collapsed; the flux score flagged all 10, ~3.3 steps ahead (token entropy 6/10, teacher-student KL 0/10). No false-positive rate.

## Caveats
Found by the ingest pass, not stated by the authors and not re-verified:
- ECOS's Table 1 numbers equal the best-w value in Table 5 in 14/15 cells, which suggests w was selected on test.
- Table 2's per-seed Physics-1.7B baselines do not reproduce the Table 1 means.
- Qwen3 only; no code link in the capture; capture appears to stop partway through Appendix B.

## Source
- `raw/research/weekly-2026-12-12/03-ecos-self-distillation.md`
- https://arxiv.org/abs/2612.09310

## Related
- [[conflicts/exopd-output-space-extrapolation]]
- [[verifiable-opd]]
- [[ride-opd-residual-extrapolation]]
- [[anti-self-distillation]]
- [[rlsd-self-distilled-rlvr]]
