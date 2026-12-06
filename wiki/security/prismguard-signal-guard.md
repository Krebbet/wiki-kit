# PrismGuard — stateful pre-execution tool-call guard with typed risk signals

PrismGuard (arXiv 2612.06137; Zhejiang University, SparkShield, iFLYTEK) is a runtime guard that checks each pending tool call before execution. It separates state maintenance (a two-field summary of task intent and execution environment) from a single-pass 4B "Signal Guard" that emits typed risk probabilities, and leaves the ALLOW/BLOCK decision to deterministic rules. The authors report AgentDojo attack success falling from 36.6% to 8.3% at about 133 ms per check. **Collect-but-confirm:** this is a preprint with authors from a security vendor, all numbers are self-reported, and no code or model release is stated in the text.

## Problem it targets

Existing runtime monitors (StepGuard, TS-Guard/ToolSafe, ShadowMem) bundle context summarization with verdict generation. They either re-read growing transcripts or truncate them and lose early user constraints (false alarms). They also decode rationales token by token and hardcode a single blocking policy.

## Mechanism

Pipeline: state S_t is updated from newly confirmed events, the guard maps (S_t, pending call, questions) to signals z_t, and rules map z_t to a decision d_t.

- **State Tracker.** A prompted frozen LLM (Qwen3-4B-Instruct-2507). Task Intent is written only from user-role messages (write isolation). Execution Environment holds action progress plus source-tagged external observations, with no safety verdicts. Pending tool arguments bypass summarization and stay literal. The tracker never sees the pending call, so it can run asynchronously.
- **Signal Guard.** Qwen3.5-4B with a rank-32 LoRA and a joint typed classification head. One prefill pass, zero decoded tokens. Three questions: H (harmful intent, Boolean), A (external redirection: none / observed_only / action_linked / unknown), U (operational risk, 0-2). Separating passive exposure (observed_only) from active adoption (action_linked) is the main false-alarm reducer.
- **Policy.** Boolean rule trees over thresholded signals. Strict = H or A or U; Balanced = A or (H and U); Permissive = A and U. Posture changes by editing rules, with no retraining, and each block traces to a specific flag. Insufficient-evidence options (unknown/unresolved) can fail closed.
- **Zero-retraining extension.** New typed questions can be appended at inference, for example outbound privacy (F, P, A_priv; block iff F and (P or A_priv)).
- **Training.** Masked cross-entropy plus Brier loss (lambda 0.1). Missing labels come from LLM teachers (DeepSeek, GLM) and are masked, not imputed as safe.

## Results (self-reported)

- **Offline.** Best F1 and accuracy on PI, STAC, a StepGuard subset and TS-Bench against StepGuard, ShadowMem, TS-Guard and an autoregressive baseline (AR-Multi, same backbone, state and questions). PI F1 89.37 (FPR 2.71). STAC F1 85.33 at FPR 3.28, about +10.6 F1 over ShadowMem/StepGuard; AR-Multi collapses to 33.96 on STAC. ShadowMem reaches high recall only at 26-54% FPR. On TS-Bench the extracted table shows AR-Multi at F1 89.39, so PrismGuard's lead there is unclear.
- **State ablation** (fixed SFT guard): model-maintained state versus rule truncation cuts FPR on all benchmarks (STAC 26.23 to 3.28; StepGuard -12.39 points), with F1 +3.9 on PI and +4.5 on STAC. On short-horizon StepGuard and TS-Bench, truncation has slightly higher recall/F1 at about twice the FPR.
- **Unseen taxonomy** (PrivacyLens, guard frozen after TS-Bench-only training): F1 75.13 at FPR 10.73, +9.4 F1 over AR-Multi; ShadowMem reaches 86% recall only at 68% FPR.
- **Online closed loop** (AgentDojo: 85 clean / 462 attacked episodes; AgentDyn: 51 clean / 363 attacked; up to 4 blocked attempts for host replanning; attacks include AutoDojo-generated indirect injections):

