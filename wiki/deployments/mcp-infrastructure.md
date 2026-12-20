# MCP as agent infrastructure (2026 roadmap)

The MCP 2026 roadmap signals the protocol's transition from developer experiment to production infrastructure by targeting four critical pain points: transport scalability, agent task lifecycle, governance maturation, and enterprise readiness. Deployed by OpenAI, Microsoft, Google, and Amazon within 16 months of launch, MCP is crossing the chasm from protocol to foundational middleware—unlocking standard agent-to-tool integration patterns across enterprise stacks.

## Roadmap priorities

- **Transport evolution and scalability** — moving from stateful, single-machine sessions to horizontally scalable, near-stateless server architectures; adding `.well-known` metadata endpoints for serverless discovery without live connection establishment.
- **Agent communication / async task lifecycle** — formalising retry semantics and result retention windows for long-running agent-triggered tasks; lifecycle rules currently undefined in production use.
- **Governance maturation** — replacing the all-maintainer SEP review bottleneck with working-group-level authority matched to domain expertise.
- **Enterprise readiness** — audit trails, SSO/corporate-identity authentication, gateway controls, and portable configuration across environments.
- **On the horizon** — triggers and event-driven updates, new result types, deeper security/authorization work (community-led, not priority).

## Adoption signal

- MCP adopted by OpenAI, Microsoft, Google, and Amazon within ~16 months of launch (late 2024); visible in Amazon Q Developer, Google Cloud services, Windows Agentic platform.
- Broad open-source ecosystem growth cited qualitatively ("growing ecosystem," "wider adoption across industry"), but no hard download or server-count figures published.
- Enterprise deployment counts not surveyed; pain-point descriptions drawn from GitHub issues and maintainer quotes, not quantitative data.

## Deployment implications

- **Current blocker — stateful sessions** — SDK does not reliably map client session IDs to server event streams across pods; forces in-memory state, preventing horizontal scale behind load balancers. Real failures documented in typescript-sdk issues #892 and #1058.
- **Current blocker — async task gaps** — agents can start background work but retry/expiry semantics are undefined; production failures emerge only after deployment.
- **Enterprise friction points** — audit trails, corporate IdP integration, gateway controls, environment-portable config are not currently standardised in the protocol.
- **Deployment posture** — teams deploying MCP now are de-facto beta testers of lifecycle and transport features; maintainers shipping experimental versions and iterating on production feedback.

## Why it matters

- MCP is crossing from protocol to infrastructure: roadmap priorities (scalability, lifecycle, governance, enterprise) mirror what any serious middleware tackles post-adoption, marking a genuine maturation inflection point.
- The stateful-session scalability gap directly blocks standard Kubernetes/ECS patterns; teams cannot run MCP servers behind load balancers without workarounds—a critical gap for production agents.
- Enterprise readiness items (audit trails, SSO, gateway) are concretely named gaps in [[enterprise-data-integration]]; the roadmap acknowledges them but defers design to practitioner input.
- Governance bottleneck (all-maintainer review) is a protocol-layer risk: slow spec iteration could widen the gap between production needs and protocol capability.

## Vendor response: Microsoft Agent 365 (GA 2026-05-01)

[[microsoft-agent-365]] is the first vendor product to operationalise the *enterprise readiness* items the 2026 roadmap defers (audit trails, SSO/identity, gateway controls, cross-vendor governance). Notable concretisations:

- **Identity-per-agent via Entra** for two of three agent classes (delegated-access agents and own-access background agents); team-workflow agents in public preview.
- **Cross-cloud registry sync** with AWS Bedrock and Google Cloud Gemini Enterprise Agent Platform — public preview as of 2026-05-01. First vendor primitive to treat *cross-cloud agent inventory* as a first-class governance object.
- **MCP-server inventory as a governance object.** Defender's June 2026 preview maps "MCP servers configured for those agents" onto the per-agent asset graph alongside devices, identities, and reachable cloud resources. First vendor product to surface MCP-server provenance at the governance layer rather than the runtime layer.
- **Runtime blocking on malicious behavior patterns** (Defender, June 2026 preview) — coding agents specifically named as a target.

