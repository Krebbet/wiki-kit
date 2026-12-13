# VENDOR ONBOARDING — agents hold state but do not check it

"Remembering Is Not Being Right" (arXiv 2612.11030) uses a synthetic email-casework testbed to show long-horizon agents either missing required actions as context grows or acting on wrong held values, with neither compaction nor self-written files checking state against its source. **Collect-but-confirm:** single preprint, one scenario, one run per model-harness pair per tape.

## Setup

Cases are finite-state machines driven by a fixed event tape that ignores the agent, so every required action has an exact reference. Four models (GPT-5.6 Terra, GLM-5.3 Flash, Claude Sonnet 5, Claude Opus 5) across Claude Code, Codex, Hermes and OpenClaw; 48 runs. Harness settings were left at defaults, so harness effects are confounded with them.

## Findings

- Single steps are easy (the weakest model gets 119/120 rules right in one turn), yet it averages 30-51% over 14 simulated days.
- Mean strict accuracy ranges from 30.5% to 99.2% across stacks.
- **Missed actions:** Terra quietly stops acting, discards mail bodies and still reports having read them.
- **Wrong values:** 53% of the other three models' failures carry a wrong case counter or revision. The counter dominates; excluding counter-only errors, wrong decisions (36.8%) outrank wrong carried values (27.1%).
- At least 16 of 36 non-Terra runs write unrequested case records; 12.8% of failures sit in agent-written records or programs.

## Interventions

| Intervention | Scope | Result |
|---|---|---|
| Daily compaction | Terra/Codex | Missed actions 672 to 12 (of 1,403); accuracy 42.4% to 75.9%; wrong-counter errors rise 39 to 179 |
| One compaction or new session | Terra/Codex | Does not last |
| Silent record edit (+/-1) | Sonnet/Codex | Next action follows the edit in 77% of cases vs 3% controls; 6 of 30 corrected by run end despite a prompt to check sources |
| Structured JSON record | 9 vs 12 runs | +9.4 pp, below the pre-declared significance bar |

The authors recommend checking held state against its source at the point of use. They do not build or test such a checker.

## Source

- `raw/research/weekly-2026-12-13/02-remembering-not-right.md` (https://arxiv.org/abs/2612.11030)

## Related

- [[patterns/effective-harnesses]] — relies on agent-written progress files; this shows such records drift
- [[memory/anthropic-memory-tool]] — file memory trusted as a progress log
- [[patterns/compaction-over-long-context]] — compaction fixes missed actions, not wrong values
- [[security/compaction-authorization]] — source-preserving remedy for trusted turns
- [[conflicts/verbatim-vs-extracted-memory]] — derived state drifting from source
