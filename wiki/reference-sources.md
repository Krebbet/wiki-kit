# Reference Sources — Weekly Radar

Signal sources scanned by `/weekly-brief` for this wiki's domain (AI products / offerings, enterprise platforms, startup radar, market reception). Ordered by signal-to-noise. Not all scanned every week — each brief run picks a small high-signal subset.

This wiki's domain is **AI product landscape**, not ML-paper research. The kit-shipped `/weekly-brief` command templates signal hierarchy for a paper-focused wiki (alphaXiv, r/MachineLearning); the `## Scope`, `## Selection priority`, and `## Local conventions` sections below **override** those kit defaults for this wiki.

## Scope

**In scope:**

- Enterprise AI platforms — Databricks, Snowflake, Salesforce, hyperscaler AI (AWS Bedrock, Azure AI, Google Cloud / Gemini Enterprise, Oracle), OpenAI/Anthropic platform products.
- Startup AI offerings — vertical agents (procurement, medtech, legal, insurance), horizontal agents (coding, knowledge-work), agent infrastructure (observability, orchestration, inference), AGI-research labs shipping product or benchmark evidence.
- Funding announcements, M&A, major launches where they reveal landscape shifts.
- Practitioner adoption data — HN threads, G2 reviews, GitHub issue volume, Stack Overflow question volume, practitioner blogs.
- Build-vs-buy signal — pricing, deployment, customization, running costs, hard limits.
- Analyst / VC framings (a16z, Bessemer, Menlo, consultancy State-of-AI reports) — with **named skepticism** (portfolio disclosure, incentive alignment).
- Occasional ML research papers **only when load-bearing for a shipping product's claimed technique**.

**Out of scope:**

- Pure ML research without a shipping-product angle — arXiv trending, alphaXiv, paperswithcode leaderboards are default-skip.
- X / LinkedIn thought-leadership posts — default-discount unless they contain non-public specifics (e.g. a practitioner post-mortem with named customers).
- **Consumer-hardware AI products** — AI pins, smart glasses, standalone consumer AI devices. Explicitly excluded even when buzzy.
- Generic SaaS news without an AI-product-landscape angle.
- Regional-market news without supply-chain or geopolitical relevance.

## Selection priority

Overrides the kit default (which is paper-focused). Applied in order when picking ≤5 captures per weekly run:

1. **Multi-source cross-confirmation** — trade-press + HN + vendor-first-party ≫ single-source mention.
2. **Novel mechanism / new technique** — a shipping product or platform move with a genuinely new capability (harness architecture, control-plane primitive, integration pattern, agent governance model) outranks incremental volume or category-level funding. A novel-mechanism single-product launch beats the 47th vertical-agent seed round.
3. **Practitioner-verifiable > vendor-claimed** — HN / G2 / GitHub-issue-volume / practitioner-blog evidence outweighs a vendor launch post on the same topic.
4. **Conflict-load-bearing** — extends or resolves an open entry in `wiki/conflicts/*.md`; weight higher when it would upgrade a "watching" flag to "resolved."
5. **Landscape-level readthrough** — category-revealing funding / M&A (e.g. a hyperscaler-lab structured deal, a record valuation for a category) still counts, but secondary to novel-mechanism signal.
6. **Wiki-fit** — must match the Scope list above.

**Hard skip:** pure vendor-PR without independent corroboration; research-only papers with no shipping-product angle; consumer-hardware AI.

## Required briefing coverage

Independent of the ≤5-captures cap, every weekly brief **must** carry a scannable ledger of three sub-categories — even when individual items don't clear the novel-mechanism bar for full capture. The cap throttles deep-write work; this section is a roundup so the user sees the week's flow.

1. **New startups surfaced** — companies appearing for the first time on this wiki's radar (YC launches, seed/Series-A out-of-stealth, hyperscaler-spinout labs). Cap ~5/week.
2. **Funding & M&A** — rounds (Series-A and up), acquisitions, structured compute-equity deals. Cap ~5/week. Include round size, lead investor, post-money where disclosed.
3. **Product launches** — net-new products or material feature shipments from tracked platforms / startups. Cap ~5/week.

Each item: one line, format `**<entity>** — <fact> — <1-line significance>`. No multi-paragraph descriptions; if an item warrants depth it earns a full capture under the ≤5 rule instead.

**Why this section exists:** the captures filter is novel-mechanism-biased and silently discards the 47th vertical-agent seed round, but the user wants funding-flow and product-launch ambient awareness regardless. This roundup is the channel for that signal without polluting the captures cap.

## Local conventions

