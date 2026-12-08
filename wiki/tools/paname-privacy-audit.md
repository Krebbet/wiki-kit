# Paname (model privacy-audit library)

Paname is an MIT-licensed Python library from ANSSI, CNIL, Inria and PEReN for testing whether AI models leak training data, mainly by membership inference and data reconstruction (arXiv 2612.07943). The paper presents the tool and reports no performance evaluation.

## What it does

- Wrappers for local and remote API models; 14 membership-inference attacks; reconstruction against predictive, language and diffusion models; report generation.
- Aimed at researchers and organisations, including GDPR compliance self-assessment. Attribute inference and automated workflows are future work.
- The paper reports that EDPB Opinion 28/2024 says anonymity assessments of models should mostly include such leakage tests (Opinion not captured here).

## Limits

No benchmarks or error rates. Attack strength depends on access and auxiliary data. Membership inference gives a lower bound, so a failed attack does not show a model is anonymous. Repository (https://github.com/paname-lib) not inspected.

## Outsider use

*(editorial; not in the paper)* A watchdog could run black-box tests with members' own records and feed results into access requests or complaints, or ask a controller for the leakage tests behind an anonymity claim. Black-box attacks may be weak and API terms may forbid it.

## Source

- `raw/research/weekly-2026-12-07/04-paname-model-privacy-audit.md` — https://arxiv.org/pdf/2612.07943 (software paper, French public bodies; trust medium-high on description, low on effectiveness).

## Related

- [[dp-audit-methodology]]
- [[dsar-and-data-deletion]]
- [[barriers-to-evidence]]
- [[regulatory-responses]]
