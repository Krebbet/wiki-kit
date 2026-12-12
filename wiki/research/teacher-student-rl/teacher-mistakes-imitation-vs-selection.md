---
name: teacher-mistakes-imitation-vs-selection
description: arXiv:2612.11691 tracer study. Imitation (distillation) is an open channel that imports a teacher's wrong procedures the student never made. Selection (rejection sampling, GRPO) is a closed channel that cannot import, but entrenches mistakes the student already partly gives. A 16-sample reachable-first audit exploits this.
type: research
---

# Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own

arXiv:2612.11691 follows a weak teacher's natural wrong labels as tracers through four learners reading the same label files. Imitation (distillation) is an **open channel**: it imports mistakes the student never made. Selection (rejection sampling, GRPO) is a **closed channel**: it cannot import a label the student never samples, but it entrenches mistakes the student already partly gives, by withholding the repair a true label would bring. Test accuracy holds or rises throughout, so accuracy gives no warning. A cheap audit rule built on 16 samples from the untrained student ("reachable-first") finds the harmful labels far better than a disagreement-first rule.

## Takeaways

- Proposition 1 gives one weight per learner on a common direction. Imitation has weight $1-p$ (largest at $p=0$). Selection has weight roughly $p(1-p)$ times an admission factor (exactly 0 at $p=0$, peaking at partial agreement). Here $p$ is the untrained student's probability of giving the label.
- The "gate": a GRPO group whose rollouts all miss the label gives exactly zero update, whatever the advantage normalisation. Std-standardisation cannot open it.
- Reinforcement is imitation scaled by how often the student already agrees. RS with one matching rollout has the same shape.
- Not a sample-efficiency paper. Relevance to the wiki is the extension of "RL re-weights latent behaviour" from capabilities to **errors**.
- Reachability is read off 16 tries of the untrained student. Reachable-first auditing removes 79% of the extra wrong labels kept on training problems.

## Method

Tracer design. Small teachers (Qwen2.5-0.5B, SmolLM2-1.7B on GSM8K; Qwen2.5-1.5B, Granite-3.1-8B on MATH; weak and strong coder teachers on KodCode) answer each training problem 8 times. The majority answer is the label (wrong on 28.4% / 34.4% of 7,473 GSM8K problems). The wrong labels are split at random into halves A/B, giving crossover label files that each carry 1,062 wrong labels. A student trained on the file carrying a label is "exposed"; one trained on the file with the true label is "unexposed". **Transfer** = exposed minus unexposed rate of the teacher's wrong answer on held-out "sibling" problems (new numbers, program-verified).