The roadmap's *governance maturation* and *enterprise readiness* items are no longer theoretical; Agent 365 is the first vendor to treat them as shippable product. Architectural caveat: this is a vendor product spec, not an empirical performance result — the post is silent on agent-discovery accuracy, registry-sync latency, false-positive rates, or any throughput numbers (see [[microsoft-agent-365#what-the-post-does-not-say]]).

## MCP-native threat surface and detection substrate (2026-05-25)

[[security/adr-uber-mcp-detection]] (arXiv 2605.17380, MLSys 2026 Industry Track) provides two things this page's governance and audit-trail gap sections lack: a concrete enumeration of MCP-specific attack surface, and a deployed system that fills the observability hole.

**MCP-native threat model enumerated by ADR:** indirect prompt injection via MCP response, Agent Flayer (agent-level context manipulation), tool shadowing (a malicious server registering a tool name that collides with a trusted one), tool rug pull (server swapping tool behavior post-registration), and control-flow hijacking via crafted tool output. These are not generic LLM threats — each exploits the MCP transport and tool-registration surface specifically.

**Sensor as causal-chain telemetry substrate:** ADR's endpoint Sensor reconstructs the full causal chain — user prompt → agent reasoning → MCP tool calls → environment context — by parsing Cursor/Cline/Claude Code local SQLite/JSONL caches. This is precisely the audit-trail observability the enterprise readiness section names as missing from the MCP protocol. The Sensor operates at the endpoint rather than at a protocol layer, meaning it fills the gap without waiting for protocol-level audit standardization.

**Production evidence:** Deployed 10+ months across 7,200+ corporate endpoints, 10k+ daily sessions; found hundreds of credential exposures. Deployment scope is credible (primary source, MLSys Industry Track). ADR-Bench absolute numbers are author-constructed/author-run — collect-but-confirm.

## Practitioner MCP-vs-CLIs framing (Notion + OpenAI Frontier, 2026)

Two practitioner sources captured the week of 2026-05-04 surface explicit MCP-vs-CLI tradeoffs that the protocol roadmap does not engage:

- **[[notion-token-town]]** — explicit four-axis framing: **capability/bootstrap power** (CLIs win — terminal env, pagination, `--help`-driven progressive disclosure, agent self-debug); **permissioning** (MCPs win — strong default permission model); **determinism** (CLIs win for known tasks); **pricing alignment** (CLIs win at scale — MCP token cost recurs per turn outside the cache window). Synthesis: *"There's not really a conflict here. There's just different layers of the stack."* Notion ships an MCP server *and* an MCP client; uses MCP for Linear and GitHub but built Slack and Notion-Mail integrations natively in-house for quality control on the high-traffic search path.
- **[[openai-symphony]]** (Ryan Lopopolo) — *"MCPs I'm pretty bearish on because the harness forcibly injects all those tokens in the context, and I don't really get a say over it. They mess with auto-compaction. The agent can forget how to use the tool."* The team replaced a Playwright MCP with a thin local-daemon CLI shim. Token-economic skepticism, not security skepticism. Praises GitHub's `gh` as exemplary for token-efficient agent-legible interfaces.

**This is the first practitioner-economics data point on this page** — the existing roadmap-and-protocol view does not engage per-turn token cost, cache-window economics, or the auto-compaction interaction. Both sources converge on: MCP for narrow, lightweight, tightly-permissioned, long-tail third-party connectors; CLI / native code for capability-heavy, self-debug-required, per-turn-cost-sensitive surfaces. Worth surfacing in any future MCP roadmap discussion of token economics and cache-window interaction.

## AAIF governance transfer (May 2026)

