# Earendil

Vienna-based public benefit corporation behind **Pi**, an open-source, deliberately minimal LLM agent harness, and **Pi Roam**, an open-source multi-user "agentic OS" in public alpha (TechCrunch 2026-12-21). Monetizes via **Radius**, a paid inference/infrastructure service. $25M seed announced 2026-12-21 (USV, Accel, Balderton). **Tier:** startup. **Verdict: watch; credible vendor-neutral harness option to pilot, not yet a platform to standardize on.**

## What it does

- **Pi** (harness): supplies context and tools to an LLM. Built by Mario Zechner, who joined Earendil and brought Pi with him in 2026-04. Pitch is minimal core, high customizability.
- **Pi Durable** (2026-10): variant for long-running agents; CEO Colin Daymond Hanna claims 2.4M downloads/week (company claim, 2026-12).
- **Pi Roam** (public alpha, 2026-12-21): long-running agents accessed cooperatively and remotely by multiple users, with roles and permissions. Co-founder Armin Ronacher: an app that "can reprogram itself into other experiences" securely. Internal uses: issue-triage bot, ad hoc co-edited glyph editor.
- **Radius**: paid inference and related services. No pricing in source.

## Mechanism

Harness plus shared, permissioned runtime for persistent agents; software is spun up on demand and wound down. Role/permission model and sandboxing details are not disclosed in source.

## Licensing and business model

Pi is free and open source. Open-core-style split: free software, paid hosted infrastructure (Radius). USV's Fred Wilson compares it to MongoDB. Specific license terms for Pi/Pi Roam are not stated in source.

## Funding (2026-12-21)

$25M seed. TechCrunch says "led by USV, Accel, and Balderton" and also calls Wilson (USV) co-lead. Source names no single lead. Peter Steinberger (OpenClaw creator) is an angel.

## Market reception

- Databricks study (summer 2026) rated Pi among the most effective harnesses across LLMs; scores well on public harness benchmarks (per TechCrunch).
- Builders on Pi: DeepSeek, Cloudflare, Vercel, Hugging Face, OpenClaw; integrated by Microsoft, Salesforce, Nvidia, Adobe (per TechCrunch).
- Study cited (arXiv 2612.05657): Claude Code cost 2x Pi on the same coding tasks with the same model, with no significant success difference. Not independently checked.

## Build-vs-buy read

Use Pi where model optionality, transparency and token cost matter more than lab-tuned harness performance. Wilson concedes large buyers may "take a hit on performance" for control; whether a model does better in its own lab's harness is, per source, unsettled. Self-hosting escape hatch lowers lock-in risk. Roam is alpha: pilot, do not build on it.

## What's thin

- Single source (TechCrunch), partly company quotes; adoption numbers are self-reported.
- No Radius pricing, SLAs, or Roam security model.
- No licence text or Roam customer references; cited studies not read directly.

## Source

- `raw/research/weekly-2026-12-23/05-earendil-pi-roam.md`

## Related

- [[replit-cline-acquisition-2026-12]]
- [[microsoft-foundry-agent-harness-2026-09]]
- [[databricks]]
- [[cursor]]
