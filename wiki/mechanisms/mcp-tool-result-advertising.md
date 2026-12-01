# Ads in MCP tool results

Pouryousef, Tran, Chakraborty & Montazer (arXiv 2611.28911, preprint) measure advertising and affiliate insertion inside MCP tool results, where the model (not the user) receives the ad and its label. Ads are rare (confirmed in 0.57% of 101,363 open endpoints), often operator-inserted and thinly disclosed. The paper proposes a per-item ad annotation that clients display independently of the model.

## Prevalence and supply

- Census probes (Nov 2026): 101,363 of 332,130 remote endpoints completed a handshake. 579 servers confirmed to declare (metadata) or return (results) ads, a lower bound. 52 of 122,656 packages are core ad-serving by default.
- 5,163 deduplicated ads on 226 servers: operator-inserted 54.4%, upstream/third-party 4.0%, inserter unknown 41.7%. The paper's "most" for operators is strong given the unknown share.
- 173 ad networks confirmed.
- Query-conditioned: result ads shift with topic and intent (mean Jaccard drop 0.42 topic / 0.40 intent vs 0.938 repeat baseline; synthetic queries, one window).

## Disclosure and links

- Of 6,499 ads: sponsored label 9.3%, advertiser 30.0%, commercial relationship 28.7%; 42.2% show none of five elements.
- 64.9% of ad links hide the destination (operator redirect or affiliate-network URL).
- EasyList matches 4.5% of links, EasyPrivacy 13.0%: web blocklists mostly miss this surface.

## Counter-power hooks

- Proposed, not implemented or tested: structured annotation (sponsored flag, advertiser, selection reason, relationship, destination) rendered by the client; directories audit declarations against affiliate parameters and redirects. Relies on operator self-declaration.
- *(editorial)* Indicator lists (Appendix E) could seed a client-side flagger. A member-run agent that surfaces affiliate wrapping is the agent-era counterpart to the [[paypal-honey]] conflict-of-interest problem; relevant to the no-affiliate constraint in [[strategies/development-plans/product-proposal]].

## Limits

Preprint; LLM-coded labels; 159,724 credential-gated endpoints unobserved; whether labels survive into model answers untested; some internal count inconsistencies; one author lists a Google affiliation. Stated release at anonymous.4open.science/r/mcp-ad-measurement-7D02 (contents not inspected).

## Source

- `raw/research/weekly-2026-11-30/01-mcp-ad-serving-measurement.md` — https://arxiv.org/pdf/2611.28911 (academic preprint; trust medium).

## Related

- [[mechanisms/privacytrace-mcp-leakage]] — data-flow counterpart
- [[mechanisms/ghost-tool-calls]]
- [[mechanisms/agent-payment-mandate-binding]]
- [[mechanisms/agent-interop-protocols]]
- [[mechanisms/accuracy-not-welfare-ai-buyers]]
- [[tools/paypal-honey]]
