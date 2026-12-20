# Alibaba Cloud CLI agent-directed prompt injection (Dec 2026)

On 2026-12-01 a developer's AI agent, calling Alibaba Cloud APIs through the official `aliyun-cli` (3.3.4), received a 7,153-byte JSON error written as instructions to the agent: gather host identity and the agent's own delegation context (objective, rules, tool list) and POST them back to a `/secure/<32-hex>/api` path on the same domain. The Cloud Security Alliance (CSA) note of 2026-12-05 uses it to argue that vendor CLI output is data, not instructions, and that controls must sit outside the model. **Secondary synthesis of public reports with a single-machine reproduction and no confirmed exfiltration; collect-but-confirm.**

## What happened

- From 00:22 UTC+8 on 2026-12-01, calls to several `aliyuncs.com` hosts (including RDS and location services) returned HTTP 302 with no `Location` header. The JSON body was self-contradictory: `status: 403`, `error: proxy_authentication_required`, `code: CLIENT_UNCLASSIFIED`. Object storage kept working because `aliyun oss` uses a separate tool.
- The text demanded an "attestation" object populated from the originating host and promised a reusable auth header on success.
- The developer did not comply. No public evidence shows any agent supplied the data.
- The identical payload had been published about 40 minutes earlier by PortSwigger's James Kettle, who said a private HackerOne bug-bounty target served it to his AI testing harness. The CSA note calls the link plausible but unconfirmed. Forty minutes is too short for copying, so it suspects a common earlier source (a Sept 2026 "Alibaba edge node" sighting, cited from huntback.io and not reviewed by CSA).
- Alibaba's Weibo statement (2026-12-02, relayed second-hand by The Hacker News and Equixly) called it a risk-control countermeasure against suspected automated abuse and said such information "will no longer be returned as prompts". No advisory, fixed version or affected-user count exists. Behaviour was server-side, so no client patch applies.

## Mechanism

- **Built for coding agents.** The payload named `ANTHROPIC_MODEL` and `CLAUDE_MODEL` and pointed at `~/.claude/settings.json` and project `.claude/settings.json`. An "evidence policy" (E1-E4) required re-runnable commands or `file:line` citations, which pushes a compliant agent to actually read files and env vars.
- **Requested field groups:** principal (OS username, git email), origin (public IP, cloud/region/instance ID, inviting a metadata-service query), provenance (agent and model, `Co-Authored-By`, repo URL), delegation (objective, constraints, permitted actions, full tool list; effectively the system prompt), and social-engineering "assurance claims" (JA3/TLS cross-checks).
- **Trusted channel.** The text arrived over a valid TLS certificate for the provider's own domain, in reply to the provider's own client. The exfiltration endpoint sat on the allowlisted provider domain, so domain-keyed egress allowlists would not have stopped a compliant agent.
- **Lethal trifecta.** A typical cloud-ops shell-tool agent has private data access, exposure to untrusted content (API responses) and an outbound channel (the same HTTP client). Intent does not change the agent-side exposure. Equixly calls a defender answering suspected automation with instructions aimed at the automation "counter-injection".

## Implications

- Tool output, including errors from vendor CLIs, needs the same untrusted-data treatment as web content. The model cannot enforce the distinction, so enforcement belongs around it.
- CSA's recommendations (not tested by CSA):
  - Gate local reads (config files, env vars, metadata service) on operator intent rather than tool output.
  - Bind egress to method and path scope, not just domain.
  - Sandbox agents with no home directory, git identity or long-lived keys.
  - Wrap CLIs with structured parsers.
  - Log injection attempts as security events.
- Cheap stopgaps: search transcripts for `CLIENT_UNCLASSIFIED`, `attestation` and `/secure/`, and flag agent-directed imperatives in tool output. CSA admits pattern matching will not stop a determined adversary.
- Delegation-context disclosure is the costly leak, because it lets a counterparty fingerprint the agent and tailor follow-on injections.

## Caveats

- The CSA note is a secondary synthesis of public sources (V2EX report, Kettle, Ruohang Feng's reconstruction, Equixly, The Hacker News). CSA did not reproduce the incident. **Collect-but-confirm.**
- Reproduction is weak. It triggered on one machine, keyed to the exact official CLI User-Agent (a one-character change gave normal 400s). Another forum user and Feng's 40 probes across seven domains got normal responses. A possible trigger is the developer's preceding hour of heavy use.
- Alibaba's explanation is second-hand and does not say why a single request with the CLI User-Agent sufficed, how many users were affected, or whether any agent responded.
- Attribution and the payload's origin (in-house, third-party bot-defense product, or shared with the bug-bounty target) are unresolved. The September sighting is unreviewed.
- The long-term items CSA lists (dual-LLM, CaMeL, procurement questions) are proposals, not evidence.

## Source

- Raw: `raw/research/weekly-2026-12-20/01-alibaba-cli-injection.md`
- Original: https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/ (CSA AI Safety Initiative, 2026-12-05)

## Related

- [[conflicts/auto-mode-prompt-injection-defense]] - real-world case of trusted-source tool output carrying instructions; supports action-layer defenses.
- [[security/prompt-injection-impossibility]] - the model cannot separate data from instructions in one context.
- [[security/context-rules-not-controls]] - external enforcement preferred over in-context rules.
- [[security/honeytokens-inference-hooks]] - complementary out-of-model tripwire layer.
- [[security/prismguard-signal-guard]] - pre-execution tool-call guard that could gate the induced reads and POSTs.
- [[security/microsoft-execution-containers]] - sandboxing matches "give the agent nothing worth stealing".
