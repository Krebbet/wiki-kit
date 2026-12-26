# OPSA vs OPD-Dual-Nature — does OPD transfer teacher-specific patterns, or just suppress the student's own low-confidence tokens?

## Positions

**Position A — OPSA ([[../research/teacher-student-rl/opsa-teacher-free-self-adaptation]]).** OPD's empirical gains come from suppressing low-log-probability tokens sampled by the student itself — an operation requiring no teacher at all. Training on noisy-only or fully teacher-free (single fixed negative advantage) supervision matches standard OPD performance; high-logp tokens, where student and teacher content would actually differ, contribute no learning signal even with random advantages assigned to them. The paper's own "Takeaway": "OPD gains may arise not from distilling teacher knowledge, but from suppressing low-probability tokens sampled by the student itself, an operation that requires no teacher at all."

**Position B — OPD-Dual-Nature ([[../research/teacher-student-rl/opd-dual-nature-generalization]]).** OPD transfers the teacher's reasoning *patterns*, not answers to particular problems (Sec 3.1). The evidence is a same-origin vs cross-origin dissociation: same-origin teacher-student pairs (shared base checkpoint) generalize broadly across language, reasoning horizon, and domain; cross-origin pairs stay narrowly fit to the training distribution, and higher cross-origin teacher competence does not improve transfer. Top-K next-token overlap between teacher and student rises over training for same-origin pairs but stays flat for cross-origin pairs (Fig. 6) — offered as mechanistic evidence that same-origin OPD pulls the student toward whole-policy agreement with the *specific* teacher, not just toward any distributional sharpening. This dissociation only makes sense if the teacher's specific behavioral content (hence its identity/origin) is actually what's being transferred.

## Extension (2026-09-11 weekly sweep) — three independent papers bear evidence against Position A

Three papers surfaced in the same week, none citing each other on this point, each independently finding a result hard to reconcile with Position A's teacher-content-independent account:

- **[[../research/teacher-student-rl/one-shot-opd]]** (Rethinking OPD II, arXiv:2609.04172) grounds its one-shot-OPD result in *measured* teacher-student distributional convergence — top-16 token-overlap ratio rising to full-data level, overlap-token advantage approaching zero, entropy gap closing (Sec 3.2/5.1) — and frames OPD as "trained to match one [teacher's] distribution." This is the paper's causal explanation for *why* one-shot OPD works, and it assumes real alignment, not mere low-logp-token suppression.
- **[[../research/teacher-student-rl/sequential-opd-then-rl]]** (arXiv:2609.04108) finds that OPD and every tested joint OPD+RLVR method plateau at/near the *specific* teacher's own measured pass@1 (56.6% on K&K) — a teacher-identity-dependent ceiling. A teacher-optional, token-suppression-only mechanism does not obviously predict that the ceiling tracks the teacher's actual performance.
- **[[../research/teacher-student-rl/tgopd-verify-before-distill]]** (TGOPD, arXiv:2609.02998) shows large, *reliability-tied* gains specifically from withholding OPD supervision on prompts where the teacher is verifiably wrong (verified via extra probe rollouts) — at 35B code, every non-gated baseline including vanilla OPD shows negative transfer, while gating on verified teacher correctness flips this to positive transfer exceeding the teacher. If OPD's gains were teacher-content-independent, gating specifically on teacher *correctness* should not produce this differential effect.

None of the three runs Position A's own diagnostics (noisy-only vs. teacher-free fixed-advantage ablation) on their own setups, so none is a direct falsification — each is a structural tension, same status as the original Position B tension. But three independent papers converging on the same objection in one week is a stronger signal than either paper alone, and shifts the weight of new evidence against Position A pending a direct ablation.

## Extension (2026-09-18 weekly sweep) — a fourth paper complicates both positions rather than siding with either

**[[../research/teacher-student-rl/privileged-info-opsd]]** (Zhang et al., "What Does Privileged Information Add to On-Policy Self-Distillation?", arXiv:2609.20612) directly targets the crux of this conflict — what a genuine teacher reference contributes beyond a reference-free control — and lands in an unusual place: partial corroboration *and* partial complication of both positions simultaneously.

