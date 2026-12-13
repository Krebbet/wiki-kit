# Judge panels — when majority vote trails a single judge

"When Majority Vote Hurts" (arXiv 2612.11523) finds that on adversarial agent-trace success judging, a fixed five-vendor majority vote trailed one judge chosen with labels, and that votes alone cannot show which to trust. **Collect-but-confirm:** single preprint, one judge prompt, no verifiably public code.

## Results (balanced accuracy, selected judge minus majority)

| Setting | n | Difference |
|---|---|---|
| AgentDojo under injection, cross-fitted selection | 460 | +0.084, CI [-0.008, 0.155] (includes 0) |
| NVIDIA injection benchmark, plan committed beforehand | 1,131 | +0.099, CI [0.083, 0.115] |
| Clean AgentRewardBench (post hoc) | 782 | +0.041, CI [0.021, 0.065] |
| Open-weight panel | 675 | about 0 |
| SWE-agent trajectories, six open judges | 1,210 | **-0.033** (majority wins) |

## Why

- Equal weighting lets mediocre judges outvote a good one, and correlated judges act as a bloc.
- On AgentDojo the majority erred mainly by rejecting real successes, not by approving hijacked runs.
- Theory: votes alone do not identify which verdicts are correct without structural assumptions.

## Practical use

- Audit the aggregation rule on labeled data; do not read agreement alone as correctness. Most of the mean recovery came with about 20-40 labels, but at 40 labels calibrated selection was still worse than majority in 16% of draws.
- Label-free weighting (Dawid-Skene and similar) was unreliable.
- [[patterns/sierra-monitor-eval-of-evals]] gates on multi-model agreement but also scores against team labels, which is the audit this paper recommends.

## Source

- `raw/research/weekly-2026-12-13/04-majority-vote-hurts.md` (https://arxiv.org/abs/2612.11523)

## Related

- [[evaluation/llm-as-judge]] — calibration protocol and judge choice
- [[patterns/sierra-monitor-eval-of-evals]] — agreement as a gating signal
- [[evaluation/spec-test-coverage-gap]] — two-judge panel validated on labels
- [[patterns/topology-taxonomy]] — majority-vote convergence criterion
