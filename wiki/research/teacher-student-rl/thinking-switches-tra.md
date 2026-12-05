# Privileged Teachers as Thinking Switches (TRA)

He, Li, Du, Xu (arXiv 2611.38946; Nanjing U / SEU / USTC / MetaStone). Argues that On-Policy Self-Distillation (OPSD) gains with a privileged teacher come from moving the student *away* from the teacher, which induces longer thinking, not from distilling knowledge. Shows Clip-OPSD is gradient-equivalent to forward-KL toward a student-biased target, then introduces Teacher Reversal Alignment (TRA, target $r \propto p^{n+1}/q^n$, $n=1$ gives $p^2/q$). In Qwen3 non-thinking mode, TRA gives AIME24 Avg@16 +27 to +47 pp with 3.8-5.6x longer outputs. Irrelevant privileged solutions give nearly the same gains, so the privileged content acts as a control signal, not knowledge.

## Takeaways

- **Mechanism, not knowledge:** randomly sampled irrelevant solutions give essentially the same gains (Avg@16 after 30 steps 40.0 / 60.4 / 71.5 for 1.7B / 4B / 8B). Over 91% of tokens with $|\text{shift}|>0.05$ move in the same direction under relevant and irrelevant solutions (91.4 / 92.8 / 92.5 / 95.8% for 1.7B / 4B / 8B / 14B); the shifted tokens are reasoning markers (maybe, however, wait, check; 23 of top-24 overlap).
- **Clip-OPSD lengthens, unclipped OPSD shortens:** the direction of the length change depends on the objective. This is a soft tension with [[opsd-compresses-rlvr]] (see below).
- **Evidence is TRA-specific:** the irrelevant-solution result is shown for TRA, not for OPSD in general. It does not prove OPSD carries no knowledge.
- **Same suspicion as no-think RL:** gains in non-thinking mode may be think-mode reactivation ([[../rlvr-mechanics/thinking-leakage-no-think-rl]]); no native-thinking or length-control baseline (budget forcing, length-reward RL) is run.
- **Not single-sample:** 100 steps x 32 questions x 8 rollouts, peak at 30-50 steps; no N=1 test. Since content is nearly irrelevant, a single-problem TRA is a natural untested probe (inference, not shown).

## Method

| Item | Detail |
|---|---|
| Setup | Same model is student $p_\theta(\cdot\mid x,y_{<t})$ and privileged teacher $q_\theta(\cdot\mid x,s,y_{<t})$ with verified solution $s$; teacher fixed; on-policy student rollouts, T=1.0 |
| OPSD (Eq. 2) | $\mathbb{E}\,\tfrac1T\sum_t D_{KL}(\mathrm{sg}(q^t)\,\|\,p^t)$ |
| Clip-OPSD (Eq. 3) | per-token KL contributions $c_i=q_i\log(q_i/p_i)$ clipped at $\epsilon=10^{-7}$ |
| Gradient equivalence (Eqs. 4-11) | Clip-OPSD = forward-KL toward $r_i = q_i\,\mathbb{I}(i\in U) + Q_C\,p_i$ ($C$ = clipped set, $Q_C$ clipped mass); logit gradient $Q_U p_j - q_j\mathbb{I}(j\in U)$. "Align to teacher" is really "align to a student-biased target" |
| TRA (Eqs. 12-14) | $r_n^t(v) = (p^t(v)/q^t(v))^n p^t(v)/Z_n^t \propto p^{n+1}/q^n$; forward-KL of student toward $\mathrm{sg}(r_n)$; $n$ sets reversal strength |
| Training | Qwen3-1.7B/4B/8B in NON-THINKING mode; math subset of OpenThoughts-114k (trace as privileged info); LoRA r=64, alpha=128, lr 5e-6, grad-clip 0.1; 100 steps; max gen 8192; seed 42 |
| Eval | AIME24 (30 problems), 16 samples, T=0.6, top-p 0.95, 32,768-token limit, question-only prompts; Avg@16, Pass@16, length |

## Results

| Experiment | Outcome |
|---|---|
| Forward-KL OPSD (Fig. 3), 1.7B | KL 0.064 to 0.045, length 3.9K to 2.5K, Avg@16 14.8 to ~9.4, Pass@16 43.3 to 30.0 (shortens, degrades) |
| Clip-OPSD (Fig. 4), 8B | KL rises; Avg@16 26.3 to 49.6, Pass@16 63.3 to 86.7, length 5.8K to ~13.2K |
| TRA headline (Fig. 1 / Table 4), AIME24 Avg@16 | 1.7B 14.4 to 41.0 (+26.7); 4B 23.1 to 67.1 (+44.0); 8B 27.1 to 73.8 (+46.7); length 5.58x / 3.75x / 3.80x base |
| Margin over best competitor | 22.1 / 24.3 / 15.6 pp (baselines: OPSD, RLCSD, RLSD, PreSO, DualOPSD) |
| 7-benchmark mean Avg@16 (Table 4), base / OPSD / TRA | 1.7B 35.6 / 36.7 / 53.3; 4B 47.6 / 51.7 / 74.7; 8B 49.7 / 62.2 / 76.4 |
| Cross-domain (math-only training) | SciBench +11.0 / +15.4 / +10.9 pp, LogiQA2.0 +1.8 / +6.4 / +5.5 pp over base ("partially domain-dependent"); 1.7B OPSD drops SciBench 37.5 to 20.6 |
| Breadth (Tables 4-5) | TRA beats Base and OPSD on Avg@16 in 21/21 model x benchmark cells; best or tied-best Pass@16 in 19/21 (exceptions: LogiQA2.0 Pass@16, 4B -1.0 and 8B -1.5 vs base) |