- **Toward Position A ("no privileged content needed")**: a reference-free control (thinking-enabled teacher scoring direct-response student prefixes, *zero* privileged content) recovers most of the gain that full-reference views achieve. At step 100, the largest content-bearing view (FULL TRACE) is statistically indistinguishable from reference-free.
- **Against Position A's specific mechanism**: the paper explicitly rejects "suppressing the student's own low-confidence tokens" as the explanation for the reference-free gain. Its own mode-reversal experiment is the sharpest evidence against a content-independent, mode-agnostic suppression account: switching *only* the student's training-rollout mode (direct-response → thinking-enabled), with the identical teacher and identical reference, flips gains into losses in both model families ("all nine gaps negative, eight significant"). If OPSA's suppression mechanism were the whole story — teacher identity and content barely mattering, only the student's own low-logp tokens — changing the rollout mode alone (same teacher, same reference, same suppression opportunity) should not reverse the sign of the effect.
- **Against a strong reading of Position A generally**: reference *content* is not fully fungible even where reference-free training is competitive — swapping in a length-matched but wrong-problem reference (wrong content, wrong answer) costs ~2 accuracy points versus the genuine reference.
- **Orthogonal to Position B**: the paper proposes a third causal story neither position captures — **cross-mode capability access**. Gains concentrate on problems the base model never solves under direct-response decoding but solves 62% of the time with thinking enabled; the interpretation is that OPSD training changes parameters shared by both inference modes, making already-latent thinking-mode capability more *accessible* under direct-response decoding, rather than either (a) content-independent token suppression (Position A) or (b) transferring the specific teacher's whole-policy behavioral identity (Position B).

This doesn't resolve the conflict — if anything it complicates the resolution rule below, since Position A's own diagnostic (mode-reversal with fixed teacher/reference) is exactly the kind of ablation §21's resolution rule calls for, and it comes out **against** Position A's generality claim, independent of the three 2026-09-11 papers' same-origin/cross-origin angle. Four independent papers now bear on this conflict from four different angles (teacher-alignment mechanism, teacher-pass@1 ceiling, reliability-gating, and now cross-mode capability access) — none siding cleanly with either original position.

## Extension (2026-09-25 weekly sweep) — a fifth and sixth paper add reliability-quantification and a third mechanistic axis, without resolving the conflict

**[[../research/teacher-student-rl/uecr-grpo-entropy-calibrated-credit]]** (Zhang et al., "When and Where to Trust the Teacher," arXiv:2609.28385) is the first paper in this conflict's evidence base whose own title poses exactly the open question. Its Fig. 1 diagnostic *quantifies* naive-teacher unreliability directly: raw teacher preference conflicts with verifier correctness on 39.1–50.8% of correct/incorrect pairs, and agrees with a blinded independent quality judge on only 56.8% of verifier-tied pairs — strong, precisely-measured support for the reliability-gating logic TGOPD and the 2026-09-11 papers argue for. Working the other direction, its component ablation (Table 3) uses the *actual* frozen teacher's log-probabilities throughout (never a noise or teacher-free control) and shows accuracy rising monotonically as real teacher signal is added and structured — corroborating-but-not-decisive counter-evidence to Position A's content-independence claim, since the paper never runs OPSA's own diagnostic (noisy-only vs. teacher-free fixed-advantage) to isolate whether the gain requires genuine teacher content or just a well-shaped advantage signal.

**[[../research/teacher-student-rl/ier-gradient-reliability-opd]]** ("1% of Tokens Can Be Enough," arXiv:2609.24432) supplies a *third* independent mechanistic account for why a small fraction of tokens can carry (nearly) all of OPD's useful gradient signal — alongside Position A's low-logp-suppression account and [[../research/teacher-student-rl/privileged-info-opsd]]'s cross-mode-capability-access account from the 2026-09-18 extension. IER's mechanism is Fisher-geometry gradient-estimation reliability (signal-to-noise of the score-function estimator), orthogonal to both prior accounts. It does not resolve the conflict either way: IER-selected tokens still depend on the teacher's distribution through $\rho(a) = \log(p_a/q_a)$, so the finding is compatible with — neither confirms nor refutes — teacher-content-dependence.

Taken together, five weekly sweeps (2026-09-04 through 2026-09-25) have now surfaced six independent papers bearing on this conflict from six different angles: teacher-alignment mechanism (one-shot OPD), teacher-pass@1 ceiling (Sequential-Beats-Joint), reliability-gating gains (TGOPD), cross-mode capability access (privileged-info-opsd/AMPLE-MATH), reliability *quantification* (UECR-GRPO), and estimator-noise sparsity (IER). None sides cleanly with either original position; the accumulating pattern is that "why do few tokens/why does the teacher matter" has multiple simultaneously-true, non-exclusive answers depending on what's measured — which itself argues that the conflict's resolution rule (a joint ablation isolating same-origin vs. cross-origin, reliability-gated vs. ungated, and token-selection-mechanism variables) needs to hold more axes fixed than originally scoped, not fewer.

