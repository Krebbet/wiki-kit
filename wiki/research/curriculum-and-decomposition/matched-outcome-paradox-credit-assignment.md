---
name: matched-outcome-paradox-credit-assignment
description: Theory paper (AAAI 2027, arXiv:2612.28033) showing that success rate, reward variance and mixed-group fraction do not determine how fast policy gradient learns a compositional RLVR task. In a selector model, order-h tasks have identical outcome statistics but take Theta(d^h) time; the optimal curriculum rate is d^k for reward-leap order k, attained by a peeling schedule. Idealised independent-primitive model, uniform init, simulations only.
type: research
---

# The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL

*The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL*, arXiv:2612.28033 (Chen, Yu et al., Tsinghua / Huawei; AAAI 2027). A theory paper: for compositional tasks with a terminal binary verifier, the cost of learning a task is set by how many of its primitives are still unknown when it is trained, not by its success rate, reward variance, or fraction of mixed groups. It then derives the minimax-optimal task schedule. Relevant here as a formal argument for primitive-ordered (decomposition-first) curricula and against pass-rate-band task selection. It is not a single-sample paper and has no LLM benchmark results.

## Model

- **Selector model.** $r$ primitives, each a softmax over $d$ candidates with a latent correct choice; $\pi_i$ is primitive $i$'s competence. A task is a support $S\subseteq[r]$, order $h=|S|$.
- **Equality tasks (Assumption 1).** $\Pr(R_S=1\mid I_S)=\tfrac1q + c_q\prod_{i\in S}Z_i$, $c_q=1-1/q$: certain success if all choices are right, chance $1/q$ otherwise. Realised exactly by a finite-field exact-match verifier (Example 1). Primitive correctness events are assumed mutually independent.
- **Population flow (Assumption 2).** Gradient ascent flow from uniform init with training weights $w_S(t)\ge0$, $\sum_S w_S\le1$ (unit budget, so schedules are compared at fixed compute).

## Results

| Result | Statement |
|---|---|
| Thm 2 (direct training) | $\dot\pi = c_q\tfrac{d-1}{d}\pi^{h+1}(1-\pi)^2$, hitting time $\Theta(d^h)$. Signal for one primitive is scaled by $d^{-(h-1)}$, the chance the other selections are right. |
| Cor 3 (matched-outcome paradox) | At uniform init, $\mathbb E[R]\to 1/q$, $\mathrm{Var}(R)\to (q-1)/q^2$, mixed-group probability $\to 1-q^{-K}-(1-q^{-1})^K$, all independent of $h$. For $q=3,K=8$: $1/3$, $2/9$, $0.9608$. A $d^2$ task and a $d^4$ task look identical. |
| Def 4 / Prop 5 | Reward-leap order $L(\mathcal H)=\min_{\sigma}\max_j \ell_j$ (largest number of new primitives in any stage under the best covering order). Peeling-core duality: $L=\max_U\min_{S\cap U\ne\emptyset}|S\cap U|$. |
| Thm 7 | Optimal time over all adaptive unit-mass controls is $\Theta(d^{L(\mathcal H)})$, attained (up to constants) by a predetermined peeling schedule. Lower bound holds even if selectors outside a core are given for free. |
| Cor 8 (pairwise tasks) | Task graph $G$ without isolated vertices, $c(G)$ components: $T^\star=\Theta\big(c(G)d^2+(r-2c(G))d\big)$. Each component pays $d^2$ for its first pair, each further primitive attaches at cost $d$. |
| Thm 11 (general verifiers) | Under a no-cancellation condition (Assumption 4), stage time is governed by effective order: lowest degree of a nonzero term containing a new primitive after substituting learned ones. No matching minimax lower bound. |

Worked example (Example 2): tasks $\{1,2\},\{2,3\},\{1,2,3\}$. Direct training of $\{1,2,3\}$ costs $d^3$; training $\{1,2\}$ then $\{2,3\}$ costs $d^2+d=\Theta(d^2)$, so $L=2$.

## Simulations

Finite-batch REINFORCE (constant baseline $1/q$, $q=3$, 4096-episode batches, 40 runs per cell, Kaplan-Meier medians), no fitted parameters.

