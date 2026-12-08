# Web-agent detectability vs bot defences

Nilforushan et al. (Simon Fraser; arXiv 2611.31962, preprint) report that a research agent combining a modified stealth browser with learned input behaviour passed page-access gates on 71/80 benchmark tasks, against 2/80 for ordinary headless automation. Relevant to whether consumer-side agents and price observatories get blocked, and to how far detector accuracy claims generalise.

## Findings

- Stealth Bench V1 (80 short unauthenticated tasks, anti-bot-protected sites): research agent 89% page access (CI 80-94); best published baseline 77% (different date and infrastructure); local headful 50%, headless 2%. Access only, not task success.
- Local audit: 0/12 full-configuration sessions flagged by a combined detector; all 36 partial configurations flagged. Samples are 5-12 per cell.
- Defender side: between-action timing remains distinguishable on some forms; one classifier drops from 0.980 to 0.618 AUC when whole devices are held out.

## Implications

- *(synthesis; the paper does not discuss consumers or price monitoring)* Scripted observatory crawlers should expect heavy blocking. High pass rates needed a custom browser, trained models and residential proxies, and carry platform-enforcement and legal risk the paper does not assess. Panel or donation designs on real users' browsers ([[tools/markup-citizen-browser]], [[tools/natural-price]]) sidestep the arms race.
- Access is not validity: nothing shows an unblocked session sees the prices a human sees.
- Stricter agent gates could also catch legitimate consumer agents ([[agents-vs-ecommerce-opacity]]); that collateral is unmeasured.

## Limits

Unreviewed; authors evaluate their own system; small or narrow human baselines; no code or benchmark download link found; no ethics section found in the captured text. Construction details deliberately omitted here.

## Source

- `raw/research/weekly-2026-11-30/03-darkagent-web-agent-detectability.md` — https://arxiv.org/pdf/2611.31962 (academic preprint; trust medium-low).

## Related

- [[mechanisms/browser-fingerprinting]]
- [[mechanisms/agentic-crawler-tracker-measurement]]
- [[agents-vs-ecommerce-opacity]]
- [[tools/natural-price]]
- [[tools/markup-citizen-browser]]
- [[mechanisms/agent-targeted-cloaking]] — 2026-12-07 weekly-brief cross-ref
