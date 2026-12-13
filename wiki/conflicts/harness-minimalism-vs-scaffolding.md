# Conflict: minimal "decide-nothing" harness vs scaffolding-heavy harness design

**Status:** OPEN — Freehand reports that stripping prompt, tools and threshold compaction beats first-party harnesses on frontier models, while existing wiki pages treat added scaffolding as the next lever; the evidence types differ and the proposed reconciling axis (model capability tier) is not yet mapped (2026-12-06).

Freehand (self-reported, collect-but-confirm) finds +5.1 pp at 49% lower cost from removing harness decisions on frontier models, and a reversal on lower-tier models. The wiki's scaffolding positions are mostly abstract or prescriptive rather than head-to-head measurements.

## Position A — Freehand: decide nothing for frontier models

From [[patterns/freehand-minimal-harness]]: one bash tool, a ~200-word descriptive prompt, an editable transcript and a status meter beat Codex, Claude Code and Gemini CLI in 11 of 11 settings. Restoring Codex's prompt and tools costs 2.5-3.8 pp and +53-68% cost; model-driven context editing matches 90% auto-compaction at lower cost. Pi, mini-swe-agent (when not constrained by a fixed template) and Anthropic's fold-subagents move point the same direction ([[patterns/fold-subagents-into-main-loop]]).

## Position B — existing wiki: scaffolding and system-layer design matter

- [[patterns/harness-scaling-position]]: system-layer design (context governance, dynamic skill routing) is the next bottleneck after model scaling. Abstract position, not empirical.
- [[patterns/effective-harnesses]]: prescriptive initializer and progress-file scaffolding; compaction alone is not sufficient.
- [[patterns/agentic-harness-engineering]]: machine-evolved components lift scores (though adding a system prompt alone gave -2.3 pp, consistent with Freehand).
- [[patterns/harness-design-space]]: curated tool layers and heavy presets are the deployed norm.

## Working position

- Likely a regime difference: Freehand's own TB4 results reverse for GPT-6 Sol, Claude Sonnet 5.5 and DeepSeek V4.1 Flash (+11.0 pp pooled reversal; GPT family borderline).
- Evidence types differ: head-to-head performance (A) vs survey, position and prescription (B). No page in B tests a minimal baseline.
- Frontier models are post-trained on first-party harnesses, which could bias either way; the crossover point is unmapped.
- Related tension, not a contradiction: [[evaluation/shellbench]] and [[evaluation/agents-last-exam]] say model gap exceeds harness gap; Freehand shows large harness effects within a model.

**Proposed reconciling axis:** model capability tier (plus horizon length). Minimal for frontier models, scaffolded for weaker ones.

Resolution rule: escalate to curator ruling when (a) an independent replication of Freehand or a head-to-head with a scaffolded harness at matched capability appears, or (b) the crossover point is measured. Until then, advise: scaffold by model tier, and treat Freehand numbers as directional.

## New evidence (2026-12-13)

- **[[evaluation/harnesstax]]** (arXiv 2612.05657, controlled, 8 models): with success tests paired by task, harnesses differ detectably on success in 2 of 72 comparisons (0 after correction) and on cost in 51 of 72. Minimal Pi sits on the cost-success frontier but is not always cheaper. This agrees with Position A on cost and does **not** reproduce large success gains from minimalism. Harnesses and models differ from Freehand's, and the test has about 50% power for a 10 pp gap, so it is not an independent replication.
- **[[patterns/harness-anti-patterns]]** (Anthropic, vendor, toy benchmark): forced verification, per-call review and forced delegation added 23-89% cost on frontier Claude models without accuracy gain. Same direction as Position A, and from the model vendor.

Status stays **OPEN**: neither source measures the crossover by capability tier. The cost side of Position A is now better supported than the success side.

## Source

- `raw/research/weekly-2026-12-06/04-freehand.md`
- `raw/research/weekly-2026-12-13/03-harnesstax.md`
- `raw/research/weekly-2026-12-13/01-unhobbling-agent-harnesses.md`

## Related

- [[patterns/freehand-minimal-harness]] — Position A
- [[patterns/harness-scaling-position]] — Position B
- [[patterns/effective-harnesses]] — Position B
- [[patterns/harness-design-space]] — survey context
- [[patterns/agentic-harness-engineering]] — evolved components
