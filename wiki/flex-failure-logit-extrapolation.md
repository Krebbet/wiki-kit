# FLEx: Failure Logit Extrapolation

FLEx (Meta MSL / UC Berkeley, Dec 2026) is a training-free contrastive decoding method for verifier-checked test-time search. Logits from a clean context are extrapolated away from logits from a failure-conditioned context. Mean solve@8 over 8 models and 6 benchmarks: 42.81 to 46.15 (+3.34pp) over independent sampling and +11.5pp over sequential revision. FLEx rollouts also give better rejection-sampling SFT data.

## Method

Two contexts, one set of weights. Clean H_c holds the problem only. Failure-conditioned H_f holds the problem plus every prior failed attempt and its verifier feedback.

- Per token: `z_flex = (1+λ)·z_c − λ·z_f`. A plausibility mask α, relative to the top clean logit, follows Li et al. 2023 contrastive decoding. Sampled tokens are appended to both contexts. λ=0 is ordinary sampling.
- Loop: verifier checks each finished attempt. A correct attempt ends the chain. A failed attempt plus feedback goes into H_f. When history gets too long, a fixed number of failures is randomly subsampled (7 failures supports k=256 attempts).
- Feedback is the weakest signal the domain offers. Math: "answer X is incorrect". IFBench: violated constraint IDs. Coding: failing input, actual output, expected output.
- λ in {0.1..0.8} and α in {1e-2..1e-8} are picked on a held-out set by solve@8. Qwen3 shares one setting per domain across all six sizes (math λ=0.8, α=1e-3).
- Orientation flip: for Qwen3 coding the selected operator is reversed, `z = (1+λ)·z_f − λ·z_c`. Execution feedback is rich enough that sequential revision already beats independent sampling there. Appendix Table 7 on LCBv6: with binary feedback only, revision loses to independent sampling on 5 of 6 Qwen3 sizes (mean −5.7pp). With execution feedback it wins on 6 of 6. Feedback richness decides which side to extrapolate from.

## Results

Setup: Qwen3 4B/8B/14B/32B/30B-A3B/235B-A22B, Granite 3.3 8B, Ministral 3 8B. Benchmarks: AIME25, AIME26, HMMT Feb 26, IMO-AnswerBench, IFBench, LiveCodeBench v6. Temperature 0.7, vLLM.

**Table 1 (avg solve@8, independent to FLEx):**

| Model | Independent | FLEx |
|---|---|---|
| Qwen3-4B | 40.47 | 43.01 |
| Qwen3-14B | 46.47 | 51.09 |
| Qwen3-32B | 47.99 | 51.60 |
| Qwen3-235B-A22B | 52.63 | 56.25 |
| Ministral 3 8B | 46.37 | 48.74 |
| Granite 3.3 8B | 20.22 | 23.51 |

- The +11.5pp over sequential revision checks against Table 1: mean rev@8 across the 8 models is about 34.6 vs FLEx 46.15.
- FLEx is the only method whose paired 95% CI vs independent sampling excludes zero for every model. It is best on average for 7 of 8 models. Exception: Qwen3-4B, where subtractive contrastive decoding with online failures scores 43.27 vs 43.01.
- Sequential revision is 5 to 13pp worse than independent sampling on every model's average. It is only slightly better on Qwen3 coding. Interpolation is also worse than independent sampling. Fixed-prompt subtractive decoding is about equal to it.
- Diversity (Fig 3): unseen-answer rate is +5.9pp over independent sampling on the 4 math sets (positive CI for all 8 models), +7.3pp on problems every method fails. Revision is far less diverse. Example: on one AIME25 problem revision answers 1274 eight times, while FLEx solves it (588) on attempt 2.
- Retained failures (Fig 4): gains grow monotonically over 0, 1, 2, 4 failures. n=0 falls back to roughly pass@8.
- Budget scaling (Fig 5, Qwen3-4B to k=256): FLEx is above pass@k from k=2. The peak gap is 9.4pp at k=125. FLEx matches pass@256 coverage after about 104 attempts.
- **Rejection-sampling SFT (Table 2):** Qwen3-4B, 20K OpenR1-Math problems, 8 samples each, token-matched at 40 steps x 262k tokens. All-samples FLEx@8 data gives +5.26 OOD pass@1 and +8.90 OOD pass@8 over the base. Independent-sampling data gives no significant pass@8 gain. The abstract states +8.7pp OOD pass@8 vs training on independent samples. One-per-problem FLEx@8 still beats Pass@8 data.

## Ablations

Extrapolation beats subtraction and interpolation. Instance-specific failures beat a generic negative prompt: the fixed "careless student" subtractive baseline is NSD-flavoured and does not improve on independent sampling, and the online-failure subtractive variant is inspired by concurrent [[negative-self-distillation]]. Contrastive decoding with α=1e-4 often fails to terminate, so those baselines use α=0.1.

## Applicability

- Verifier-checkable tasks (math, code, instruction following) where the checker gives at least a binary signal.
- Uses: pass@k test-time search and rejection-sampling/SFT data generation. RL rollout generation is flagged by the authors as future work.
- Needs control over the decoding loop: logits from two contexts per step, so about 2x forward compute plus a growing failure-history KV cache. Open weights only, since API models expose no logits. A verifier is required at inference.
- Under the [[test-time-scaling-taxonomy]] it is test-time scaling with no weight updates, a fixed-model leaf-level method between parallel and sequential sampling. It is a diversity vs solve-rate data point. Contrast [[tempo-test-time-rl]], which also uses a model's own wrong outputs but updates weights.

## Novelty

Refinement of contrastive decoding (Li et al. 2023), DoLa, classifier-free guidance and O'Brien & Lewis 2023. The new element is the contrast source: the model's own failure history plus verifier feedback, built online, instead of a different model, layer or fixed prompt. It reframes failures in context from a trap (revision gets stuck on repeated wrong answers) into a contrastive signal that improves as failures accumulate.

Related extrapolation idea: [[ride-opd-residual-extrapolation]] (extrapolating past a reference via a prediction difference). Coverage framing: [[es-solution-coverage]] (pass@k coverage vs pass@1 sharpening). The SFT result parallels [[sft-with-sampling]] (better data from decode-time search before SFT).

## Reproducibility

Code: github.com/facebookresearch/flex (vLLM implementation). Blog: zwcolin.github.io/flex. Open Qwen3, Granite and Ministral weights. The paper gives hyperparameter tables, prompts, feedback templates and a paired per-problem CI protocol. No independent reproduction yet. Preprint dated Dec 15, 2026, with no external adoption or citations.

## Caveats

- λ, α and the operator orientation are tuned on validation per family and domain.
- IMO-AnswerBench, IFBench and LCB use a single seed.
- RoPE/YaRN settings differ between experiments, so absolute scores do not transfer across settings.
- SFT evidence is Qwen3-4B on math only. Frontier models and RL rollouts are untested.
- Compute cost (about 2x forward per token, long failure contexts) is not equalized against pass@k in the headline comparisons.

## Source

- `raw/research/weekly-2026-12-19/03-flex-decoding.md`
- arXiv:2612.21487 (Thanks for Failing: Better Test-Time Search from Wrong Attempts)

## Related

[[test-time-scaling-taxonomy]], [[negative-self-distillation]], [[ride-opd-residual-extrapolation]], [[es-solution-coverage]], [[sft-with-sampling]], [[tempo-test-time-rl]]
