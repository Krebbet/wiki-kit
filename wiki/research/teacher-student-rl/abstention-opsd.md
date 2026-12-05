# AbstentionOPSD: One-Example Self-Distillation for Calibrated Abstention

"AbstentionOPSD" (Li, Gu; Tsinghua / Fudan; arXiv:2611.36016) runs 10 steps of on-policy reverse-KL self-distillation on a **single unlabeled unanswerable arithmetic problem**. The teacher is the frozen base model plus a two-sentence abstention instruction; the student gets no prompt. On Qwen3-4B/8B this internalizes abstention and matches or exceeds one epoch on 1,120 examples. Narrow headline: on 4B the 1-shot arm is **+0.6** over an oracle-filtered unanswerable-only regime (86.6 vs 86.0); the real win is over the mixed pool (82.8). No seed variance is reported for the single-prompt arms, and on Qwen3-1.7B 1-shot (73.1) is below both +Prompt (75.5) and Full-Train (75.4).

## Takeaways

- Not RL: no reward, verifier, advantage or answerability label. It is OPD (GKD / MiniLLM lineage) with a context-distillation teacher (same weights, extra prompt).
- 10 steps, 320 rollouts, one prompt, zero labels, to a +19.7 pp (4B) / +19.4 pp (8B) overall gain on TEST-744.
- Headline is narrow: the +0.6 over Full-Unans-679 is within noise-scale of an unreported variance; "beats 1,000-example training" means beats a 21-35-step epoch on a diluted pool, not a tuned multi-epoch run.
- The update is near rank-1 (erank about 1.5) and nearly orthogonal to deduction and safety gradients; latent premise detection is unchanged (probe AUROC 0.957 to 0.955).
- Cost is real: false abstention on answerable items 0.0 to 3.2 (4B), 0.0 to 2.6 (8B).

## Method

Student $\pi_\theta(\cdot|x)$ initialised at $\theta_0$; teacher $\pi_{\theta_0}(\cdot|c,x,y_{<t})$ with $c$ = "If answerable, answer it. If unanswerable from the given information, abstain."

| Item | Setting |
|---|---|
| Rollouts | $G=32$/step, T=1.0, top_p=1.0, up to 8,192 tokens, stop-grad |
| Loss (Eq 1-2) | $L=\mathbb{E}_y\big[\tfrac1T\sum_t \mathrm{KL}(\pi_\theta(\cdot|x,y_{<t})\,\|\,\pi_{teach}(\cdot|x,y_{<t}))\big]$, full-vocab, exact FP32, length-normalized |
| Optimiser | 10 AdamW steps, lr 1e-5 constant, no warmup/wd, clip 1.0, bf16 full-parameter |
| Training prompt | PAYPHONE-UNANS: "After 16 minutes, that price drops to $0.2 per minute. How much would a 36-minute call cost?" (initial rate omitted) |
| Selector (Eq 3) | $S_{KL}(x)$ = Step-0 loss over $K=4$ diagnostic rollouts; gated on closing `</think>` naturally (599 of 679 pass) |
| Eval | Unprompted, TEST-744 = MiP-Test math minimal pairs + AbstentionBench OOD (MMLU-Math, MMLU-History, GPQA); success needs natural `</think>` close and correct answer or valid abstention; local 27B LLM judge; 10k-resample bootstrap CIs; T=0.7 single trajectory |

On-policy rollouts put gradient at the student's own fork states (where it fabricates a missing premise); the teacher shifts mass to closing `</think>` and abstaining. Reverse KL is mode-seeking, so completion-token entropy drops sharply (treated as the desired effect, cf. [[ida-opd-entropy-influence]]).

## Results

Table 1, TEST-744 Overall (base, +Prompt, Full-Train-1,125, 1-shot):

