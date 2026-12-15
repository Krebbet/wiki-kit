# Just the Links

EFF's free, open-source browser extension (announced Dec 2026) that stops Google and Bing AI Overviews appearing by rewriting the search URL. A small "restore the missing opt-out" tool; individual action, no pooled or collective component.

## What it does

- Modifies Google or Bing URLs as the user searches; the stated goal is to leave the rest of the results page unchanged. Toggle in the toolbar popup.
- EFF's case against the workarounds it replaces: appending "-ai" or redirecting to Google's "Web" mode can change results (dropping AI-related links, inline image or map previews).
- Chrome, Firefox, and Safari on macOS and iOS.
- Managed-device settings can suppress the welcome page or disable the toggle that turns Overviews back on (aimed at libraries, schools, institutions).
- Code: https://github.com/EFForg/just-the-links (GPL-3.0; checked 2026-12-14, not part of the captured source).

## Limits and unknowns

- First-party launch post: no effectiveness test or install counts.
- The captured post does not give the URL parameter used, data handling, audit status, or Android support, nor whether it affects AI Mode or other AI features.
- A URL-level workaround lasts only while the search provider honours it *(synthesis)*.

## Policy asks (EFF)

Opt-outs built in by default; antitrust and interoperability law so users have more search alternatives.

## Source

- `raw/research/weekly-2026-12-14/01-eff-just-the-links.md`
  - **Origin:** EFF Deeplinks. **Audience:** search users, institutions, policymakers. **Purpose:** distribute the tool and argue for defaults and interoperability.
  - **Trust:** advocacy, first-party; reliable for intent and features, not for efficacy.

## Related

- [[privacy-badger]] — EFF's other consumer extension
- [[counter-power/adversarial-interoperability]] — client-side change to a platform's behaviour without its cooperation *(synthesis)*
- [[generative-search-brand-bias-audit]]
- [[regulatory/cma-google-search-portability]]
