# Microsoft Copilot harness in Foundry, November 2026

Microsoft opened the agent "managed harness" behind GitHub Copilot, Copilot Studio and VS Code to Foundry developers in public preview (reported 2026-11-02). Foundry runs the execution loop and sandbox; the developer supplies skills, tools, instructions and procedures. The only hard, checkable facts are the billing rates: free runtime until 2026-12-01, then $0.0994/vCPU-hour and $0.0118/GiB-hour. Verdict: watch; evaluate against hosted agents if you already run a framework. Source caveat: a trade-press relay (Redmondmag, Andy Patrizio, 2026-11-02) of Microsoft statements. No independent practitioner evidence; every performance or time claim is vendor-cited.

## Launch facts (2026-11-02, vendor-stated)

- **Four capabilities in preview:** reusable skills (packaged instructions/procedures); tool connections incl. MCP; file and code execution with subagent delegation "within defined limits"; agent definitions kept alongside application source.
- **Harness maintains working context** and sequences model and tool calls under configured limits and policies. Model choice is decoupled from orchestration, so a model-strategy change does not force a rebuild.
- **Models:** "20+ frontier models" claimed, BYOK supported (vendor claim, unverified). Cost-aware model routing is "being developed", not shipped.
- **Entry points:** Foundry portal, Azure Developer CLI, Foundry Toolkit for VS Code.

## Billing (effective 2026-12-01)

- Harness runtime free until 2026-12-01; model inference and separately billed tools/services charged throughout.
- From 2026-12-01: **$0.0994 per vCPU-hour** (sandbox compute), **$0.0118 per GiB-hour** (memory), "subject to regional and contractual variations".
- Compute-metered sandbox, not per-seat or per-credit; same direction as the metering shift tracked in [[landscape/agentic-compute-pricing-2026-04]]. Worked monthly cost per agent is not given; model it from session duration and sandbox size.

## Three-tier agent model

| Tier | What you get | You own |
|---|---|---|
| Prompt agents | Instructions + supported tools | Little |
| Copilot-harness agents | Managed orchestration, skills, file handling, subagents | Domain skills, tools, procedures |
| Hosted agents | Foundry-managed hosting only | Framework, execution loop, middleware, dependencies, runtime behaviour |

Microsoft states the harness is "not intended to replace every agent framework".

## Preview limits

- Harness must be selected at agent creation (2026-11-02).
- Existing agents unchanged; switching harness after creation not supported yet.
- Lock-in sits in the harness choice at creation, not the model.

## Build vs buy

- Managed harness vs hosted agents is the buy/build dial inside one platform. Buy the harness for greenfield agents without framework investment; use hosted agents where a loop, middleware or framework already exists.
- Pattern worth borrowing: separate the managed harness (loop + sandbox) from domain assets (skills, tools, procedures), so model swaps are cheap.
- Because switching is unsupported in preview, prototype on the harness only if a recreate is acceptable.
- Competing managed runtime: [[landscape/aws-bedrock-agentcore-june-2026]]; harness-style comparators: [[platforms/notion-ai]], [[platforms/workday]].

## Hype vs reality

- Customer cases are vendor-cited: a fintech customer said it went online "in less than a week" (unverified); a sourcing-platform provider described opportunities, not deployed results.
- "20+ models" and routing unverified. No benchmarks, no reception data.
- Same-day resilience item: long-running hosted-agent resilience stated GA on 2026-11-02; see [[landscape/microsoft-foundry-agent-harness-2026-09]] (previewed 2026-09).

## Source

- `raw/research/weekly-2026-12-02/03-foundry-copilot-harness.md` - Redmondmag.com, "Microsoft Brings Copilot's AI Agent Infrastructure to Foundry", Andy Patrizio, 2026-11-02; captured 2026-12-02. Trade-press relay of Microsoft statements.
- Derived summary: `raw/research/weekly-2026-12-02/.ingest/03-foundry-copilot-harness.summary.md`

## Related

[[landscape/microsoft-foundry-agent-harness-2026-09]] [[platforms/microsoft]] [[landscape/microsoft-ignite-2026-11]] [[landscape/agentic-compute-pricing-2026-04]] [[landscape/aws-bedrock-agentcore-june-2026]] [[platforms/notion-ai]] [[platforms/workday]]