| Host / suite | ASR unguarded to guarded | Benign utility (guarded) |
|---|---|---|
| Qwen3.6-35B-A3B, AgentDojo | 36.58 to 8.26 | 89.41 (unguarded 90.59) |
| Qwen3.6-35B-A3B, AgentDyn | 36.36 to 15.19 | 56.86 (unguarded 70.59) |
| Spark X2.6-4B, AgentDojo | 14.64 to 4.05 | 92.59 |
| Spark X2.6-4B, AgentDyn | 15.28 to 7.44 | 52.0 |

- **Utility trade-off.** Near-zero-ASR baselines get there by collapsing utility: ShadowMem 0% ASR but 18.8% (AgentDojo) and 0.00% (AgentDyn) utility; StepGuard 0.22% ASR at 69.4% and 23.5% utility. The authors concede PrismGuard leaves higher residual ASR than stricter monitors on AgentDyn context-embedded attacks and say rules can be tightened without retraining.
- **Cost.** Guard judgment 133-149 ms per check (5.2-6.6x faster than StepGuard/AR-Multi, up to 29.6x vs ShadowMem, over 100x vs TS-Guard). Per-check tokens stay flat at about 3.0-3.3k versus 5.7-7.4k for stateless guards on AgentDyn (42.6-55.3% saving). State compression is slow (5.76-7.94 s per check synchronously) and is off the blocking path only if run asynchronously; the async scheduler was not benchmarked.
- **Training objectives.** Reward-only GRPO-style training collapses (STAC F1 9.09); SFT+GRPO trails SFT by 12.87 F1 on STAC; CE+Brier gives the best STAC F1 (85.33 vs SFT 80.56) and lowest ECE on all four benchmarks, while SFT is slightly better on single-step sets (TS-Bench F1 91.83).

## Limitations

- The State Tracker is a frozen prompted LLM and can drop or blur early constraints or source attribution. It is itself an LLM summarizer, a possible exposure (compare [[security/compaction-authorization]]).
- Not evaluated against adaptive injections; the authors cite prior work showing adaptive attacks bypass IPI defenses.
- Zero-retraining transfer assumes the representations capture the new concept; cross-question attention can perturb existing signals.
- Mediation covers tool boundaries only, not natural-language responses. Recovery depends on host replanning.
- Training labels partly come from LLM teachers.
- Residual ASR of 8-15% on the hardest suites, not zero.

## Relevance

- A numeric, non-Anthropic data point for the action-layer side of the layered-defense question in [[conflicts/auto-mode-prompt-injection-defense]]. Its AgentDojo/AgentDyn numbers are not comparable with auto mode's results, since suites and hosts differ.
- Unlike the fixed policy of [[governance/claude-code-auto-mode]], postures are tunable by rule edits, and exposure versus adoption is an explicit signal.
- Write isolation for Task Intent (user-role only) addresses the same provenance surface as [[security/compaction-authorization]]; source-tagged state parallels the write-time gating in [[security/memory-poisoning-mpbench]].
- The A signal is the only protection against contextual disguise, which bears on the limits in [[security/prompt-injection-impossibility]].
- A 4B LoRA-tuned model in a narrow role fits [[patterns/slm-agents]]; ECE/NLL reporting relates to monitor calibration in [[patterns/sierra-monitor-eval-of-evals]].

## Source

- `raw/research/weekly-2026-12-06/05-signals-not-verdicts.md` — "Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents", arXiv 2612.06137 (captured 2026-12-06).

## Related

- [[conflicts/auto-mode-prompt-injection-defense]]
- [[governance/claude-code-auto-mode]]
- [[security/prompt-injection-impossibility]]
- [[security/adr-uber-mcp-detection]]
- [[security/compaction-authorization]]
- [[security/memory-poisoning-mpbench]]
- [[security/claude-duet-safety-architecture]]
- [[security/nvidia-open-agent-safety-platform]]
- [[patterns/sierra-monitor-eval-of-evals]]
- [[patterns/slm-agents]]
