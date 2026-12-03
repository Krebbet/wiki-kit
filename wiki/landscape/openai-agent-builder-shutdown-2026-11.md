# OpenAI Agent Builder Shutdown (2026-11-30)

OpenAI shut down Agent Builder, the hosted visual no-code workflow builder in its AgentKit stack, on 2026-11-30 (OpenAI migration doc, captured 2026-12-02). The only automated escape hatch was the builder's **Code** dialog, which exported TypeScript or Python targeting the Agents SDK. Users without a saved export must rebuild from notes or tests. Lesson: hosted no-code agent builders carry vendor-sunset risk; the portable artifact is code, so export on day one or build on the SDK directly.

## Shutdown and migration paths (2026-12-02)

- **Shutdown date:** 2026-11-30. Product lifetime is not stated in the source; the wiki dates AgentKit to Oct 2025 (see [[../llms/openai|openai]]), roughly 13 months.
- **Agents SDK (code):** run the exported TypeScript/Python in an app you build and deploy. Rebuilding requires defining agents/tools and recreating orchestration in code (a node-reference guide maps builder nodes to application behavior). You own runtime config, tools, auth, permissions, deployment.
- **ChatGPT Workspace Agents (natural language, team-shared):** needs a ChatGPT Business, Enterprise, or Edu workspace with agent-creation permission. Migration is manual: paste exported code or requirements into an agent-studio chat with a conversion prompt, then Preview, compare against original behavior, and Create. Apps, tools, skills, authentication, and connection permissions must be re-configured.
- **Agents API (third path):** for long-running sessions with OpenAI managing the Codex harness. A fresh implementation from requirements, not a target of the export.
- **ChatKit:** the doc lists "Custom ChatKit integration" only as a related resource; it is not described as a migration target. Treat the UI-layer role as unconfirmed.

## Limits (vendor-stated, 2026-12-02)

- **Export-only escape hatch:** no automated path without the saved code export.
- **Determinism:** "workflows with strong determinism at their core may not migrate faithfully to a workspace agent." Graph-style flows do not map cleanly onto a prompt-driven agent.
- **No equivalence guarantee:** the doc says "validate the migrated behavior before using it in production"; "some workflow behavior may need manual recreation" (control flow, triggers, tools, permissions).
- Connected apps, auth, publishing, and permissions need separate review in ChatGPT.

## Build-vs-buy lesson

- **Avoid** hosted no-code builders for anything with deterministic control flow or compliance exposure; the source states no notice period.
- **Buy** only with a tested export path and a recorded requirements spec (branches, tool-failure behavior, user-declined actions) kept outside the vendor.
- **Prefer** the SDK path for determinism; the workspace-agent path trades control for ease and re-incurs connector/permission setup.
- Same platform-dependence class as other hosted low-code builders (Copilot Studio, Agentforce): see [[../platforms/salesforce|salesforce]] and [[../thesis/agents-eating-saas|agents-eating-saas]].

## Evidence quality

- **Single vendor doc.** No rationale for the shutdown, no cost detail, no customer reaction, no usage numbers.
- **Unverified:** a community post reportedly says Evals/prompts APIs also end 2026-11-30. This is not in the captured doc and is unconfirmed; do not rely on it.

## Source

- `raw/research/weekly-2026-12-02/02-openai-agent-builder-shutdown.md` (OpenAI developer docs, "Migrate from Agent Builder", captured 2026-12-02)

## Related

- [[../llms/openai|openai]] — AgentKit to Frontier to Workspace Agents stack
- [[enterprise-ai-market-2025-2026|enterprise-ai-market-2025-2026]] — buy-vs-build patterns; hosted-builder lock-in data point
- [[../thesis/agents-eating-saas|agents-eating-saas]] — vendor-sunset risk for no-code agent layers
- [[../platforms/salesforce|salesforce]] — Agentforce builder, comparable platform dependence
- [[openai-devday-dots-gpt61-sol-2026-09|openai-devday-dots-gpt61-sol-2026-09]] — DevDay Agents API mention
