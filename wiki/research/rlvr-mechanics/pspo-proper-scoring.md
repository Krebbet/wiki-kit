# PSPO: Proper Scoring Decomposition of pass@1 and the Sharpening Term (Fan)

Fan (NWPU; arXiv:2611.37158) shows $\text{pass@1} = \tfrac12\,\text{Brier}(q,a^*) + \tfrac12\sum_a q(a)^2$: a strictly proper score plus a label-free "sharpening" term. On this account GRPO-style RLVR mostly applies the sharpening term, which concentrates mass on the mode and suppresses minority-correct answers, so pass@k stays flat or falls. PSPO is the proposed fix: Brier-only reward with a leave-one-out baseline, then labeled sharpening re-added late. **Evidence is thin for the method:** theory, linear-softmax simulations, and a 150-step GRPO diagnostic on Qwen2.5-1.5B-Instruct. PSPO itself is not trained on any real LLM (authors say in progress). Not a single-sample paper; relevance is the mechanism of mode collapse.

## Takeaways

- **Identity (Thm 1):** the square is the unique label-free subtraction leaving a strictly proper remainder. Gradient splits into $[r - q(a)]$ (label-dependent) plus $q(a)$ (label-free sharpening, weight 1).
- **Four-layer error split (Eq. 2, $T_0{=}1.0$, $T_1{=}0.6$, $k{=}16$):**

| Layer | Definition | Needs |
|---|---|---|
| L1 | pass@1($T_1$) - pass@1($T_0$) | temperature noise |
| L2 | maj@k - pass@1 | correct is the mode |
| L3 | pass@k - maj@k | correct in minority; needs label |
| L4 | 1 - pass@k | never sampled; needs distillation/search |

- **PSPO:** $J(\kappa)=\mathbb{E}[S_\text{Brier}]+\kappa\,\mathbb{E}[\phi_\text{quad}]$; per-sample reward $r-(1-\kappa)q(a)$. Group-mean baseline leaves residual sharpening of weight $1/(G-1)$ (Thm 2); fix is leave-one-out advantage (unbiased for $G\ge3$, sums to zero, no std normalisation). Algorithm 1: $\kappa=0$ for first ~80% of steps, then linear ramp to 1, which ends at [[../rl-optimizers/dr-grpo]]. Same sampling/verifier cost as GRPO; no teacher or PRM. Stage 2 must keep labels.
- **Unifying view (Thm 3, Table 3):** any local objective $f(p)$ splits uniquely into proper + label-free parts; label-free part is constant iff $f=c_1\log p+c_2$. Label-free parts: Dr.GRPO $q$, GRPO $\sqrt{q/(1-q)}$ (std normalisation = $2\arcsin\sqrt p$ objective), pass@k $kq(1-q)^{k-1}$, MaxRL $1-(1-q)^{G-1}$. Thm 5: MaxRL at finite $G$ zeroes answers with $b(a)\le\lambda^*/(G-1)$; needs $G=\Omega(1/b_{\min})$.
- **Limit:** a proper score reaches calibration but cannot lower the irreducible term set by the representation. L3 recovery needs discriminative features; L4 still needs distillation/search. This is an in-support refinement of [[../self-play/invisible-leash]], not an escape from it.
- **Token/step fixes do not help (Sec 2.3):** forking-token method 0.590 vs GRPO 0.641 on MATH-500; step search below maj@16 at equal compute. Contrast [[high-entropy-minority-tokens]] (larger models, different task).
- **Label-free rewards (TTRL, RLSC) = sharpening term only.** Compatible with their reported gains, which land mostly on L2 problems. See [[../single-sample-rl-finetuning/rlsc-self-confidence]], [[wrong-votes-right-gradients]].
- All-wrong groups still receive gradient via $-q(a)$ (GRPO/Dr.GRPO/MaxRL give zero). Format failures (empty answer: no `\boxed{}` or length cut) form a frequent wrong answer and get penalised.

## Evidence

**Real-model diagnostic only** (Qwen2.5-1.5B-Instruct, 150 GRPO steps, 8,086 MATH L3-5 problems, 32 problems x 8 samples/step, eval 16 samples, single model, single seed):

