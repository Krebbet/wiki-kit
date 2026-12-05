# Endogenous Forgetting in RL Post-Training (Shen, Milani, Krishnamurthy, Ash)

On-policy RL on a fixed i.i.d. prompt set erodes capabilities the policy already had ("endogenous forgetting"), because the policy shapes its own effective gradient distribution. The paper decomposes net pass@1 gain into attained gain minus unrecovered loss, shows that SFT on RL rollouts in generation order forgets more than the same data shuffled, and shows that a successful-trajectory replay term (self-imitation-style MLE with prioritised prompt sampling) cuts unrecovered loss, keeps pass@64 higher and sustains learning past the standard-RL plateau. arXiv:2611.35529 (NYU / Microsoft Research NYC). Models at most 8B; binary verifiable reward; not a few-shot paper.

## Method

- **Setup.** Dr.GRPO-style GRPO (no std-normalisation, no KL), advantage $\hat A_i = R_i - \frac1G\sum_j R_j$, clipped surrogate. Implemented in verl.
- **Endogenous non-stationarity.** Effective gradient distribution $\mu_t(q,o)\propto D_{tr}(q)\prod_i \pi_t(o_i|q)\,\mathbb 1[\mathrm{Var}(R)>0]$. Prompt side: implicit curriculum (all-correct and all-incorrect groups give zero advantage). Response side: $\pi_t(o|q)$ moves. Argued to apply to GRPO, Dr.GRPO, DAPO, GSPO, CISPO, RLOO, and critic-based PPO (App. B.1).
- **Metrics** (fixed eval set; $m(q,t)$ per-prompt pass@1, $m^\star(q,t)=\max_{\tau\le t}m(q,\tau)$):

| Quantity | Definition |
|---|---|
| Attained gain | $G^{att}(t)=E[m^\star(q,t)-m(q,0)]$ |
| Unrecovered loss | $F^{unrec}(t)=E[m^\star(q,t)-m(q,t)]$ |
| Identity | net pass@1 gain $=G^{att}-F^{unrec}$ |
| Total variation | $V(q)=\sum_t\lvert m(q,t)-m(q,t-1)\rvert$; $V>1$ implies oscillation |
| Monotonic improvement % | prompts with at least one detected improvement and no detected decline |

  Li et al. 2026's PTFS / PECS are special cases: $F^{unrec}=P_{TFS}$, $G^{att}=P_{ECS}-P_{Base}$ (App. C).
- **Mitigation: successful-trajectory replay.** $J^{RR}_t=J_t+\lambda J_{rep,t}$, $J_{rep}$ = token-normalised log-likelihood of buffered correct trajectories (forward-KL / MLE term, not an importance-weighted off-policy PG). $\lambda=0.1$ in RL, $1$ in SFT. Prompts sampled $\nu^{prompt}\propto(1-\hat p_t(q))\,c_t(q)$ ($\hat p_t$ = last observed, stale, group pass rate); cooldown $c_t(q)=1$ if never replayed else $\min\{1,(t-\tau^{rep}(q))/H\}$, $H$ = steps per epoch; uniform within prompt. Replay batch 256-2048.

## Results

**Ordered vs Shuffled SFT** (one epoch on the same positive-advantage trajectories of a GRPO run; Table 1, six settings): Ordered has higher $G^{att}$ and higher $F^{unrec}$ in every setting; lower pass@1 in 4/6 and lower pass@64 in 5/6. Same pattern with all-correct groups retained (Table 5), so not just a zero-advantage artefact. Old-rollout loss flattens and creeps up under Ordered, keeps falling under Shuffled (Fig. 3); fit to new data is similar.

| Setting | Ordered P@1 / P@64 / $F^{unrec}$ | Shuffled P@1 / P@64 / $F^{unrec}$ |
|---|---|---|
| Math, Qwen2.5-3B | 23.2 / 51.9 / 7.9 | 26.0 / 59.4 / 3.6 |
| Coding, Llama3.2-3B-Inst | 53.2 / 71.2 / 12.4 | 57.0 / 77.6 / 4.3 |

SFT + replay (Table 2): $\Delta F^{unrec}$ negative in all six (-0.8 to -6.9); $\Delta$P@1 -2.6 to +1.6; $\Delta$P@64 +0.7 to +7.2.

**RL, Standard vs Replay** (Table 3; KK, Cryptarithm, Math x3, Coding x3; pass@k at 64):

