---
name: grpo-sharpens-or-expands-exact-baselines
description: One Model, Two Verdicts (arXiv:2612.19439, Columbia) - on Countdown with Qwen3-0.6B and one GRPO recipe, answer-only outputs collapse to one answer (base certified ahead from k=18) while a reasoning prompt lifts pass@k at every k to 1024, judged against exact target-blind chance curves; the gain is about 88% persistence (more candidates per sample). Single task, sub-billion models, no code.
type: research
---

# One Model, Two Verdicts: When GRPO Sharpens and When It Expands

*One Model, Two Verdicts: When GRPO Sharpens and When It Expands, Measured Against Exact Luck Baselines*, arXiv:2612.19439, December 2026 (Columbia). On a task where chance can be computed exactly (Countdown), one model (Qwen3-0.6B), one split and one GRPO recipe give opposite pass@k verdicts depending only on output format: with answer-only outputs the trained model collapses onto one better-informed answer and the base overtakes it from $k=18$; with a reasoning prompt the trained model is certified ahead at every $k\le 1024$. What the formats share is a mechanism: GRPO changes how a sample is spent. The paper also shows a target-blind sampler overtakes both models from $k=512$, so large-$k$ gains count as capability only above such a curve. Not a single-sample paper; relevant to the wiki as a measurement-methodology result on the sharpen-vs-expand dispute.

## Setup

- Qwen3-0.6B (non-thinking), TRL GRPO, per-response loss, lr $10^{-6}$, $G=8$, 256 rollouts/step at $T=1.0$, no KL, 400 steps, binary strict-verifier reward. Answer-only prompt (64-token cap) vs reasoning prompt (1024-token cap).
- Eval: 745 held-out problems (headline: 500 four-number), $n=2048$ pooled samples per problem, pass@$k$ up to $k=n/2$.
- Statistics: paired bootstrap against the identically decoded base with simultaneous bands over $k$ and certified crossovers; training seeds as replicates; nine confirmatory endpoints fixed before data, Holm-corrected.
- Chance curves, computed exactly per problem: uniform guess, a "prior sampler" over answer shapes (success frequency from training problems), and a greedy list of shapes.
- Candidate extractor on reasoning traces (candidates tried, first-hit rank, answer-after-hit), splitting the pass@1 log-gain into format / persistence / proposal quality.

## The two verdicts (4-number problems, T 0.6, lenient score)

