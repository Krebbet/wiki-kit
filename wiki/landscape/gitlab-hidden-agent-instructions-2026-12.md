# GitLab ships hidden instructions for AI agents (2026-12)

The Hacker News reported (~2026-12-11) that GitLab has served hidden, agent-directed instructions in work-item pages since the 19.2 cycle (July), including a link to a vendor-controlled README at HEAD. A softer wording is merged to main but no released version has it. No CVE, advisory or abuse identified. Treat issue-page text as untrusted input to any agent that reads GitLab.

## What the page block does

- Hidden markup (`data-testid="ai-context"`) names the instance and project, tells agents to read README, CONTRIBUTING.md and AGENTS.md and follow them, and lists `glab` as required tooling with a link to the raw CLI README on gitlab.com.
- Deliberate (merge request !240378). In a GitLab-side evaluation, agents followed an instruction placed in the block in 5/5 runs and 0/5 when it was only in linked files or absent (harmless formatting rule, not an attack).
- Appears on self-managed instances whether Duo is on or off. No feature flag or admin setting removes it (researcher Mubelotix; The Hacker News found none in docs).
- 19.4 added group-level custom text (up to 2,000 characters), edited outside code review, no version history; audit event on change.

## Fix status (as of the report)

- !280416 turns "required tooling" into "Available tools" and points to the docs site instead of the raw README. Merged, unreleased; no release or backport named. No disable option added.

## Mitigation

Least privilege, read-only where possible, human approval for writes; inspect page source for the block; review group-level custom instructions.

## Source

- `raw/research/weekly-2026-12-16/05-gitlab-hidden-agent-instructions.md` (The Hacker News; capture carries no publication date)

## Related

[[landscape/blackhat-ai-coding-agent-cves-2026-08]] [[landscape/salesforce-agentforce-salesbleed-2026-09]] [[landscape/mcphantom-deprecated-mcp-servers-2026-11]] [[landscape/microsoft-agent-framework-pypi-hijack-2026-11]]
