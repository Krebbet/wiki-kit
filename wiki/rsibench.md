# RSIBench: can agents improve their own harnesses?

arXiv:2612.41450. 100-task recursive harness-revision benchmark with frozen weights: all 7 models show positive held-out lift (+0.55 to +8.33 pp), from one search per cell with large baseline variance.

## Method
- Editable surface: 18 modules of the Pi 0.82.1 harness. The inherited harness executes tasks and proposes the next revision (5 rounds, one candidate each).
- Accept gate uses training tasks only: mean up, at least 2 tasks improved, no perfect task falling to 1/3 or lower.
- Terminal-Bench 2.1, EdgeBench, DeepSWE, ScienceAgentBench; 50 train / 50 held-out, k=3.

## Results
- Overall held-out lift: Opus 5 +8.33, Kimi K3 +7.05, GLM-5.3 +3.44, DeepSeek V4 Pro +2.67, Opus 4.8 +2.44, GPT-5.6-Sol +1.78, GPT-5.5 +0.55.
- 32/140 revisions accepted; 16 of 21 runs with an acceptance improve held-out.
- Post-hoc: runs editing only agent loop / session / tool runtime 9/9 improve (+8.14); prompt-only 4/6 (+1.87).
- 30-round runs: no acceptance after round 4.
- Evolved Pi still trails frozen Codex by 0.95 pp (GPT-5.6-Sol).

## Caveats
- No fixed-initial-harness proposer control, so recursion is not separated from plain search.
- 8-15 held-out tasks per domain; one baseline cell swings 33-67 across runs.
- No code link seen in the captured text (the weekly scan reported code; unverified).

## Source
- `raw/research/weekly-2026-12-26/03-rsibench.md`
- https://arxiv.org/abs/2612.41450

## Related
- [[self-evolving-agent-harness]]
- [[recurva-nested-loop-rsi]]
- [[rsi-exam]]
- [[resolution-hypothesis]]
- [[memoharness]]
