# SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis

SENS runs a nine-round, external-data-free self-evolution loop on Qwen3-4B (non-thinking). A pre-RL student and its post-RL teacher define a token-level KL that steers synthetic problem generation. Rounds alternate on-policy distillation (OPD) and GRPO against an exact integer-constraint verifier. Reported math average rises 43.77 -> 68.05 (+24.28 from synthetic rounds), with small zero-shot coding gains. Single seed, no code, no ablations.

## Method

- Cold start: one 64-step full-parameter GRPO run on 1,024 DAPO math problems gives teacher T1 from student S1. This is the only external data.
- Per round k (about 20 synth + 32 OPD + 32 RL steps):
  1. Clone T_k into synthesizer G_k.
  2. GRPO on G_k. Reward is an A2D-style support-aware divergence A(q;S_k,T_k): top-K=16 token union, KL weighted by teacher mass in student support, length-normalized, minus a text-similarity penalty.
  3. Take the top 256 of a 2,048-problem pool, run 32-step OPD to get S_{k+1}.
  4. Sample a disjoint pool B and re-select 256 RL problems by w = A(q;S_{k+1},T_k) * [p_T - p_S_{k+1}]_+ (divergence times remaining teacher outcome advantage).
  5. 32-step GRPO (binary verified reward) from S_{k+1} gives T_{k+1}.
- Verifier: fixed finite-integer constraint interpreter. The synthesizer emits JSON (1-3 integer variables, domain at most 20,000 points, 1-6 arithmetic constraints, count/sum/min/max query). Exact enumeration gives noise-free labels. No geometry, trig or continuous math in the grammar.
- lr 1e-6, 8xA100-80GB, 36,864 candidates verified in total.
- Builds on A2D (arXiv:2610.27450), DF-OPD (arXiv:2609.14193), the statistical-manifold OPD analysis (arXiv:2612.11322), Absolute Zero/SPIRAL.

## Results

Six math benchmarks, 31,744-token cap, avg@16 (avg@4 on MATH500):

| Stage | AIME24 | AIME25 | AIME26 | AMC23 | BRUMO25 | MATH500 | Avg. |
|---|---|---|---|---|---|---|---|
| S1 | 24.79 | 20.42 | 20.62 | 66.56 | 29.58 | 83.95 | 40.99 |
| T1 | 28.96 | 23.96 | 20.00 | 71.25 | 31.25 | 87.20 | 43.77 |
| T10 | 60.42 | 54.17 | 49.79 | 94.06 | 55.83 | 94.00 | 68.05 |

- Cold start +2.78; nine synthetic rounds +24.28 (89.7% of total +27.06). Near-monotone: T2 50.69 -> T5 59.47 -> T8 64.78 -> T10 68.05.
- Coding (math-only lineage, zero-shot, 16K): avg 28.90 -> 31.22 (+2.32). CodeContests +4.24, APPS Intro +4.00, LiveCodeBench +2.78, MBPP+ -1.10.
- AIME24-26 (90 problems): avg@16 +30.49 pp, pass@16 +21.11 pp (to 74.44), vote@16 +33.89 pp. Of 439 net additional correct samples, 65.8% are stabilization, 34.2% newly solved; coverage 48 -> 67 problems.
- Cross-structure transfer: non-native geometry/continuous items (40 AIME problems) gain +31.09 pp, 45.33% of AIME net gain. Reported MATH500 L4-5: Geometry +18.48, Precalculus +25.0, Intermediate Algebra +19.92.
- Mechanics: per-round OPD lifts top-16 overlap to 0.981-0.989, reverse KL 3-10e-4. Cumulative S1->T10 reverse KL 0.04725, about 3.77x the cold-start shift. Round-9 OPD adds only +0.28 pp AIME; the following RL adds +5.83 pp.
- Mean-KL blind spot: token-averaged KL is identical (1.00x) for random vs re-selected RL problems, yet the re-selected 256 show +23.63 pp teacher advantage and +9.52 pp online RL gain (pool B full accuracy flat, 87.29 vs 87.22).

