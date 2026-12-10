# AWS Bedrock Gateway and Smart Routing (2026-12)

Around 2026-12-01 (re:Invent week; the capture itself is undated, date per SiliconANGLE and search snippets) AWS announced Amazon Bedrock Gateway (per-user/group/IAM-role dollar budgets enforced before a request reaches a model) and smart routing (per-request model selection within a model family), both in "gated preview". AWS claims 40-50% lower inference cost at "comparable" quality from smart routing, "based on early results"; this is a vendor number with no published methodology. AWS positions both as the in-platform alternative to a third-party gateway or self-built router.

## Bedrock Gateway (gated preview, ~2026-12-01)

- Dollar spend limit per user, group, or IAM role. Once the limit is hit, requests stop before reaching a model; Bedrock can alert the admin or stop all Bedrock spend in the associated account.
- Limit changes are recorded in AWS CloudTrail; each response shows remaining budget.
- Identity: Okta, Microsoft Entra ID, or AWS IAM; each request is tied to a user or application, so spend is attributable down to user and application.
- Admins can restrict which models each user or group may use.
- One gateway can be shared across multiple AWS accounts. AWS says it also supports models outside Bedrock (other providers, customer-hosted).
- AWS manages capacity, scaling and availability ("fully managed"); no infrastructure to operate.

## Smart routing (gated preview, ~2026-12-01)

- Evaluates each request on task complexity, per-model strengths, and the customer's cost/quality goals; sends harder tasks to larger frontier models and simpler ones to cheaper models within a family.
- Adoption: swap the model ID for a router ID. A test-run mode on real traffic shows which model would have been picked and the projected savings, with apps unchanged.
- Gated-preview model coverage: Anthropic and OpenAI only.
- Vendor-claimed: 40-50% lower cost vs always using the most capable model in the family (AWS, early results).
- Customer claims, all vendor-published: monday.com reports 57% average lower cost at matched quality on its internal benchmark (coding, document processing); Bundesliga reports a 35% service-cost cut with "same accuracy" by splitting simple and hard questions between models (a hand-built split, not smart routing).

## Context claims (AWS-stated)

- Bedrock: 300,000+ active customers as of 2026-10 (2.5x year over year); customer spend up more than 10x since the start of 2026, as of 2026-11. AWS calls it the "fastest-growing" multibillion-dollar service in its history. Self-reported.
- Framing: agents run in loops with unknown step counts, so inference spend is unpredictable and deployments stall without cost confidence.
- Content on Bedrock-hosted models is not shared with model providers for training (AWS statement).

## Build-vs-buy readthrough

AWS's pitch explicitly targets both build (running and securing a gateway every AI app depends on; rebuilding router logic at each model release or deprecation) and buy (another system to maintain). Bundling budget enforcement and routing into the inference platform removes the third-party gateway layer for AWS-centric shops, at the cost of coupling to Bedrock and, for now, to a gated preview limited to Anthropic and OpenAI models. Router quality and savings are unverified outside vendor and customer testimonials; test-run mode is the way to check on own traffic. Same cost-control direction as Google's "Smart Routing" claim in [[landscape/gemini-at-work-agent-2026-10]] and Notion's `Auto` router in [[landscape/agentic-compute-pricing-2026-04]].

## Source

- raw/research/weekly-2026-12-09/01-bedrock-gateway-smart-routing.md
- https://www.aboutamazon.com/news/aws/amazon-bedrock-gateway-smart-routing-reduced-ai-costs

## Related

- [[landscape/aws-bedrock-agentcore-june-2026]]
- [[landscape/agentic-compute-pricing-2026-04]]
- [[landscape/gemini-at-work-agent-2026-10]]
- [[landscape/stripe-openrouter-acquisition-2026-08]]
