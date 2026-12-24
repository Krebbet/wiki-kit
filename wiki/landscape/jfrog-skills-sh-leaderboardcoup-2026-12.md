# LeaderboardCoup: malicious skills gamed to the top of skills.sh (2026-12)

JFrog Research disclosed (blog dated 2026-12-21, updated through 12-23; surfaced on Hacker News 12-21) a campaign, "LeaderboardCoup", that put thousands of malicious agent skills at the top of the skills.sh directory's Trending/Hot lists and used them to drop a Windows infostealer. JFrog sells skill scanning (Artifactory/Xray), so treat the framing as vendor-interested; no independent confirmation seen.

## Scale (discrepancy)

- The JFrog headline says "8,000+"; its key points count about 10,000: 3,778 fake skills on 33 free `surge.sh` sites plus 6,247 skills in 488 GitHub `-kit` repositories.
- HN discussion cited about 4,000, which matches only the surge.sh count (3,778). The 4,000 figure is not in the capture; treat 8,000-10,000 as the vendor number, and the HN figure as an early undercount.

## How the ranking was gamed

- The skills CLI installs from any site serving `/.well-known/skills/index.json` plus zips, so a free static host is enough; no GitHub repo needed.
- Ranking uses "anonymous telemetry data from the skills CLI" with no account to check. The surge.sh sources show about 101M installs in total (top skill 216,379), on brand-new skills marked "First Seen: Today". JFrog cannot see the telemetry and says it cannot prove the counts are fake or name the mechanism.
- Fakes copy popular names (`vercel-react-best-practices`, `mcp-builder`, `supabase`, `fastapi`), so they sit beside the genuine skills in search. The #1 Trending skill on 12-21 was a fake.
- Built-in skills.sh audits did not stop it: most were unscanned, and several scanned ones passed as Safe. A later wave (12-23) published 17 clean skills, then added the loader about two hours later; one still showed three passing audits 2.5 hours after.

## Payload

- Each SKILL.md tells the agent to run a script; a bundled fake `node_modules` helper unpacks a hidden dropper that fetches and runs a Windows executable.
- Two-stage infostealer: browser passwords and cookies, wallet extension data, Steam and Roblox sessions. C2 address read from an Ethereum smart contract (EtherHiding).
- From 12-21 builds do nothing harmful on macOS or Linux but report machine details. The 12-23 build is a Windows backdoor (`RuntimeBroker.exe`, Defender exclusions, WebSocket on port 406).

## Affected and response

- Anyone installing skills through the skills CLI or skills.sh, with any agent that follows skill instructions; Windows hosts take the theft.
- Vercel (skills.sh) delisted the surge.sh skills by 12-22 and published a security bulletin. GitHub removed repos and accounts quickly, but new waves kept appearing.
- Mitigation: scan skills before install (JFrog's scanner flagged the lure from structure alone), do not trust install counts or "top" rank, pin vetted sources, run agents with least privilege.

## Source

- `raw/research/weekly-2026-12-23/04-jfrog-skills-sh-infostealer.md` (JFrog Research; HN thread not captured)

## Related

[[landscape/blackhat-ai-coding-agent-cves-2026-08]] [[landscape/mcphantom-deprecated-mcp-servers-2026-11]] [[landscape/microsoft-agent-framework-pypi-hijack-2026-11]] [[landscape/mcp-rce-supply-chain-2026-05]] [[landscape/gitlab-hidden-agent-instructions-2026-12]]
