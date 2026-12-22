# "Reject all" Consent Non-Compliance (OpenDingo audit)

OpenDingo's EU-side crawl of 40,215 sites (Nov–Dec 2026) found that on 42% of the 9,260 sites where a "Reject all" click was confirmed to work, well-known trackers still loaded afterwards; half of all sites loaded trackers before any choice. Vendor-published, medium trust; the click-and-diff method is replicable as a collective consent-audit observatory.

## Findings

- **Sample:** 40,215 sites visited from the EU (24,203 from a public popularity ranking, 16,012 smaller sites shared in tech-news discussions); government, military, central-bank and public-hospital sites excluded. 13,235 (32.9%) showed a banner; on 9,260 the Reject click was confirmed to work.
- **After confirmed Reject:** 3,877 sites (41.9%) still loaded well-known trackers (54.4% counting lesser-known services). 206 sites (2.2%) told Google consent was granted after Reject; 130 began tracking only after the click.
- **Before any choice:** 49.5% of all sites loaded well-known trackers (59.5% of banner sites); 8.9% ran session recording (Clarity 2,675, Hotjar 849); 6.0% used fingerprinting.
- **Re-load after Reject, given the service loaded while the banner waited:** HubSpot 87.0%, Clarity 79.3%, TikTok 78.8%, Microsoft Ads 75.9%, LinkedIn 70.0%, Meta Pixel 55.9%, Google Analytics 46.3%, Google advertising 35.3%, Adobe 27.1%.
- **Domain groups:** EU/EEA endings tracked after Reject on 34.3%; `.com` 43.7%; `.uk` 54.1% (n=229).
- **Reproducibility:** a re-visit of 300 sites after 4–5 days matched pre-choice results on 292/296 and post-Reject results on 155/161.
- Security side-findings (28.5% use a JS library with a known flaw; 97% lack a strong CSP) are out of this wiki's scope.

## Method and caveats

Bot crawl from the EU: click Reject, diff network requests against a public tracking-service list. Counts are a lower bound. Early figures (1 in 3) were corrected on 2 Dec after excluding unconfirmed clicks; the revision history is public. Gating behaviour may differ for bots versus humans; no cookie-persistence analysis; totals-only CSV, no raw data or code, sites unnamed. Not peer reviewed; the report doubles as publicity for OpenDingo's free report-card scanner.

## Design inputs *(editorial)*

- Click-Reject-and-diff is a cheap, automatable compliance probe: a crowd or federation could run it per-site and feed noyb-style complaint templates with per-service re-load rates as a ranking.
- Graded "report card" output is a shareable-artifact hook (cf. [[bootstrap-strategy]]).
- Client-side blocking ([[privacy-badger]]) remains the fallback when consent signals are not honoured.

## Source

- `raw/research/weekly-2026-12-21/01-opendingo-reject-all.md` — OpenDingo Research Report 1. **Origin:** vendor (website security/privacy report-card service). **Audience:** site owners, public. **Purpose:** research publicity. **Trust:** medium.

## Related

[[iab-gpp-consent-propagation]] · [[agentic-crawler-tracker-measurement]] · [[browser-fingerprinting]] · [[mozilla-fingerprinting-in-the-wild]] · [[transparency-tools]] · [[noyb]] · [[regulatory-responses]] · [[dsar-and-data-deletion]] · [[adtt-interaction-taint-tracker-detection]]
