# HarnessTax — harness versus model effects on cost and success

HarnessTax (arXiv 2612.05657, UC Berkeley / Arena preprint) swaps Claude Code, Codex CLI and Pi under fixed models and finds that success rarely changes detectably while cost often does: a median 1.33x "harness tax" at similar success, up to 5.1x. **Collect-but-confirm:** preprint; released code and data were not checked.

## Setup

Eight models (Claude Fable 5, Opus 5.5, Opus 4.8, Sonnet 4.6, Haiku 4.5, GPT-5.6 Sol and Luna, Kimi K3), with Cursor CLI on a subset. SWE-bench Lite and Terminal-Bench 2.0 (30 tasks x 3 runs), Terminal-Bench 4.0 (63 x 1) and TB-Science (70 x 1). 7,092 main runs. Paired sign-flip tests, equivalence testing and Holm correction.

## Results

- SWE/TB2/TB4: cost gaps detectable in 51 of 72 harness comparisons (37 after Holm); success gaps in 2 of 72 (0 after Holm).
- Success spread across harnesses is about 1/9 of the spread across models (1.8 vs 15.9 pp SD).
- Pi (four tools) is on the cost-success Pareto frontier on all four benchmarks, though not always cheapest.
- A vendor's own harness never detectably beats the best alternative.
- **Short tasks:** instructions and tool definitions are 94% of Claude Code's extra cost over Pi (Fable 5, SWE-bench Lite). **Long tasks:** accumulated context (51%) and output (25%) dominate (estimated split).

## Component ablations

- **Subagents** (GPT-5.6 Sol): 3.0x cost on TB2 at high effort, 10-24x at max effort on SWE/TB2, no detectable success gain and no speed-up.
- **Tool-output cap** (2,000 tokens): cost -26% (Luna) and -14% (Sol), no detectable success change.
- **Earlier compaction** (Claude Code, Opus 5.5, 15 TB4 tasks): at a 100.8K threshold, -13.3 pp success (p=0.063, not detectable) and 1.70x cost; at 64.8K, -24.4 pp (survives Holm).
- **Four direct tools** replacing Codex tools and code mode: cheaper in 10 of 12 comparisons, only one surviving correction.

## When success does differ

Missing system features (Pi lacks image resizing and a default bash timeout), background servers killed at agent exit, refusal retries in Codex, and subagents fetching benchmark material when the parent omits the offline rule (restated in only 24% of prompts in one Claude Code cell).

## Limits

"No detectable difference" is not equivalence: the test catches a true 10 pp gap about half the time. TB4 and TB-Science are one run per task. API format translation and access-route differences confound some pairs. Ablations cover mostly Codex with GPT-5.6.

## Source

- `raw/research/weekly-2026-12-13/03-harnesstax.md` (https://arxiv.org/abs/2612.05657)

## Related

- [[conflicts/harness-minimalism-vs-scaffolding]] — adds controlled cost evidence
- [[patterns/freehand-minimal-harness]] — agrees on cost, finds larger success effects
- [[patterns/harness-anti-patterns]] — vendor account of the same overheads
- [[patterns/fold-subagents-into-main-loop]] — subagent cost
- [[patterns/compaction-over-long-context]] — tension on compaction frequency
- [[evaluation/shellbench]] — model gap exceeds harness gap
- [[patterns/sol-pi-harness-efficiency]] — observation-handling savings
