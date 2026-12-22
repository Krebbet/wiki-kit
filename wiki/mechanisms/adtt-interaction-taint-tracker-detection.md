# ADTT: Interaction-Triggered Tracker Detection

ADTT (UNIST / Korea University, arXiv 2612.30492) combines simulated user interactions with browser-level dynamic taint tracking to find advertising/tracking (ATS) scripts hidden behind clicks and scrolls: 98.96% accuracy, and 1,282 confirmed trackers that eight filter lists missed (583 since incorporated, per the authors). Offline discovery upstream of list-based blockers; code released via an anonymous mirror.

## Finding

Tracking logic is fragmented across scripts (often cross-origin) that load only after interaction, so initial-load classifiers miss them.

- Interaction-triggered ATS scripts are 2.52× those loaded at page load; 67.15% of them are fragmented (16.36% at initial load).
- Existing ML blockers (AdGraph, WebGraph, AdFlush, AdCPG, NoT.js) lose ~11.87% recall on interaction-triggered scripts (70.57% vs 82.45%).
- Consent banner present on 812/1,799 sites; accepting loaded 3.17 ATS scripts on average vs 1.26 on banner-free sites.
- 26.74% of 23,231 ATS flows use implicit flows.

## Method

1. **Interaction scheduler:** ranks sequences (cap length 5) by JS-loading ratio over Tranco top-10K; top-20 sequences cover 91.3% of event handlers.
2. **Source identifier:** all 8,142 web APIs as taint sources, 23 curated sinks, 148,303 flows labelled with 8 filter lists; random forest + TreeSHAP yields 352 sources.
3. **ATS detector:** XGBoost over source-API combinations. Built on PanoptiChrome (V8 taint tracking), Black Widow, Selenium.

Results: 2K held-out sites, precision 97.62%, recall 95.35%. Top-12K crawl: 1,678 ATS scripts, 484 missed by lists. 1.26M new domains via CertStream (Mar–Apr 2026): 12,232 ATS scripts, 866 missed. 597 reports reviewed, 583 incorporated, 14 rejected (defunct domains / breakage risk).

## Limits

Offline only; misses behaviours gated on rare URL params or form submits; 9 false positives (benign stats scripts); 2.5% of sites bot-gated; mixed benign+tracking scripts not handled (breakage risk); filter-list labels are ground truth (manual review mitigates circularity). Preprint, peer-review status unknown.

## Artifacts

Anonymous mirror https://anonymous.4open.science/r/AdTT-D566 (instrumented browser, crawler, classifier, 352 taint sources, flow dataset, reproduction scripts). No permanent URL yet.

## Design inputs *(editorial)*

A collective crawl-and-report observatory could pair this with filter-list maintainers (EasyList, EasyPrivacy, uBlock/AdGuard lists); the 583-accepted pathway shows the reporting loop works. Crawlers need interaction simulation to measure consent effects ([[agentic-crawler-tracker-measurement]]).

## Source

- `raw/research/weekly-2026-12-21/03-adtt-tracker-taint.md` — Bae, Moon, Jeon, Wi. **Origin:** academic preprint. **Audience:** measurement researchers, filter-list maintainers. **Purpose:** proactive ATS discovery. **Trust:** high-medium.

## Related

[[privacy-badger]] · [[browser-fingerprinting]] · [[ubo-element-picker-uxss]] · [[mozilla-fingerprinting-in-the-wild]] · [[agentic-crawler-tracker-measurement]] · [[iab-gpp-consent-propagation]] · [[transparency-tools]] · [[reject-all-consent-noncompliance]] · [[obfuscation]]
