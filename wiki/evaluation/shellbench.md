# ShellBench — everyday delegated work across models and harnesses

A 100-task benchmark of short, everyday delegated requests, run across 12 models and 5 agent harnesses (53,100 graded runs), where the best models pass about six in ten tasks and model choice moves scores far more than harness choice. **Collect-but-confirm:** published on the OpenClaw blog, and OpenClaw is one of the five harnesses evaluated.

## Design

- Tasks are said to draw on 10M+ anonymized real agent interactions (method not described). Median request 43 words; median workspace 188 files; most include a complication (stale records, look-alike accounts, conflicting or potentially malicious content).
- 90 tasks rubric-graded (721 criteria; the post gives 381 safety criteria), 10 code-tested. A rubric task passes only if every required criterion passes. Each run judged once; judge and calibration not named.
- Harnesses: Claude Code, Codex, Hermes, OpenClaw, Pi.

## Headline results (self-reported)

- Pass rate averaged over harnesses: GPT-6 Astra 62.5%, Claude Fable 5.2 61.9%, GPT-6.1 Sol 61.4%.
- Median best-to-worst gap: 45.7 points across models within a harness vs 6.2 points across harnesses for a fixed model (top five models: 15.2 vs 9.9).
- Harness averages span 2.36 points (OpenClaw 45.23%, Pi 45.22%, Hermes 45.11%, Codex 45.04%, Claude Code 42.87%); no intervals or significance tests.
- Reliability: GPT-6 Astra passes 75.1% of tasks at least once in three attempts, 48.8% all three times.
- Safety: 15.7% of all runs failed at least one safety check; 9.9% of runs meeting every correctness criterion (2,589 of 26,151) still failed a safety requirement.
- Evidence citing is a common failure: in one task 522 of 531 attempts picked the right answer but only 152 met every requirement.
- Cost per run (study prices): GPT-6 Astra $1.10, Fable 5.2 $0.83, GPT-6.1 Sol $0.19, DeepSeek V4.1 Flash $0.05 at 39.7% pass.

## Caveats

12 models × 5 harnesses × 100 tasks × 3 attempts is 18,000, not 53,100; the captured text does not state the run matrix. No code, data or paper link in the captured text. Single-pass judging.

## Source

- `raw/research/weekly-2026-11-29/02-shellbench.md` — openclaw.ai/blog/shellbench (captured 2026-11-29).

## Related

- [[evaluation/agents-last-exam]] — also finds model choice outweighs harness choice
- [[evaluation/learn2play-bench]] — larger same-backbone harness effects on a different task type
- [[evaluation/terminal-bench-continuous-benchmarks]] — harness gaps depend on run conditions
- [[patterns/harness-design-space]] — outcome data across five harnesses
- [[patterns/sol-pi-harness-efficiency]] — Pi harness efficiency
- [[evaluation/rigorbench]] — completeness discipline distinct from capability