**Answer-only privilege (Sec 5.4, Table 3, Table 1):** thinking direction depends on answer-trajectory consistency. Matched answer under TRA: length 3.9K to 32.7K but Avg@16 only 14.4 to 16.3 (Pass@16 43.3 to 60.0). Mismatched answer: length collapses 3.9K to 3.3 tokens. Token shifts: `wait` -1.039 (solution) vs -0.338 / -0.257 (answer match / mismatch); EOS -0.110 (solution), +0.026 (matched), -0.230 (mismatched).

**Strong external teacher (Sec 5.6, Table 2):** Qwen3-4B-Instruct-2507 teaching Qwen3-1.7B is worse with privileged solutions: mean Avg@16 53.6 (OPD without PI) vs 51.2 (with PI), down on 6 of 7 benchmarks (AIME24 -4.0, AIME26 -6.0). Partially consistent with reliability-gating papers ([[tgopd-verify-before-distill]]).

## Tension with prior pages

| Page | Claim there | Claim here | Likely reconciliation |
|---|---|---|---|
| [[opsd-compresses-rlvr]] | OPSD is compaction: correct-only -29% length, ~0 accuracy change; pipeline SFT, RLVR, OPSD | Clip-OPSD lengthens output and raises accuracy; only unclipped forward-KL compresses | Setting difference (non-thinking base vs post-RLVR thinking model; clipped vs unclipped objective). Soft tension, no ruling; no new conflict file opened |
| [[tgopd-verify-before-distill]], [[sequential-opd-then-rl]] | Gains tied to verified teacher correctness / teacher pass@1 | Privileged content is nearly irrelevant for gains | External-teacher OPD vs self-distillation with fixed teacher context; Sec 5.6 partially consistent |
| [[privileged-info-opsd]] | Cross-mode capability access; reference adds little, model-dependent | Thinking-switch account; different causal story, same "little genuine reference value" conclusion | Complementary: both say latent thinking is being unlocked |

## Limitations and caveats

- **Number mismatches (Fig. 1 vs Table 4):** Fig. 1 text gives 1.7B base 13.8 and +27.2, Table 4 gives 14.4 and +26.7; 8B gain +47.3 (text) vs +46.7 (Table 4). The 1.7B $n=0.1$ peak is 39.6 in Sec 5.2 / Table 3 but Table 4 reports 41.0, and which $n$ produced Table 4 is unclear.
- **Collapse at $n=1$:** all responses hit the 32K cap by ~step 60, Avg@16 goes to 0.0 (authors call it truncation, 100%, not mode collapse). $n=0.1$ is gentler (peak 39.6 / 65.8 / 73.3; lengths still 29.2K / 30.5K / 19.7K by step 50) but not clearly optimal.
- **Checkpoint selection** uses "best-performing checkpoints" apparently on the eval distribution; the TRA curve peaks then collapses, so numbers are optimistic and there is no held-out early-stopping rule.
- Single seed (42), Qwen3 family only, 30-problem AIME sets, other benchmarks sub-sampled to 200 examples, LoRA only, math-only data.
- Outputs 3.75-5.58x longer: accuracy-per-token is much worse, no budget-matched comparison.
- No reward or verifier at training time; the signal is dense distribution matching from a self-teacher, so it is not RL in the strict sense, though it resembles RLVR length growth and reflection unlocking.
- Findings 1 and 7 were not visible in the extracted text.

## Leads

Adjacent 2026 critiques of OPSD: Baumann et al. 2609.21561 (repulsive/attractive teachers; strongest follow-up), Huang et al. 2609.38995 (clipping reverses correction), Li et al. 2609.39118, Ichihara et al. 2608.09228, Kaur et al. 2607.05184, Liu et al. 2605.30833. Original OPSD: Zhao et al. 2601.18734. Length control baselines not run: L1 2503.04697, s1 budget forcing.

## Source

- `raw/research/weekly-2026-12-04/02-thinking-switches-privileged-teachers.md`
- Summary: `raw/research/weekly-2026-12-04/.ingest/02-thinking-switches-privileged-teachers.summary.md`

## Related

- [[../../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep
- [[opsd-compresses-rlvr]] — soft tension on length direction under Clip-OPSD
- [[privileged-info-opsd]] — cross-mode capability access, parallel latent-thinking account
- [[opsa-teacher-free-self-adaptation]] — parallel teacher-free mechanism reinterpretation
- [[../../conflicts/opsa-vs-opd-pattern-transfer]] — additional data point
- [[../../conflicts/adrs-vs-opsd-compaction]] — third reading of what OPSD does
- [[rlcsd]] — compared baseline (TRA beats it)
- [[sgsd-skill-gated-distillation]] — OPSD variant relying on teacher trust
- [[tgopd-verify-before-distill]] — teacher-reliability gating
- [[gc-opd-group-calibrated]] — teacher-reliability gating
- [[sequential-opd-then-rl]] — teacher-pass@1 ceiling
- [[one-shot-opd]] — a TRA single-query test would probe the single-sample thesis
- [[../rlvr-mechanics/thinking-leakage-no-think-rl]] — non-thinking-mode reactivation concern
- [[../rlvr-mechanics/wait-marker-provenance]] — teacher suppresses `wait`, TRA releases it
- [[../rlvr-mechanics/what-outcome-rl-buys]] — length/finishing effects, budget-aware evaluation lens
- [[../rlvr-mechanics/rethinking-rl-sparse-selection]] — selection-not-learning framing
- [[../rlvr-mechanics/rlvr-ood-gain-answer-format]] — measurement-validity caution for cross-domain gains
