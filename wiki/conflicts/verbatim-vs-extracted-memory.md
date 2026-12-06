# Conflict: Verbatim storage vs extracted-fact consolidation

**Status:** OPEN — empirical evidence is mixed and depends on regime (corpus scale, query type, retrieval metric vs end-to-end QA metric). *(2026-05-11: a third position — direct corpus interaction with **no separate index at all** — entered the conflict; see [Position 3](#position-3--no-index-direct-substrate-search-direct-corpus-interaction).)*

Two production memory libraries operating in the same family of [[memory-architectures]] (*retrieval-augmented memory stores*) have made directly opposing design commitments on whether to summarise / extract or store verbatim. A May 2026 academic paper has now added a third pole that questions whether a separate index is needed at all.

## Position 1 — Verbatim, never summarise: [[mempalace]]

From `CLAUDE.md` of the project: *"Verbatim always — Never summarize, paraphrase, or lossy-compress user data. The system searches the index and returns the original words. If a user said it, we store exactly what they said. This is the foundational promise."*

Mechanism: chunk transcripts into ~800-character drawers, store as ChromaDB documents, retrieve with cosine similarity over drawer text. The wings/rooms/halls structure is metadata-scoping over the verbatim corpus, not transformation. The closet layer (compact-pointer index) optionally adds extracted topic/entity keys but the headline benchmark path bypasses it.

**Argument for the position** (paraphrased from MISSION.md and CLAUDE.md): existing memory systems felt like *"large empty warehouses where you just dump huge amounts of info"*; LLM-mediated summarisation introduces drift and forgets the user's exact words; storing verbatim is the only way to honour the promise *"the system searches the index and returns the original words."* 100% recall is the design requirement.

**Reproducible evidence:** 96.6% R@5 on [[longmemeval]] in raw mode (verbatim drawers + ChromaDB cosine, no LLM, no API key) — independently reproduced by [@gizmax (issue #39)](https://github.com/MemPalace/mempalace/issues/39).

## Position 2 — Extract and consolidate: [[mem0]]

From the Mem0 paper (arXiv 2504.19413): two-phase incremental pipeline runs an LLM extraction function `φ(P) → Ω` on each new message pair, producing candidate facts; an update phase classifies each candidate against existing memories as ADD / UPDATE / DELETE / NOOP via function calling.

Mechanism: facts (not transcripts) are the unit of storage. Mem0g extends to a labelled directed graph `(V, E, L)` with entity nodes, relationship edges, and conflict-detection on relationship invalidation.

**Argument for the position** (from the paper): full-context approaches face a *"reasoning through irrelevant material"* problem — quality degrades, latency and cost inflate. Selective retrieval of consolidated facts maintains near-full-context answer quality at *91% lower p95 latency and >90% lower token cost* on LOCOMO. The mem0 token footprint is 1,764 retrieval tokens average vs 26,031 for full context.

**Reproducible evidence:** LOCOMO J = 66.88 base / 68.44 graph; full-context J = 72.90 (Mem0 trades ~6pp accuracy for the latency/cost reduction).

## Position 3 — No index, direct substrate search: [[direct-corpus-interaction]]

From "Beyond Semantic Similarity" (arXiv 2605.05242, May 2026): *no offline index at all.* The agent searches the raw corpus using terminal tools (`grep` / `rg` / `head` / `cat`), moving semantic interpretation downward into the LLM at query time.

Mechanism: bash-mediated traversal of raw files. No embedding model, no top-k API, no extracted facts. Both Position 1's "preserve original" commitment and Position 2's "extract for selection" mechanism are bypassed — there is nothing between the agent and the substrate.

**Argument for the position:** the bottleneck isn't the retriever, it's the *retrieval interface resolution*. Top-k similarity collapses the corpus into a fixed-format ranked list and silently filters out evidence that downstream reasoning cannot recover. Stronger models can extract better evidence from raw text than any retriever can pre-package.

**Reproducible evidence:** on BrowseComp-Plus with matched Sonnet 4.6 backbone, replacing Qwen3-Embedding-8B retrieval with DCI lifts accuracy 69.0 → 80.0 (+11 pp) **while reducing cost 29.4%**. +30.7 pp average over best retrieval-agent baseline on six knowledge-intensive QA benchmarks. Operates well in depth (within-document evidence isolation 48.4 vs 21.7) but poorly in breadth — at 200K docs cost more than doubles for −13.6 pp accuracy; at 400K docs accuracy falls to 37.5%.

**Limitation that bears on this conflict:** DCI is workspace-scale, not 10M-doc enterprise-scale, in its current form. Hybrid (cheap retriever to narrow then DCI within subset) is unexplored.

## What the [[longmemeval]] paper says

The ICLR 2025 LongMemEval paper, neutral on either project, recommends a **hybrid** at the index layer (§5.3): *"While using a flat index with the memory values themselves as the keys is a strong baseline, further expanding the keys with extracted user facts improves both memory recall (9.4% higher recall@k) and downstream question answering (5.4% higher accuracy)."*

That is: keep verbatim values, but enrich the keys with extracted facts. MemPalace's intended architecture (closets-as-keys → drawers-as-values) gestures at this hybrid; MemPalace's benchmarked configuration (raw ChromaDB over drawer text) does not. Mem0 inverts the hybrid — the extracted fact is both key and value.

## Reconciling axes *(synthesis — tentative)*

The conflict may be partially resolvable along one or more of these axes; the wiki has no empirical bridge yet.

| Axis | Verbatim wins when… | Extraction wins when… | No-index DCI wins when… |
|---|---|---|---|
| **Corpus scale** | Corpus fits comfortably in storage and retrieve-everything-then-rerank is feasible (≤ ~10M tokens) | Multi-year corpora where retrieve-all is infeasible; context-stuffing breaks down | Workspace / project-scale corpora (≤ ~100K docs) where the agent can traverse via tools without an index |
| **Query type** | "What did I say about X?" — exact-words questions, single-fact recall, citation grounding | Multi-session reasoning, knowledge updates, temporal inference across many fragments | Multi-hop QA where evidence must be located *within* a document, not just that the document was retrieved |
| **Trust budget** | User does not trust LLM to faithfully extract / summarise their words | User accepts faithful-summary tradeoff for 90% latency reduction | User accepts higher reasoning-tier model dependency for 11+ pp accuracy lift at 29% lower cost |
| **Metric** | Retrieval recall (`recall@k`) — verbatim is hard to beat at finding the relevant text | End-to-end QA accuracy — extracted facts already pre-digest the multi-step reasoning | Within-document **localisation** (DCI 48.4 vs retrieval 21.7) over coverage (DCI 28.0 vs 56.7) |
| **Index existence** | Index exists; values are verbatim text | Index exists; values *are* the extracted facts | **No index**; raw corpus is itself the queryable substrate |

These axes are speculative; the wiki does not yet have a benchmark that directly compares verbatim-MemPalace, extracted-Mem0, and no-index-DCI on the *same* metric across the *same* corpus scale.

**The "Index existence" axis** (added 2026-05-11) is the new structural axis introduced by Position 3. The earlier two positions both assume an index — they disagree on what to put *in* it. DCI questions whether the index needs to exist at all for capable agents on appropriately-sized corpora.

## The scale-ceiling argument *(claim to confirm)*

Third-party reviews of [[mempalace]] argue that verbatim-everything has a scale ceiling: a year of daily agent conversations produces ~10M tokens, at which point retrieve-everything-then-let-the-LLM-sort-it-out is no longer feasible and selective retrieval becomes mandatory. The verbatim camp's response (per `MISSION.md` and the `CLAUDE.md` design principles) is that the discipline is precisely about *preserving* the original words for audit and citation grounding, with retrieval quality as a downstream optimisation problem to be solved within the discipline rather than around it. No matched-scale benchmark currently arbitrates this.

## New data points — 2026-05-18

### (a) GroupMemBench: first matched-corpus empirical evidence for the verbatim/no-extraction side

[[memory/groupmembench]] (arXiv 2605.14498) is the first benchmark to compare extraction-based agent memory systems against a BM25 verbatim baseline on a matched corpus with controlled ingestion. Results (reported; collect-but-confirm): BM25 (~43.2% cross-domain accuracy, ~\$0 ingestion) strictly Pareto-dominates four of five extraction-based systems — Mem0 (~25.7%), MemGPT (~28.2%), A-Mem (~35.1%), GraphRAG (~20.6%). Extraction pipelines lose ~10–20pp absolute to BM25 on average. Only Hindsight (~46.0%) beats BM25.

This is load-bearing for Position 1 (verbatim) and Position 3 (no-index): both positions predict that extraction discards structural and lexical features that matter for retrieval; GroupMemBench's multi-party corpus (speaker identity, thread structure, coexisting beliefs) amplifies exactly those discarded features. The result fills the "no matched-scale benchmark" gap explicitly noted in the reconciling-axes table above.

Knowledge-Update sub-result: Mem0 collapses to ~4.67% vs BM25 ~25.23% — Mem0's extractor appends new statements alongside obsolete ones without speaker-conditioned consolidation, a regime it was not designed for. Caveat: GroupMemBench is multi-party; favorable Mem0 LOCOMO numbers come from a dyadic regime. The conflict is real but involves a regime shift, not a direct contradiction on the same corpus.

### (b) Memory-evolution survey: abstraction-depth framing axis

[[memory/memory-evolution-survey]] (arXiv 2605.06716) adds a third framing axis to this conflict. Its Storage → Reflection → Experience evolutionary taxonomy maps the conflict positions onto a cognitive-depth axis: **Storage = verbatim-fidelity pole** (Position 1), **Reflection = middle ground** (extraction + consolidation, Position 2), **Experience = full-abstraction pole** (cross-trajectory policy priors, not yet a named position in this conflict). [[memory/longmemeval]]'s hybrid recommendation (verbatim values + extracted-fact keys) sits at the Storage/Reflection boundary on this axis. The survey does not resolve the conflict but provides vocabulary for locating each position. The survey also cites evidence (Xiong et al. 2025, Srivastava and He 2025 — collect-but-confirm) that unrestricted memory expansion is detrimental, which is mild pressure against the pure Storage/verbatim pole.

**Status remains OPEN** — GroupMemBench strengthens Position 1/3 empirically on multi-party corpora; the regime dependency (dyadic vs multi-party) means the conflict is not closed, only better bounded.

### 2026-05-23: the doctrinal split as a Claude Code product choice

*Note: the following is illustrative — these instances confirm the axis exists as a product-level choice, not new empirical evidence. They do not change the conflict's status.*

The verbatim-vs-extract axis is now directly visible to practitioners as a choice between Claude Code memory plugins and tools. The positions map cleanly:

- **Extract pole:** [[mem0]] (concrete CC lifecycle hooks — Pre-Compaction, Task-Completed — are the "extraction at named events" doctrine in product form) and [[claude-mem]] (AI compress-and-inject: tool-usage observations are AI-compressed and injected at SessionStart and PreToolUse:Read).
- **Verbatim pole:** [[mempalace]] and mcp-knowledge-graph (verbatim entity/relation/observation triples stored and retrieved via keyword search, no extraction step).
- **A distinct third stance — user-authored structured notes:** Basic Memory stores human-written markdown notes in a structured schema, neither machine-extracted nor raw-trace capture. This sits orthogonally to the verbatim/extract axis: the *content* is authoritative (user-authored), but the representation is structured, and retrieval is index-mediated.

For the full practitioner landscape across these options, see [[claude-code-memory-ecosystem]]. Status remains OPEN; these product instances confirm the doctrinal axis has real-world traction but do not constitute a benchmark comparison.

### 2026-05-24: more open-source instances (illustrative, not new evidence)

*Note: as with the 2026-05-23 instances, these confirm the axis exists as a product choice; they add **no new matched-corpus evidence** and do not change the status.*

A wider scan of open-source agent-memory systems (`raw/research/oss-agent-memory/`) adds instances on both poles:

- **Extract pole (more instances):** [[graphiti]] (Zep's OSS core — LLM-extracted entities/relations carrying **bi-temporal** validity windows with automatic fact invalidation; a worked example of *automated conflict resolution* on this pole), [[cognee]] (graph+vector `cognify` transform), [[supermemory]] (fact extraction + static/dynamic user profiles + contradiction resolution; hosted engine), [[memori]] (LLM-extracted typed memory from agent *execution* + chat), and the official [[mcp-memory-server]] (the LLM decides what to write as atomic observations).
- **Verbatim-with-index pole:** [[claude-self-reflect]] indexes raw `~/.claude` conversation JSONL into a local vector store and returns full conversations verbatim — the same posture as MemPalace's raw mode. The **conversation-history indexers** `claude-conversation-search-mcp` (Tantivy/BM25) and `cowork-history` (SQLite FTS5 + macOS Spotlight) are pure-keyword verbatim instances of the same pattern (catalogued at [[claude-code-memory-ecosystem]]) — BM25/FTS over raw transcripts with no extraction step, structurally [[direct-corpus-interaction]]-adjacent.
- **The straddle made concrete:** claude-self-reflect ships *both* — verbatim base indexing **plus** an opt-in "AI Narratives" LLM-enrichment layer — demonstrating that verbatim and extract are composable layers, not a forced either/or.

**Metric-comparability hazard (recurring):** [[supermemory]] claims "#1 LongMemEval 81.6%" (end-to-end QA, self-graded via its own MemoryBench framework) while [[mempalace]] claims 96.6% LongMemEval (recall@5). Different metrics, different harnesses — **not rankable against each other**, exactly the trap the *Metric* row of the reconciling-axes table warns about.

**LoCoMo ranking flips by harness (2026-05-25):** the [[memori]] paper (arXiv 2603.19935) reports Zep at 79.09% overall on LoCoMo and Mem0 at 62.47% (Zep ≫ Mem0), with the competitor rows *borrowed from Du et al. 2025* rather than re-run. But [[mem0]]'s own LoCoMo table has Mem0 (J 66.88) marginally *ahead* of Zep (J 65.99). Same benchmark, two harnesses → not only different absolute numbers but a **reversed Mem0-vs-Zep winner.** This is the sharpest concrete case yet that cross-paper LoCoMo / LongMemEval rankings cannot be stacked; only matched-harness comparisons (same reader model, same retrieval budget, same judge) carry weight. The practical rule for the wiki: record each system's benchmark number *with its harness*, and never build a leaderboard across papers.

### 2026-05-25: EvoMemBench — extraction-failure on knowledge tasks, recovery on execution tasks

[[memory/evomembench]] (arXiv 2605.18421) benchmarks 15 agent-memory methods on a 2×2 axis: scope (in-episode / cross-episode) × content (knowledge-oriented / execution-oriented) across 6 datasets. All extraction-based methods use a DeepSeek-V3.2 backbone (a harness constraint — numbers are NOT comparable cross-backbone with GroupMemBench or LongMemEval; consistent with the recurring "record each number with its harness" rule).

**On KNOWLEDGE tasks**, EvoMemBench is the second independent empirical data point for the no-extraction / verbatim-first pole (after [[memory/groupmembench]]): long-context LLM baselines (Gemini-3-Flash ranks #1 overall) and BM25 beat or match extraction-based general long-term memory (Mem0, A-MEM, MemOS). On easy cross-episode knowledge, extraction methods trail even the no-memory DeepSeek-V3.2 baseline — e.g., Mem0 44.6% / A-MEM 43.8% vs no-memory 52.1%. On the hardest multi-hop FactConsolidation task, all memory methods collapse to 1–7% vs Gemini-3-Flash 58%. Token cost: memory-augmented methods use 2–5× the tokens of the no-memory baseline.

**Key nuance — EXECUTION tasks change the picture:** on execution-oriented tasks, procedural memory (ReasoningBank/AWM) and extraction-based methods ARE competitive or lead. The best memory method is +14.5 pp over the no-memory baseline at 16K context, shrinking to ~+8 pp at 128K. Memory helps most when context is tight; as context budgets grow, the extraction advantage erodes but does not vanish the way it does on knowledge tasks.

**Implication for this conflict:** EvoMemBench refines rather than simply reinforces the verbatim/no-extraction pole. The knowledge task evidence supports Position 1/3 on the same terms GroupMemBench does. But the execution task evidence shows that extraction-based methods retain meaningful lift for *procedural* memory at constrained budgets — a regime distinction the reconciling-axes table's "Query type" row was gesturing at but lacked direct evidence for. The conflict remains OPEN; the new data tightens the "when" rather than resolving the "who wins."

## Experience-learning evidence: Learn2Play Bench (2026-10)

[[evaluation/learn2play-bench]] (arXiv 2610.08215) tests cross-episode learning in 20 text games with hidden rules, a different regime from factual recall. With a **Kimi K3** backbone, MEMORY (complete raw interaction histories in the prompt) led all four metrics among the self-evolving methods (Max/Mean 63.3/48.0 vs Reflexion 61.6/40.4, ReasoningBank 59.9/40.1, AWM 56.1/37.0, EvoTest 62.4/48.0, NAIVE 54.7/31.9). The authors' account is that rules and strategies extracted early can freeze an incomplete understanding, while raw evidence lets earlier conclusions be revised (worked failure: a GEMFORGE rule forbidding combinations that would have succeeded).

**It is not a clean win for the verbatim pole.** With **Opus 5**, EvoTest (66.1 Max / 51.3 Mean) and Reflexion (64.8 / 48.8) beat MEMORY (60.9 / 48.2) on Max and Mean; with GPT-5 Mini, MEMORY has the best Mean but Reflexion the best Max. Only three backbones, three trials and one seed per game; method implementations are the authors' own (collect-but-confirm).

Two axes this adds to the reconciling-axes table above:

| Axis | Verbatim wins when... | Extraction/abstraction wins when... |
|---|---|---|
| **Task type: factual recall vs experience-based rule learning** | Learning requires revising hypotheses against evidence; premature rules can lock in wrong beliefs, so raw records are the safer substrate | The model can reliably induce correct rules from few episodes, and prompt budget makes replaying full history costly |
| **Backbone dependence** | Backbones (e.g., Kimi K3 here) that exploit long raw histories well | Backbones (e.g., Opus 5 here) whose reflections/rules are accurate enough to beat replay |

Related practical points from the paper: replaying full history per action is expensive (MEMORY input tokens about 2.3x a generic flexible harness), and a context-budget cutoff drops the oldest episodes, so MEMORY degrades on long horizons. The suggested synthesis, distilled rules kept as revisable hypotheses with links to the raw interactions behind them, is a hybrid in the spirit of [[longmemeval]]'s verbatim-values-plus-extracted-keys recommendation.

This is the third independent benchmark leaning toward raw/no-extraction on some regime (after [[memory/groupmembench]] and the knowledge-task half of [[memory/evomembench]]), but the backbone split means the conflict **stays OPEN**: it tightens the "when" rather than naming a winner.

## RAW-RAG matched-benchmark evidence (2026-10-25)

[[memory/raw-rag-baseline]] (arXiv 2610.30755) supplies the closest thing yet to the matched comparison this page says is missing: a naive raw-history baseline (256-token windows, dense retrieval, cross-encoder rerank, no LLM at write time) run against 12 agentic memory systems on LoCoMo, LongMemEval-S, MEME and MemoryAgentBench. Reported (author-run, collect-but-confirm): it ranks first in 6 of 7 benchmark-model settings, e.g. LoCoMo 89.07 vs [[mem0]] 66.88 (GPT-4o-mini). Adding atomic-fact extraction to it costs 19.62 points on MemoryAgentBench (summaries -5.81, graph expansion -5.78), and transformed stores on MEME stay 7.58-29.38 points below a raw-evidence control.

New reconciling axis: **coverage vs utilization.** Systems differ far more in whether sufficient evidence is retrieved (coverage 19-45%) than in using it (80-90%), and tracking questions need relations and dependency order, which lossy writes drop. Cost also separates the poles: about 12 min for RAW-RAG vs 2.9-8.8 h for memory-management systems on MEME.

Limits: the LongMemEval margin is 0.13 (a tie), Full-context beats RAW-RAG by about 20 points on DeepSeek MEME, MemMachine wins that setting, and scope is offline conversation benchmarks with no deletion/privacy or interactive settings. The comparison with Mem0's own LOCOMO claim (26% J gain over OpenAI memory, 92% lower p95 latency vs full context) is not like-for-like. Extends Position 1 evidence (alongside [[memory/groupmembench]] and [[memory/evomembench]]); **status remains OPEN.**

## Use-time format evidence: Forge Decision Context (2026-11-15, abstract-only)

[[memory/forge-decision-context]] (NeurIPS 2026 listing) reports that behavioral corrections are followed reliably when compiled into imperative RULE directives injected at decision points (95% compliance) but unreliably as raw retrieved text (55%). This is a *use-time format* argument, distinct from the storage-time extraction debate: it can coexist with verbatim-first storage if compilation happens at read/inject time. Self-built benchmark (71 scenarios), abstract-only; status stays OPEN.

## Agentic search over raw event logs (2026-12)

[[memory/event-log-agentic-search]] (Hatchery blog, 2026-12-02; vendor self-run, collect-but-confirm) reports that an agent running SQL/FTS5 over an immutable raw event log matches or beats Mem0 and Graphon on DolphinBench (85.7% at $4.73 vs Mem0 70.7% at $96.21) and scores 94.6% / 92.2% on LongMemEval V1 (V2 79.8%, slightly behind a grep baseline at 81.2%). Its new contribution is a **model-strength axis**: a consolidated "dreaming" wiki helps weaker models (+0.227 Sonnet 5.5, +0.134 Haiku 5.5) but is about neutral on the strongest (+0.039 to -0.011), and the raw-log advantage grows with model tier and context (Luna-to-Sol gain +6.4 at 100K to +13.8 at 10M tokens). Consolidation therefore looks like a scaffold for weaker readers, not a universal gain.

This is a scope refinement, not a refutation of extraction: the regime is frontier models with agentic tool use, not the budget-constrained setting where [[memory/evomembench]] finds extraction retaining lift. Caveats: leaderboard model names differ from scaling-run models, competitor numbers look borrowed, and the proposed L0/L1/L2 cache/index/log design has no results. **Status remains OPEN.**

## Status — why this is OPEN

A direct empirical comparison would require:
- Running all three approaches on the same corpus at multiple scales (e.g. 100k, 1M, 10M tokens).
- Reporting both retrieval recall and end-to-end QA accuracy on the same question set.
- Holding the LLM reader constant.

No such comparison exists in the captured sources. Until one does, the wiki keeps the three positions documented and recommends practitioners pick by corpus-scale and metric they actually care about. DCI's scale ceiling (degrades sharply above 200K docs) and Mem0's claimed scale advantage (multi-year corpora) suggest the three positions may end up partitioning the regime space rather than competing head-on.

## Source

- [[mempalace]] (and `raw/research/mempalace/01-readme.md`, `06-claude-md.md`, `02-mission.md` for the verbatim-discipline argument; `09-vectorize-review.md` for the scale-ceiling argument)
- [[mem0]] (and `raw/research/memory-management/07-04-mem0.md` for the extraction-discipline argument and LOCOMO numbers)
- [[longmemeval]] (and `raw/research/mempalace/11-longmemeval-paper.md` for the hybrid recommendation)
- [[direct-corpus-interaction]] (and `raw/research/weekly-2026-05-11/05-beyond-semantic-similarity.md` for the no-index argument and BrowseComp-Plus / multi-hop QA numbers)
- `raw/research/cc-memory-ecosystem/01-claude-mem-repo.md` — [[claude-mem]] as extract-pole CC plugin instance
- `raw/research/cc-memory-ecosystem/04-basic-memory-cc.md` — Basic Memory as the user-authored third stance
- `raw/research/cc-memory-ecosystem/05-mcp-knowledge-graph.md` — mcp-knowledge-graph as verbatim-pole CC plugin instance

## Gated consolidation note (2026-11-22, status stays OPEN)

[[memory/memoir]] (secondary-source, unverified) reports merging memories only after a judge confirms evidence preservation — a hybrid between extraction and verbatim storage. Baseline is bare cosine, not raw RAG, so it does not resolve the conflict.

**2026-11-29 update:** the primary paper (arXiv 2611.07631) is now captured. It compares against Mem0, Mem0g and Zep (baseline numbers apparently borrowed from published results), with mixed end-to-end accuracy by backbone, and still has no raw-history or standalone BM25 baseline. The conflict stays OPEN.

## Related

- [[memory-architectures]] — Positions 1 and 2 live in the *retrieval-augmented memory stores* family; Position 3 challenges the family-defining assumption that an index exists.
- [[mempalace]] — Position 1 (verbatim, with index).
- [[mem0]] — Position 2 (extracted, with index).
- [[direct-corpus-interaction]] — Position 3 (no index, direct substrate search).
- [[longmemeval]] — academic source recommending a *with-index* hybrid (verbatim values + fact-augmented keys); DCI sits at a different point on the new "Index existence" axis.
- [[generative-agents]] — historical antecedent of the extraction position (memory-stream summaries via the recency × importance × relevance scoring formula).
- [[memory/groupmembench]] — 2026-05-18 addition; first matched-corpus benchmark evidence for Position 1/3 (BM25 Pareto-dominates four of five extraction systems on multi-party corpora).
- [[memory/memory-evolution-survey]] — 2026-05-18 addition; Storage→Reflection→Experience axis locates each position on an abstraction-depth continuum.
- [[claude-code-memory-ecosystem]] — 2026-05-23 addition; practitioner landscape where the doctrinal split is visible as a product choice.
- [[claude-mem]] — 2026-05-23 addition; extract-pole CC community plugin (AI-compress, ChromaDB+SQLite).
- [[graphiti]] / [[cognee]] / [[supermemory]] / [[memori]] / [[mcp-memory-server]] — 2026-05-24; further extract-pole open-source instances (Graphiti adds bi-temporal automated conflict resolution; Memori extracts from agent execution). Illustrative, no new evidence.
- [[claude-self-reflect]] — 2026-05-24; verbatim-with-index instance (conversation-history indexer) that also ships an optional extract layer — the straddle made concrete.
- [[memory/evomembench]] — 2026-05-25; second independent empirical data point for no-extraction pole on knowledge tasks; first direct evidence that extraction-based methods retain lift on execution tasks at constrained context budgets — refines the conflict's "Query type" axis.
- [[evaluation/learn2play-bench]] - 2026-10; experience-learning benchmark where raw histories beat reflection/rule-extraction on Kimi K3 but not uniformly across backbones; adds task-type and backbone-dependence axes.
- [[memory/raw-rag-baseline]] - 2026-10-25; author-run matched-benchmark evidence for the verbatim pole (raw dense+rerank beats 12 memory systems in 6 of 7 settings; adding extraction hurts); adds coverage-vs-utilization axis.
- [[memory/event-log-agentic-search]] - 2026-12-06; vendor self-run evidence for raw-log agentic search; adds a model-strength axis (consolidation helps weak models, neutral on strong).
