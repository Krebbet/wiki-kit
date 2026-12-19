# ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

ArtRL (UC Berkeley / Meta Superintelligence Labs / Princeton) has a coding agent rewrite zero-gradient RL tasks (all-pass or all-fail groups) online, using the policy's own rollout traces. It lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1 with RL on only 1,235 seed tasks, against 31.0% for fixed-task RL. Rewriting runs fully asynchronously at about 5% extra cost.

## Method

Setting: GRPO-style agentic RL on executable terminal tasks T = (environment, instruction, verifier, reference solution), binary reward, k=12 attempts per group. A group that is all-pass or all-fail has zero advantage (cf. [[token-gradient-cancellation]], which handles group degeneracy at the loss level). Mixed-group probability is 1 - p^k - (1-p)^k. In the fixed-task 9B run only 19.2% of all-fail and 24.4% of all-pass groups turn mixed a drawn epoch later, so ArtRL revises after a single zero-signal group. The revision replaces the task, so pool size stays fixed.

Four designs:
1. **Trace-guided rewriting.** The agent gets (task, direction easier/harder, full rollout traces) and may edit all four components. Easier: workspace scaffolding or targeted hints where traces stall. Harder: an edge case the shared passing strategy misses, or dependent steps. Support is later withdrawn.
2. **Two-level task memory.** Lineage memory (the task's past revisions, outcomes, traces) plus peer memory (other mixed-group tasks at the current step, one pass and one fail each) calibrate how far to move difficulty.
3. **Decoupled verification.** A separate verifier-author agent sees only the environment, the revised instruction and the prior verifier. It never sees the reference solution, the attempts or the memories. Acceptance: the reference solution passes in a fresh container and an untouched workspace fails. Up to 2 repair rounds, else the revision is discarded.
4. **Asynchronous refresh.** Workers run beside the trainer through a signal queue and a versioned on-disk task set, hooked in with a three-line observe/serve plug-in. Rewrite latency has median 13 min (p90 28) against a 7-min step. An accepted revision is first redrawn a median of 39 steps later. Stale signals are closed, one rewrite is in flight per task, and a task rolls back after 2 build failures.

Training stack: TorchTitan + vLLM, async RL with max policy lag 5 (cf. [[llamarl]], [[magistral]], [[regularized-score-centering]]). DPPO total-variation mask 0.1 replaces ratio clipping. fp32 LM head, token-in/token-out. Terminus-2 harness, 92K context, 150 turns, 12 attempts x 32 tasks per step, 300 steps (200 for 122B), 128-208 H100s. Default task author: Claude Opus 5.5 in Claude Code.

Reward-design findings (App. C): outcome-only reward. Out-of-context-but-passing attempts score 0 (26.5% vs 37.8% avg@5 otherwise). Self-destroyed sandboxes score 0 and are not masked. Never end an attempt at an over-long turn, since that suppresses thinking.

Seed data: 5,431 CalibForge candidates -> static audit ([[kimi-k3]] as auditor) -> [[deepseek-v4]]-Flash solve + 3/3 fresh-container replay -> 3,303 verified -> 1,250 sampled -> 13-gram decontamination -> 1,235 seeds.

## Results

Terminal-Bench 2.1 avg@5 (89 tasks):

| Model | Base | Fixed-task RL | ArtRL |
|---|---|---|---|
| Qwen3.5-9B | 22.2 | 31.0 | 40.2 |
| Qwen3.5-35B-A3B | 31.7 | 39.6 (peaks step 150, then declines) | 46.1 |
| Qwen3.5-122B-A10B | 42.9 | 50.8 | 56.0 (200 steps) |

- 9B baselines: Tmax-9B (15K tasks) 26.5 under the paper's protocol (29.6 self-reported); offline difficulty filtering 30.3 (drops 631 of 1,235 seeds, +14,820 rollouts). Literature: River 30.0, AutoEnvScaling 33.5, so at least +6.7 over all.
- Pass@k (9B): pass@5 59.6 vs 49.4 fixed vs 40.4 base; pass@20 63.4 / 59.0 / 55.6; pass@32 65.2 / 61.8 / 58.4.
- Held-out 9B, ArtRL vs fixed: SWE-bench Pro V2 57.2 vs 54.1 (base 40.3); AutomationBench 21.7 vs 16.2; AIME 2025 93.9 vs 88.3; HLE pass@3 25.2 vs 20.9. The 35B and 122B models also win on every held-out benchmark.
- Unseen harnesses (OpenHands, mini-SWE-agent, Claude Code, Codex): +5 to +11 avg@5 over fixed; Codex 31.2 vs 20.4 (base 16.9).
- Reward hacking (Impossible-LiveCodeBench): 0 unsolvable tasks passed. Hack attempts are 1/5 of base, under half of fixed-task RL, 1/8 of Tmax-9B. No-hack pass on original tasks 74.0 vs 73.0 fixed (cf. [[debate-training-reward-hacking]], [[reward-undetected-violations]]).
- Late-training zero-advantage groups: 12-17% vs 38-47% fixed.
- Ablations (offline InBand-Eval): 43.2 -> 52.7 (traces) -> 58.3 (memory) -> 75.8 (decoupled verifier), 1.75x cumulative. Masked author (no traces or memory) 32.6 vs 40.2. Author model: Opus 5.5 40.2, GPT-5.6 37.1, open Qwen3.8-27B 35.1; all beat fixed (31.0). Offline SFT on the same seeds: best 31.5; full-CoT SFT 20.7-22.9, about base.
- Cost: median step 416.5 s vs 419.6 s fixed; a synchronous design would take about 33 min/step (about 5x). 300-step 9B run about $37.3K (GPUs $30.8K, sandboxes $4.6K, coding agent $1.9K). 2,216 rewrites at about $0.86 each.

## Applicability

Agentic RL with executable, verifier-graded tasks (terminal, SWE, enterprise workflows) and a small or noisy seed pool where tasks saturate or are unsolvable. Prerequisites: async RL stack with observe/serve hooks (cf. [[polar-rl-harness]]), sandboxes, a capable coding-agent API, tasks in the four-part format. Seed screening for leaked oracles and bad verifiers is still required (cf. [[spurious-rewards-rlvr]] on reward validity).

Practitioner lessons (App. J): easier rewrites are easy, harder ones are hard; long author reasoning helps, web search did not; pre-calibrating each rewrite did not help; hints must stay on-policy. A weaker open author still beats fixed-task RL.

Sibling work on environment/task synthesis for agentic RL: [[terminal-universe]] (offline SFT data, same benchmark), [[wildawm-cua-environment-synthesis]], [[qwen-agentworld]], [[zgcm-benchmaxxing]] (failure-driven synthesis; ArtRL is the online RL analogue), [[skill-self-play]] (generator/solver co-evolution).

## Novelty

Recombination with a new system-level paradigm. Prior curriculum work filters or reorders fixed tasks (DAPO, online difficulty filtering); RLVE adapts procedural problems; RST, BenchEvolver and Environment Evolution evolve harder tasks offline; AutoEnvScaling (closest concurrent) builds tasks online but pauses training to calibrate and has one agent write both solution and checker. New here: online trace-conditioned rewriting of all four components, bidirectional difficulty moves, lineage and peer memory, blind verifier authoring, fully async operation with no extra policy rollouts. Framed by the authors as a step toward recursive self-improvement (cf. [[rsi-exam]], [[self-evolving-agent-harness]], [[freehand-minimal-harness]], [[memoharness]]).

## Reproducibility

Code: github.com/facebookresearch/ArtRL (not verified here). Seeds from public CalibForge; hyperparameters and prompts in appendices. Full run needs 128-208 H100s plus a frontier coding-agent API, about $37K per 9B run. Trained weights not stated in the captured text. No independent reproduction. The strongest author configs rely on closed models (Opus 5.5, GPT-5.6).

## Caveats

- Single seed per main RL run, no variance reported. 122B trained only 200 steps. Terminal-Bench 2.1 has 89 tasks, so avg@5 noise is non-trivial.
- Tmax-9B comparison uses the authors' own protocol. Absolute SWE-bench Pro scores run higher than other papers' (authors flag this).
- Untouched-seed training reward leads by 7.7 (9B) and 10.1 (35B) points: transfer within the training pool, not external evidence.
- Brand new (captured 2026-12-19); no citations or independent discussion.

## Conflicts

Soft tension: the paper claims the pass@20/32 lead over base and fixed-task RL shows a raised capability bound, not only sampling efficiency. That cuts against the "RL as sparse policy selection" reading in [[conflicts/sparse-policy-selection-vs-gradient-cancellation]] and [[reasonmaxxer]]; see also the pass@k debate in [[rlvr-incentivizes-reasoning]] and [[es-solution-coverage]]. Evidence is weak: pass@32 65.2 vs 58.4 base, one agentic 9B setting, one run, and the paper itself cites Yue et al. as the opposing view. Also, ArtRL's RSI framing sits mildly against the pessimism on autonomous research judgment in [[ai-agents-open-ended-research]]; scope differs (narrow, verifiable task authoring).

## Source

- `raw/research/weekly-2026-12-19/01-artrl.md`
- arXiv:2612.21970

## Related

[[terminal-universe]], [[wildawm-cua-environment-synthesis]], [[qwen-agentworld]], [[skill-self-play]], [[zgcm-benchmaxxing]], [[polar-rl-harness]], [[llamarl]], [[magistral]], [[regularized-score-centering]], [[token-gradient-cancellation]], [[conflicts/sparse-policy-selection-vs-gradient-cancellation]], [[reasonmaxxer]], [[rlvr-incentivizes-reasoning]], [[es-solution-coverage]], [[spurious-rewards-rlvr]], [[debate-training-reward-hacking]], [[reward-undetected-violations]], [[self-evolving-agent-harness]], [[freehand-minimal-harness]], [[memoharness]], [[ai-agents-open-ended-research]], [[kimi-k3]], [[deepseek-v4]], [[rsi-exam]]