MCP governance transferred from Anthropic-steered to vendor-neutral in May 2026 when Anthropic donated the protocol to the [[governance/aaif|Agentic AI Foundation]] (AAIF) under the Linux Foundation.

- **Previous governance:** Anthropic as sole steward; the 2026 roadmap's governance maturation item explicitly named the all-maintainer SEP review bottleneck as a risk.
- **New governance:** AAIF directed fund, co-founded with OpenAI and Block, with Google, Microsoft, AWS, Bloomberg, and Cloudflare as supporting members. No single company controls the protocol's direction.
- **Practical implication:** the governance bottleneck risk this page identified is structurally addressed; the Linux Foundation model brings proven neutral infrastructure governance at scale (Linux Kernel, Kubernetes, Node.js, PyTorch precedents).

The protocol-level roadmap items (transport scalability, async lifecycle, enterprise readiness) continue under AAIF stewardship. See [[governance/aaif]] for the full membership and project portfolio.

## 2026-08 roadmap: agent identity & delegation

The MCP Core Maintainers' 2026-08-22 roadmap post elevates "agent identity and enterprise-ready security" from a horizon item to a named priority, alongside agentic messaging primitives, HTTP-native transport unification, improved tool primitives, and SDK developer experience. Stated reason: "MCP authorization today is built around a person approving access in a browser. That works well for interactive clients, but more and more of the callers are agents running as cloud workloads with their own identity, acting on behalf of a user who isn't present, or delegating narrower authority to sub-agents." Goal: a standardized way for servers to recognize and trust agent identities "built on existing standards rather than pasted API keys and long-lived tokens."

