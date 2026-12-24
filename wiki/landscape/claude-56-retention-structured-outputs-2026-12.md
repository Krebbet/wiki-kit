# Claude Opus 5.6: data retention and structured-outputs contract (2026-12)

Opus 5.6 (released 2026-12-21 per the weekly brief; the captures carry no release date) ships with ZDR for enterprise customers and 30-day retention for self-serve Claude Platform. Structured outputs are strongly enforced but not an absolute guarantee: a new `schema_enforcement_failed` stop reason exists for rare misses. Verdict for enterprise/ZDR buyers: buy, but parse only on `end_turn`/`tool_use` and build a retry path. HN and press framings (retention required; JSON guarantee removed; failed outputs billed) are only partly confirmed by the vendor captures, as detailed below.

## Data retention (vendor page, updated 2026-12-22)

- **No change** for Claude Free, Pro, Max or Ultra plans, including Claude Code.
- **ZDR available** for enterprise customers on the Claude Platform or via cloud platforms with an Anthropic or partner relationship.
- **Self-serve Claude Platform:** Opus 5.6 is available with retention. Data is stored 30 days by Anthropic or the cloud provider, then deleted, except in "limited cases" (not detailed in the capture).
- **No account team:** can apply for ZDR via the Verification Portal.
- **Enterprise Frontier Safeguards (EFS):** the customer encrypts and stores its own data; Anthropic's automated systems monitor it for abuse; neither Anthropic nor cloud-provider staff can access inputs and outputs. Anthropic recommends starting EFS, but states it is **not required** for Opus 5.6.
- Stated rationale: retention lets Anthropic catch attacks spread across sessions. Anthropic says it does not train on commercial customer data without explicit permission.

## Structured-outputs contract (docs troubleshooting page, captured 2026-12-23)

- Parse JSON only when `stop_reason` is `end_turn`; parse a strict tool's input only on `tool_use`. Any other stop reason: output may not match the schema.
- `max_tokens`: output can be short, empty or incomplete; budget about 2x expected output, because thinking tokens count.
- `refusal`: HTTP 200, billed for generated tokens, output may not match the schema.
- `schema_enforcement_failed`: "in rare cases" a response may not match; returned on models later than Claude 5.5. HTTP 200, `content` may be empty or JSON cut short, **billed for the response**. Docs say discard it, do not run its tool calls, resend from your own code; the SDK does not retry. On Bedrock it is a 400 error instead.
- Strict tool calls that fail to match are omitted along with later calls; streams may leave a block open.
- Values can be invented unless properties are required (nullable if input may lack them); optional properties can be skipped.

## Practitioner and secondary claims (not confirmed by captures)

- **HN item 51009951 (663 pts, 2026-12-22) and press: "retention required" for Opus 5.6.** Capture contradicts the strong form: ZDR is offered and EFS is "not required". The 30-day default for self-serve is confirmed.
- **"JSON guarantee removed."** Partly supported: the docs concede rare mismatches. The HN thread was not captured, and the capture does not say a prior guarantee was withdrawn.
- **"Bills failed outputs."** Confirmed narrowly: `schema_enforcement_failed` and `refusal` are billed. No refund or credit terms appear.

## Build-vs-buy read

Buy for ZDR-bound enterprises, but get ZDR through the account team or portal and start EFS paperwork before committing. Self-serve teams with a no-retention requirement should not use Opus 5.6 until approved. Budget retries as paid calls.

## Source

- `raw/research/weekly-2026-12-23/02-claude-opus-56-data-retention.md` (claude.com changelog, captured 2026-12-23, updated 2026-12-22)
- `raw/research/weekly-2026-12-23/03-claude-56-structured-outputs.md` (platform.claude.com docs, captured 2026-12-23)
- HN item 51009951 and press framing: as relayed in the brief; not captured.

## Related

[[llms/anthropic-claude-family]] [[landscape/claude-unified-enterprise-2026-10]] [[landscape/claude-ship-2026-11]] [[landscape/claude-fable-5-2-2026-11]]