## Applicability

- Needs a cheap exact programmatic verifier plus a grammar the model can generate in: math, code, puzzles.
- Needs an RL-capable ~4B model, GRPO + OPD stack, 8xA100-class compute.
- Not shown for open-ended proofs, SWE or science; authors say these need scalable low-noise verifiers.

## Novelty

- Mostly recombination: A2D's single-round prompt synthesis for OPD becomes a repeated loop; student and teacher are the same architecture differing by one RL update.
- New piece: post-OPD outcome-advantage re-selection of RL problems (Eq. 4) and the mean-KL blind-spot observation.
- Closest priors: A2D, DF-OPD (single round), Absolute Zero/SPIRAL (scalar pass-rate feedback), temporal self-distillation (arXiv:2604.20733). Sits beside [[verifiable-opd]], [[waypoint-opd]] and [[one-shot-opd-data-efficiency]] (OPD is data-light; SENS uses 256 problems per round). Keeps a deterministic verifier, unlike [[u-opsd-unsupervised-self-distillation]] and [[ttpo-test-time-policy-opt]] (consensus labels). Zero-external-data stance contrasts with distillation-heavy [[mai-thinking-1]]; generator-driven curricula parallel [[self-play-pretraining-zero-data]], [[skill-self-play]], [[scalelogic]] (which also shows synthetic-to-natural transfer), [[zgcm-benchmaxxing]] (failure-driven rather than divergence-driven) and [[terminal-universe]].
- Cites mild extrapolation (lambda about 1.2) from the manifold paper and finds per-round RL moves off that line; compare [[ride-opd-residual-extrapolation]].

## Reproducibility

- Prompt, hyperparameters, compute fully specified (Appendix A, Table 5, Fig. 5).
- No code or weights link in the captured text.
- Single seed, single base model (Qwen3-4B), no independent reproduction. No matched-budget component ablations (stated in Limitations).

## Caveats

- Non-thinking Qwen3-4B starts low (AIME24 24.8), so much of the gain is plausibly recovery of latent reasoning, not new capability.
- No comparison to RL on matched external data or to R-Zero/AZR in a table.
- Transfer claims rest on one grammar and one seed; attribution to "needs-driven" selection vs. simply more RL rounds is untested.
- Just posted (Dec 2026); no community uptake. Authors overlap with the A2D/DF-OPD cluster.

## Tension with RLVR-selection framing

Weak, framing-level only. The 34.2% newly solved problems (pass@16 +21 pp), out-of-grammar transfer, and per-round RL opening new directions (45-53% orthogonal residual) cut against the "RLVR only sharpens or selects sparse policy" view in [[spurious-rewards-rlvr]] and [[reasonmaxxer]]. The 65.8% stabilization share is consistent with that view, and [[rlvr-incentivizes-reasoning]] bears on the same pass@k boundary. The evidence is on different setups and is not a refutation; see [[conflicts/sparse-policy-selection-vs-gradient-cancellation]]. Note also that SENS's Eq. 4 selection is a form of problem-level, not token-level, selection.

## Source

- `raw/research/weekly-2026-12-19/05-sens-needs-driven.md` (arXiv:2612.20551)

## Related

[[spurious-rewards-rlvr]], [[reasonmaxxer]], [[conflicts/sparse-policy-selection-vs-gradient-cancellation]], [[rlvr-incentivizes-reasoning]], [[verifiable-opd]], [[waypoint-opd]], [[one-shot-opd-data-efficiency]], [[ride-opd-residual-extrapolation]], [[dopd-dual-on-policy-distillation]], [[flux-opd]], [[p2-mopd]], [[anti-self-distillation]], [[rlsd-self-distilled-rlvr]], [[ecos-self-distillation]], [[u-opsd-unsupervised-self-distillation]], [[ttpo-test-time-policy-opt]], [[self-play-pretraining-zero-data]], [[skill-self-play]], [[scalelogic]], [[zgcm-benchmaxxing]], [[terminal-universe]], [[mai-thinking-1]]
