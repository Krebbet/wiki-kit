# Fine-tuning an open model on production traces (Chat LangChain)

LangChain fine-tuned the open GLM 5.3 Flash with answer-only DPO on tasks built from Chat LangChain's production traces. It scored 0.735 on a 128-question held-out benchmark, against 0.679 for the base model and 0.748 for GPT-6.1 Sol, at a claimed 83% lower cost than GPT-6.1 Sol. A production A/B and online evals followed. **Collect-but-confirm:** vendor blog post (2026-12-06 capture); every number is self-reported, with no code, data, hyperparameters or third-party replication.

## Mechanism: traces to benchmark to training to online eval

- **Traces to tasks.** An internal agent groups production traces into usage patterns. Each pattern becomes a task with an answer key scored by automated "verifiers". Tasks split into train and a 128-task held-out benchmark.
- **Mocked environment.** The environment mirrors production config, so score changes come from the model rather than the tools or data.
- **Benchmark calibration.** LangChain checked that stronger models rank higher, that verifiers agree across repeated grading, and that a model reviews verifier decisions. Errors were fixed until a run found none. This echoes [[patterns/sierra-monitor-eval-of-evals]].
- **Scoring.** 1 for correct and complete, 0 for short, -0.5 for confidently wrong, averaged over 8 attempts per question. 78 of the 128 tasks (61%) were chosen because the base model struggled, which leaves headroom to detect training effects but also hardens the benchmark.

## Three training methods compared

| Method | Delta vs base | Side effect |
|---|---|---|
| Teacher SFT (larger GLM 5.3, about 8 tool calls per question) | +0.052 | Student used 14.5 tool calls per question vs 5 for base, more than its teacher. Median offline latency rose from 17s to 75s. Self-distillation gave only +0.014. |
| GRPO | +0.037 | Tool calls +42%, turns +40%. Soft tool-call penalties failed to restrain research. Hard caps and strong efficiency weights dropped the score below base. Costlier to train. |
| Answer-only DPO (deployed) | +0.056 | Tool calls +33%, turns +25%. |

The DPO preference pairs came from base-model candidates, picked by hand annotation plus a council of judge models. Best-of-4 scores 0.914 against about 0.7 for a single attempt, which is the headroom DPO exploits. About 1 in 5 rejected answers were confident "X doesn't exist" claims after shallow search. The authors hypothesise that DPO taught the model not to stop searching early. That hypothesis is untested.

## Cost and production validation (vendor-reported)

- Cost per 1,000 questions: GLM base $9, Gemini 3.5 Flash Lite $20, Sonnet 5.5 $192, Opus 5.5 $330. The fine-tune costs about $12 per 1,000 in production, against $20 for Gemini, and runs about twice as slow as Gemini. The post does not describe the self-hosted versus provider pricing assumptions.
- Traffic was split evenly across the fine-tune, base GLM and Gemini 3.5 Flash Lite, and scored with LangSmith online evals. The fine-tune led on groundedness every day. Follow-up-question rate was 36% vs 41% for Gemini.
- A model judge picked a GLM model 82% of the time across 119 substantive comparisons, split evenly between fine-tune and base. This says nothing about fine-tune vs base.
- Online evals caught a latency regression: 18.7% of fine-tune runs took over 30s early on. A "keep answers concise" instruction cut that to 5.9% within 6 days (base GLM: 5.4%).
- The design accepts slower answers for a docs assistant, because a wrong answer costs more than a few seconds.

## Limitations

- Single domain (docs QA). No confidence intervals, and the fine-tune sits within 0.013 of GPT-6.1 Sol.
- Training recipe lacks dataset size, hyperparameters and judge identities. Nothing was released, and the post ends with a consulting-style call to action.
- Tool-call inflation appeared under every method. It is a side effect to monitor, not a solved problem.

## Relevance

This is a weight-level counterpart to the harness-level and routing-level levers in the wiki. It is a concrete Monitor to Iterate loop (see [[patterns/agent-development-lifecycle]]) and an alternative to runtime routing (see [[patterns/model-cost-routing]]). The reusable idea is the closed loop: derive a headroom-rich benchmark from traces, train against it, then validate with online evals before trusting the offline gain.

## Source

- `raw/research/weekly-2026-12-06/03-langchain-docs-agent-finetune.md`
- https://langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces (captured 2026-12-06)

## Related

- [[patterns/model-cost-routing]] — routing as the alternative route to cheap near-frontier quality
- [[patterns/agent-development-lifecycle]] — the Monitor to Iterate loop this instantiates
- [[patterns/langsmith-tuned-evaluators]] — LangSmith evals and judges as the validation layer
- [[patterns/sierra-monitor-eval-of-evals]] — calibrating verifiers and judges
- [[coding-agents/langchain-deep-agents]] — same vendor and harness lineage
- [[patterns/skillos]] — weight-level versus skill-library adaptation
- [[patterns/sdar]] — weight-level post-training for agents, GRPO baseline
- [[coding-agents/cognition-swe-2]] — post-training an open model for a vendor's own agent
- [[patterns/terminal-universe-trajectory-reconstruction]] — SFT on environment-derived trajectories, contrasted with trace-derived tasks
- [[evaluation/open-world-agents]] — loose parallel on SFT vs RL failure modes
- [[patterns/claude-platform-cost-optimization]] — cost-per-1,000-questions framing
- [[patterns/agentic-harness-engineering]] — harness evolution with frozen weights, the contrast case
