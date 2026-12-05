# Freehand: a minimal agent harness for frontier models

arXiv:2612.02442 (Microsoft Research / XJTU / ZJU / Fudan). Argues that for frontier models, preset harness decisions (prompted workflows, tool suites, fixed timeouts, threshold compaction) cost more than they save. A minimal harness (one bash tool with model-set timeouts, an editable transcript file, a per-turn cost and context meter, a ~200-word descriptive prompt) reports +5.1 pp mean over first-party harnesses (Codex, Claude Code, Gemini CLI) at $3.73 vs $7.34 per task (-49%). All numbers are self-reported by the authors.

## Method
- Keeps only the ReAct loop and hands strategy, execution and memory to the model.
- Prompt: ~200 words describing the runtime, no workflow, no reminders.
- Tool: a single `bash(command, timeout_s?)`. The model sets timeouts; there are no file, search, patch or GUI wrappers. A reply without a tool call ends the loop.
- Memory: active history is a mutable `transcript.json` in the provider's native schema. The model prunes, condenses and checkpoints it via bash, and can insert base64 screenshots as image blocks. A one-line footer reports turn, context size, cumulative tokens and cost, and elapsed time.
- Hypothesis: presets are a crutch for weak models and a cage for frontier ones; returning a decision requires also returning the lever for it.
- Audit of 8 harnesses: static prefixes of ~1.2K-15.1K tokens and 4-34 default tools; Freehand ~0.35K.

## Results
- Setup: GPT-6-astra and Claude Opus 5.5 on 5 benchmarks, plus Gemini 4 Carbon on Terminal-Bench 4, giving 11 settings; 191 evaluation rounds. Benchmarks: Terminal-Bench 4 (63 tasks), Terminal-Bench Science (70), Agents' Last Exam (105), OSWorld 2.1 (108), AutomationBench (600). Cross-round SD 0.2-4.0 pp.
- Highest score and lowest cost in all 11 settings. Gains over first-party harnesses reach +7.9 pp (OSWorld 2.1 Astra), +7.6 (TB4 Carbon) and +7.0 (TB4 Opus); per-setting cost reductions run 30-74%.
- Ten-setting means: score 63.2% vs first-party 58.4%, Pi 59.3%, DeepSeek Harness 57.4%, OpenCode 56.8%. Cost $3.23 vs $6.70, $4.49, $12.76, $5.16. Runtime 31.7 min vs 32-36.5. A same-machine lockstep rerun found the others 17-62% slower.
- mini-swe-agent (bash-only, fixed 30 s timeout) scores 53.7% vs Freehand 57.1% on TB4 at 35% higher cost; the timeout interrupts 38 of 63 tasks. This isolates returning control from mere simplicity.
- Ablations (GPT-6-astra): 90% threshold compaction keeps accuracy (ALE 67.7 vs 67.5) but adds 19% cost on ALE and 7% on TB4. Restoring Codex's prompt and tools drops ALE 67.5 to 63.7 (+68% cost). Codex's system prompt alone causes Turn-1 refusals on a benign task in 10/10 runs.
- Cumulative input tokens fall 44-91%. Case study (TB-Science): peak context 48.7K and $8.60 vs Codex 241.6K and $25.13.
- Crutch-to-cage reversal (TB4, 5 rounds): on lower-tier models the first-party harness wins by 5.1-6.7 pp (GPT-6 Sol: Codex 34.9 vs 29.2; Sonnet 5.5: Claude Code 41.6 vs 34.9; DeepSeek V4.1 Flash: DeepSeek Harness 28.9 vs 23.8). See [[deepseek-v4]].
- Behavior: 85.1% of Freehand calls on ALE are pipelines or scripts (Codex 51.5%); Codex averages 11.6 write_stdin polls per task; Claude Code injects 38-199 reminders per task.

## Applicability and caveats
- Applies to frontier-tier models, sandboxed bash-capable environments (safety moves to the environment), and as a minimal-harness baseline for harness-optimization work. The paper also suggests training models directly with shell, editable memory and a meter ([[polar-rl-harness]]).
- Models are API-only. Costs use unified list prices and runtimes are normalised, so they are not raw wall-clock. Some baseline rows come from only 2-3 rounds. Mostly a recombination (mini-swe-agent, Pi, agent-edited context); the contribution is bundling three levers and large-scale evaluation.
- Soft tension with [[memoharness]] and [[self-evolving-agent-harness]], plus [[skillopt]], [[macaron-v1]] and [[coevo-rsi]]: those present optimized or structured harness engineering as the source of gains, while Freehand argues fixed structure is a net cost on frontier models. This is an open tension, not a contradiction: they use different baselines and benchmarks and none was run head-to-head against a minimal bash harness. A conflict page is a candidate and needs user ruling.
- Self-managed context shows cost savings only (accuracy unchanged), a more modest claim than [[context-language-models]] and [[akv-cache-engineering]] imply.

## Reproducibility
Code at github.com/microsoft/FreeHand with a project page. Same prompt and interface across models, pinned harness versions, official verifiers. No independent reproduction seen.

## Source
- `raw/research/weekly-2026-12-05/05-freehand.md`
- https://arxiv.org/abs/2612.02442

## Related
- [[memoharness]] - optimized six-dimension harness; open tension.
- [[self-evolving-agent-harness]] - harness self-evolution; open tension.
- [[skillopt]] - same MSRA group; heavier external presets.
- [[macaron-v1]] - harness as co-optimized training target.
- [[coevo-rsi]] - model-harness co-evolution.
- [[context-language-models]] - LM edits its own live context as a file.
- [[akv-cache-engineering]] - agent-controlled context pruning.
- [[argus-agentic-runtime]] - role-separated runtime with admission contracts.
- [[polar-rl-harness]] - harness-agnostic proxy for RL.
- [[terminal-universe]] - Terminal-Bench style environments.
- [[deepseek-v4]]
- [[agents-a1-horizon-scaling]]
- [[wildawm-cua-environment-synthesis]] - GUI agents (OSWorld).
