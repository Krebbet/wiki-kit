# Freehand — minimal "decide-nothing" agent harness (crutch-to-cage thesis)

Freehand (arXiv 2612.02442, Microsoft Research-affiliated, code released) argues that for frontier models, preset prompts, tool suites, timeouts and threshold compaction are a "cage": decisions fixed before the model sees the task. It shows a minimal harness (one bash tool, an editable transcript file, a status meter) beating each vendor's first-party harness on score, cost and runtime, while reversing on lower-tier models. **Collect-but-confirm:** authors' own evaluation; model and benchmark names are future-dated and not independently verifiable here (2026-12-06).

## Mechanism

- **Prompt:** ~200 words, descriptive, no workflow rules, no runtime reminders (static prefix ~0.35K tokens vs ~1.2K for Pi and ~15.1K for Codex).
- **One tool:** `bash(command, timeout_s?)`; the model picks its own timeouts. Control returns to the model instead of a fixed cutoff.
- **Editable transcript:** the active conversation is a mutable `transcript.json` in the provider's native schema. The model prunes or condenses turns itself and can insert base64 screenshots as image blocks (vision without a vision tool).
- **Status footer:** one line per turn (turn, context size, cumulative tokens and cost, elapsed time). It reports state and gives no instructions.
- **Boundaries stay in the host:** permissions, sandboxing and budgets are enforced by the environment, not the prompt.
- **Audit of 8 harnesses:** built-in tool counts Codex 23, Claude Code 22, Gemini CLI 16, DeepSeek Harness 34, OpenCode 10, Pi 4. Compaction triggers: Codex at 90% of window, DeepSeek 80%, Claude Code near window minus 33K.

## Results (self-reported)

Setup: GPT-6-astra and Claude Opus 5.5 on five benchmarks (Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1, AutomationBench) plus Gemini 4 Carbon on Terminal-Bench 4; 11 settings, identical containers and official verifiers, 191 rounds, list-price cost.

- Beats the first-party harness in all 11 settings: +5.1 pp mean at 49% lower cost ($3.73 vs $7.34).
- Mean over 10 GPT/Claude settings: Freehand 63.2% at $3.23/task and 31.7 min; first-party 58.4% / $6.70 / 33.0 min; Pi 59.3% / $4.49; DeepSeek Harness 57.4% / $12.76; OpenCode 56.8% / $5.16.
- OSWorld 2.1: 76.2% (Astra) and 80.1% (Opus) at about a quarter of first-party cost. Terminal-Bench 4: 57.1% / 61.9% / 57.1% (Carbon, vs Gemini CLI 49.5%).
- Same-machine lockstep rerun: other harnesses take 17-62% longer. p<0.001 on aggregate score and cost gains (permutation and cluster bootstrap).
- **Ablations (GPT-6-astra):** swapping model-driven context editing for 90% auto-compaction leaves accuracy flat (ALE 67.7 vs 67.5; TB4 56.8 vs 57.1) but costs +19% / +7%. Restoring Codex's prompt and tools lowers accuracy (-3.8 / -2.5 pp) and raises cost +68% / +53%. mini-swe-agent (bash-only but fixed template and 30 s timeout) scores 53.7% vs 57.1%; the 30 s cutoff interrupts 60% of TB4 tasks. The gain is returned control, not tool count.
- **Trajectory mechanisms:** input tokens fall 44-91% (OSWorld Astra 12.66M to 1.11M); models write bespoke scripts (85.1% multi-stage calls on ALE vs 51.5% in Codex); polling vanishes (Codex 11.6 write_stdin polls per task, Claude Code 38-199 injected reminders); context editing scales with horizon (0.2% of AutomationBench tasks, 58-64% TB-Science, 78-92% OSWorld). Codex's system prompt alone triggers false refusals on a benign protein-docking task (10/10 vs 0/10).

## Crutch-to-cage reversal

On lower-tier models the first-party harness wins on TB4: GPT-6 Sol 34.9 vs Freehand 29.2, Claude Sonnet 5.5 41.6 vs 34.9, DeepSeek V4.1 Flash with DeepSeek Harness 28.9 vs 23.8. Pooled interaction test +11.0 pp reversal (p<0.001); significant for the Claude family, borderline for GPT (p~0.05, CI includes 0).

## Limitations

- Authors' evaluation; cross-round SD up to 4 pp; some tests borderline; list-price cost, normalized runtime.
- Crossover point (model scale, reasoning budget, horizon) not mapped.
- Frontier models are post-trained on first-party tool schemas, so the bias direction is unclear.
- No security evaluation; safety rests on external sandboxing. An editable transcript is an unexamined attack surface (see [[security/compaction-authorization]]).
- Sub-agents and multi-agent division of labour left to future work.

## Relevance

Gives a quantified counter-position to scaffolding-heavy harness design, with capability tier as the likely moderator. See [[conflicts/harness-minimalism-vs-scaffolding]]. Its cost saving from model-driven context edits is evidence for agent-managed memory over threshold compaction.

## Source

- `raw/research/weekly-2026-12-06/04-freehand.md` — arXiv 2612.02442; code github.com/microsoft/FreeHand, project page microsoft.github.io/FreeHand.

## Related

- [[conflicts/harness-minimalism-vs-scaffolding]] — open conflict this page anchors
- [[patterns/harness-design-space]] — heavy-preset regime Freehand argues against
- [[patterns/sol-pi-harness-efficiency]] — searches for efficiency mechanisms; Freehand removes them
- [[patterns/agentic-harness-engineering]] — adds evolved components; Freehand removes presets
- [[patterns/harness-scaling-position]] — says system-layer design is the next bottleneck
- [[patterns/effective-harnesses]] — prescriptive scaffolding vs descriptive-only prompt
- [[patterns/self-gc-context]] — model-driven context pruning
- [[patterns/compaction-over-long-context]] — frequent compaction vs model-driven edits
- [[patterns/fold-subagents-into-main-loop]] — same simplification direction
- [[patterns/direct-corpus-interaction]] — shell as general interface
- [[evaluation/shellbench]] — model gap exceeds harness gap
- [[evaluation/agents-last-exam]] — benchmark used
- [[evaluation/terminal-bench-continuous-benchmarks]] — timeout and wall-clock sensitivity
- [[evaluation/osworld-v2]] — GUI tasks via scripts
- [[deployments/deepseek-v4-1-flash]] — lower-tier model where DeepSeek Harness wins
- [[security/microsoft-execution-containers]] — OS-level boundaries in place of prompt rules
