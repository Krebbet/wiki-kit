# Claude Ship — policy-gated PR review, fixing and approval

Anthropic's beta product (announced Nov 2026) that bundles the already-available Code Review with two new beta agents, PR Steward and Claude Approvals, to review, fix and, where a team's policy file allows, approve GitHub pull requests. **Vendor announcement:** mechanics are trustworthy, numbers are collect-but-confirm, and no evaluation of the approval agent is published in it.

## Components

| Component | Role |
|---|---|
| Code Review (GA) | Multi-lens review against the codebase; findings adversarially verified, categorized, posted to the PR. Quick / Standard / Deep set per repo. |
| PR Steward (beta) | Acts on failing CI, merge conflicts and review feedback. Designed not to approve or merge. Comments after every push with what changed and how to undo it; `@claude stop` halts it. |
| Claude Approvals (beta) | Applies an approval policy written as a file in the repo; may approve routine changes itself or require deeper human sign-off. Signals include Code Review findings and team-written natural-language classifiers ("a smarter CODEOWNERS file"). |

- Rollout advice: start Claude Approvals observe-only, then require its green light in branch protection.
- Claude Approvals activates when a connected repo has a policy file on its default branch; admins can turn it off.
- Developer path: `/ship` in Claude Code pushes, opens the PR, reviews it and works through feedback and checks.

## Availability and cost

Team and Enterprise plans, GitHub only. Not available with Zero Data Retention, the HIPAA configuration or customer-managed encryption keys. Token-billed: Claude Approvals has no base charge, but classifiers bill tokens and a policy that uses Claude's review triggers a billed review even in observe mode. No per-PR price given.

## Reported numbers (Anthropic-stated)

On the Claude Code team, where Claude review is one layer of a broader process, merged PRs more than doubled June–September while the reverted share fell by more than 40% (no baseline or method here; not attributable to Code Review alone).

## Not disclosed in the announcement

Policy syntax in text form, models used, false-approval and false-positive rates, protections against prompt injection through PR content, and whether a Claude approval satisfies GitHub required-reviewer rules.

## Relation to Anthropic's internal process

[[governance/claude-code-review-at-anthropic]] describes an internal tier table where low-risk changes need no human and an agent approval never fills a human slot. The product's policy-permitted agent approval is compatible with that if policy-approved changes are ones needing no human; the announcement does not say how an agent approval counts against human-reviewer requirements. *(synthesis)*

## Source

- `raw/research/weekly-2026-11-29/01-claude-ship.md` — claude.com/resources/articles/introducing-claude-ship (captured 2026-11-29). Vendor primary.

## Related

- [[governance/claude-code-review-at-anthropic]] — the internal process this productizes
- [[governance/anthropic-ai-native-sdlc]] — post-PR stage of the lifecycle
- [[governance/claude-code-auto-mode]] — same classifier-gated trust, applied at PR approval
- [[deployments/openai-symphony]] — contrast: 0% pre-merge human review in a greenfield experiment
- [[deployments/cursor-cloud-agents]] — PR-event-triggered agents
- [[deployments/devin-security-swarm]] — agentic review and remediation, security-specific
