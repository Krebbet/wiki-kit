# ZGCM-1.5-27B: gains and limits of benchmaxxing

ZGCM (arXiv:2612.09708). SFT-only post-training of Qwen3.8-27B on tasks synthesized from public-benchmark failures ("Environment-Task RSI"). All targeted benchmarks rise; held-out transfer is uneven and executions get longer and costlier.

## Method
- Per benchmark: diagnose failures, synthesize new tasks + verifiers, decontaminate, collect verified teacher or skill-assisted rollouts, train an expert; then joint SFT on the merged data plus general data.
- ~482M supervised / 1.08B total tokens; skills stripped from training inputs.

## Results
- Targeted (base -> ZGCM): Terminal-Bench 2.1 70.8 -> 83.2; DeepSWE 42.2 -> 57.5; SWE Atlas QnA 47.4 -> 58.1.
- Held-out: OfficeQA-Pro 33.3 -> 43.3 and HLE subset 40.7 -> 45.4, but TerminalWorld 51.0 -> 46.0 and BankerToolBench 20 -> 16.
- Evaluator shift: an APEX-1.0-only expert gains 5.7 on 1.0 and loses 12.9 vs base on 1.1.
- Merging experts can cost: Toolathlon 78.7 (expert) vs 68.5 (joint).
- Skill-assisted distillation on FrontierFinance: 58.2 vs 54.6 direct, with tool calls per task up 2.6x from base.

## Caveats
- DeepSWE and SWE Atlas training tasks share repos and base commits with the eval (authors flag this).
- Decontamination differs per benchmark; no overlap check against held-out sets found.
- No seeds or CIs on main tables; quantized (W4A8) model has no accuracy evaluation found. Release links not verified.

## Source
- `raw/research/weekly-2026-12-12/04-zgcm-benchmaxxing.md`
- https://arxiv.org/abs/2612.09708

## Related
- [[terminal-universe]] - parallel SFT-only environment synthesis.
- [[skillopt]]
- [[coevo-rsi]]
- [[evolutionary-search-eval-rigor]]
- [[rsi-exam]] - visible-to-hidden gap for agentic optimisation.