- **Voice:** terse, expert, facts-first, no hedging. Lead with the conclusion (buy / build / watch / avoid) when a question admits one, then the evidence.
- **Date every claim** about pricing, features, or adoption. Flag anything >6 months old as potentially stale.
- **Scare-quote vendor marketing adjectives** ("industry-leading", "state-of-the-art", "best-in-class") rather than repeating them. When evidence is thin, say it's thin — don't hedge.
- **Friction-surface outranks vendor marketing** — G2 reviews, HN threads, GitHub issues, Stack Overflow volume beat press releases on contested questions.
- **Bot-walled hosts** (see section below): if a source is needed from one of those, user downloads manually to `raw/research/<topic>/`; do not retry the capture script.
- **Cadence:** weekly **Sunday 7am America/Toronto** via the user's local cron (see Weekly sweep schedule). 7-day window by default; `--since` arg overrides.
- **Autonomous:** no human gate mid-run; the brief is the audit trail.
- **Don't commit.** Changes land uncommitted on the current branch; user commits on next login after reviewing the diff.
- **Kit-level learnings** (tool bugs, command gaps) → append to `master_notes.md` with `Status: open`. Don't harvest mid-run.

## Tier 1 — trade press (primary product / funding signal)

- **TechCrunch AI** — https://techcrunch.com/category/artificial-intelligence/ — funding announcements, product launches, enterprise moves. Solid signal-to-noise.
- **The Information — AI beat** — paywalled; capture whatever's accessible via RSS or excerpt.
- **Stratechery (Ben Thompson)** — strategy-level analysis of platform moves; paywalled.
- **VentureBeat — AI** — https://venturebeat.com/category/ai/ — product launches, enterprise deployments.
- **The Register — AI / Software** — practitioner-tone coverage of enterprise software moves; useful counter-signal to vendor PR.
- **CyberScoop** — security-primary trade press; first-pass reporting on agent/AI vulnerability disclosures and government cyber response (added 2026-09-30).

## Tier 2 — practitioner friction surface (ground truth)

- **Hacker News front page + "Ask HN" threads** — https://news.ycombinator.com/ — first-class ground-truth evidence per this wiki's `/research` authoritative-sources policy.
- **r/LocalLLaMA** — https://reddit.com/r/LocalLLaMA — practitioner use / model reception / deployment specifics.
- **r/MachineLearning** — adjacent signal; useful for when ML research crosses into product land.
- **G2 / Reddit / product-specific subreddits** — for offerings already profiled (e.g. r/Salesforce when tracking Agentforce adoption).
- **GitHub issues + Stack Overflow question volume** on tracked products — for real-usage / real-limitation signal.
- **claudeissues.com** — live tracker of anthropics/claude-code GitHub issues (open count, median time-to-close); surfaced 2026-08-19 as a concrete adoption-friction telemetry source, more direct than manually sampling the GitHub issue tracker.
- **air.security** (blog) — original-discoverer AI-agent supply-chain security research (The Story of Skills → SkillJacking → Plugin4Shell, 2026-09); surfaced 2026-09-23 as a higher-signal primary source than trade-press paraphrase for this wiki's recurring coding-agent-CVE thread — prefer capturing directly from here over a secondary write-up when a new disclosure in this series lands.
- **releasebot.io/updates/anthropic/claude-code** — per-version Claude Code changelog tracker; regression tracking (added 2026-10-07; aggregator, point to primary).
- **statusgator.com/services/anthropic/outage-history** — independent Anthropic outage history, avoids relying on vendor status page (added 2026-10-07).
- **Zenity Labs blog** — agent-security vendor research (e.g. SalesBleed, 2026-09); primary source for agent-platform vulnerabilities but vendor-interested, so check fix verification against the affected vendor.

## Tier 3 — analyst / VC thesis (framing, with skepticism)

- **a16z** — https://a16z.com/ai/ — CIO surveys, thesis posts. Skepticism applied: a16z is an OpenAI investor.
- **Bessemer Venture Partners — Atlas** — https://www.bvp.com/atlas/ — thematic roadmaps (e.g. AI Infrastructure Roadmap). Skepticism applied: portfolio companies named without per-company disclosure.
- **Menlo Ventures — Perspective** — https://menlovc.com/perspective/ — annual State of Enterprise GenAI report. Skepticism: Anthropic investor.
- **Deloitte / McKinsey / BCG — State of AI surveys** — macro adoption framing. Skepticism: consultancy pay-to-play + Gartner-style dynamics.
- **Andreessen / Benchmark / Sequoia podcast transcripts** — track for specific named companies.

## Tier 4 — startup signal

