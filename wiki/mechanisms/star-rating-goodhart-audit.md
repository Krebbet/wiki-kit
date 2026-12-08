# Star-rating Goodhart audit (contracted service networks)

Fire (arXiv 2612.04378, preprint) audits 135,372 Google reviews of Israeli garages and finds headline stars and an insurer's published scores hide much of the dissatisfaction found in detailed repair accounts. Review-burst patterns are consistent with solicitation, not proof of it.

## Method

Pooled mean, then equal weight per provider, then flags for superficial five-star reviews and bursts, then star-blind specificity tiers. Goodhart Distortion Index (GDI) = overall mean stars minus mean stars of detailed reviews. Bilingual lexicons and word counts; no model at inference.

## Findings

- 80.3% of 299 active garages score 9 or 10 on Harel's 1-10 quality score; correlation with detailed-review rating is weak (Spearman 0.28).
- Detailed reviews are 9.6% of the corpus; low-specificity five-star reviews 71.1%.
- GDI: Harel +0.67, Phoenix +0.67, Clal +0.83, comparison +0.57. On full rosters only Clal's difference from comparison is significant.
- Burst reviews are more often five-star (94.6% vs 75.7%). Direct effect on a displayed rating is small (+0.04 stars).
- Higher burst prevalence in insurer networks is **not conclusive** after volume adjustment (OR 1.48, CI 0.78-2.81).

## Limits

Single author, unreviewed, observational, one country and sector. Recall of the specificity classifier is low when reweighted to the corpus (37-53%). Comparison group differs in garage type. Code and labels promised on acceptance.

## Design input

*(editorial)* A per-provider overlay could show a specificity-filtered rating and burst flags beside the headline average. It needs review-history collection (terms-of-service risk not assessed) and the thresholds could be gamed once targeted.

## Source

- `raw/research/weekly-2026-12-07/03-star-rating-goodhart-audit.md` — https://arxiv.org/pdf/2612.04378 (academic preprint; trust medium).

## Related

- [[transparency-tools]]
- [[fakespot]]
- [[tools/fairfare]]
- [[possible-strategic-levers]]
