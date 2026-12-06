# Event-log agentic search ("bitter lesson" for agent memory)

Hatchery's 2026-12-02 blog post (Arjun Kumar) argues that an agent given SQL and FTS5 search over its own immutable, un-summarised event log matches or beats specialised memory systems (Mem0, Supermemory, Graphon), and that the advantage grows with model strength, so compression should be deferred to query time. **Collect-but-confirm:** vendor blog from an agent-memory eval product, all numbers self-run and not peer-reviewed; the proposed L0/L1/L2 design is a proposal with no results. Captured 2026-12-06.

## Framing

- Memory is split into encode / consolidate / retrieve, each classed open-loop (fixed pipeline) or closed-loop (the agent decides).
- The post's table places: Compaction; Mastra (observer/reflector); Mem0 (per-turn fact vectors, top_k); Supermemory (batched extraction, temporal graph, background "dreaming"); Codex (idle rollout summaries in /memories linked to raw transcripts); Letta/Claude (markdown or git files, sleep/dreaming, agentic search); and "raw logs" (no encoding or consolidation, closed-loop FTS5+SQL).
- Theory: deferring compression avoids guessing future queries. Cites Letta's sleep-time compute result (offline precompute helps when queries are predictable; test-time compute wins otherwise).

## Mechanism tested

- No encoding or consolidation. The agent gets Tardigrade tools: `sessions_list/search/read/query` for cross-session benchmarks and `describe/search/query` over a single-session log.
- A "dreaming" arm (`wiki_*` tools; a dreamer agent writes wiki pages and an index after each task) is modelled on Anthropic's approach and serves as the consolidation comparator.
- Prompts were tuned on 20 BEAM-100K questions.

## Results (self-reported)

Benchmarks: DolphinBench, LongMemEval V1/V2, BEAM (100K to 10M tokens), Continual Learning Bench `database_exploration` (40 stateful SQL episodes with schema migration).

- DolphinBench leaderboard (GPT-5.6 Luna): raw log 85.7% at $4.73; Graphon 84.0% at $11.84; Mem0 70.7% at $96.21.
- LongMemEval V1: 94.6% (S), 92.2% (M). V2: 79.8% vs AgentRunbook-C 81.2% (grep over transcripts), i.e. slightly behind.
- Model-tier scaling on DolphinBench: 87.2% ($2.47) to 90.5% to 93.8% ($36.38). The Luna-to-Sol gain grows with context: +6.4 (BEAM-100K), +9.9 (1M), +13.8 (10M, 53.2% to 67.0%).
- CL Bench: raw logs lift mean reward 0.422 to 0.768 (Opus 5.5) and 0.282 to 0.727 (GPT-6.1 Terra).
- Dreaming-wiki ablation by model strength: helps weaker models (+0.227 Sonnet 5.5, +0.134 Haiku 5.5, +0.118 Luna) but roughly nothing on the strongest (+0.039 Sol, -0.004 Terra, -0.011 Opus 5.5). Reading: the consolidated wiki is a scaffold for weak models.

## Proposed design (no results)

Memory as a cache (materialised views, invalidated by contradicting events) plus an index (high "information scent" pointers, Codex-style hierarchy) over an immutable log (L0/L1/L2). The author draws an analogy to linear vs full attention.

## Limitations

- Leaderboard model name (GPT-5.6 Luna) differs from the models in the scaling runs (GPT-6 Luna); not obviously like-for-like.
- Competitor numbers look like leaderboard values, not re-runs.
- Cost/latency per query reported only as dollar totals; BEAM-10M tops out at 67%, and failure at larger scale is not discussed.
- The author concedes latency-sensitive applications may still want memory stores.
- Benchmark setup is published (github.com/clavia-labs/agent-memory-benchmarks), so replication is possible but not yet done by anyone else here.

## Relevance

Adds a vendor-run data point for the verbatim / no-index side of [[conflicts/verbatim-vs-extracted-memory]] and, more distinctively, a model-strength axis: consolidation helps weak models and is neutral for strong ones. This reads as a scope refinement (frontier models, agentic SQL search) rather than a refutation of extraction where budgets are tight ([[memory/evomembench]]). The L0/L1/L2 idea parallels the verbatim-first ladder in [[proposals/memory-system-architecture]].

## Source

- raw/research/weekly-2026-12-06/02-bitter-lesson-agent-memory.md
- Original: Hatchery, "The bitter lesson for agent memory" (Arjun Kumar, 2026-12-02); benchmarks at github.com/clavia-labs/agent-memory-benchmarks; Tardigrade docs at tardigrade.sh.

## Related

- [[conflicts/verbatim-vs-extracted-memory]] — the doctrinal conflict this extends (status OPEN).
- [[memory/mem0]] — named baseline (70.7% at $96.21, reported by a competitor).
- [[memory/supermemory]] — classified as open-loop extraction with background dreaming.
- [[memory/longmemeval]] — V1/V2 numbers claimed with raw-log search.
- [[memory/letta-memory-blocks]] — sleep-time compute cited as supporting evidence.
- [[memory/anthropic-memory-tool]] — dreaming approach referenced.
- [[memory/memory-architectures]] — write-manage-read taxonomy parallels the encode/consolidate/retrieve lens.
- [[memory/memory-evolution-survey]] — Storage/Reflection/Experience axis parallels dreaming-as-scaffold.
- [[memory/groupmembench]] — BM25-beats-extraction evidence.
- [[memory/evomembench]] — procedural regime where extraction retains lift.
- [[memory/raw-rag-baseline]] — nearby raw-store baseline.
- [[memory/agent-native-memory-system]] — verbatim raw storage beats extraction.
- [[evaluation/learn2play-bench]] — raw histories beat extracted memory on strong backbones only.
- [[patterns/direct-corpus-interaction]] — no-index agentic search analogue.
- [[proposals/memory-system-architecture]] — verbatim-first retrieval ladder.