- **Y Combinator launch tweets / demo-day batch pages** — https://www.ycombinator.com/companies — batch-level signal.
- **Product Hunt AI category** — consumer / prosumer launches. Skew toward enterprise-adjacent; **consumer-hardware AI is out of scope** regardless.
- **Extruct AI / Crunchbase / PitchBook** — structured batch and funding data; paywalled in varying degrees.

## Tier 5 — vendor first-party (primary features / pricing)

- **Anthropic news / product pages** — https://www.anthropic.com/news
- **OpenAI blog** — https://openai.com/blog — JS-heavy; capture with `--js` or fall through to a third-party excerpt.
- **Google Cloud / AWS / Azure / Databricks / Snowflake blogs** — launch posts, pricing pages, changelogs.
- **Salesforce news / developer blog** — product launches, TDX announcements.

## Tier 6 — long-form / podcasts (deeper context)

- **Latent Space podcast** — https://latent.space/ — engineer-to-engineer depth on specific products.
- **Dwarkesh Patel podcast** — long-form founder / researcher interviews.
- **The Cognitive Revolution** — enterprise-tilted AI interviews.
- **Lenny's Newsletter** — product-management lens.

## Known bot-walled hosts

Hosts reproducibly block the capture scripts (logged in `master_notes.md`). When a source is needed from one of these, the user downloads manually via browser and drops the file into `raw/research/<topic>/`:

- **MDPI** — Akamai/edgesuite "Access Denied" on HTML and PDFs.
- **ScienceDirect** — Cloudflare IP-block.
- **McKinsey** — HTTP/2 protocol error on HTML, read-timeout on PDFs (reproducible).
- **GeekWire** — Cloudflare "Attention Required" (reproducible including with `--js`).
- **OpenAI blog** — JS-heavy, `networkidle` times out at 30s; try `--js` with a longer timeout, or use a third-party summary / excerpt.
- **Bloomberg** — "Are you a robot?" bot-check page on direct capture (reproducible, 2026-09-02). Workaround that worked: WebSearch for the story, then capture the same report via a syndication partner (e.g. `finance.yahoo.com/technology/ai/articles/...` — Yahoo Finance mirrors Bloomberg articles near-verbatim including the "(Bloomberg) --" byline) instead of retrying `bloomberg.com` directly.
- **Axios** — Cloudflare "Just a moment" challenge on direct capture (reproducible, 2026-09-30). Workaround that worked: find the same story via a syndication/aggregator (e.g. Dataconomy) instead of retrying axios.com.

## Weekly sweep schedule