## Resolution rule

*(Open — no ruling yet.)* The extension above sharpens what would resolve it: Position A's own noisy/teacher-free ablation, re-run (a) on a query the student never solves under one-shot OPD's setup, (b) at TGOPD's low-teacher-reliability prompts specifically, and (c) tracking whether the teacher-free variant's performance ceiling still tracks teacher pass@1 as in Sequential-Beats-Joint. If teacher-free training reproduces all three results, Position A survives intact and the three papers' causal *framing* (not their data) would be wrong. If it doesn't, Position A's generality claim (holds regardless of teacher quality/identity) would not survive.

This is a direct, not merely soft, tension: Position A's mechanism (advantage mass concentrates on student-low-logp tokens; teacher identity/noise barely matters) predicts that *which* teacher supplies the advantage sign should matter little beyond producing roughly the right sign on roughly the right tokens — it does not obviously predict a same-origin/cross-origin generalization split, since a teacher-free fixed advantage on the same token selection reproduces OPD's gains in Position A's own experiments. Conversely, Position B's mechanism requires the *specific* teacher's whole-policy identity to be what's being absorbed, which is difficult to reconcile with Position A's finding that teacher supervision noise (up to 97.8% mis-signed tokens for a 235B teacher) barely changes final performance.

Two threads worth separating before either position is dismissed:
- **Different measurement targets.** Position A's noise-insensitivity result is measured on in-distribution math accuracy (AIME24 etc.) after training on a single teacher's noisy vs. clean supervision. Position B's central evidence is *out-of-distribution transfer* (cross-language, cross-horizon, cross-domain) between teacher-swapped pairs, not accuracy on the training distribution. It is possible that near-teacher-invariant, low-logp-suppression-driven gains dominate the training-distribution numbers (explaining Position A's noise-insensitivity) while a smaller, teacher-identity-dependent whole-policy-alignment effect exists underneath and only shows up in Position B's OOD transfer probes — i.e., the two papers may be measuring different slices of the same phenomenon rather than contradicting each other outright.
- **Confound in Position B's origin manipulation.** Same-origin vs cross-origin pairs necessarily differ in more than "teacher identity" — they differ in base-checkpoint compatibility, tokenizer/architecture match, and (per Position A's finding) potentially in how noisy/well-calibrated the teacher's advantage signal is against that particular student's own token distribution. Position B does not run Position A's noisy/teacher-free ablations within its same-origin vs cross-origin design, so it cannot currently rule out that the same-origin advantage is itself a token-selection/calibration artifact rather than genuine whole-policy content transfer.

**What would resolve it:** run Position A's diagnostics (noisy-only vs clean-only vs teacher-free fixed-advantage training; high-logp-token ablation) separately for same-origin and cross-origin teacher-student pairs from Position B's setup. If teacher-free fixed-advantage training reproduces cross-origin OOD transfer as well as same-origin OOD transfer, Position B's origin-dependent generalization claim would not survive — the effect would reduce to token-selection dynamics that happen to correlate with origin. If teacher-free training reproduces same-origin transfer but *not* cross-origin transfer (i.e., the origin gap persists even with no real teacher influence beyond sign/selection), that would indicate a genuine teacher-identity-dependent component Position A's diagnosis does not capture.

## Source

Surfaced via the 2026-09-04 weekly sweep. OPSA (arXiv:2608.31046), Sections 2.2–2.3, 3.1–3.2, in `raw/research/weekly-2026-09-04/.ingest/01-opsa-does-opd-really-distill.summary.md`. Extended via the 2026-09-11 weekly sweep with three independent papers (arXiv:2609.04172, 2609.04108, 2609.02998). Extended again via the 2026-09-18 weekly sweep with arXiv:2609.20612. Extended again via the 2026-09-25 weekly sweep with arXiv:2609.28385 and arXiv:2609.24432.

## Related

