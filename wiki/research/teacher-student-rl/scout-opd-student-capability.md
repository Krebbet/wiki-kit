---
name: scout-opd-student-capability
description: SCOUT-OPD (arXiv 2612.21617, ByteDance et al.) corrects the teacher target in on-policy distillation at a few high-student-entropy, low-student-teacher-KL (Q2) prefixes, using student continuation outcomes tilted under a Hoeffding risk budget. +1.7 to +2.1 pp Macro-6 Avg@8 and +3.0 to +4.7 pp Pass@8 over vanilla OPD on Qwen3 students, 2.0 to 7.6x cheaper than outcome-corrected OPD baselines. Margins over EOPD are small; single-teacher, verifiable-math only.
type: research
---

# SCOUT-OPD: Beyond Teacher Preference, Adapting OPD to Student Capability

Dai, Chen et al. (ByteDance, SYSU, Tsinghua), arXiv:2612.21617, December 2026; code at github.com/ddll8/SCOUT-OPD. Vanilla on-policy distillation (OPD) minimizes the reverse KL $D_{KL}(p_\theta\|T)$ on student-visited prefixes and so treats teacher-preferred tokens as reliable targets. The paper shows they are not uniformly so, and corrects the target only where it is least trustworthy, using the student's own continuation success rates. Not a single-sample paper; it matters here as a sparse-supervision-budget result (a handful of corrected tokens per batch) and as another data point in the OPD-mechanism dispute.

## Diagnosis

Qwen3-8B teacher, Qwen3-1.7B-Base student, MATH500.

- **Rescue analysis.** Branching from the student's greedy trajectory at 10%-90% progress and forcing the teacher Top-1 token, replacing it with a Top-2 to Top-4 token rescues up to 23.6% (63/267) of the failed Top-1 branches.
- **Quadrants** (following TIP): normalized student entropy $H_S(h)$ and $G(h)=D_{KL}(S\|T)$ split prefixes into Q1 to Q4. High $G$ (Q1, Q3): vanilla OPD already gets a strong signal. Q4 (confident, aligned): needs nothing. **Q2 (high $H_S$, low $G$):** student and teacher are close but both dispersed, so reverse KL is nearly flat and does not resolve the choice.
- **Preference vs outcome** (16 continuations per candidate, post-OPD student, one prefix per problem per quadrant):

| Quadrant | Top-1 beats Top-2 | Top-2 beats Top-1 |
|---|---|---|
| Q4 | 40.2% | 14.2% |
| Q2 | 16.8% | 16.6% (66.6% ties) |

The teacher ordering is informative in Q4 and approximately uninformative in Q2. Note that most Q2 comparisons are ties at 16 samples, so "preference vanishes" is partly "mostly indistinguishable".

## Method

Vanilla OPD loss over all tokens plus a sparse correction, $L=L_{OPD}+\lambda L_{corr}$ ($\lambda=1$), with detached targets:

1. **Select.** $A_{Q2}(h)=\mathrm{pct}_B(H_S(h))-\mathrm{pct}_B(G(h))$; take the top $M=4$ prefixes globally per 128-problem batch (no per-response quota).
2. **Scout.** For the teacher's top $K=4$ candidates $a_i$ (prior $\pi_{T,i}$, candidate mass $\mu_h$), sample $n=4$ frozen-student continuations each; the final-answer verifier gives $\hat Q_i=s_i/n_i$.
3. **Tilt.** $\pi_{P,i}\propto\pi_{T,i}\exp(\beta\hat Q_i)$, $\beta=2$; $d=\pi_P-\pi_T$.
4. **Risk-constrain.** Hoeffding intervals $[L_i,U_i]$ at $\delta=0.1$; worst-case utility change $g_h(d)=\sum_{d_i\ge0}d_iL_i+\sum_{d_i<0}d_iU_i$; retention $\alpha_h=\min(1,-\epsilon/g_h(d))$ when $g_h<-\epsilon$ ($\epsilon=0.05$); $\pi_R=\pi_T+\alpha_h d$. Guarantee: with probability $\ge1-\delta$ expected continuation success drops by at most $\mu_h\epsilon$.
5. **Exact sparse update.** The full-vocabulary target keeps $\mu_h$ and non-candidate tokens, so the difference to the original reverse KL is an exact $K$-term sum: $\Delta\ell=\sum_i p_\theta(a_i|h)\log(\pi_{T,i}/\pi_{R,i})$. When all $\hat Q_i$ tie, $d=0$ and it is vanilla OPD.

Scouting continuations are never trained on (target evidence only), so there is one backward pass per sequence.

## Results

Qwen3-8B teacher; 0.6B and 1.7B students on MATH (3 epochs), 4B on DAPO-Math-14k (2 epochs); six benchmarks (MATH500, AMC23, OlympiadBench, HMMT60, AIME24, AIME25), 8 samples per problem.

| Student | OPD Avg@8 / Pass@8 | EOPD | SCOUT-OPD | Gain over OPD |
|---|---|---|---|---|
| 0.6B | 16.55 / 31.32 | 17.60 / 32.59 | 18.24 / 34.27 | +1.69 / +2.95 |
| 1.7B | 25.67 / 41.34 | 26.61 / 43.67 | 27.41 / 45.54 | +1.74 / +4.20 |
| 4B | 35.82 / 50.49 | 37.71 / 54.77 | 37.95 / 55.15 | +2.13 / +4.66 |

(Macro-6.) Over the strongest non-outcome baseline (EOPD) the margin is +0.80 / +1.87 at 1.7B and only +0.24 / +0.38 at 4B. Three 1.7B seeds: $27.17\pm0.22$ Avg@8, $45.72\pm0.72$ Pass@8. Visual reasoning (InternVL3.5-2B student, 8B teacher, Geometry3K, one run): MathVista +1.40, MathVerse Vision-only +0.13, DynaMath worst-case +0.60 over OPD.