| Metric | Before | After |
|---|---|---|
| MATH-500 pass@1 ($T$=1.0) | 0.388 | 0.514 |
| MATH-500 pass@1 ($T$=0.6) | 0.515 | 0.557 |
| L1 / L2 / L3 / L4 (MATH-500) | 12.7 / 16.5 / 15.6 / 16.4 | 4.3 / 11.1 / 16.8 / 16.4 |
| maj@16 | 0.680 | 0.668 |
| pass@16 (MATH-500) | 0.836 | 0.836 |
| AMC22-24 pass@16 | 0.567 | 0.537 |
| GSM8K pass@4 | 0.894 | 0.868 |

Most of the gain is concentration (trained $T$=0.6 pass@1 within [-0.8, +1.4] of base greedy). The L3 shift (+1.2) is small; MATH-500 pass@16 is unchanged and the drop appears only on AMC.

**Simulation** (K=5 answers, 20 classes, linear-softmax, G=8, 2000 steps, 3 seeds; Table 4):

| Env | Method | pass@16 | Notes |
|---|---|---|---|
| A | GRPO | 0.645 | L3->L4 = 1.00 |
| A | PSPO stage 1 | 0.903 | L3->L4 0.00, L4->not-L4 0.93 |
| A | MaxRL (G=8) | 0.718 | 59% L3->L4 |
| A | Brier, group-mean baseline | 0.858 | 4% L3->L4 |
| B | GRPO / PSPO stage 1 | 0.915 / 0.965 | argmax same (0.822 / 0.824) |
| C | GRPO | 0.866 | argmax 0.787 |
| C | PSPO stage 1 | 0.978 | argmax 0.821 |
| C | two-stage PSPO (1600+400) | 0.958 | p@1($T$=0.6) 0.788 vs 0.781; p@1($T$=1.0) 0.754 vs 0.769 (worse) |

Env C (slow features at 1/10 the rate of fast ones) is constructed to favour the thesis. Stage 2 without labels degrades argmax to 0.712. Answer entropy at end of stage 1: 1.06/0.42/0.57 vs GRPO 0.01/0.17/0.20.

## Caveats

- Simulations are linear-softmax, K=5, with built-in fast-bias/slow-feature asymmetry; whether LLMs resemble Env B or C is unknown.
- "PSPO fixes it" is unverified on real models; the title says "Online LLM Reasoning" but the evidence does not support that scope yet.
- Two-stage PSPO loses p@1 at $T$=1.0 in all three envs; stage 1 loses slightly more L2 modes (8% vs 4%). Stage-2 schedule is sensitive (fast anneal, high LR, label-free sharpening undo stage 1).
- Requires groupable answers (math/code/MC); per-problem Brier needs $G\ge3$ and $\hat q$ is noisy at $G=8$ for rare answers.
- Appendix proofs (A.1-A.7) and Appendix B were not read in the ingest summary.

## Relevance to the project

In an N=1 regime one problem's samples dominate the update, so the label-free sharpening term would dominate and minority-correct paths collapse. This gives a mechanism, not a validated remedy. The leave-one-out baseline and $-q(a)$ gradient on all-wrong groups are candidate cheap modifications to test on top of Dr.GRPO.

## Source

- arXiv: https://arxiv.org/abs/2611.37158
- Raw: `../../../raw/research/weekly-2026-12-04/05-pspo-proper-scoring.md`

## Related

- [[../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep
- [[_overview]]
- [[deepseekmath-grpo]] — GRPO objective; std-normalised advantage is label-free sharpening
- [[../rl-optimizers/dr-grpo]] — PSPO at $\kappa=1$ is exactly Dr.GRPO
- [[../rl-optimizers/mcpo]] and [[../../conflicts/mcpo-vs-dr-grpo-std-fix]] — std-normalisation debate; PSPO argues std division makes the objective improper
- [[../self-play/invisible-leash]] — L3 (in-support) vs L4 boundary
- [[../self-play/yue-rlvr-boundary]] — pass@k inversion explained via the sharpening term
- [[../../conflicts/invisible-leash-vs-spiral-transfer]]
- [[../single-sample-rl-finetuning/rlsc-self-confidence]] — RLSC reward equals the sharpening term
- [[../single-sample-rl-finetuning/1-shot-rlvr]]
- [[wrong-votes-right-gradients]]
- [[binary-rewards-rl-challenges]]
- [[what-outcome-rl-buys]] — finishing/reliability account; corroborates concentration-dominated gains
- [[rl-take-off-successful-groups]] — opposing dynamic: rare-action take-off vs L3->L4 collapse
- [[high-entropy-minority-tokens]]
- [[dense-rewards-grpo-matched-compute]]
- [[../test-time-training/tempo]]
