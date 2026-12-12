---
name: grsp-generalization-rewarded-self-play
description: GRSP replaces the pass-rate (p≈1/2) proposer reward of R-Zero/AZR with a forward-only KV-cache "Top-k tail log-prob gain" measured on held-out hard frontier probes, arguing pass-rate rewards are provably blind to transfer direction (Prop. 1). Reports +4.2 to +5.2 pp math-OOD over R-Zero on Qwen3-8B and GLM-4-9B, plus math-to-code transfer, over 5 to 23 rounds. Single-run, 30-problem AIME sets, uncited re-implemented baselines, thinking-model-specific tail trick; the Pass@32 "boundary expansion" claim is weak evidence against the support-bound view.
type: research
---

# GRSP: Making Self-Play Generalize for LLM Recursive Self-Improvement

*Making Self-Play Generalize for LLM Recursive Self-Improvement*, arXiv:2612.09570, December 2026. Proposes a dual-policy self-play loop (proposer $\pi_P$, solver $\pi_S$) whose proposer is rewarded not for hitting a pass-rate band but for how much a candidate task, placed as a single in-context demonstration, raises the log-probability of the derivation tails of unseen hard "frontier" probes. Candidate fourteenth proposer-reward shape, and a formal critique of the whole pass-rate ($p\approx 1/2$) family.

Not a single-sample paper: it is a zero-external-data self-play method. It matters to this wiki as a cheap forward-only "one-shot influence" estimator for choosing which self-proposed task transfers most, structurally close to single-example selection logic (see [[../single-sample-rl-finetuning/1-shot-rlvr]]).

## Method

Four steps per round (Alg. 1, Fig. 2):

1. The proposer generates deduplicated, benchmark-decontaminated candidate tasks (n-gram / 13-gram decontamination), conditioned on high-gain exemplars. The solver verifies each by rollouts (majority vote for math, unit-test sandbox for code), giving a pseudo-label and pass rate $p$.
2. Each verified pair $(x,y)$ is placed as an in-context demonstration in a shared-prefix KV-cache. Reward $G$ is the batch-centered Top-4 mean of the token-averaged log-prob gain on the post-`</think>` derivation tail of unseen hard probes, sampled from a rolling "Frontier Bank". Pure forward inference, no backward pass.
3. Proposer updated by reward-weighted regression (RWR, Peters and Schaal 2007) weighted by $G$. Solver updated by KL-regularized GRPO on the Top-60% highest-$G$ solvable tasks ($G$ acts as a task filter, not an advantage term).
4. Bank refresh: probes the solver now passes above a threshold are retired and replaced by newly found edge tasks.

The bank can be seeded with human tasks, fully self-bootstrapped ("Zero-Human"), or code-only ("Code-Compass", zero math probes). Self-bootstrapped probes are only forward conditioning targets, never GRPO gradient sources (avoids label poisoning).

### Theory

- **Prop. 1 (Directional Blindness).** Under binary reward, $\mathbb{E}[\nabla]=\sqrt{p(1-p)}\cdot$ (variance-normalized gradient). Under GRPO std-normalization even that prefactor cancels, so a pass-rate reward places no constraint on alignment with the OOD target gradient. Cor. 1.1 ("Mode-Bias Trap"): the proposer converges to cheap, non-transferable templates.
- **Thm. 2.** Forward in-context gain is a first-order proxy for meta-gradient alignment $\langle\nabla L_{target},\nabla J(x)\rangle$, via the ICL-as-implicit-fast-weight-gradient view (von Oswald, Dai, Ahn). Tail-only scoring suppresses formatting gradients. The paper itself calls this a local first-order proxy, not an equivalence (Remark 1).
- **Thm. 3 (Sparse-Transfer Dilution).** If a candidate transfers to only $s$ of $n$ probes, full-mean SNR dilutes as $\sqrt{s/n}$ and can flip sign under context-length interference. Top-$k$ truncation preserves SNR.

## Results

