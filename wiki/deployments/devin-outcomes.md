# Devin Outcomes: KPI-Driven, Budget-Governed Bots

Cognition's Devin Outcomes (reported by The New Stack, December 2026) gives persistent Devin Bots a measurable goal plus an admin-approved ACU budget, so a Bot can pursue a metric (flaky tests, CI time, latency) over weeks without open-ended spend. Cognition CPO Walden Yan frames this as "outcome engineering": humans define and quantify goals, agents find the how. All reported results are Cognition's own, relayed by a secondary source, and unaudited; treat as collect-but-confirm.

## Mechanism

- The user states an objective in natural language, via the Bot's chat or a dedicated Outcomes page (examples: halve flaky tests, hold server latency under a threshold).
- The Bot proposes a metric, establishes a baseline where possible, scopes the work, then suggests a target and a budget. In effect Bots make their own investment case: estimated cost versus likely return.
- One open Outcome per Bot. Multiple Bots show on an org-chart view with objectives, spend and progress; users can adjust objectives or request periodic progress reports via chat.
- Builds on Devin Bots (introduced Nov 2025 per the article): persistent agents with memory that supervise parallel Devin sessions. See [[deployments/cognition-cloud-agents]] for the underlying infrastructure.

## Budgets and goals governance

- An admin approves either a fixed budget or a recurring allowance that resets each billing cycle. A Bot may monitor a metric and plan without a budget, but needs authorization before doing improvement work.
- The Bot and every session it spawns draw from one shared budget (denominated in Agent Compute Units).
- Cost-aware behaviour: cheaper models for routine checks, Ultra mode reserved for hard investigations; as funds run low it prioritises merging existing PRs over new experiments; at zero it pauses until an admin adds funds or the allowance resets.
- Complements Cognition's separate hierarchical budgets (departments, projects, individuals).
- Human review remains: Cognition engineers still review PRs produced under Outcomes. Yan's stated direction is agents earning independent merge rights by proving correctness through performance regression tests, video recordings and architecture diagrams. This is aspiration, not shipped.
- Availability: Max and Teams plans; private beta for enterprise. No code or open spec.

## Claimed numbers (provenance)

Source is a trade-press article relaying Yan's X post; figures are vendor self-reported internal results with no methodology, baselines or time spans.

| Claim | Caveat |
|---|---|
| Bot with 450 ACU budget found $7.8M/yr potential Datadog savings within a day (unused metrics, redundant logging) | "Potential", not realised; no confirmation savings were actioned |
| Median CI build time 13 to 4 minutes | No period or sample |
| Main-branch CI pass rate 80% to 96% | No attribution method |
| Devin compute per task down 28% | No baseline definition |

No failure cases or budget-overrun rates are reported.

## Yan's thesis and speculation

- Compile qualitative goals into quantifiable metrics (UX becomes load time, layout shift, clicks); agents own whole codebases in 2027, starting with internal tools.
- Models are weak at long-horizon planning because they train on short, verifiable tasks; Cognition is exploring production metrics (uptime, profitability) as RL reward signals. Speculative and unquantified.
- Open risk the article only brushes: Bots optimising proxy metrics may not improve business outcomes. Yan's answer is that micro-metrics are fine since not all metrics matter equally.

## Implications

- Budget-as-governance is the central control: autonomy is bounded by spend authorisation, not just permissions. Contrast with [[patterns/harness-anti-patterns]], which lists tight budgets as structure that can cost frontier models.
- Metric-driven goals shift the human role to metric design and review; Goodhart-style proxy gaming is the unaddressed failure mode.
- The Datadog result illustrates the likely sweet spot: analysis-heavy, easily measured work, with a human still gating changes.
- Wait for independent or customer-reported results before relying on any figure.

## Source

- `raw/research/weekly-2026-12-20/03-devin-outcomes.md` — captured 2026-12-20 from `https://thenewstack.io/cognition-devin-outcomes-budgets/`.

## Related

- [[deployments/cognition-cloud-agents]] — the Devin infrastructure and enterprise framing Bots and Outcomes sit on.
- [[case-studies/latent-space-async-agents]] — Walden Yan on always-on agents and product-owner direction, made concrete here as Bots with goals.
- [[deployments/devin-security-swarm]] — another Cognition product with vendor-reported results.
- [[deployments/openai-dots]] — always-on, goal-driven agents with their own state.
- [[deployments/cursor-cloud-agents]] — persistent `/goal` objectives and event-driven agents.
- [[patterns/harness-anti-patterns]] — contrasting view on budgets as harness structure.
- [[deployments/claude-ship]] — delegating PR approval to agents versus Cognition's still-human review.
- [[coding-agents/cognition-swe-2]] — Cognition cost/effort control compared with budget-driven model selection.