### Ablations (1.7B)

| Factor | Setting | Avg@8 / Pass@8 |
|---|---|---|
| Selector | Q2, global (B4) | 27.41 / 45.54 |
| | Random | -1.04 / -2.44 vs Q2 |
| | Q2 per response (R4) | -0.83 / -1.10 vs Q2 |
| Correction | Point (alpha=1) | 26.26 / 43.26 |
| | Fixed scale | 26.19 / 43.60 |
| | TV-only cap | 26.89 / 44.86 |
| | Risk-constrained | 27.41 / 45.54 |
| Budget M | 1 / 2 / 4 / 8 / 16 | 26.83 / 26.95 / 27.41 / 26.33 / 26.55 |
| Continuations n | 2 / 4 / 8 / 16 / 32 | 26.79 / 27.41 / 27.07 / 27.45 / 26.24 |

Even $M=1$ per batch gives +1.16 Avg@8 and +3.48 Pass@8 over OPD; more correction does not monotonically help.

### Efficiency (1.7B)

8.22e8 GFLOPs vs 7.91e8 for vanilla OPD (+3.9%); 2.0x, 2.7x, 7.6x cheaper than SPOT, OPDVR, GC-OPD; also below GRPO. At most 64 extra suffix generations per update; about 0.004% of tokens corrected. Costs of the baselines are re-measured locally by the authors.

## Relation to the wiki

- **Outcome-corrected OPD family.** Sits beside [[gc-opd-group-calibrated]] and [[opdvr-verifiable-reward]] (both trajectory-level verifier modulation) and verify-before-distill gating ([[tgopd-verify-before-distill]]). SCOUT-OPD is the token-level, continuation-estimated, sparse end of that spectrum, and the most compute-frugal.
- **Continuation-based value estimates.** Same mechanism as [[../process-reward-models/math-shepherd]] and [[../process-reward-models/pav-rewarding-progress]], repurposed to reshape the distillation target rather than to train a PRM or credit assignment.
- **OPD-mechanism dispute.** Fits neither side cleanly. It supports the view that dense reverse-KL signal is concentrated at high-divergence tokens (consonant with [[opsa-teacher-free-self-adaptation]]'s emphasis on where gains come from), yet still depends on the teacher prior and recovers it when outcomes tie, in line with [[opd-dual-nature-generalization]]'s picture of the teacher as the transferred object. See [[../../conflicts/opsa-vs-opd-pattern-transfer]].
- **Token selection under scarce supervision.** Same flavor as [[../rlvr-mechanics/high-entropy-minority-tokens]] (forks carry the signal), [[topsd-teachable-prefixes]], and [[one-shot-opd]]: a very small, well-chosen subset of positions carries most of the usable signal. Relevant to the wiki thesis only as a selection principle; nothing is tested about concepts.

## Caveats

- Single-paper claims; seeds only for the 1.7B SCOUT-OPD run, no seeds for baselines, ablations at 1.7B only.
- Margins over EOPD are small (0.24 to 0.80 pp Avg@8), on 30-problem AIME sets and HMMT60 where scores are 1 to 7%. Some Pass@8 gaps are within the reported seed std.
- Baseline numbers are mixed: KD, GRPO, OPD, EOPD on five benchmarks are copied from the EOPD paper; HMMT60 and SPOT / GC-OPD / OPDVR are run by the authors. OPDVR at 0.6B (9.86 Macro Avg@8) is below KD, which hints at a tuning or fidelity issue.
- Needs a rule-based final-answer verifier; one teacher (Qwen3-8B, same family as the students); no cross-origin teacher or capability-gap sweep, so the "student capability" framing is operationalized only as frozen-student continuation success.
- The Q2 diagnosis comes from MATH500 at 1.7B with many ties.
- No concept-transfer, compositionality, or OOD test beyond a small 2B visual run.

## Source

- `raw/research/weekly-2026-12-18/04-scout-opd-student-capability.md`

## Related

- [[_overview]] — teacher-student RL theme overview.
- [[gc-opd-group-calibrated]] — baseline (7.6x compute); trajectory-level verifier residual.
- [[opdvr-verifiable-reward]] — baseline (2.7x compute).
- [[tgopd-verify-before-distill]] — verification-based gating of OPD supervision.
- [[ier-gradient-reliability-opd]] — another take on unreliable per-token OPD signal.
- [[topsd-teachable-prefixes]] — prefix selection for supervision.
- [[ida-opd-entropy-influence]] — entropy-based token influence in OPD.
- [[rstg-selective-negative-group-distillation]] — selective OPD supervision.
- [[teacher-mistakes-imitation-vs-selection]] — teacher-error handling in distillation.
- [[opsa-teacher-free-self-adaptation]] and [[opd-dual-nature-generalization]] — the OPD-mechanism dispute.
- [[opd-mismatch-tolerance]] — teacher-student mismatch.
- [[reverse-kl-distillation-guarantees]] — reverse-KL framework.
- [[one-shot-opd]] — scarce-supervision OPD.
- [[../rlvr-mechanics/high-entropy-minority-tokens]] — high-entropy tokens as reasoning forks.
- [[../process-reward-models/math-shepherd]] and [[../process-reward-models/pav-rewarding-progress]] — continuation-rollout value estimates.
- [[../../conflicts/opsa-vs-opd-pattern-transfer]]
- [[../../weekly-briefs/2026-12-18]] — brought in by the 2026-12-18 weekly sweep