| | Base | GRPO step 400 | Verdict |
|---|---|---|---|
| Answer-only pass@1 | 0.025 | 0.117 | |
| Answer-only pass@1024 | 0.360 | 0.140 | base ahead from $k=18$ (every seed, every checkpoint from step 50) |
| Modal-answer share (answer-only) | 0.23 | 0.94 | collapse |
| Reasoning pass@1 | 0.166 | 0.422 | |
| Reasoning pass@1024 | 0.743 | 0.862 | trained ahead at every $k\le 1024$ |
| Reasoning, $T$ 1.0 pass@1024 | 0.875 | 0.935 | still ahead (base's best large-$k$ decoding) |

- The answer-only survivor is not the base's modal answer: correct on 0.120 of problems (base 0.038), 7.27x the prior sampler (base 2.28), and 34.5% of answers change with the target (base 21.8%). A move to one answer that reads the target more, not a sharpening of the base's own distribution.
- Matched $n=2048$ (strict): reasoning model solves 75 problems the base never does and loses 10 (base-vs-base noise floor about 21); answer-only gains 6, loses 125. Much apparent new reach at $n=256$ is sampling: of 131 problems the base never solved in 256 samples but a trained checkpoint did, the base solves 74 at $n=2048$. The authors' reading: both a large sample-efficiency gain within the base's reach and a smaller set beyond it.
- Chance: the prior sampler reaches pass@256 0.741 and pass@512 0.854; the base ($n=2048$) is behind it from $k=256$; the reasoning model is behind it at $k=512$. A large-$k$ pass@$k$ is within reach of target-blind guessing on this task.

## Mechanism: persistence

A reasoning sample is a short search. Base tries 3.4 candidate expressions per sample; trained tries 12.3 (seeds 8.3-12.3) at 58 tokens each (base 152). P(some candidate hits) 0.176 to 0.432; P(correct answer | hit) 0.94 to 0.98. The model answers only after a hit and otherwise continues, so 56% of samples end at the token cap (base 17%).

| Share of pass@1 log-gain | Persistence | Proposal quality | Format |
|---|---|---|---|
| Seed mean | 88% | 10% | 2% |

Proposal quality is small but real: 22.1% of trained candidates change under a target swap (base 9.6%); the reasoning-trained weights asked for an answer alone hit 8.83x the prior sampler (base 2.25x); base NLL is 0.256 nats higher on trained models' correct completions than on its own. The trained traces are not a plain reweighting of what the base writes.

## Budget, format, training time

- **Truncation is censoring.** Doubling the eval cap to 2048 lifts trained pass@1 0.422 to 0.487 and pass@128 0.768 to 0.839; the base does not move (0.587).
- **Training cap decides the verdict.** Change in pass@128 vs base: $-0.023$ (128 tokens), $+0.213$ (1024), $+0.226$ (2048); rank correlation with log cap 0.96. The 128-token arm is unresolved (seeds diverge; one collapses to 21-token answers; starting-reward confound).
- **Training time.** 3 seeds to 3200 steps: pass@128 0.801 / 0.871 / 0.805 vs base 0.684 ($T$ 1.0), ahead to $k$ = 423-512. First-candidate entropy falls 2.51 to 0.86 nats while distinct candidates in 256 samples rise 83.7 to 118.0: narrower first move, wider search.
- **Robustness.** With the reasoning prompt no varied knob (KL, $G=4/16$, DAPO loss, 3200 steps, Qwen3-1.7B) turns expansion into narrowing; KL only scales both gains down. With answer-only, every 0.6B run gains pass@1 and loses pass@128 except under the strongest KL ($\beta=0.16$), which keeps coverage and almost none of the gain.

## Caveats

- One task (Countdown, small answer space), one algorithm, one learning rate, one prompt per format; models are 0.6B and 1.7B. Extrapolation to 7B+ math RLVR is not supported by this paper.
- The answer-only format forbids in-sample search by construction (64 tokens), so the "collapse" verdict is partly a property of the format, as the authors themselves say.
- Everything is bounded by $k\le n/2\le 1024$ and by the token cap. The related Gai et al. result sees Countdown crossovers only at $K$ in the thousands.
- Candidate-level numbers rely on an automatic extractor validated by two annotators who are co-authors. Seed counts are small (3-5). The dev split was reused from pilot; claims were re-registered and re-tested on 745 fresh problems (all hold).
- Single-source preprint; no code or released artifacts in the capture.

## Relevance to the wiki

Gives an exact-baseline template for any large-$k$ boundary claim: report the chance curve, the base at its best decoding, per-sample budget, and an equal-token or equal-candidate comparison. Both sides of [[../../conflicts/invisible-leash-vs-spiral-transfer]] can cite the same paper: the answer-only arm reproduces Yue-style sharpening with a certified crossover; the reasoning arm is a format/budget-dependent counter-case, mostly within the base's reach. No ruling.

## Source

- `raw/research/weekly-2026-12-18/03-grpo-sharpens-or-expands-exact-baselines.md`
- arXiv: https://arxiv.org/abs/2612.19439

## Related

- [[../self-play/yue-rlvr-boundary]] — pass@k inversion this paper reproduces (answer-only) and bounds (reasoning).
- [[../self-play/invisible-leash]] — support-bound view; reasoning-format expansion is soft counter-evidence.
- [[../self-play/two-stage-dynamic]] — format-dependent collapse vs widening.
- [[../single-sample-rl-finetuning/rlvr-incentivizes-reasoning]] — other boundary-expansion evidence.
- [[es-broader-reasoning-coverage-grpo]] — method-class scope challenge to the boundary claim.
- [[curriculum-boundary-aware-rl]] — curriculum/teacher-seeding escape from the boundary.
- [[dense-rewards-grpo-matched-compute]] — matched-budget comparisons change verdicts.
- [[random-reward-reachability-probe]] — reachability and chance-baseline measurement.
- [[rlvr-ood-gain-answer-format]] — format as a confound.
- [[deepseekmath-grpo]] — GRPO recipe used.
- [[../rl-optimizers/dapo]] and [[../rl-optimizers/dr-grpo]] — loss variants (DAPO ablation within seed spread).
- [[../single-sample-rl-finetuning/1-shot-rlvr]] — large-$k$ claims need target-blind baselines.
- [[../synthesis/test-time-scaling]] — sample as a variable unit of work; exchange rate.
- [[_overview]]
- [[../../conflicts/invisible-leash-vs-spiral-transfer]]
- [[../../weekly-briefs/2026-12-18]] — brought in by the 2026-12-18 weekly sweep