- [[../research/teacher-student-rl/opsa-teacher-free-self-adaptation]] — Position A paper
- [[../research/teacher-student-rl/opd-dual-nature-generalization]] — Position B paper
- [[../research/teacher-student-rl/opdvr-verifiable-reward]] — related OPD-noise diagnosis, sides with calibrating-not-removing the teacher
- [[../research/teacher-student-rl/gc-opd-group-calibrated]] — related OPD-noise diagnosis, sides with calibrating-not-removing the teacher
- [[../research/teacher-student-rl/one-shot-opd]] — 2026-09-11 extension: teacher-alignment mechanism for one-shot OPD
- [[../research/teacher-student-rl/sequential-opd-then-rl]] — 2026-09-11 extension: teacher-pass@1-bounded ceiling
- [[../research/teacher-student-rl/tgopd-verify-before-distill]] — 2026-09-11 extension: reliability-tied gating gains
- [[../research/teacher-student-rl/privileged-info-opsd]] — 2026-09-18 extension: cross-mode capability access, mode-reversal evidence against Position A's specific mechanism
- [[../research/teacher-student-rl/uecr-grpo-entropy-calibrated-credit]] — 2026-09-25 extension: quantifies teacher-preference/verifier-conflict rate; suggestive counter-evidence to Position A via real-teacher-signal ablation
- [[../research/teacher-student-rl/ier-gradient-reliability-opd]] — 2026-09-25 extension: third mechanistic axis (gradient-estimation reliability) for OPD's sparse-token sufficiency
- [[../../weekly-briefs/2026-09-04]] — brought in by the 2026-09-04 weekly sweep
- [[../../weekly-briefs/2026-09-11]] — extended by the 2026-09-11 weekly sweep
- [[../../weekly-briefs/2026-09-18]] — extended by the 2026-09-18 weekly sweep
- [[../../weekly-briefs/2026-09-25]] — extended by the 2026-09-25 weekly sweep

## 2026-10-16 extension (weekly sweep)

Two datapoints, both scoping rather than settling the dispute:

- [[../research/teacher-student-rl/opd-skill-vs-knowledge-transfer]] (Tang & Yang, 2610.09639) — Position B (teacher-specific transfer) datapoint: a skill-bearing teacher yields 79.10% on unseen tree structures vs 0.72% for the matched frozen-student control. Caveats: synthetic digit-lookup composition; the control is a frozen student copy, not OPSA's teacher-free ablation, so Position A isn't directly tested; teacher-specific supervision matters for compositional skill, not facts; one model, one run, teachers fine-tuned on the eval set.
- [[../research/teacher-student-rl/semi-opd-offline-student-rollouts]] (2610.11291) — teacher-alignment datapoint: OPD gains/losses track initial teacher–student top-64 overlap (r=−0.73, n=17); at low overlap OPD can degrade and a frozen-rollout baseline wins, supporting the view that teacher–student compatibility governs outcomes. Correlational, math-only.

- [[../weekly-briefs/2026-10-16]] — extended by the 2026-10-16 weekly sweep

## 2026-10-23 extension (weekly sweep)

Two soft datapoints, neither settling the dispute:

- [[../research/teacher-student-rl/pi-opsd-effectiveness-prediction]] (2610.22512) — Position B leaning: mismatched-trajectory privileged information nearly halves performance, so gains depend on real teacher content, not only low-logp suppression. Agentic 4B setting, not OPSA's ablation.
- [[../research/teacher-student-rl/bsd-bridged-self-distillation]] (2610.26397) — trace content matters (+2.2 over answer-only RLSD) but there is no matched trace-less self-teacher control, so it does not isolate teacher-specific signal.

- [[../weekly-briefs/2026-10-23]] — extended by the 2026-10-23 weekly sweep

## Update 2026-10-30 (weekly-brief)

- [[../research/teacher-student-rl/wisd-weakening-induced-opsd]] (2610.38681) — Position A flavour: no teacher and no privileged info (original-vs-weakened self contrast), +4.0/+5.5 pp avg. Confounded by response shortening and tuned weakening strength.
- [[../research/teacher-student-rl/opst-data-free-self-training]] (2610.32770) — Position B: placebo PI (40.2) and no PI (40.6) recover only ~3 of 10.2 MMLU points vs full 47.7; sample-specific content matters, residual is EMA self-distillation.
- [[../research/teacher-student-rl/fin-sd-hindsight-self-distillation]] (2610.36082) — leans A on information content: placebo hint (72.52) matches the informative hint (72.19); but no hint-free truncation control and CIs overlap.
- Ledger: nine papers now bear on this conflict; still no clean ruling.
- [[../weekly-briefs/2026-10-30]] — extended by the 2026-10-30 weekly sweep

