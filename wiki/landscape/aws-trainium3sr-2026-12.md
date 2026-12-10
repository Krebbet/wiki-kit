# AWS Trainium3SR: SRAM decode chip, Ergo model, Trainium4 update (re:Invent week, ~2026-12-01)

Amazon announced Trainium3SR (limited preview, re:Invent week ~2026-12-01; capture undated), a disaggregated inference system: Trainium3 handles prefill, a new SRAM-based chip handles decode, over one scale-out network and one SDK. **Watch: the architecture bet is prefill/decode split with SRAM for decode; every performance number below is vendor-claimed, with no independent benchmark and no pricing.** Same post updates Trainium4 targets, Graviton5/Nitro v7, and Trainium adoption claims.

## Trainium3SR (vendor-stated, re:Invent week, ~2026-12-01)

- Design: Trainium3 for compute-bound prefill; a specialized SRAM-based chip for decode, which Amazon frames as memory-bandwidth-bound (weights re-read per token; HBM "limits" token rate). Amazon says SRAM "largely removes" the bottleneck.
- Integrated stack: two chips, one high-speed scale-out network, one SDK. Amazon claims whole-stack integration enables inference optimizations "in entirely new ways" (unspecified).
- Availability: limited preview as of re:Invent week, ~2026-12-01; more capacity "over the next few months". Amazon plans to optimize more Bedrock models for it over time, including partner models. No pricing, chip specs, SRAM capacity or power figures disclosed.
- Claimed "more power efficient": no number given.

## Ergo (vendor-stated, re:Invent week, ~2026-12-01)

- New Amazon agentic reasoning model for coding/software engineering, announced same day.
- Vendor-claimed: more than 400 output tokens/s on Trainium3 alone (Amazon says similar-capability models generally run at under half that); up to 2,200 tokens/s on Trainium3 + Trainium3SR, "nearly 5x" its "industry-leading" standard speed and "a record" for its class. No independent measurement; no quality benchmarks in the source.

## Trainium4 (vendor-stated, re:Invent week, ~2026-12-01)

- Announced December 2025 with goals of at least 6x compute and 4x memory bandwidth vs Trainium3. Amazon now says it is on track for 10x compute, 5x memory bandwidth, 2x memory capacity. Availability: second half of 2027.
- New quantization technique, Computed Permutation Trellis Coding (CPTC): claimed 3.5x KV-cache reduction in Amazon's testing with quality preserved. Unverified.
- Amazon says AI agents working alongside chip-design tools completed in about a week work that took engineers months, yielding a circuit nearly 30% more energy efficient (vendor-claimed). Agents ran on Trainium; design tools ran on Graviton.

## Adoption claims (vendor-stated, re:Invent week, ~2026-12-01)

- Custom silicon (Trainium, Graviton, Nitro) above a $25B annual revenue run rate in Q2 2026; triple-digit % YoY growth in Q3 2026.
- Trainium serves the majority of Amazon Bedrock traffic; nearly 80% of Fortune 100 use Trainium via Bedrock.
- Anthropic's Claude runs on more than 1 million Trainium2 chips; OpenAI has committed to 2 GW of Trainium capacity starting 2027.
- Customer claims: RunwayML Praxis-1 (world action model) at 104 ms robot action latency on Trainium3, exceeding real-time metrics by more than 30%; Odyssey-3 sustained more than 85% MFU in some compute-heavy parts and 3.5x price-performance from low-precision types. Both tuned with Annapurna Labs support.
- Neuron SDK integrates with PyTorch; Amazon claims switching needs minimal config changes and no rewrites.

## Graviton5 and Nitro v7 (vendor-stated, re:Invent week, ~2026-12-01)

- Six new Graviton5 instances. C9gn: up to 600 Gbps networking, "the fastest" for general computing in the cloud (claim). Others: up to 120 TB local storage or up to 3 TB memory.
- Nitro v7: up to 1.6 Tbps per card, 4x previous generation, 10x message rate; runs on fifth-generation EFA.
- Graviton: over 180,000 customers; Amazon claims about $11.8B customer savings since 2018. Supabase reports 38% better price-performance after migrating (customer claim via Amazon). Meta uses tens of millions of Graviton cores for its Muse agent workloads.
- Scale: more than 50,000 server racks manufactured per week; an AI chip installed about every 14 seconds (claims).

## Read

- Decode-on-SRAM is the notable architectural signal; compare to other inference-specialized silicon in [[ai-infrastructure-frontiers-2026]]. Treat 2,200 tokens/s as a best-case, preview-hardware number until measured externally.
- Trainium3SR is preview-only; Trainium4 is H2 2027. Neither is procurable at scale today.
- Context: Amazon's separate acquisition of Decart's optimization stack (signed 2026-11-23) targets Trainium cost-performance; see [[amazon-decart-2026-11]].

## Source

- Amazon, "Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements", https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip, captured 2026-12-09 (`raw/research/weekly-2026-12-09/05-trainium3sr.md`). Single vendor source; all figures vendor-claimed.

## Related

- [[ai-infrastructure-frontiers-2026]]
- [[amazon-decart-2026-11]]
- [[openai-jalapeno-chip-2026-06]]
- [[anthropic-claude-family]]
