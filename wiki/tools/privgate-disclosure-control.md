# PrivGate: On-Device Disclosure Control for LLM Chats

PrivGate (HUST, arXiv 2612.23838) is an on-device ledger layer that minimizes LLM prompts and blocks turns whose cumulative disclosures would make sensitive facts attributable to a user. In a synthetic six-turn evaluation it cut unique identity resolution from 91.2% to 9.4%. Individual, client-side tooling; code released; needs a laptop-class GPU.

## Mechanism

- A local SLM (default Gemma4-E4B via Ollama; also Qwen3 1.7–8B, Llama3.2-3B, Granite4-3B) extracts privacy facts (direct identifiers, quasi-identifiers, sensitive info), profiles the task and labels each fact Must / Related / Irrelevant.
- A persistent local **released-information ledger** feeds two monotone scores: Identifiability I(S) (diminishing per-type cue weights plus one-time cross-type pair weights) and Potential Harm H(S) (authentication secrets hard-override). Thresholds (τ_I, τ_H) = (4.5, 2.5).
- Irrelevant facts are masked; Related facts chosen by branch-and-bound maximizing utility × (1 − cost). Must facts are kept or the turn is blocked (fail-closed); the user may revise or start a new session.

## Results (synthetic)

170 six-turn conversations, GPT-5.4 attacker over a 1,100-candidate pool.

| Defence | Unique identity resolution |
|---|---|
| Raw | 91.2% |
| CPrivacy | 75.3% |
| Papillon | 63.5% |
| PrivGate | 9.4% |

Sensitive attribution 91.2% → 7.1%, but sensitive exposure stays 72.9% (limits attribution, not content). Stateless ablation 77.1% unique, so the ledger is the key component. Utility: MedQA 97.2% of raw (5/100 blocked); PUPA 90.2%. Latency 0.95–2.67 s/turn on an RTX 5070 Ti laptop. Agent simulation: 10.4% of turns blocked.

## Limits

No formal guarantee; extraction/labelling errors cause over- or under-blocking (role-assignment kappa varies 0.36–0.94 by model); single-session scope; assumes the on-device layer sees raw input and is trusted (fails against OS-level screen-reading agents); synthetic personas, LLM-simulated users, author-labelled data, no human study; no mobile data. Preprint.

## Artifacts

https://github.com/UnrealdDei/PrivGate (implementation, datasets, simulation scenarios). Appendix B gives a reusable fact taxonomy and weights.

## Design inputs *(editorial)*

Proposed extension to tool arguments and agent workflows with recipient-specific ledgers maps onto [[ghost-tool-calls]] and [[privacytrace-mcp-leakage]]. No collective element: individual defence only.

## Source

- `raw/research/weekly-2026-12-21/04-privgate.md` — Xie, Xia, Wang & Wang. **Origin:** academic preprint. **Audience:** privacy/security researchers. **Purpose:** propose and evaluate a defence. **Trust:** medium.

## Related

[[chatbot-contextual-leakage]] · [[privacytrace-mcp-leakage]] · [[ghost-tool-calls]] · [[agentic-privacy-preference-taxonomy]] · [[credential-disclosure-assistants]] · [[obfuscation]] · [[big-bird-dp-privacy-budget]] · [[dpagent-dark-pattern-repair]] · [[llm-privacy-agent-idp-decisions]]
