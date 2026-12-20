# Recurva: Nested-Loop Infrastructure for Auditable Recursive Self-Improvement

arXiv:2612.29132 (Xu et al., submitted 2026-12-17) introduces Recurva, an infrastructure for designing, running, debugging and auditing recursive self-improvement (RSI) algorithms. Its core is an algorithm-independent nested-loops protocol in which an outer layer optimizes the improvement mechanism beneath it and scores each candidate by executing the inner loop, with method-visible feedback (X) strictly separated from sealed held-out evaluation (Y). A two-layer harness-improvement case study (Harness^2) lifts CyberGym reproduction from 28.47% to 42.87% but shows no significant gain on Harvey LAB. The contribution is methodological (making RSI claims attributable and diagnosable), not a new state-of-the-art method.

**Capture caveat**: the raw source is the arXiv abstract page only (via marker PDF fallback). Everything below is abstract-level and author-claimed. No method details, tables, seeds or confidence intervals were captured, and the code is announced ("will be open-sourced") but unreleased. Collect-but-confirm until a full-text ingest.

## Problem framing

The authors name three obstacles to treating RSI as an experimental science:

- Task gains cannot distinguish a better system from a better improver.
- Gains are hard to attribute when system states, tasks and budgets vary between runs.
- Feedback consumed during optimization can mask poor generalization.

## Nested-loop mechanism

Each layer is a self-contained self-improvement loop. An outer layer treats the inner loop (the improvement mechanism) as the object being optimized: it proposes a modified inner loop, runs it, and evaluates the candidate by the result of that execution. Recurva realizes this through modular loop layers plus supporting machinery: cross-layer nesting policies, hierarchical resource accounting (so budgets are attributable per layer), immutable snapshots of system state, and persistent event logs.

The case study, Harness^2, is a two-layer instance: the inner layer improves an agent harness; the outer layer improves the harness-improvement procedure. It is in the same family as [[patterns/autodesign-meta-harness]] and [[patterns/self-hpo-harness-policy-optimization]], but one level up.

## X/Y separation and auditability

The design choice most relevant to this wiki is the explicit split between X (feedback visible to the method during optimization) and Y (sealed held-out evaluation the method cannot consume). Together with immutable snapshots, hierarchical cost accounting and event logs, this lets an auditor replay a run, attribute a gain to a specific layer and budget, and check whether improvement survives on Y. It is the same leakage concern that drives [[conflicts/swe-bench-contamination]], applied inside the optimization loop rather than at benchmark construction.

## Claimed results (author-claimed, abstract-level)

- CyberGym reproduction rate: 28.47% to 42.87% with Harness^2.
- Harvey LAB: no significant gain, attributed to absent objective online feedback and scarce baseline headroom.
- A/B test of a held-out retention rule: the filtering threshold falls within measurement noise.
- Inner-loop updates overfit visible feedback and do not generalize to held-out tasks.

Open question: the abstract does not say whether the 42.87% figure is measured on sealed Y. Given the authors' own overfitting finding, part of the CyberGym gain may be visible-feedback fit.

## Implications

- Harness self-evolution gains appear to depend on a verifiable feedback signal; where none exists (Harvey LAB) the loop yields little. This supports the feedback-dependence reading in [[conflicts/harness-minimalism-vs-scaffolding]] and echoes the limits in [[evaluation/harness-adaptation-gap-arc-agi-3]].
- Self-evolution claims in [[patterns/harness-self-evolution-survey]] and [[patterns/moss-production-self-evolution]] should be weighed by whether they report held-out Y results and per-layer cost attribution, as this protocol demands.
- The overfitting-to-visible-feedback result is a caution for any production loop that improves on its own traces.
- CyberGym is a cyber-eval benchmark; see [[security/cyber-eval-sandbox-escapes]] for sandboxing concerns in such evaluations.
- Reproducibility is currently nil: no released code.

## Source

- Raw: `raw/research/weekly-2026-12-20/05-recurva.md`
- arXiv: https://arxiv.org/abs/2612.29132

## Related

- [[patterns/harness-self-evolution-survey]]
- [[patterns/autodesign-meta-harness]]
- [[patterns/self-hpo-harness-policy-optimization]]
- [[patterns/moss-production-self-evolution]]
- [[evaluation/harness-adaptation-gap-arc-agi-3]]
- [[security/cyber-eval-sandbox-escapes]]
- [[conflicts/harness-minimalism-vs-scaffolding]]
- [[conflicts/swe-bench-contamination]]