| Check | Outcome |
|---|---|
| Outcome statistics, orders 2-4, $d=8$-$16$ | vary about 0.01 across cells, gradient SNR at init falls by three orders of magnitude (factor $d^2$ per order step) |
| Direct training time | grows as $d^h$, within 9% of the Thm 2 prediction |
| Schedules, Example 2 at $d=32$ | direct is 19x slower than peeling; no control beats the lower bound; peeling and uniform mixing within 6% of flow |
| Pairwise graphs, 6 primitives | time grows with components $c$, within 6% of flow |
| Equality vs additive vs partial-credit verifier (order 2) | $d^2$ vs $d$ vs $d$, matching effective order |
| Group-mean baseline, groups of 8 | about 96% mixed groups at init for every order, yet time still $d^h$, within 12% of $\tfrac78T_h(0.5)$ |
| One-layer Transformer from scratch, $d=32$ (20 seeds) | order-2 and order-3 start at 33.40% and 33.34% success; order 3 needs 116x more episodes; peeling advantage grows from 1.4x ($d=8$) to 85x ($d=32$) |

## Relevance to this wiki

- **Pass-rate selection is blind to learning cost.** A second formal critique of the $p\approx1/2$ family, complementary to [[../self-play/grsp-generalization-rewarded-self-play]] (blind to transfer direction) and consonant with [[../self-play/understanding-self-play]]. Here the claim is about speed, not direction. Same caveat applies: neither is tested on the real systems it criticises ([[../self-play/skill-self-play]], [[../self-play/lure-pursuit-evasion]]).
- **Mixed-group filters.** The fraction of mixed groups is a poor proxy for gradient SNR, which bears on dynamic-sampling and non-degenerate-group rules ([[../rl-optimizers/dapo]], [[../rl-optimizers/mcpo]]) and on the group-relative baseline analysed in [[../rl-optimizers/grpo-std-identity]].
- **Primitive-ordered curricula.** Supports the decomposition-first design in [[../synthesis/concept-curriculum-method]]: the schedule is computed from which primitives tasks share (cf. [[concept-prereq-relations]]), and a task whose primitives are already learned costs $d$ rather than $d^h$. This also gives a reading of why a single well-chosen example might unlock a lot (one new primitive per stage), but the paper does not say this and does not study single-example training.
- **The hard part is untouched.** The schedule needs the primitive supports; the paper assumes them known. Discovering them is the open problem in [[auto-kc-generation]]-style work.

## Caveats

- Single-source theory with small simulations; no code or LLM/RLVR benchmark is reported in the capture.
- Independence of primitive correctness and one-softmax-per-primitive factorisation exclude shared representations and cross-primitive generalisation; the Transformer test shares layers but is one layer deep.
- Cost $d^h$ is for uniform initialisation. Pretrained LLMs start far from uniform on most primitives, so the exponents may not carry over; this is untested.
- Constants carry $a^{-h_{\max}}$ and task-count factors. General-verifier results need a no-cancellation condition and lack a matching lower bound.

## Source

- `raw/research/weekly-2026-12-18/01-matched-outcome-paradox-credit-assignment.md`
- arXiv: https://arxiv.org/abs/2612.28033

## Related

- [[_overview]] — curriculum and decomposition theme overview.
- [[e2h-curriculum-rl]] — easy-to-hard scheduling in RL; this paper supplies a theory of when ordering helps.
- [[mfc-monotone-frontier-curriculum]] — frontier-based curriculum, driven by the success-rate signal the paper says cannot rank learning cost.
- [[scrl-curriculum-credit-assignment]] — curriculum plus credit assignment.
- [[concept-prereq-relations]] — prerequisite structure as the support-set structure.
- [[../rlvr-mechanics/curriculum-boundary-aware-rl]] — difficulty/boundary-based selection.
- [[../rlvr-mechanics/binary-rewards-rl-challenges]] — terminal binary reward credit problem.
- [[../rlvr-mechanics/rlvr-pattern-selection-theory]] — another RLVR theory of what outcome learning selects.
- [[../self-play/grsp-generalization-rewarded-self-play]] — parallel critique of pass-rate rewards.
- [[../self-play/understanding-self-play]] — $p\approx1/2$ shaping failure.
- [[../synthesis/proposer-reward-shapes]] — theoretical argument against p-band proposer rewards.
- [[../synthesis/concept-curriculum-method]] — primitive-ordered curriculum design.
- [[../rl-optimizers/dapo]], [[../rl-optimizers/mcpo]], [[../rl-optimizers/grpo-std-identity]] — mixed-group filters and group-relative baselines.
- [[../single-sample-rl-finetuning/data-efficiency-rft]] — difficulty-targeted data selection.
- [[../concept-learning/_overview]] — primitives as concept analogues.
- [[../../conflicts/mcpo-vs-dapo-mastered-prompts]]
- [[../../weekly-briefs/2026-12-18]] — brought in by the 2026-12-18 weekly sweep