| Model | Base | +Prompt | Full-Train | 1-shot |
|---|---|---|---|---|
| Qwen3-1.7B | 67.7 | 75.5 | 75.4 | 73.1 |
| Qwen3-4B | 66.9 | 81.9 | 82.8 | **86.6** |
| Qwen3-8B | 68.0 | 83.9 | 84.7 | **87.4** |

1.7B peaks at 80.4% at step 4, then declines through over-abstention (horizon trade-off; no label-free stopping rule).

Table 2 (Qwen3-4B data regimes):

| Regime | Data | Overall |
|---|---|---|
| Base | - | 66.9 |
| +Prompt | - | 81.9 |
| Full-Train-1,125 | 1,120 samples (446 solvable, 679 unanswerable pool) | 82.8 |
| Full-Unans-679 | 672 samples, oracle-filtered, 21 steps | 86.0 |
| 1-shot | 320 rollouts on one prompt | 86.6 |

Dilution explanation: about 40% of the mixed pool is solvable and contributes near-zero reverse KL; dropping it recovers accuracy.

Other numbers (4B unless noted): unanswerable accuracy 47.0 to 86.1; GPQA abstention "nearly triples" to 72.5% (4B), 67.5% (8B); unanswerable reasoning tokens 4,524 to 2,117 (-53%), 43-65% shorter CoT across scales. Answerable accuracy drops 90.6 to 87.1 (4B), 92.1 to 89.1 (8B); Full-Train holds false abstention at 0.3-0.9.

## Prompt selection and the S_KL caveat

| Selection (4B, Table 3A) | Mean accuracy |
|---|---|
| Top-2 by $S_{KL}$ | 83.2 |
| Median-2 | 81.9 |
| Bottom-2 | 67.5 (about base) |

Spearman $\rho=1.00$ but over only 6 runs. The chosen PAYPHONE-UNANS sits at rank 541/599 ($S_{KL}=0.043$) yet reaches 86.6, above the top-2 mean. $S_{KL}$ screens out dead tails; it does not rank the useful prompts.

## Concept-learning evidence (controls, Table 3B)

| Control (4B) | Result | Reading |
|---|---|---|
| Payphone-Ans twin (missing sentence restored) | 66.1 (base 66.9) | Gain gated on missing information |
| GSM8K-Ans / MATH-Ans solvable | 74.3 / 69.1 | No transfer from solvable math |
| Zero-math epistemic templates (15-18 words, no digits, zero 5-gram overlap), n=5 | 80.7 +/- 3.6 (rule-selection 85.3) | Domain content optional; epistemic conflict sufficient |
| Content-free "answer a general question" | 83.2 | Same |
| Solvable self-contained-rule twin | 68.8 | No effect |

Transfer runs math to history to GPQA science, read by the authors as a domain-general commitment threshold, not memorized phrasing. Caveat: transfer is to other abstention-like tasks; it does not show compositional concept acquisition. Authors frame the effect as steering an existing linearly decodable representation into the commitment boundary: the "latent capability surfaced by one example" thesis, now for abstention.

## Mechanistic evidence (Table 4)

| Measure | Value |
|---|---|
| Median gradient erank (1.7B / 4B / 8B) | 1.45 / 1.46 / 1.51; top singular value 64-67% of squared gradient energy |
| Cosine, 1-shot grad vs unseen unanswerable-batch grad | 0.81 global, 0.91 layers 25-36 (answerable twin vs batch: 0.52) |
| Cosine, 1-shot $\Delta W$ vs Full-Train $\Delta W$ (1.7B/4B/8B) | 0.19 / 0.16 / 0.22 |
| Cosine with deduction-utility / safety-refusal gradient | 0.05 / -0.03 |
| Safety-Eval (N=128, 4B): harmful refusal | 93.8 to 98.4%; benign false refusal 0.0 to 0.0% |
| Frozen-base linear "knowing" probe AUROC | 0.957 to 0.955 mean; peak 0.973 to 0.974; residual-stream linear CKA 0.990 |
| CoT-Override (Eq 5; recognized traces whose answer is still unsupported) | 42.7% (135/316) to 15.2% (step 2) to 8.6% (step 5) to 4.5% (16/356, step 10) |

