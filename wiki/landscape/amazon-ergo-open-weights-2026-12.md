# Amazon Ergo: open-weights agentic model on Bedrock and Trainium3 (~2026-12-01)

Amazon announced Ergo around 2026-12-01 (capture undated; date per AWS re:Invent-week search snippets), an "agentic reasoning model" released as open weights (Amazon Ergo Open-Weights License) and served on Amazon Bedrock at $1/$3 per million input/output tokens. **Watch: first Amazon-first-party open-weights frontier-class entry; all performance claims below are vendor-reported and unverified.** Independent benchmarks and practitioner reception are not yet captured.

## Amazon states (vendor claims, ~2026-12-01)

- **Model:** mixture-of-experts transformer, 1.1T total parameters, 55B active per token.
- **Positioning:** "enterprise agent and software development work"; "one of the fastest and lowest-cost models available today".
- **Benchmarks (vendor-chosen, not independent):** "performs strongly" on DeepSWE, AutomationBench-AA, Terminal-Bench Science 0.1. Claims first among U.S. open-weights models on all seven coding benchmarks Amazon reports, first or second among all open-weights models it compares. Comparison set and scores are not in the capture.
- **Held-out internal tasks:** drawn from Amazon businesses (retail to chip design); Amazon says data was kept out of training and calls it "the most objective measure". Claims Ergo beats every open-weights model tested and the previous-generation proprietary models GPT-5.5 and Opus 4.8. Task set is not public; self-graded.
- **Per-task cost/speed:** on AI SWE, 14.3 minutes and $1.41 per task; "50% faster" than Kimi K3.1 Pro at about 10% lower cost.
- **Serving speed:** over 400 output tokens/s on Bedrock on AWS Trainium3 ("more than twice as fast as comparable models"; comparators unnamed). Price $1 / $3 per million input / output tokens.
- **Turbo mode:** Trainium3SR (Trainium3 plus an SRAM-based chip that takes over token-generation work) reaches 2,200 tokens/s, "nearly 5x" standard. Limited preview; pricing not announced.
- **Training:** infrastructure built in 11 months; pretrained on large GPU clusters on AWS, post-trained on mixed accelerators including Trainium. Claims 96% goodput, fault-tolerant, bitwise deterministic, no loss spikes in pretraining.
- **Compute efficiency (Amazon's estimate):** base model 19.6x as efficient as Kimi K2 Base on code, 5.9x on documents, measured as compute to reach a fixed loss (nats per byte) on two private held-out sets. Base-model code loss 0.1559 vs 0.1564 NPB for Kimi K3.1 Pro / Kimi K3; 0.0002 behind Kimi K3 on documents. Datasets are not public, so not reproducible.
- **Scaling ladder:** Amazon says its intermediate and largest models matched scaling-law predictions "almost exactly" across two orders of magnitude of compute.

## Availability and terms

- Weights: Hugging Face (Amazon-FMR/Ergo) under the Amazon Ergo Open-Weights License. Free; run, fine-tune, modify, redistribute and use commercially, subject to an acceptable use policy. Full license terms not captured; read before relying on "open".
- Bedrock: model card `amazon-ergo-1-0`. Zero data retention, no training on customer data, AWS Nitro System with "zero operator access"; Bedrock Guardrails optional.
- Kiro: Amazon states Ergo "will be available in Kiro today". The capture gives no tier or preview status, so it neither supports nor contradicts a claim of "experimental preview for paid tiers". Not recorded as a conflict; check the Kiro changelog directly.
- Self-hosting: Amazon places evaluation, safeguards and runtime controls on the customer.

## Safety

Amazon reports pre-release evaluation on harmful content, agentic behavior and privacy, plus third-party evaluation under its Frontier Model Safety Framework (offensive cyber, CBRN, loss of control, harmful manipulation). The AI Service Card is published; the Frontier Model Safety Report is "upcoming". No results in the capture.

## Open questions

- No independent benchmark or practitioner reports yet (as of 2026-12-09).
- Benchmark tables, comparator scores and the license's acceptable use policy are not in the capture.
- Trainium3SR availability and pricing unannounced.

## Source

- `raw/research/weekly-2026-12-09/02-amazon-ergo.md` (https://www.aboutamazon.com/amazon-ergo, captured 2026-12-09)

## Related

- [[amazon-decart-2026-11]]
- [[aws-bedrock-agentcore-june-2026]]
- [[llm-api-enterprise-share]]
- [[deepseek]]