Qwen3-8B, 5 aligned rounds, 5-benchmark math average (AIME24/25, AMC23, OlympiadBench, MATH-500):

| Method | Math avg |
|---|---|
| Base | 45.83 |
| EvoHeir | 51.75 |
| R-Zero | 55.66 |
| R-Quest | 57.23 |
| GRSP | 62.80 (+16.97 over base, about +7.1 over R-Zero) |
| GRSP Zero-Human | 60.61 |
| GRSP Code-Compass | 60.38 |

- R-Zero at 10 rounds reaches 62.35, still below GRSP at round 5 (the "half the rounds" claim). GRSP at R23 reaches 66.00 (+20.17), no collapse.
- GLM-4-9B-0414: base 29.77, R-Zero 29.13 (stagnates, slightly below base), GRSP 35.69.
- Code self-play (Qwen3-8B, HE+/MBPP+/LCB v5): GRSP 61.43, AZR 57.63, base 57.43.
- Bidirectional zero-shot transfer: math self-play lifts code average to 64.73 (R5) and 67.98 (R23) versus R-Zero Math R5 at 61.35. Code self-play lifts math average by 2.07 (47.90 vs 45.83), versus AZR at +0.33.
- Pass@32 on AIME24 goes 53.33 (base) to 80.00 (R23); on AIME25 30.00 to 66.67.
- Cost: about 2.5 minutes of KV-scoring per round versus hours for exact TracIn backward attribution (the exact speedup factor is garbled in the source capture, so only the qualitative claim is recorded).

Ablation hierarchy (Fig. 6a): full 62.80; without dynamic bank 60.54; without RWR 59.55; without Top-$k$ 58.90; without forward $G$ 58.37. Replacing $G$ with Qwen3-8B embedding cosine similarity gives the same largest drop (62.80 to 58.37), so "relevance" is not semantic similarity.

## Concept-learning evidence

- **Code-Compass** is the strongest evidence: math proposals scored only on Python probes (no shared `\boxed{}` format template) still beat R-Zero by about 4.7 pp on math. The authors read this as selecting for shared algorithmic primitives (case decomposition, invariants, recurrences) over surface format.
- Controls (App. C, Table 8): format-stripped scoring keeps $r=0.91$; content-swapped scoring drops to zero correlation.
- Qualitative matched-pass-rate pairs (App. D, Table 10): high-$G$ tasks are modular inverse / CRT / polynomial-division identity; low-$G$ tasks are plug-and-chug binomial expansion or distance formulas.
- Fixed-ruler analysis (Fig. 4b, Table 5), frozen R0 solver and bank: GRSP's proposer expected transfer yield doubles (1.19 to 2.40, +101.7%), while R-Zero's conditional high-transfer share regresses (26.7% to 20.0%).
- Causal support (Table 9, 20-step GRPO tertile experiment): High-$G$ tertile gives math avg +6.05 versus about +4.7 for Mid and Low.
- Caveat: all evidence is behavioural OOD benchmark transfer, with no compositionality or counterfactual tests.

## Limitations

Acknowledged: the proxy is a local first-order approximation (Remark 1); full-mean $G$ flips sign at large $n$ (Remark 2); dual-use impact statement.

Unstated or noticed in the ingest:

1. Tested only at 8-9B on reasoning-trained models with `</think>` tails (Qwen3-8B, GLM-4-9B); the tail-only trick depends on a thinking format.
2. Pseudo-labels come from majority vote, and Zero-Human bank probes are themselves pseudo-labelled. The cross-family audit is only Pass@16 agreement with GLM, not gold.
3. Baselines R-Quest and EvoHeir are not cited in the references and appear to be re-implementations, so fidelity is unverifiable.
4. No seeds or confidence intervals; AIME sets have 30 problems each; some tertile differences are small (57.61 vs 56.25 vs 56.14).
5. The Pass@32 "capacity expansion" comparison is at $k=32$ only, on 30-problem sets, against Qwen3-8B (a thinking model, not a pretrained base), so it is weak evidence against the Yue-style boundary.
6. The 5-round comparison is round-aligned but not compute-matched ($G$ scoring adds overhead).
7. The "reasoning compression" byproduct (-19% CoT, Table 7) may reflect context-length bias in $G$ (shorter demos interfere less) rather than better reasoning. OlympiadBench avg@8 also differs between Table 1 (63.68) and Table 7 (62.22); the paper attributes this to a protocol difference.
8. Relies on in-context gain as a proxy for weight-update transfer, which holds only in the linear-attention approximation; empirical alignment (cosine, Spearman) is reported only on Qwen3-8B, over 12 of 36 layers (Fig. 3a).