## Update 2026-11-13 (weekly-brief)

- [[../research/teacher-student-rl/topsd-teachable-prefixes]] (2611.08179) — Teacher Drift: the self-teacher's signal collapses into the student's error basin as prefixes lengthen; mild relevance, supports limiting supervision to recoverable prefixes. No ruling.
- [[../weekly-briefs/2026-11-13]] — extended by the 2026-11-13 weekly sweep

## Update 2026-11-20 (weekly-brief)

- [[../research/teacher-student-rl/agentic-opd-react-patterns]] (2611.19244) — signed-Delta token selection beats advantage and random masking, and the student's ask-call pattern is not a copy of the teacher's behaviour. Bears on what OPD transfers. No ruling.
- [[../research/teacher-student-rl/mrpd-replay-consolidation]] (2611.24059) — on identical expert logs the distillation term adds ~0.5–1 pt over PG/SFT/RAFT; small but consistent. No ruling.
- [[../weekly-briefs/2026-11-20]] — extended by the 2026-11-20 weekly sweep

## Update 2026-12-04 (weekly-brief)

- [[../research/teacher-student-rl/thinking-switches-tra]] (2611.38946) — Position A flavour on content: irrelevant privileged solutions reproduce TRA's gains and likelihood shifts (>91% same-direction), so privileged content acts as a thinking switch, not transferred knowledge. Caveats: OPSD-specific (self-teacher), shown for TRA only, not OPSA's noisy/teacher-free ablation, and a strong external teacher with privileged solutions does worse than without (51.2 vs 53.6), so it does not address cross-model pattern transfer. Another non-exclusive mechanism (length-direction control). No ruling.
- [[../weekly-briefs/2026-12-04]] — extended by the 2026-12-04 weekly sweep

## Update 2026-12-11 (weekly-brief)

- [[../research/teacher-student-rl/opd-recovery-transfer-forgetting]] (2612.13544) — Position B evidence: with the same agentic prompts, the expert teacher beat the control teacher (no STEM expertise) in 13 of 14 matched pairs (+39 pts mean), so transfer is carried by the teacher's expertise, not the prompts. Caveats: RL expert training and OPD share prompts; no teacher-free or noisy-teacher arm (OPSA's ablation) was run.
- [[../research/teacher-student-rl/teacher-mistakes-imitation-vs-selection]] (2612.11691) — Position B flavour: imitation imports a teacher's wrong procedures the student never made, so teacher content is transferred, errors included. Tracer study on weak-teacher labels, not OPD-specific. No ruling.
- [[../weekly-briefs/2026-12-11]] — extended by the 2026-12-11 weekly sweep

## Update 2026-12-18 (weekly-brief)

- [[../research/teacher-student-rl/safer-saturation-aware-self-distillation]] (2612.23791) — leans Position B indirectly: student-restating collapsed positions (94.1% of support) give +0.1 pt, teacher-overruling positions (3.2%) give +6.1 pt. Self-teacher with forced-continuation probe, not cross-model. No ruling.
- [[../research/teacher-student-rl/scout-opd-student-capability]] (2612.21617) — Top-1 vs Top-2 teacher ordering is nearly uninformative at high-entropy low-KL prefixes (16.8% vs 16.6% wins, 66.6% ties at 1.7B), mild tension with B; method still tilts the teacher prior and has no teacher-free ablation. No ruling.
- [[../weekly-briefs/2026-12-18]] — extended by the 2026-12-18 weekly sweep

## Update 2026-12-25 (weekly-brief)

- [[../research/teacher-student-rl/epistemic-contrast-opsd]] (2612.40749) — Position A flavour on content: unrelated text beats full reference solutions as privileged context. The teacher signal is still a frozen model under a context, so teacher-free supervision is not tested.
- [[../research/teacher-student-rl/sparse-opd-gradient-analysis]] (2612.40441) — adjudicates neither. The logit-gradient norm $\propto |A_t|(1-p_S)$ makes OPSA's inert high-log-prob tokens expected mechanically; $1-p_S$ alone is a usable selector but trails the product with the teacher gap $|A_t|$. Selector gains lie along the full-OPD update direction. No teacher-free or cross-origin arm.
- [[../weekly-briefs/2026-12-25]] — extended by the 2026-12-25 weekly sweep
