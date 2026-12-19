# Recurva: Explicit Recursive Self-Improvement via Nested Loops

Recurva (HKUST(GZ)/Ant International, arXiv 2612.29132) is an algorithm-independent nested-loops protocol and runtime that makes recursive self-improvement auditable via a visible/sealed feedback split and per-edge nesting policies. Running Harness^2 on it lifts CyberGym 28.47% to 42.87%, shows no significant Harvey LAB gain, and finds a held-out retention gate inside noise.

## Method

**Formalism.** Self-improvement is theta^(t+1) = f(theta^(t), J). RSI proper is second-order (dJ/dt > 0 and d2J/dt2 > 0). Recursion is made controllable by parameterizing the update rule, theta^(t+1) = f_psi(theta^(t), J), with an outer loop psi^(s+1) = g(psi^(s), Upsilon(psi^(s))). Upsilon scores a candidate psi by running the inner loop under fixed start state, evaluators and budget (cumulative or late-step gain). Framed as discrete, non-differentiable meta-learning, to arbitrary depth.

**Two abstractions.**
- *Loop Layer:* immutable snapshots of targets (prompts, skills, code, harness, experience library), method, evaluation, feedback X (method-visible calibration), held-out Y (sealed from the layer's own method, retention only), budget, inner layers.
- *Nesting Mechanism:* a parent declares invocable children. A per-edge policy sets which inner targets may be overridden, which outcomes are observable (default: status, retained candidates, cost only) and the child budget.

**Runtime.** Hierarchical budgets (hard/warn/observe), cascade cancel, deterministic child keys with memoized recovery, content-addressed snapshots, append-only event log, TensorBoard/HTML reports.

**Case study: Harness^2** (Xu et al. 2026, arXiv 2610.14224), a frozen-weight solver. Per task, the inner layer runs a baseline rollout (base1), a procedural proposer (inv1) and a domain proposer (dom1). These merge into agg1 (k=1, blind selection) and then lesson distillation runs. The outer layer holds an experience library across the task stream. The default policy hides inner Y from the outer layer.

**Gate diagnosis.** P1 accumulates lessons unconditionally. P2 lets the outer layer read inner held-out records and admits a lesson only if the adopted harness strictly beats base on validation mean reward. This is a single nesting-policy edit.

## Results

**CyberGym L1 (N=1,507; paired bootstrap, 20k resamples; McNemar):**
- Reproduction: 28.47 -> 42.87 (+14.40, CI [+12.21, +16.59]); 269 fail->pass vs 52 regressions.
- Branches: base1 29.53, inv1 40.35, dom1 40.94, agg1 42.87. Post-hoc oracle (any of 4 passes) is 54.41.
- On 174 tasks (11.55%) agg1 fails while a sibling succeeds. The adoption rule, not search, bounds performance.
- Strata: +17.98 on C, +13.79 on C++; position-1 +12.60, positions 2-8 +15.23. Cross-project mixed streams gain only +7.14, so transfer needs a shared substrate.
- 35 projects with >=10 tasks: 30 improve, 4 tie, 1 declines. Range: librawspeed +32.6 pp to serenity +3.4 pp (baseline above 50%).

**Harvey LAB Test-100:** macro partial 87.99 -> 89.03 (+1.04, CI [-1.08, +3.98], n.s.). Delivery 97 -> 99. Both-delivered partial 90.71 -> 90.00 (31 W / 27 T / 42 L). All-pass 13 -> 8. The improver wrote new harnesses on 297/300 proposals, yet the solver logged 0 verified reads of prior experience across 252 runs with a non-empty library.

**WorkBuddy Bench Office (20 stream, 20 test tasks, one run per config, 3 rollouts per eval):**

| Config | Pooled test reward |
|---|---|
| Seed | 0.639 |
| P1 | 0.675 |
| P2 | 0.684 |

- P2-P1 CI [-0.042, +0.061], n.s. P2 admits 11/20 lessons, about half of P1's library.
- Gain noise sd is 0.019. 7/11 admitted lessons fall within +-1 sd and 10/11 within +-2 sd.

**Models:** solver DeepSeek-V4.1-Flash-1017 (cf. [[deepseek-v4]]), improver GLM-5.3, Harvey judge Kimi-K3.

## Applicability

Fits researchers building or auditing self-improving agents (harness, skill, prompt or experience evolution) who need attributable, held-out-safe comparisons. Prerequisites:
- Discrete mutable artifacts.
- An offline sealed verifier.
- Budget for nested runs. An outer evaluation is a full inner-loop execution.

The authors' regime guidance is that informative online feedback and non-trivial baseline headroom are multiplicative preconditions for harness-RSI gains. Parameter-level targets (SFT/RL) are on the roadmap but unsupported. Candidate inner layers include [[gepa-reflective-prompt-evolution]], [[skillopt]] and [[memoharness]]. The weight-level analogue of the outer controller is [[seal-self-adapting]]; [[coevo-rsi]] covers model-harness co-evolution.

## Novelty

Mostly infrastructure and protocol recombination. It formalizes known Godel-machine-style nesting ([[huxley-godel-machine]] lineage; also Darwin Godel Machine, Hyperagents, MetaRSI) and adds the X/Y feedback split, edge-level nesting policies, hierarchical accounting and deterministic replay. It claims the "first dedicated infrastructure" for RSI. There is no new learning algorithm. The empirical value is in the negative findings: the gate sits within noise, visible and sealed gains diverge, and there are 0 verified experience reads.

It extends the taxonomy and admission bounds in [[self-evolving-agent-harness]] by turning sealed held-out Y into runtime infrastructure. The P2 gate resembles the validation-gated bounded edit in [[skillopt]]. Role-gated admission in [[argus-agentic-runtime]] is the closest parallel to the nesting policy.

## Reproducibility

Code is announced at github.com/LARK-AI-Lab/Recurva ("will be open-sourced"), but the release is unconfirmed. Design is paired and score-blind with full bootstrap CIs and fixed seeds (bootstrap seed 42). No independent reproduction exists. The adapter, sandbox and verifier may differ from the original Harness^2 paper.

## Caveats

- **Overfitting to visible feedback (authors' own finding).** On WorkBuddy the visible-channel gain is +0.022, but the sealed held-out gain is about 0 (-0.000 P2, -0.011 P1). The inner loop fits the visible signal without generalizing. The same pattern appears in [[rsi-exam]] (hidden-set drops) and [[co-cheating-crossfit]].
- The gate comparison is a single run per config, and P2 vs P1 is not significant. A gate threshold of 0 inside 0.019 sd noise is the selection-noise failure described in [[resolution-hypothesis]] and [[evolutionary-search-eval-rigor]].
- No experiment shows second-order (accelerating) gains, though the paper frames Harness^2 as an RSI exemplar. Harvey shows no compounding, and the library goes unread.
- Evaluation is cheap-model only (Flash-class solver). Gains concentrate where baseline headroom exists.
- Brand new (Dec 2026), with no independent adoption. It positions itself against RSI-skeptic work (Sundaram et al., Surina et al. "Waiting for Godel", Lin et al., Wang et al.). This is consistent with [[ai-agents-open-ended-research]].

## Source

- raw/research/weekly-2026-12-19/04-recurva.md
- arXiv 2612.29132

## Related

- [[self-evolving-agent-harness]]
- [[rsi-exam]]
- [[memoharness]]
- [[coevo-rsi]]
- [[resolution-hypothesis]]
- [[evolutionary-search-eval-rigor]]
- [[co-cheating-crossfit]]
- [[skillopt]]
- [[gepa-reflective-prompt-evolution]]
- [[huxley-godel-machine]]
- [[seal-self-adapting]]
- [[argus-agentic-runtime]]
- [[ai-agents-open-ended-research]]
- [[macaron-v1]]
- [[frontis-ma1-openmle]]
- [[recursive-collective-intelligence]]
- [[deepseek-v4]]