`/weekly-brief` is configured to fire **Sunday 7am America/Toronto** (user's local timezone — crontab interprets as local, not UTC). The cron line in the user's crontab:

```
0 7 * * 0 cd /home/david/code/wiki-ai-offerings-trends && git checkout ai-offerings-trends-wiki && claude -p "/weekly-brief" >> /tmp/weekly-brief-cron.log 2>&1
```

`0 7 * * 0` = 07:00 Sunday. (The prior 2026-04-22 and 2026-04-23 runs fired on Wednesday and Thursday respectively as interactive runs, before the Sunday cadence was set.)

The `git checkout` step ensures the run lands on the intended weekly-brief branch even if the working tree was left on `main` after a `/harvest` or other operation.

## Additions (2026-10-14)
- **SEC EDGAR full-text search (Anthropic/OpenAI)** — catch a public S-1 flip for the Anthropic IPO.
- **Arena / LMArena leaderboard + Alignment Index** — practitioner-verifiable model reliability signal.
- **TechCrunch Disrupt (2026-10-13→15)** — launch/funding cluster; scan next window.

## Additions (2026-10-21)
- **aiagentstore.ai daily digest** — aggregator; lead-finding only, confirm every item with a primary.
- **Help Net Security, The Hacker News, eSecurityPlanet** — security sites with fast agent-security disclosure coverage.
- **Constellation Research** — enterprise vendor launch analysis (secondary; relays vendor statements).
- **Techzine** — enterprise platform coverage.

## Additions (2026-10-28)
- **aifunding.me weekly roundups** — funding tracker; lead-finding only, confirm every round with a primary or tier-1 press.
- **valueaddvc.com** — monthly funding roundups; lead-finding only, dates often unverified.
- **sessionwatcher.com** — outage aggregator; use to find incidents, then point to the vendor status page or primary.
- **erp.today** — SAP / enterprise-apps trade press; useful for SAP Joule and ERP-vendor agent launches.
- **Constellation Research** — already listed (2026-10-21); still used for enterprise vendor launch analysis.

## Additions (2026-11-04)
- **github.blog/changelog** — first-party Copilot/agent feature dates and policy details.
- **SiliconReport AI archive** (siliconreport.com/ai/archive) — weekly headline index; lead-finding only, confirm elsewhere.
- **havoptic.com** — coding-agent release tracker; aggregator, point to primary.
- **SecurityWeek, OODA Loop** — agent-security trade coverage.
- **Scan caveat:** search index was stale for Databricks/Snowflake/AWS/Google/Azure this window; open vendor newsrooms directly next run.

## Additions (2026-11-11)
- **snowflake.com/en/news/press-releases** — first-party press releases are directly capturable; use instead of aggregator relays.
- **claude.com/blog** — Anthropic product/admin posts (distinct from anthropic.com/news).
- **aiagentsdirectory.com daily briefs** — lead-finding only, M&A leads; confirm with a primary.
- **Scan caveat:** AWS, Azure, Databricks and OpenAI first-party items again not surfaced by search; open newsrooms directly next run.

## Additions (2026-11-18)
- **aiweekly.co/alerts** — fast funding/launch alerts; lead-finding only, confirm with a primary.
- **labs.cloudsecurityalliance.org** (CISO daily briefing) — agent/MCP vulnerability roundups; verify CVE IDs on NVD.
- **docs.databricks.com release notes** — first-party Databricks changelog (first Databricks primary to surface in weeks).
- **thenextweb.com** — reliably capturable funding/launch coverage.
- **Capture caveat:** a search-reported IBM URL returned an unrelated older watsonx page; confirm captured text mentions the event before ingest.
- **Scan caveat:** AWS/Azure first-party items still not surfaced; Ignite 2026 not yet indexed.

## Additions (2026-11-25)
- **help.openai.com ChatGPT release notes** — first-party OpenAI dates.
- **claude.com/resources/articles** — Anthropic product launch articles; directly capturable, may lack a date.
- **AWS What's New** (aws.amazon.com/about-aws/whats-new) — first-party AWS launches; domain-restricted search surfaces them.
- **docs.databricks.com/aws/en/release-notes/unity-gateway** — gateway and routing changes.
- **NVD API and CISA KEV** — verify CVE IDs and patch status before ingest.
- **Capture caveat:** a theregister.com article returned navigation only; use The Hacker News or CSA instead.
- **Cron caveat:** `poetry` is in `~/.local/bin`, which may be missing from PATH in unattended runs.

## Additions (2026-12-02)
- **developers.openai.com/api/docs (guides, deprecations, pricing)** — first-party OpenAI; migration guide captured directly with `--js`.
- **github.blog/changelog dated URLs** — directly capturable, short first-party items.
- **dealroom.co/news, buttondown AI-funding weeklies** — funding leads; snippet-only, confirm with a primary.
- **Capture caveat:** hpcwire.com returned a Cloudflare block page (Menlo report); `capture_url` detected it correctly.
- **Scan caveat:** all four scan agents found almost nothing dated inside the window; re:Invent 2026 not indexed. Open aws.amazon.com/about-aws/whats-new and vendor newsrooms directly next run.

## Additions (2026-12-09)
- **aboutamazon.com/news/aws** — first-party re:Invent posts, directly capturable but pages carry no publication date; date from SiliconANGLE or search.
- **dealroom.co/news** — capturable short funding items; dates also absent from capture text.
- **labs.cloudsecurityalliance.org daily PDFs** — best lead source for agent/MCP security items this window.
- **Scan caveat:** no first-party OpenAI/Anthropic/Google items surfaced again; open help.openai.com, claude.com/blog, status pages directly next run.

## Additions (2026-12-16)
- **status.openai.com, githubstatus.com, status.claude.com Atom feeds** — first-party incident data; the Claude and GitHub history pages render empty to fetchers.
- **github.com/openai/codex and anthropics/claude-code issues** — best limits and regression friction signal this window.
- **hn.algolia.com API with a date filter** — reliable in-window HN discovery.
- **socket.dev/blog** — first-party supply-chain research touching agent credentials.
- **Scan note:** opening first-party newsrooms directly fixed most of the earlier in-window gap (Azure and Salesforce newsrooms still unopened).

## Additions (2026-12-23)
- **claude.com/changelog** — first-party Anthropic policy/retention changes; directly capturable.
- **platform.claude.com/docs** — first-party API contract docs; directly capturable.
- **research.jfrog.com** — agent-skills supply-chain research (vendor-interested); directly capturable.
- **metr.org/blog** — independent agent-control and capability assessments.
- **Scan caveat:** Snowflake, Salesforce, Azure, Google Cloud, Oracle, SAP, ServiceNow newsrooms still returned nothing in-window via search; open directly next run. status.openai.com Atom feed failed to parse.