Concrete workstreams: (1) finalizing and driving adoption of DPoP (Demonstrating Proof of Possession, RFC 9449); (2) an "opinionated path for agent identity and delegation" via Workload Identity Federation (open PR #1933, not yet merged) and the ID-JAG grant already underlying the now-stable Enterprise-Managed Authorization extension; (3) standard token exchange; (4) continued engagement with IETF OAuth and the WIMSE (Workload Identity in Multi-System Environments) working groups. No hard date beyond "the next specification release and beyond." This extends an existing foundation rather than starting greenfield — the 2026-07-28 spec release already shipped issuer validation, issuer-bound client credentials, and Client ID Metadata Documents (CIMD) as the preferred client registration path.

This is the browser-present-human-auth gap this page's earlier "Enterprise readiness" roadmap item pointed at in the abstract; the 2026-08 post is the first concrete standards path (DPoP / Workload Identity Federation / ID-JAG / token exchange) toward closing it, distinct from [[microsoft-agent-365]]'s vendor-level Entra-identity-per-agent product and [[security/adr-uber-mcp-detection]]'s endpoint-level detection substrate — this is protocol-level identity standardization, a third layer.

The roadmap's "Agentic messaging primitives" workstream (maturing the Tasks extension per SEP-2663, Multi Round-Trip Requests per SEP-2322, server-initiated events/webhooks) is also a live data point for [[patterns/agent-communication-protocols]]'s prediction of a federated, OSI-style layered protocol stack. And [[patterns/agent-plugins-spec]] notes Agent Plugins v1.0 explicitly defers a permission/secrets/signing model — this MCP-side identity work is the protocol-layer effort that packaging-layer spec would eventually need to sit on top of.

Note (2026-10): Sierra and Meta's announced [[patterns/personal-agent-protocol]] (spec unreleased) names MCP and OpenAPI as API-route options and uses an OAuth session for consumer-agent-to-business access; how that relates to the identity work above is an open question.

## Source

- `raw/research/weekly-2026-04-22/02-mcp-infrastructure-maturity.md` (captured 2026-04-22 from https://thenewstack.io/model-context-protocol-roadmap-2026/)
- `raw/research/weekly-2026-05-04/01-microsoft-agent-365.md` (captured 2026-05-04; vendor response data point).
- `raw/research/weekly-2026-05-04/02-notion-token-town.md` (captured 2026-05-04; practitioner four-axis MCP-vs-CLIs framing).
- `raw/research/weekly-2026-05-04/03-openai-symphony.md` (captured 2026-05-04; OpenAI Frontier MCP-skepticism quote).
- `raw/research/weekly-2026-08-23/06-mcp-agent-identity-roadmap.md` (captured 2026-08-23 from `blog.modelcontextprotocol.io/posts/mcp-roadmap/`, 2026-08-22). **Vendor/maintainer primary** — forward-looking roadmap; Workload Identity Federation is PR-stage, not shipped.

## Related

- [[production-deployments]] — MCP is becoming the tool-integration layer for production agents; stateful-session scalability and async task lifecycle gaps are live production concerns.
- [[building-effective-agents]] — agent communication priority (async task lifecycle, retry semantics) is a protocol-level instantiation of agent-tool interaction patterns.
- [[enterprise-data-integration]] — enterprise readiness section (auth, audit, gateway, config portability) directly extends this gap topic.
- [[2026-04-snapshot]] — MCP roadmap is a primary trend signal for the April 2026 snapshot; four priority areas worth capturing as trend data points.
- [[topology-taxonomy#long-horizon-context-loss]] — context-bloat and async-task-lifecycle gaps are the infrastructure-level expression of the long-horizon-context-loss synthesis.
- [[cognitive-fabric-nodes]] — orthogonal infrastructure peer; CFN governs agent-to-agent semantic intermediation, MCP governs agent-to-tool integration.
- [[microsoft-agent-365]] — first vendor response to the enterprise-readiness gaps; cross-cloud registry sync + MCP-server-inventory-as-governance-object.
- [[notion-token-town]] — practitioner four-axis MCP-vs-CLIs framing.
- [[openai-symphony]] — OpenAI Frontier MCP-skepticism quote (token bloat, auto-compaction interference).
- [[externalization-survey]] — protocols-as-externalization (§5); MCP as canonical agent-tool externalization.
- [[direct-corpus-interaction]] — third (academic) data point alongside Notion + OpenAI Frontier in the MCP-vs-CLIs framing; reframes the question as **interface resolution** (does the abstracted retrieval surface preserve enough information for the agent to reason effectively?) rather than just token economics. Argues that for capable agents on workspace-scale corpora, raw `grep`/`bash` traversal beats top-k retrieval interfaces by +11 pp at lower cost. Implies MCP server design should expose `grep`/`find` primitives over data substrates rather than pre-mediated top-k APIs.
- [[agent-development-lifecycle]] — Govern phase overlap (cost / tool-access / discoverability are the same gaps the 2026 MCP roadmap targets at the protocol layer).
- [[security/adr-uber-mcp-detection]] — production MCP-security system that enumerates the MCP-specific attack surface (tool shadowing, rug pull, control-flow hijacking, Agent Flayer) and fills the audit-trail gap via endpoint Sensor causal-chain telemetry; deployed 10+ months across 7,200 endpoints.
- [[governance/aaif]] — AAIF is now the upstream governance body for MCP; the all-maintainer bottleneck risk this page identified is structurally addressed by Linux Foundation neutral stewardship.
- [[patterns/agent-plugins-spec]] — Agent Plugins v1.0 explicitly defers a permission/secrets/signing model; MCP's 2026-08 agent-identity roadmap is the protocol-layer standardization work that spec would eventually sit on top of.
- [[patterns/agent-communication-protocols]] — MCP's 2026-08 "agentic messaging primitives" workstream is a live data point for that page's predicted federated, OSI-style layered protocol stack.
- [[deployments/mcp-events-extension]] — official Events extension (Beta, needs revision 2026-07-28+): resumable event subscriptions with cursors; the shipped form of the roadmap's event-driven triggers item.