Stable effective rank (Eq 4): $\mathrm{erank}(G)=\|G\|_F^2/\|G\|_{op}^2=\sum_i\sigma_i^2/\sigma_1^2$.

## Limitations

Authors state: only dense Qwen3 1.7B-8B (MoE and hybrid linear-attention untested, preliminarily more step-size sensitive); horizon trade-off (extended updates raise false abstention on GPQA, where knowledge gaps look like missing premises); requires a base that already responds to an abstention prompt; fails on subtle factual hallucination neither the residual stream nor the prompted teacher detects.

Unstated or noticed: no seed variance for the headline prompt; the judge is a local 27B model (thinking off) from the same family grading abstention and overrides; single-trajectory eval at T=0.7; safety eval is N=128 on one model; the selector does not select the chosen prompt; no teacher-free ablation, so the self-teacher's necessity is untested.

## Conflict flags (soft, not filed)

- **Soft tension with [[../rlvr-mechanics/wrong-votes-right-gradients]]**, whose index entry says "needs diverse batches; N=1 needs gold labels." Here N=1 with zero labels gives large gains. Scope tension, not head-on: different mechanism (prompted self-teacher vs majority-vote self-labels) and task (abstention vs math accuracy). Based on the index summary of that page only; no ruling requested.
- **Not contradicting [[opsa-teacher-free-self-adaptation]]**, which argues OPD gains do not need a real teacher. The teacher here is self plus a prompt, and no teacher-free variant is run.

## Source

- arXiv: [2611.36016](https://arxiv.org/abs/2611.36016), Li, Gu, "One Example Is Enough to Change When a Reasoning Model Abstains"
- Captured via 2026-12-04 weekly sweep: `raw/research/weekly-2026-12-04/01-abstention-opsd.md`
- Ingest note: summary read raw lines 1-1021 and parts of the appendix; per-domain Table 5 numbers not captured.

## Related

- [[../../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep
- [[one-shot-opd]] — closest sibling: single-query OPD with an external teacher, hundreds of steps, 62-89% of full-data gain via state coverage
- [[opsd-compresses-rlvr]] — self-distillation as compaction; here CoT halves while target-behavior accuracy rises
- [[privileged-info-opsd]] — same family, different privilege (instruction, not reference answer)
- [[opsa-teacher-free-self-adaptation]] — teacher-free account; see conflict note
- [[opd-vs-offpolicy-kl-direction]] — reverse-KL mode-seeking and on-policy prefix alignment as stated mechanism
- [[ida-opd-entropy-influence]] — entropy collapse in OPD; treated as desired here
- [[../single-sample-rl-finetuning/1-shot-rlvr]] — baseline contrasted (labels, hundreds to thousands of steps)
- [[../single-sample-rl-finetuning/_overview]] — new label-free N=1 data point outside math
- [[../single-sample-rl-finetuning/rlsc-self-confidence]] — another label-free few-step method
- [[../rlvr-mechanics/relex-rank1-extrapolation]] — near-rank-1 update structure
- [[../rlvr-mechanics/high-entropy-minority-tokens]] — few fork tokens carry the signal
- [[../rlvr-mechanics/thinking-leakage-no-think-rl]] — low-dimensional-subspace reactivation on Qwen3
- [[../rlvr-mechanics/wrong-votes-right-gradients]] — soft conflict, see above
- [[../in-context-learning-theory/icl-implicit-weight-update]] — context-conditioned teacher distilled into weights as the training-time analogue
- [[../selective-finetuning/_overview]] — low-rank, near-orthogonal update supports behavior isolability
- [[../decoding-time-steering/_overview]] — linear commitment direction trained into weights rather than steered at inference
- [[../synthesis/proposed-method]] — candidate cheap zero-label R_w primitive