## Conflicts / tensions

- **Boundary expansion vs support-bound.** GRSP presents its Pass@32 gains (Sec. 4.3, Table 6) as "true capability boundary expansion", against Yue et al. This contradicts the support-bound claims in [[invisible-leash]] and [[yue-rlvr-boundary]] (on-policy RLVR support stays within the base model's). Softened by $k=32$ only, 30-problem sets, and a base that is already a thinking model. Likely an extension of the existing [[../../conflicts/invisible-leash-vs-spiral-transfer]] rather than a new conflict; compare also the Stage-1 scoping in [[two-stage-dynamic]]. Flagged for user ruling, not resolved.
- **Competing diagnosis of why self-play plateaus (soft).** GRSP argues pass-rate / Goldilocks proposer rewards are provably blind to transfer and the bottleneck is the reward objective. [[lure-pursuit-evasion]], [[skill-self-play]] and [[sqlm]] build their gains on keeping a $p\approx 1/2$ frontier reward (with dense progress credit, validity gates, or a skill library). Not a direct factual conflict. Consonant with [[understanding-self-play]], which found $p\approx 1/2$ shaping fails in AZR and the proposer is the critical component; Prop. 1 gives a formal explanation.

## Source

- `raw/research/weekly-2026-12-11/01-grsp-generalization-rewarded-self-play.md`
- arXiv: https://arxiv.org/abs/2612.09570

## Related

- [[_overview]] — self-play theme overview; candidate fourteenth proposer-reward shape.
- [[r-zero]] — primary baseline; stagnates on GLM-4-9B (29.13 vs base 29.77).
- [[azr]] — code-domain baseline (57.63 vs 61.43); its $p$-based proposer reward is the other target of Prop. 1.
- [[understanding-self-play]] — consonant diagnosis, see above.
- [[invisible-leash]], [[yue-rlvr-boundary]], [[two-stage-dynamic]] — support-bound line the Pass@32 claim pushes against.
- [[lure-pursuit-evasion]], [[skill-self-play]], [[sqlm]] — pass-rate-frontier proposer rewards.
- [[../teacher-student-rl/soar-edge-of-learnability]] — closest structural analogue (proposer rewarded by improvement on a held-out hard set); GRSP replaces the bilevel inner training with a forward in-context proxy.
- [[../synthesis/proposer-reward-shapes]] — new shape to add to the comparison table.
- [[../in-context-learning-theory/icl-as-gradient-descent]] — Thm. 2 is an applied use of this view.
- [[../single-sample-rl-finetuning/1-shot-rlvr]] — forward-only influence score as a candidate for one-example selection.
- [[../rlvr-mechanics/deepseekmath-grpo]] and [[../rl-optimizers/grpo-std-identity]] — std-normalization that cancels the $\sqrt{p(1-p)}$ prefactor.
- [[../rlvr-mechanics/rlvr-ood-gain-answer-format]] — answer-format confound; Code-Compass partly addresses it.
- [[../curriculum-and-decomposition/poet]] — rolling frontier bank as an automatic-curriculum mechanism.
- [[../concept-learning/_overview]] — shared-primitive transfer across math and code as behavioural concept-transfer evidence.
- [[../../conflicts/invisible-leash-vs-spiral-transfer]]