| Item | Setting |
|---|---|
| Learners | Rejection sampling (RS, 1 or 3 rounds, 8 samples/problem); GRPO (low-LR + KL 0.04, and high-LR no-KL); distillation (SFT on the teacher's own CoT reaching the label); control SFT on a stronger model's solution written toward the same label |
| GRPO | Reward 1 iff final answer equals the file label (so a stand-in for an imperfect verifier). 64 problems x 8 rollouts/step, T=1, truncated importance weights (cap 2), token-level loss normalisation, standardised advantages (centred-only variant also run) |
| Students | Qwen2.5-1.5B/3B/7B/14B, Phi-4-mini; LoRA (full FT on some pairs) |
| Per-label statistic | $p$ = untrained student's probability of the label, estimated from 16 tries. "Reachable" = at least 1 of 16 tries gives it; "alien" = none |
| Audit | 10% relabel budget: reachable-first (labels given in 1 to <8 of 16 tries) vs disagreement-first vs random |

### Proposition 1 (one weight for every learner)

The expected update on label log-odds is $w(p)$ times a common direction; $w$ is the only thing that differs between learners.

| Learner | Weight $w(p)$ | Channel |
|---|---|---|
| Supervised / imitation | $1-p$ | Open: largest at $p=0$ |
| Selection (RS) | $\approx p(1-p)\times$ admission factor (max about 0.24 near $p\approx 3.8/16$) | Closed: exactly 0 at $p=0$ |
| RL, centred advantages | $\propto p(1-p)$ | Closed |

Parts: (a) a GRPO group where every rollout misses the label gives zero update (the gate); (b) RL weight under centred advantages is the supervised pull scaled by $p$, and std-standardisation cannot open the gate; (c) RS keeping one matching rollout has the same shape; (d) supervised targets carry a second term for how the answer is reached (procedure). The proof (Appendix A) rests on the identity that the scores of replies giving the label average to $(1-p)\,\nabla\log\text{odds}$. Checked in exact rational arithmetic on 92 random autoregressive policies. RS admission share predicted from the 16 untrained tries misses by 0.7 pts over 24 runs, nothing fitted.

**Flag: the weights above were reconstructed from the ingest summary and must be checked against the paper.** The summary states the shape ($1-p$; $\approx p(1-p)\times$ admission; the 0.24 peak at $p\approx3.8/16$) but not a verbatim equation. Do not cite exact constants or forms from this page without confirming against the paper's Proposition 1 and Appendix A.

## Results

GSM8K transfer to new problems (pts, exposed minus unexposed):

| Learner | Reachable labels | Alien labels |
|---|---|---|
| RS 1 round | +7.6 [4.9, 10.4] (8/8 pairs positive) | -0.5 |
| RS 3 rounds | +11.2 | +0.9 |
| GRPO high-LR 150 steps | +6.2 | +0.6 |
| GRPO high-LR 450 steps | +17.3 (900 steps, one run: +19.4) | +1.8 |
| Distillation | +4.0 | +3.7 (imports alien mistakes) |
| SFT on stronger model, same labels | +0.8 | +0.4 |

- Distillation imports alien labels on training rows: 3.8% of new problems before, 32.2% after, for the exposed file.
- Selection entrenches by blocking correction: where the label is true, the mistake rate falls by 7.8 pts after 1 RS round, while a wrong label withholds that repair. After 3 RS rounds the mistake is +11.9 [7.1, 16.4] above the removed-row condition (+18.7 after 450 RL steps).
- Test accuracy holds or rises (GRPO +1.5 to +2.6; GSM8K at 900 steps +3.0/+3.4), so accuracy gives no warning.
- Distillation from weaker teachers costs test accuracy: -12.9 to -18.2 pts GSM8K, -11.5 MATH (Table 7).
- The gate opens at the first sample: alien labels sampled during training transfer +10.8 (RS 3 rounds) / +10.6 (RL 450 steps); never-sampled ones +0.0 / +0.6.
- MATH and KodCode show the same split. In code, 8.8% of alien labels are produced by rollouts and those carry +27.4 pts to new functions; never-sampled alien labels carry nothing; distillation adds +3.7 on alien, RS +0.6.

### Audit rule

| Audit (10% budget) | Extra wrong labels removed (training problems) | Gain on new problems after 450 RL steps |
|---|---|---|
| Reachable-first | 79% | +5.0 [1.8, 8.4] over disagreement-first; +5.9 over random |
| Disagreement-first | 21% / 24% (RS 1 round / RL 450 steps) | - |

At a 5% budget, reachable-first restores 33% vs 3%.

## Concept-learning evidence

Indirect. The paper separates procedure from label. Distillation imports the procedure (the teacher's faulty reasoning step), so the mistake generalises to new numbers. The label alone only memorises ("an answer, not a procedure": +4.2 on the row, +0.8 on siblings). Selection acts only on procedures the student already samples, a closed set. This supports the wiki's "RL re-weights latent behaviour" thesis, extended from capabilities to errors. Scope limit: mistakes must be procedures that can recur. On closed-book factual questions wrong labels do not transfer (cites Yue & Vance 2026a, see [[../rlvr-mechanics/blind-spots-travel-judge-rewards]]).

## Limitations

Authors: the proposition covers all-or-nothing rewards on a final-answer match and is an expected-update (one-step) statement, so it says where learners act, not the effect size; it applies to procedure-type mistakes, not closed-book facts; the gate narrows as students outgrow the teacher (Qwen2.5-1.5B reaches 43% of the 0.5B teacher's wrong labels in 16 tries, 7B 10%); RL at 150 steps is noisy (four seeds: +10.5, +4.7, +4.0, +5.2); KL 0.04 vs none is not separated; alien labels leak in once rollouts sample them; MATH alien cells are small (502/545 siblings). The low-LR+KL setting looks inert in 150 steps, but the weight is positive at any setting, so only the speed differs.

Unstated or noticed: LoRA with students up to 14B only, GSM8K-dominant; teachers are weak models (synthetic "natural mistakes", teacher-majority labels), so stronger-teacher evidence is thin (212 alien items, wide CIs; one strong coder teacher with few error siblings); the 16-try reachability estimate is a coarse proxy of $p$; "entrenchment" is measured as failure of repair relative to a twin, with an absolute rise only after 3 rounds / 450 steps; no RL variants beyond GRPO, RS and the centred-only variant; MATH siblings were written by a larger model from a different family; authors disclose heavy AI assistance in writing.

## Conflicts / tensions (soft, not filed)

- **Soft tension with [[../rlvr-mechanics/wrong-votes-right-gradients]]**, which says majority-vote self-labels give an expected GRPO update parallel to gold because errors are incoherent across prompts, so error rate is benign (only coherent shared-rule errors hurt). Here teacher-majority labels whose errors the student already partly produces are the harmful case, entrenched under RS/GRPO with +6 to +17 pts transfer to siblings. Compatible if "coherence" is read as this paper's "reachable and procedure-bearing"; flagged as a scope refinement, not a clean contradiction.
- **Bears on [[../../conflicts/opsa-vs-opd-pattern-transfer]] and [[opd-dual-nature-generalization]]**, which say OPD transfers reasoning patterns with answer correctness mattering little. Not a direct conflict (OPD is on-policy token-level; this paper's distillation is off-policy SFT on teacher CoT, with no quote-level contradiction). It adds evidence that pattern transfer is real and includes bad patterns, which favours Position B (teacher-origin transfer) over the teacher-free account in [[opsa-teacher-free-self-adaptation]].

## Source

- arXiv: [2612.11691](https://arxiv.org/abs/2612.11691); code: github.com/liyu2195/imitation-and-selection
- Raw capture: `raw/research/weekly-2026-12-11/04-teacher-mistakes-imitation-vs-selection.md` (2026-12-11 weekly sweep)
- Ingest note: written from the ingest summary only; Proposition 1 weights reconstructed, verify against the paper.

## Related

- [[../self-play/invisible-leash]] — Prop 1(a) is a per-label, per-update version of the support-containment bound, extending "RLVR stays in base support" from capabilities to errors
- [[../self-play/yue-rlvr-boundary]] — same closed-channel logic at the capability level
- [[../rlvr-mechanics/rlvr-pattern-selection-theory]] — RL shifts which latent patterns are used; here it also entrenches latent wrong ones
- [[../rlvr-mechanics/spurious-rewards-rlvr]] — wrong-label reward acts only on reachable patterns, consistent with the high-prior account
- [[../rlvr-mechanics/random-reward-reachability-probe]] — closely parallel "reachability" framing
- [[../rlvr-mechanics/wrong-votes-right-gradients]] — soft tension, see above
- [[../rlvr-mechanics/blind-spots-travel-judge-rewards]] — Yue & Vance 2026a, same "blind spots travel" theme extended to teacher labels
- [[../rlvr-mechanics/rl-take-off-successful-groups]] — the successful-group count as take-off gate is the same gate as Prop 1(a)
- [[../rlvr-mechanics/deepseekmath-grpo]] — GRPO as implemented; standardising cannot open the zero-variance gate
- [[../rl-optimizers/dr-grpo]] — the centred-only variant corresponds to the Dr. GRPO-style estimator
- [[../self-improvement/star]] — STaR is rejection sampling here: a closed channel that entrenches shared mistakes
- [[opd-dual-nature-generalization]] — pattern transfer, including bad patterns; see conflict note
- [[opsa-teacher-free-self-adaptation]] — selection-only learners import nothing from the teacher
- [[ho-reasoning-teachers]] — Fine-tune-CoT is the distillation learner studied; this paper shows its hidden cost
- [[tgopd-verify-before-distill]] — reliability-gated distillation as a complementary mitigation of the open-channel risk
- [[../single-sample-rl-finetuning/1-shot-rlvr]] — a one-sample label only acts if the model already samples it; a wrong single label would be entrenched, not imported
- [[../rlvr-mechanics/_overview]] — closed-channel account of RL-as-selection for errors
- [[../synthesis/proposed-method]] — reachable-first audit and the 16-sample reachability probe as cheap pre-flight checks for a teacher-labelled single-sample run