| Outcome | Result |
|---|---|
| $F^{unrec}$ | lower in 7/8; exception Cryptarithm (0.2 to 1.7; standard RL stalls early) |
| Monotonic improvement % | higher in 8/8 |
| Pass@1 | comparable or higher in 7/8 (Llama3.2-3B coding -0.9) |
| Pass@64 | higher in 8/8 |
| Cryptarithm, Qwen2.5-3B | P@1 31.8 -> 58.6 (+26.8) |
| Math, Qwen3-8B-Base | P@1 34.4 -> 41.3; $F^{unrec}$ 17.5 -> 4.5 |
| Math, Qwen2.5-3B | P@64 54.0 -> 62.7 |
| Coding, Qwen3-1.7B-Base | P@64 70.3 -> 83.7 |

Replay generally has lower $G^{att}$ but lower $F^{unrec}$; net better or equal. Standard-RL unrecovered loss is 5.7 (KK), 9.6 (Math Qwen2.5-3B), 17.5 (Math Qwen3-8B). Pass@128 collapses under standard RL (Fig. 5).

- **Learning rate (Fig. 8, Math, 6e-7 to 6e-6):** standard RL collapses at 3e-6 and 6e-6; KL does not reliably prevent it; replay stays stable and reaches the frontier earlier.
- **KK speedup (Fig. 7):** standard RL's final pass@1 reached about 1.7x faster, final pass@64 about 3.2x faster (base pass@1 only 6.5%). Speedup claimed on KK only.
- **Alternatives:** reference-policy KL protects only base behaviours (worse than replay on Math, fine on Coding where base pass@64 is near saturated); history-based reward baseline (DDPO-style) raises pass@1 but has higher $F^{unrec}$ and lower pass@64 (Fig. 9).
- **Regimes:** Math/Coding "sharpening" (pass@1 up, large-k coverage down vs base); KK/Cryptarithm "expansion". Replay limits coverage loss in the sharpening regime. Forgetting also occurs on training prompts (App. E.3); loss concentrates on low-initial-pass-rate prompts (Fig. 20).

## Limits

- Authors: replay is likely not the best fix (prompt-level unrecovered-loss prioritisation would be more targeted, but buffered pass rates go stale); at most 8B; no qualitative account of which prompts are forgotten.
- Noticed: 8 settings, seed counts unclear and no variance in main tables; replay trades peak gain for retention; buffer unbounded; Math pass@1 gains small (+0.2 to +2.4) except Qwen3-8B; Cryptarithm SFT infeasible (147 correct responses after filtering); no compositionality or transfer tests (in-domain held-out pass@k only). Summary-based: App. E.3-E.5 and F were not read in full.

## Bearing on the thesis

- Not single-sample (KK 1,000 puzzles per level, Polaris-53K, 320 MBPP prompts, 22,172 Cryptarithm puzzles). Indirectly relevant: forgetting of rare early successes removes the only gradient signal on hard prompts, consistent with the successful-group threshold in [[../rlvr-mechanics/rl-take-off-successful-groups]]. For single-sample RL design, a rare early success is exactly what endogenous forgetting removes *(synthesis)*; a retention term is a candidate component.
- **Scope qualification (not a ruling):** the wiki's "RLVR forgets far less than SFT" and KL-minimality claims ([[_overview]], [[rls-razor]]) concern cross-task / sequential forgetting. This paper measures in-domain, within-run loss of previously attained behaviours; both can hold. Candidate for a `conflicts/` entry if David wants a ruling.
- **KL as anchor:** weakens KL-to-base as sufficient protection against in-run drift (helps only where base coverage is already saturated); compare [[../rl-optimizers/mcpo]] mastered-prompt hinge-KL.

## Source

- raw/research/weekly-2026-12-04/03-endogenous-forgetting-rl.md (arXiv:2611.35529)

## Related

- [[_overview]]
- [[rls-razor]]
- [[composing-cl-anchors-long-horizon]] — replay-as-anchor line
- [[../rlvr-mechanics/rl-recovered-from-rollouts]] — ordered SFT on RL rollouts; see ordering note there
- [[../rlvr-mechanics/rl-take-off-successful-groups]]
- [[../rlvr-mechanics/curriculum-boundary-aware-rl]] — zero-advantage collapse as endogenous curriculum
- [[../rlvr-mechanics/deepseekmath-grpo]] — base objective (this paper uses the no-std, no-KL variant)
- [[../rlvr-mechanics/datpo-difficulty-adaptive-tree-rlvr]]
- [[../rlvr-mechanics/what-outcome-rl-buys]]
- [[../rlvr-mechanics/rethinking-rl-sparse-selection]] — sharpening vs expansion
- [[../rl-optimizers/mcpo]]
- [[../rl-optimizers/_overview]]
- [[../single-sample-rl-finetuning/_overview]]
- [[../single-sample-rl-finetuning/1-shot-rlvr]]
- [[../single-sample-rl-finetuning/data-efficiency-rft]] — replay for efficiency vs retention
- [[../teacher-student-rl/mrpd-replay-consolidation]]
- [[../../weekly-briefs/2026-12-04]] — brought in by the 2026-12-04 weekly sweep
