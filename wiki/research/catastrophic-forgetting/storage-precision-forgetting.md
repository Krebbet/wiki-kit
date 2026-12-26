# Less Precision, Less Forgetting: Weight Storage Precision and Skill Retention

Nahum and Maalouf (Haifa, arXiv:2612.39602) find that storing trained weights, gradients and optimizer states in bfloat16 rather than float32 (bf16 forward/backward in both arms) reduces forgetting in all 16 matched full-SFT pairs, by up to 16.3 points, and can change method comparisons. A methodological confound for any forgetting result that says only "bfloat16". One 7B model, two tasks, 1-3 seeds; no RL.

## Setup

100 runs, Qwen2.5-7B-Instruct, two epochs, AdamW. Tasks: Science Q&A (SciKnowEval chemistry, 2,674 examples), Countdown (10k). SFT and SDFT, full and LoRA. Forgetting = mean point drop over HellaSwag, Winogrande, HumanEval, IFEval, MMLU, TruthfulQA. All models scored in bf16.

## Results

| Comparison | Forgetting (points) |
|---|---|
| Science Q&A, lr 5e-5, bs 32: BF16 vs FP32 (acc 69.6 vs 69.0%) | 1.36 vs 10.94 |
| Countdown, same setting | gap 15.67 |
| Countdown, lr 2.5e-5 | gap 16.28 (largest) |
| Precision switch vs SFT↔SDFT switch (Science Q&A, bs 16) | ~11.8 vs < 0.4 |
| Mean BF16-FP32 gap, full SFT vs LoRA (7 matches, exploratory) | 10.13 vs 0.18 |

- **LR interaction.** Gap narrows at low LR: FP32 at 1e-5 matches BF16 at 5e-5 on Science Q&A (~69% acc, ~1.4 lost); BF16 at 1e-5 learns poorly (55%). Tune LR and precision jointly.
- **Ranking reversal.** At matched precision, changing that precision flips which of SFT/SDFT is more accurate on Countdown (lr 5e-5: SFT +10.85 under BF16, SDFT +12.20 under FP32).
- **Mechanism.** Updates below half a bf16 weight step round away. Changed weights: 8.7-59.7% (BF16) vs 62.3-89.6% (FP32). In FP32 SDFT, freezing weights $\ge 2^{-7}$ (59% of weights) cut forgetting 6.09 points (85% of the gap); freezing random ones cut 4.87. The largest-vs-random difference is not seed-confirmed.

## Reproducibility trap

On eight GPUs, Accelerate silently converted bf16 weights to float32 before the first update. Papers stating only "bfloat16" are ambiguous. This may bear on the disagreement between published SFT-vs-SDFT forgetting gaps (11.1 vs 0.63 points), though the authors call their evidence inconclusive and partly against.

## Caveats

- One model, two tasks, one optimizer, 1-3 seeds, no task sequence. Intervals are over items, not seeds.
- Weight, gradient and optimizer-state precision never varied separately; no stochastic rounding.
- Accuracy matching reuses test questions. Some loss is answer-format carryover.
- Reader's view: FP32 models are rounded to bf16 once before scoring with no float32 scoring control; the effect may behave largely like a smaller effective step size.

## Relation to the wiki

- [[tune-for-retention-sft]] — precision is one more variable to tune with LR/batch; its bf16 description should be read as ambiguous.
- [[rls-razor]], [[path-not-taken]] — update sparsity and retention; storage rounding is an alternative source of sparsity. RL itself is untested here.
- [[../teacher-student-rl/mopd-gradient-diagnosis]] — BF16 hides most weight changes.
- [[../teacher-student-rl/opd-vs-offpolicy-kl-direction]] — LR governs forgetting and sparsity.
- [[../selective-finetuning/deletion-tuning]] — restricting which weights move.
- [[../../conflicts/on-policy-forgetting-vs-lr-confound]] — second confound alongside LR.

## Source

- `raw/research/weekly-2026-12-25/03-storage-precision-forgetting.md` — https://arxiv.org/abs/2612.39602

## Related

- [[_overview]] — theme overview.
- [[tune-for-retention-sft]], [[rls-razor]], [[path-not-taken]]
- [[../teacher-student-rl/mopd-gradient-diagnosis]], [[../teacher-student-rl/opd-vs-offpolicy-kl-direction]]
- [[../selective-finetuning/deletion-tuning]]
- [[../../conflicts/on-policy-forgetting-vs-lr-confound]]
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
