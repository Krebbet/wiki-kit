# On-policy forgetting advantage vs learning-rate confound

Does on-policy rollout data itself reduce forgetting and update magnitude (RL's Razor, RFT papers), or is that effect an artifact of the learning rates that RL-style and SFT-style runs are typically trained at?

## Positions

**Position A — on-policy is protective.** [[../research/catastrophic-forgetting/rls-razor]]: at matched new-task accuracy, on-policy RL forgets less than SFT because it is biased to KL-minimal solutions. [[../research/catastrophic-forgetting/rft-mitigates-forgetting]] and [[../research/catastrophic-forgetting/rft-data-perspective]]: self-generated rollouts are low-perplexity-gap, low-eNTK-magnitude data that preserve prior knowledge.

**Position B — rollout policy is not the driver ([[../research/teacher-student-rl/opd-vs-offpolicy-kl-direction]]).** In a controlled strong-to-weak distillation study varying rollout policy, KL direction and learning rate independently, rollout policy "does not necessarily play a central role"; learning rate governs forgetting and update sparsity, and KL direction governs performance and coverage. On-policy data helps generalise to harder Countdown variants but not reliably after later RLVR.

## Tension

Position A attributes low forgetting/sparse updates to on-policy data; Position B finds those track learning rate with rollout policy held to a spectrum. If B generalises, existing RL-vs-SFT forgetting gaps may partly reflect different LRs rather than data provenance.

Non-identical settings, so not a clean contradiction: B is distillation with a dense teacher KL objective (forward/reverse), not outcome-reward RL; A's comparisons are RL vs SFT on verifiable tasks. Reverse-KL, the OPD-style objective, is where B also finds on-policy rollouts matter, so partial agreement is plausible.

## Resolution rule

*(Open — no ruling yet.)* Resolve by an LR-matched RL-vs-SFT forgetting comparison (sweep LR for both, compare at matched new-task accuracy), or by checking whether B's LR-dependence of forgetting holds with an outcome-reward objective.

## Source

Surfaced via the 2026-10-02 weekly sweep: arXiv:2609.35259 abstract, `raw/research/weekly-2026-10-02/02-opd-vs-offpolicy-kl-direction.md` (abstract only), checked against the wiki's catastrophic-forgetting theme.

## Related

- [[../research/teacher-student-rl/opd-vs-offpolicy-kl-direction]] — Position B paper
- [[../research/catastrophic-forgetting/rls-razor]] — Position A
- [[../research/catastrophic-forgetting/rft-mitigates-forgetting]] — Position A
- [[../research/catastrophic-forgetting/rft-data-perspective]] — Position A
- [[../research/catastrophic-forgetting/_overview]]
- [[../weekly-briefs/2026-10-02]] — brought in by the 2026-10-02 weekly sweep

## Update 2026-11-13 (weekly-brief)

- [[../research/catastrophic-forgetting/capability-drift-multilingual-post-training]] (2611.15717) — leans against Position A: heavy forgetting under on-policy GRPO when the reward is blind; no matched SFT/LR control, so not clean evidence for B.
- [[../research/selective-finetuning/deletion-tuning]] (2611.10866) — leans A (forward KL predicts forgetting; deletion lowers it further); no rollout-policy/LR variation.
- [[../research/rlvr-mechanics/dense-rewards-grpo-matched-compute]] (2611.13560) — analogous confound: an LR retune erased most of the apparent method gain.
- [[../weekly-briefs/2026-11-13]] — extended by the 2026-11-13 weekly sweep

## Update 2026-11-27 (weekly-brief)

- [[../research/catastrophic-forgetting/tune-for-retention-sft]] (2611.34579): changing only SFT lr/batch removes most of a 21–33 pp drop in Chen et al.'s settings; on 8B MMLU tuned SFT (+12.13 / +0.55) matches GRPO (+11.95 / −1.22). GRPO keeps an edge on at least one axis in the other three settings, and on-policy SDFT is more lr-robust.
- Effect on positions: A is weakened as a magnitude claim where SFT was not tuned for retention, not refuted. B's lr-dependence is reproduced for demonstration SFT/SDFT.
- Resolution rule still unmet: GRPO is not lr-swept, gain is not matched, no outcome-reward method is swept. **Stays open.**
- [[../weekly-briefs/2026-11-27]] — extended by the 2026-11-27 weekly sweep

## Update 2026-12-11 (weekly-brief)

- [[../research/catastrophic-forgetting/within-task-forgetting-rlvr-agn]] (2612.11064): within one RLVR run, forgetting appears after the plateau and tracks Adam update-noise variance, not KL or the expected update; at 0.5x LR none is detectable, at 3x LR more than 10x chance. AGN removes about two thirds at 3x LR. Supports LR/update-magnitude as the lever (Position B flavour) inside RL itself. Scope: in-run, relative to the plateau policy.
- [[../research/teacher-student-rl/opd-recovery-transfer-forgetting]] (2612.13544): the offline-CE arm recovers equally (93% vs 94%) and also does not forget, so on-policy data is not shown to be the protective factor there. Same-init, shared-base conditions and small forgetting benchmarks may explain it. Soft evidence.
- Resolution rule still unmet (no matched-gain, LR-swept outcome-reward comparison). **Stays open.**
- [[../weekly-briefs/2026-12-11]] — extended by the 2026-12-11 weekly sweep

## Update 2026-12-18 (weekly-brief)

- [[../research/catastrophic-forgetting/tangent-geometry-fine-tuning-forgetting]] (2612.28623) — Position B flavour: the forgetting score depends on incoming gradient and old-task Jacobian, not on on-policy-ness. No on/off-policy comparison and no RL, so it cannot adjudicate.
- [[../weekly-briefs/2026-12-18]] — extended by the 2026-12-18 weekly sweep

## Update 2026-12-25 (weekly-brief)

- [[../research/catastrophic-forgetting/storage-precision-forgetting]] (2612.39602) — Position B flavour, plus a second confound: at matched LR/batch/precision, SDFT (on-policy) and SFT differ little where SFT loses under 5 points, and storage precision can move forgetting more than the method does (~11.8 vs <0.4 pts, Science Q&A). Some higher-loss settings (mainly Countdown) still show an SDFT advantage. No RL, one model. Any resolving comparison must now also fix storage precision. **Stays open.**
- [[../weekly-briefs/2026-12-25]] — extended by the 2026-12-25 weekly sweep
