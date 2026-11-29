# Spec-test coverage gap — overspecified tests in SWE-bench

Aggarwal and Hu (arXiv 2611.31839) use a two-model judge panel to flag tests that demand details the task never states, flagging 23% of SWE-bench Verified and 35% of public SWE-bench Pro tasks, with execution-based support on Verified only. Single preprint.

## Method

- Claude Opus 5.5 and GPT-6.1 Sol score each task 1–4 from the specification, failing-test names and test patch only; the lower score counts, so a flag needs both.
- Validated on 206 held-out labeled tasks: flags 89% of known-overspecified (100/112) and 4% of known-fine (4/94); inter-judge kappa 0.82 (0.61–0.62 on full benchmarks). Recall 97% on tasks OpenAI excluded from Verified, 78% on Pro tasks later repaired.
- 3,917 model calls, about $138.

## Findings

- Flagged: 117/500 Verified (23%); 258/731 public Pro (35%; 31% outside validation tasks).
- Top-30 Verified submissions resolve 31% of flagged tasks vs 88% of unflagged.
- Relaxing flagged tests (93 of 108 produced valid loosened tests) lets 61% of previously failing candidate patches pass; forced loosening on unflagged tasks flips 29%, and 0% when the relaxer sees no judge findings (vs 49% on flagged).
- Counting every flip as resolved adds up to 12 points to a submission and changes the rank of 28 of the top 30 (**upper bound**, not corrected scores).

## Limitations

Pro false-flag rate unmeasured and no execution check on Pro; flipped patches are not proven correct; the relaxer is also one of the judges. Code stated at github.com/ObviAvi/Spec-Test-Coverage-Gap (not checked).

This is a test-validity axis, separate from training contamination.

## Source

- `raw/research/weekly-2026-11-29/05-spec-test-coverage-gap.md` — arXiv 2611.31839 (captured 2026-11-29).

## Related

- [[evaluation/swe-bench-pro]] — 35% of public tasks flagged
- [[conflicts/swe-bench-contamination]] — separate axis, supports neither position
- [[evaluation/swe-cycle]] — another audit of SWE-bench-style instances
- [[evaluation/terminal-bench-continuous-benchmarks]] — benchmark-defect theme
- [[evaluation/llm-as-judge]] — multi-judge validation against labeled examples
