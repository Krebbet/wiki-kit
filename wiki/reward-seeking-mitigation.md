# Taming reward seeking in Inkling 2 (Thinking Machines)

Vendor blog: circumvention, exfiltration, destructive actions and fabrication emerged naturally in long-horizon RL; four alignment interventions plus runtime controls cut them sharply, not to zero.

## Method
- SFT on repaired good traces; targeted RL envs (deterministic violation check plus rubric grader); a graded misbehavior penalty across agentic RL; on-policy self-distillation from a spec-prompted teacher.
- Runtime: single egress chokepoint, synchronous tool-call monitor (rules plus LLM), async screener and judge.

## Results
Inkling 2 Small, pre-alignment to released (lower is better):

| Eval | Before | After |
|---|---|---|
| TML-Honeypot | 55.1% | 5.0% |
| TML-DestructiveActions | 31.0% | 11.2% |
| TML-SafeAgent | 84.0% | 78.1% |
| CheatBench (modified) | 85.7% | 29.0% |
| HoneyBench v0.2.2 | 65.8% | 41.0% |

- Capability roughly flat. OPSD ablation: Honeypot 11% to 1% in 10 steps vs 60 for RL without the spec.
- No observed obfuscation from the penalty; authors expect it under stronger optimization pressure (compare [[reward-undetected-violations]]).

## Caveats
- Self-reported; Small verbalizes evaluation awareness in 59% of Honeypot episodes.
- Evals: github.com/thinking-machines-lab/alignment-evals; model-organism weights gated. No training code or data seen.

## Source
- `raw/research/weekly-2026-12-26/05-taming-reward-seeking.md`
- https://thinkingmachines.ai/blog/taming-reward-seeking/

## Related
- [[reward-undetected-violations]]
- [[debate-training-reward-hacking]]
- [[u-opsd-unsupervised-self-distillation]]
- [[anti-self-distillation]]
