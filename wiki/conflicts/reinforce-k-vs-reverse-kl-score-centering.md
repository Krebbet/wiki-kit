# REINFORCE-K vs Reverse-KL Score Centering (async RL stabilizer)

**Status:** open (soft). Opened 2026-12-19 by weekly-brief. Not like-for-like: different benchmarks and models; neither side has multi-seed evidence.

## Position A — reverse-KL penalty on score centering is the async-RL stabilizer

**Source:** [[regularized-score-centering]].

**Claim:** A reverse-KL penalty on top of score centering stabilizes asynchronous / off-policy RL and is best across six agentic benchmarks (+14.3% on AppWorld, per the wiki page).

## Position B — a single reverse-KL term with unclipped token-level IS beats SC + reverse KL

**Source:** [[reinforce-k]] (NVIDIA, arXiv:2612.27713).

**Claim:** On Qwen3.5-35B-A3B, REINFORCE-K (unclipped token-level importance sampling + reverse-KL, beta 1e-3, against engine-recorded log-probs) gets the best held-out TBLite result (62.2% solved@1, +14.7 over base), ahead of the SC + reverse-KL ablation (+11.5). On Qwen3.5-9B, SC + reverse KL ends at step 63 after a KL jump from one large-gradient update.

**Basis:** §5.2, Fig. 3. Single-run, no seeds, no released code.

## Why it is only a soft conflict

The ablation baseline is the paper's own re-implementation of SC + reverse KL, not the [[regularized-score-centering]] authors' setup; benchmarks differ (TBLite vs AppWorld-style agentic suite). The two papers agree that a reverse-KL term is the load-bearing piece; they disagree on whether score centering adds anything on top.

## Resolution rule

Run SC + reverse-KL and REINFORCE-K on the same async harness (same staleness, same base model, ≥3 seeds). If SC adds ≥ the seed spread, Position A holds; if not, SC is redundant given a correct IS correction (Position B).

## Related

- [[regularized-score-centering]], [[reinforce-k]], [[llamarl]], [[magistral]]
- [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] — adjacent RLVR-mechanism debate.

## Update 2026-12-26
[[nesterov-policy-opt]] (arXiv:2612.41057) offers a third route (lookahead-EMA anchor, no importance ratios). Its baselines include SC and TIS-SC but neither reverse-KL method, so it does not discriminate between Positions A and B.
