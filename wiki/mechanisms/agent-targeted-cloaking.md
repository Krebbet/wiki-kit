# Agent-targeted web cloaking (Parallax)

Chen, Karray & Chen (arXiv 2611.38549, preprint) compare what sites serve a self-declared AI agent and an otherwise identical browser. The main effect is refusal, not rewriting: declared AI identities were denied on 17.7-27.8% of sites (Firefox 0.5%, null 0.2%). Relevant to consumer agents and price observatories.

## Findings

- Tranco top 10k: 4,705 distinct sites with a valid campus window, 354,204 requests.
- ChatGPT-User vs Chrome, top sites: same page 74%, altered 5%, refused 21%.
- Not AI-specific alone: spoofed search crawlers denied 21.6%, automation tokens 18.6% and 23.1%. AI-specific content alteration is only 0.3-1.7 points.
- Cloudflare and Akamai front 49% of measured sites and account for 75% of AI denials.
- 88% of fetcher denials come from sites whose robots.txt does not disallow them.
- Anthropic's verified fetcher got 77% of 180 pages that denied the self-declared Claude-User (one vendor only).
- Rare but present: sponsored copy served only to AI fetchers (one major news publisher), agent-directed text (four sites, lower bound), llms.txt steering text (about 70 sites).

## Method

Within-window browser-vs-browser null plus a repeated reference fetch; identity, client and network varied to attribute cause. Without calibration 7.2% of sites are flagged by chance.

## Limits

Unreviewed; one week of October 2026 plus a re-fetch; two of three vantages in one country; no signed or vendor-range requests; interactive flows and checkout untested; prices not measured. Code promised on acceptance, not released.

## Design input

*(editorial)* Reuse the calibrated null in any price-personalisation observatory, with a separate price extractor (text-level detection misses price-only changes). An observatory that declares an honest agent name should expect refusals; the authors do not advise spoofing a browser and propose signed requests (Web Bot Auth) instead.

## Source

- `raw/research/weekly-2026-12-07/01-agent-targeted-web-cloaking.md` — https://arxiv.org/pdf/2611.38549 (academic preprint; trust medium).

## Related

- [[mechanisms/web-agent-detectability]]
- [[decentralized-agent-identity]]
- [[agentic-crawler-tracker-measurement]]
- [[agents-vs-ecommerce-opacity]]
- [[mechanisms/mcp-tool-result-advertising]]
- [[tools/natural-price]]
- [[transparency-tools]]
