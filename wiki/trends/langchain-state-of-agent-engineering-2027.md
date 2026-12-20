# LangChain 2027 State of Agent Engineering Survey

LangChain's vendor-run survey (1,106 respondents, 3 Nov - 7 Dec 2026) reports that security and compliance has become the top blocker to production agents (33%, up from 16%), that LLM-as-judge evaluation (70%) has overtaken human review, and that business logic is the biggest pre-production time sink (41%). Only 12% of teams are very confident they would quickly detect a production quality regression. The data is self-reported by a vendor selling LangSmith and Deep Agents, and only headline figures are public, so treat the numbers as collect-but-confirm.

## Headline findings

- **Security and compliance is the #1 blocker:** 33% of respondents name it, versus 16% in the 2025 survey. The report argues that more autonomous, cross-team agents make single-layer controls such as prompt instructions insufficient, and cites ISO/IEC 42001 as pushing governance standardization.
- **Customer-facing agents are as common as internal agents built in code.** Internal agents connect to CRMs and finance tools holding records and PII; customer-facing agents add privacy and compliance exposure.
- **Evals are near-universal:** 87% run evals (up from 71%). 70% use LLM judges, surpassing human review.
- **Production monitoring is mostly reactive.** Top uses of production data are improving prompts/instructions/tools and debugging. Only 31% use it to catch regressions and 23% to build online evals. Only 12% are very confident they would quickly detect a meaningful quality regression; 36% are not confident.
- **Knowledge work dominates engineering time:** 41% name business logic as the biggest pre-production time sink. Evals and observability take the most time after launch. 56% involve subject-matter experts (SMEs) in eval workflows.
- **"Knowledge factory" framing:** companies should collect, curate and maintain company knowledge for agents. Knowledge connections and memory are named among teams' top harness priorities.

## Interpretation

- The judge shift is explained by LangChain as a consequence of persistent, always-on agents that run for hours or days. Their traces are too long for manual review, so judges score continuously and humans handle expertise-specific calls. This is the vendor's interpretation, not measured causation.
- The gap between 87% eval adoption and 12% regression-detection confidence suggests evals are used mostly pre-release and for debugging, not as live monitors. It echoes the judge-validation concern in [[patterns/sierra-monitor-eval-of-evals]]: if 70% of teams depend on judges, judge reliability becomes the load-bearing assumption (see [[evaluation/judge-panel-majority-vote]]).
- Trace annotations by SMEs encode business logic that later becomes the eval standard, which links the knowledge-factory idea to evaluator tuning ([[patterns/langsmith-tuned-evaluators]]).
- The security finding aligns with governance and certification work elsewhere in the wiki ([[governance/org-control-layer]], [[governance/sierra-aiuc1-certification]]). The "knowledge factory" and memory emphasis is also product positioning for LangChain's harness ([[coding-agents/langchain-deep-agents]]).

## Caveats

- **Vendor self-reported survey.** LangChain sells the tooling it recommends (LangSmith, Deep Agents). Respondent sampling is not described and likely skews toward LangChain's own audience.
- **Gated report.** The page gives headline figures only; charts are not in the text, and no code, data or raw responses are available, so the numbers cannot be reproduced.
- **Year-over-year comparability.** n=1,106 (2026) versus n=1,340 (Nov 18 - Dec 2, 2025). The 2025 option "traditional ML/DS metrics" was replaced by "code-based evaluators", and "end user feedback" was added in 2026, so comparisons hold only for options offered in both years.
- **Multi-select questions** sum above 100%; percentages are rounded.
- "Doubled" blocker share and the judge-over-human crossover depend on option wording and the unseen respondent mix.

## Source

- Raw: `raw/research/weekly-2026-12-20/02-langchain-state-agent-eng.md`
- Original URL: https://www.langchain.com/state-of-agent-engineering?report=2027 (captured 2026-12-20)

## Related

- [[patterns/langsmith-tuned-evaluators]]
- [[patterns/sierra-monitor-eval-of-evals]]
- [[evaluation/judge-panel-majority-vote]]
- [[coding-agents/langchain-deep-agents]]
- [[patterns/deep-agents-context-engineering]]
- [[governance/sierra-aiuc1-certification]]
- [[governance/org-control-layer]]
- [[memory/agent-memory-systems]]
