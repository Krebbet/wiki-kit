# One Label to Identify, Not to Supervise: Escaping Majority Lock-in (DTR)

Arslan (single author, arXiv:2612.37014) shows that when a model's majority answer is systematically wrong, label-free self-agreement rewards lock it in, and one label spent as a training target mostly does not fix it, while the same label spent to *identify* the correct candidate procedure does. Diagnose-Then-Repair (DTR) then rewards every problem with that procedure's answer and escapes on 14/14 pre-registered error cells (1.7B-14B). Single preprint; applies only to short checkable answers with a nameable wrong procedure, and is effectively verifier selection.

## Limit on label-free rewards

"Mirror world" (Prop. 1): two truths $f_1, f_2$ that give a label-free method identical inputs force $\mathrm{err}_{f_1} + \mathrm{err}_{f_2} \ge P(f_1(x) \ne f_2(x))$. Theorem 7: the vote reward locks in; a rollout group that never samples the truth cannot raise its logit (7c).

## Method

GRPO with a vote reward (LoRA r16, lr 1e-5, 16 problems × 8 samples, 150 steps, no KL). At steps 1, 51, 101:

1. Find affine "laws" linking the model's answers on edited problems.
2. Drop candidate procedures that violate them.
3. While more than one remains, label the most-disagreed probe.

Each step, sampled answers explained only by condemned procedures are discarded and the surviving plurality is rewarded. Candidates are hand-declared or programs the model writes (up to 3 identification + 2 verification labels).

## Results

| Use of the label(s) | Outcome |
|---|---|
| Vote only (TTRL-style, no label) | wrong on 14/14 |
| DTR, declared candidates | > 0.97 on 14/14 |
| Label as training or worked example | near zero on 13/14 |
| One-problem RLVR on the labelled problem (3 core cells) | 0.631 / 0.892 / 0.289 vs DTR 1.000 / 1.000 / 0.972 |
| Label as target (exploratory) | escapes 11/25 runs |
| Vote shifted by the revealed offset (calibrated vote) | escapes 19/20 extension runs |
| DTR, model-written procedures | escapes 12/14 |
| Label-free DTR | escapes 5/14 (exactly those its pre-training check predicted) |

Follow-up on other authors' reported errors: model-written DTR escapes 6/7; pure RLVR on the problems DTR labelled escapes none. On shortest-path trap items label-free DTR reaches 0.852 / 0.773 vs CoVerRL 0.808 / 0.715. Fix transfers to held-out wording (1.000 / 0.944); 100-2,000-day gaps fail for all methods.

## Caveats

- Needs a problem generator, law edits, a truth among the candidates (else falls back to the vote or abstains), and ~1.31-1.35x the vote's generations.
- Selection conditions on the failure DTR targets (21 of 156 screened cells).
- Once identification succeeds the reward is ground truth, so there is no new training signal; this is verifier selection.
- The calibrated vote also works where errors are constant offsets, which is most extension cells.
- Three runs per cell; many main-study evaluation items also occur in training.

## Relation to the thesis

One label per *task family* buys what one label per problem would. For single-sample concept learning, the lesson is that the scarce example may be worth more as a discriminator between candidate rules than as a training datum, when the model can already propose the right rule. It does not address the case where it cannot.

- [[1-shot-rlvr]] reports that one well-chosen example matches full-set RLVR on MATH500. Here one-problem RLVR misses the 0.90 escape bar on all three core cells. Scope difference (systematic-error tasks, other models, LoRA-16, problem chosen for disagreement), not a direct contradiction.
- [[../rlvr-mechanics/wrong-votes-right-gradients]] — this is the coherent-error case where vote rewards fail.
- [[rlsc-self-confidence]] — bound on self-agreement rewards.
- [[../rlvr-mechanics/pspo-proper-scoring]] — related label-free sharpening account.
- [[../test-time-training/tempo]] — also corrects TTRL-style training with a labelled set.
- [[../teacher-student-rl/teacher-mistakes-imitation-vs-selection]] — what selection can and cannot change about wrong procedures.
- [[../self-play/invisible-leash]] — parallel support limit (Theorem 7c).

## Source

- `raw/research/weekly-2026-12-25/02-label-to-identify-majority-lock-in.md` — https://arxiv.org/abs/2612.37014

## Related

- [[_overview]] — theme overview.
- [[1-shot-rlvr]], [[rlsc-self-confidence]]
- [[../rlvr-mechanics/wrong-votes-right-gradients]], [[../rlvr-mechanics/pspo-proper-scoring]]
- [[../test-time-training/tempo]]
- [[../teacher-student-rl/teacher-mistakes-imitation-vs-selection]]
- [[../self-play/invisible-leash]]
- [[../../conflicts/invisible-leash-vs-spiral-transfer]]
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
