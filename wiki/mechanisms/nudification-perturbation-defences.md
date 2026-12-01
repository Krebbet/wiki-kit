# Adversarial image cloaks vs AI nudification (BODYBENCH)

Li, Abdel Magid et al. (Michigan / Princeton; arXiv 2611.31774) benchmark four protective-perturbation methods (PhotoGuard, DiffusionGuard, AdvPaint, DiffVax) against diffusion inpainting used for non-consensual intimate imagery. Strong protection appears essentially only when AdvPaint's protection mask exactly matches the attacker's mask. The authors conclude there is no deployable technical countermeasure.

## Findings

Setup: SD 1.5 Inpainting attacker, 648 synthetic adults; DefenseScore (higher is better) from an automated nudity detector plus skin ratio; unprotected baseline 0.489 on the body mask.

| Protection | exact body mask | body+context mask | dilated d=31 |
|---|---|---|---|
| Unprotected | 0.489 | 0.194 | 0.110 |
| AdvPaint (body) | 0.951 | 0.385 | 0.283 |
| PhotoGuard (body) | 0.328 | 0.190 | 0.124 |
| DiffusionGuard (body) | 0.420 | 0.257 | 0.206 |

- AdvPaint degrades sharply under dilation (0.739 / 0.457 / 0.283 at d=7/15/31) but stays above the unprotected baseline, despite the paper's broader "breaks all methods" framing.
- DiffVax reaches 0.725 on the body mask in a body+context variant, then falls to baseline levels under wider masks.
- PSNR (r=-0.16) and SSIM (r=-0.18) barely track DefenseScore, so prior evaluations on them do not support protection claims.

## Design implication

*(editorial)* Do not ship a nudification-protection promise on these methods. Reuse the checklist for any cloaking or poisoning claim: unknown attacker mask and preprocessing, harm-aligned metric, unprotected baseline. Platform, distribution and legal levers carry the weight meanwhile. Same pattern as [[mechanisms/face-cloak-evaluation-protocol]].

## Limits

One attacker model; synthetic subjects; no purification tested; no variance reported. Venue (NeurIPS 2026 datasets track) as printed, unverified. Code and dataset: github.com/gauchewy/BodyBench (existence checked by the scan, contents not run).

## Source

- `raw/research/weekly-2026-11-30/02-bodybench-nudification-defences.md` — https://arxiv.org/pdf/2611.31774 (academic; trust medium-high for the negative result within its setup).

## Related

- [[mechanisms/face-cloak-evaluation-protocol]]
- [[tools/seal-face-cloaking]]
- [[tools/nightshade-glaze]]
- [[mechanisms/obfuscation]]
- [[mechanisms/adversarial-data-poisoning]]
