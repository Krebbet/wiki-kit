# Harness anti-patterns — unhobbling frontier models

An Anthropic post (claude.dev, 2026-12-08) argues that harness structure added to patch older models now often adds cost or lowers performance on frontier Claude models and should be audited out. **Collect-but-confirm:** vendor-run figures on a toy support-desk benchmark the authors built, with no stated task count, trial count or variance.

## Anti-patterns and reported effects

| Anti-pattern | What the post reports |
|---|---|
| Verification rituals ("double-check") | Forcing Opus 5.5 to re-look up orders after refunds or escalations: ~23% more cost, no gain |
| Reviewer on every tool call | ~89% more cost per ticket, no accuracy gain |
| Forced sub-agent delegation | ~55% more cost per ticket; the main agent often repeated the lookup |
| Prescriptive process and rules | Claude Code removed over 80% of its system prompt for Opus 5 / Fable 5 with no measurable coding-eval loss |
| Forced "think" tools | Unnecessary with interleaved thinking; asking Opus 5.5 to write out reasoning may get the request declined |
| Narrow tools | Become a ceiling; given a shared SQL database, Claude built its own coordination tables |
| Tight token budgets | A visible 6,000-token countdown: 41% of the last five tickets per shift resolved, against 100% with 40,000 |
| Emphatic boosters (IMPORTANT, MUST) | "Be extra careful" added a check and ~11% cost; use the effort parameter |

## Remedies

- `/claude-api prompt-audit` and `/claude-api harness-audit`; `/doctor prompt-audit` for CLAUDE.md and skills. With eight anti-patterns planted one at a time, the matching audit cut cost per ticket ~23% on average (authors planted them; illustrative).
- In unattended runs, give the agent a tool to report broken environments (missing file, bad credential, silent tool failure).
- Run evals before and after. The right structure shifts with model capability.

## Limits

Claude-only and mostly frontier-tier; most support-desk results report cost with little accuracy detail. The capture lacks the figures and the closing guidance tables.

## Source

- `raw/research/weekly-2026-12-13/01-unhobbling-agent-harnesses.md` (https://claude.dev/blog/unhobbling-agent-harnesses/)

## Related

- [[conflicts/harness-minimalism-vs-scaffolding]] — vendor support for the minimal side along the capability-tier axis
- [[evaluation/harnesstax]] — independent controlled data on subagent and prefix cost
- [[patterns/fold-subagents-into-main-loop]] — same fold-in guidance
- [[patterns/freehand-minimal-harness]] — same direction at frontier tier
- [[patterns/claude-platform-cost-optimization]] — `prompt-audit` lever
- [[patterns/effective-harnesses]] — earlier scaffolding this post says newer models need less of
