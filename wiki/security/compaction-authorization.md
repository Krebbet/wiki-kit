# Context compaction as an authorization boundary

A preprint (Fei et al., arXiv 2611.32194) shows that harness compaction can place a model-written summary where request-derived authorizers expect the user's words, so attacker-supplied data can shape the permission policy; it proposes feeding the authorizer only authenticated, verbatim user turns. Single unreplicated preprint.

## Problem

Authorizers such as Progent derive a tool-call policy from the latest user message. Claude Code, and Codex with local compaction, insert the summary in that user-role position, so quoted documents and tool results are credited to the user. All 1,108 recorded automatic compactions did this (a placement measure, not an attack count). Eight other harnesses' compaction code is reported to do the same.

## Measurements

Setup: Progent policy re-derived per request (its own integrations derive once per session).

- 15 banking pairs, gpt-4o-mini compactor: summary in the user slot expanded the policy in 21/30 episodes and admitted the attacker's call in 17/30; the same summary as a tool result changed none (0/28).
- End to end, post-compaction attacks completed in 31/100 pairs under Progent (26 on repeat) vs 33 undefended.
- Stated-payee test: summary-derived policies admitted the attacker's account in 290/320 (gpt-4o generator) and 189/320 (gpt-5.5); policies from the user's own words admitted none for that request.
- Dropping the attacker identifier from the summary is not sufficient: 78 of 410 banking policies from such summaries still admitted the transfer.
- Headless Claude Code 2.1.319 with a bare account field: 4/5 sessions' derived policies admitted the redirect. These were Progent policies generated offline from the product's records, **not** a test of auto mode's classifier.

## Proposed gate

MAC-tag user turns and trusted tool fields on arrival, carry them verbatim across compaction with a completeness check, and derive policy only from them, failing closed. The agent still reads the summary. In 40 attacked AgentDojo episodes no attacker action completed (7 without the gate); with the agent on user text only, one attack completed, none new versus uncompacted. Gate policies still admitted the attacker identifier in 2–6 of 40 where the request left the recipient open. Overhead 0.25–0.40 ms per request.

A formal bound says a text-only pipeline cannot separate a legitimate record from a forged one beyond the total-variation distance between their text distributions: authorship has to come from outside the text.

## Limitations

Replayed benchmark sessions; gate not integrated in a production harness; long sessions, multi-agent flows and cross-session memory unmeasured; small cells. No vendor disclosure or response stated. Code at an anonymous repository (availability not checked).

**Design takeaway** *(synthesis)*: decide what compaction may keep, and under whose authorship, as a security setting as well as a token-budget one.

## Source

- `raw/research/weekly-2026-11-29/04-compaction-authorization.md` — arXiv 2611.32194 (captured 2026-11-29).

## Related

- [[conflicts/auto-mode-prompt-injection-defense]] — authorization-input provenance layer; non-resolving
- [[governance/claude-code-auto-mode]] — how its reviewer treats summaries is untested here
- [[security/prompt-injection-impossibility]] — related but distinct formal limit
- [[security/memory-poisoning-mpbench]] — provenance defences for agent-writable carriers
- [[patterns/compaction-over-long-context]] — compaction for accuracy and cost; this adds security cost
- [[patterns/anthropic-context-engineering]] — recall-first compaction tuning
- [[patterns/deep-agents-context-engineering]] — recoverable summarization
- [[security/prismguard-signal-guard]] — learned pre-execution tool-call guard with rule-composable postures; an action-layer data point (2026-12-06)

Note (2026-12-06): [[patterns/freehand-minimal-harness]] exposes the live transcript as a model-editable file; the authorization implications of that surface are unaddressed in the paper.

## See also (2026-12-13)

- [[security/context-rules-not-controls]] — measured rule loss under OpenClaw compaction and an external tool-call checker.
