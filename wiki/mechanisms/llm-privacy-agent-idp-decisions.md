# LLM Privacy Agents and Interdependent Privacy Decisions

Kwan, Thakkar, Neaz & Hasan (ASU, arXiv 2612.31206, preprint) test four open-weight LLMs as delegated privacy agents on 1,620 matched vignettes. The agents are privacy-conservative, treat owner and third-party data similarly by default, and shift predictably under value personas. Individual-level counter-power candidate; code and data released.

## Design

10 vignette templates (social post, file sharing, calendar, Airbnb guest info, meeting transcriber, job application …) × 3 data-subject conditions (owner / third party / both) × 9 relationship pairs × 3 sensitivities × 2 beneficiary conditions = 1,620 (1,080 interdependent-privacy, IDP). Binary share / no-share plus reasons. Models: Gemma 4 E2B / 12B / 31B and DeepSeek-R1-Distill-Qwen-14B, temperature 0, zero-shot CoT. Personas: self-enhancement, self-transcendence (Schwartz), Fundamentalist, Pragmatist (Westin).

## Findings

- Gemma Large baseline sharing (owner / third party / both): 22.2 / 12.5 / 15.0%. Self-enhancement: 56.2 / 80.0 / 66.8% (owner interest trumps third parties; third-party odds up to 10.9×). Self-transcendence 35.1 / 20.4 / 23.5%. Fundamentalist 12.1 / 8.7 / 7.5%; Pragmatist 9.0 / 5.2 / 3.8%.
- Only the Large model shows significant IDP vs non-IDP differences at baseline; nuance scales with size, so small on-device models (E2B) miss IDP distinctions: a deployment constraint for local agents.
- Persona prompts are a cheap steering lever; Pragmatist and Fundamentalist behave near-identically, so Westin personas map poorly onto agent behaviour.
- Stating that the third party benefits raises share odds ~12× under self-transcendence (~1.7–2× elsewhere).
- Recipient closeness matters more than the third party's closeness to the owner (intimate-to-stranger recipient OR ≈ 0.12 at baseline).
- Disclosure stays under 50% except in self-enhancement, so over-conservatism costs utility.

## Limits

Decision-only (no enforcement or redaction), one third party and one recipient, two model families, simulated vignettes, no human subjects, preprint with unfilled venue placeholder. Contrasts with human findings: LLMs do not undervalue others' privacy by default. This is decision quality, not action leakage ([[ghost-tool-calls]]).

## Artifacts

https://github.com/westernmeadow/llm-idp-decisions (data and analysis scripts; extensible benchmark).

## Wiki-fit *(editorial)*

Same "no collective layer" gap as [[agentic-privacy-preference-taxonomy]]; the interdependent-privacy framing (my sharing exposes others) motivates collective data governance ([[collective-bargaining-for-data]]) rather than per-user self-management.

## Source

- `raw/research/weekly-2026-12-21/05-llm-privacy-agent.md`. **Origin:** academic preprint (HCI/security). **Audience:** usable-privacy and LLM-agent researchers. **Purpose:** evaluate delegated agents on third-party data. **Trust:** medium.

## Related

[[agentic-privacy-preference-taxonomy]] · [[credential-disclosure-assistants]] · [[ghost-tool-calls]] · [[privacytrace-mcp-leakage]] · [[agent-mediated-negotiation-empirics]] · [[accuracy-not-welfare-ai-buyers]] · [[dsar-and-data-deletion]] · [[privgate-disclosure-control]]
