# MEMOIR — judge-gated consolidation + retrospective attribution

A training-free memory lifecycle for long-horizon agents (Anand, Raj, Jha, Saha; arXiv 2611.07631) that screens offline memory merges with LLM judges and updates retrieval priority after each query. The matched feedback gains are small (+1.50 pp evidence recall@5) and end-to-end QA results are mixed. Rewritten 2026-11-29 from the primary paper; the earlier secondary-sourced version wrongly said there was no Mem0/Zep comparison and no end-to-end accuracy.

## Mechanisms

- **Online scoring:** cosine, weighted by relevance and importance terms, plus BM25, an MMR diversity penalty and a UCB bonus for under-exposed memories (deployed recency weight 0).
- **Retrospective attribution:** support is estimated by unigram overlap between memory and answer; importance only increases. The deployed mode updates only when answer token confidence is ≥0.80; no reference answers needed.
- **Gated MERGE (every 8 queries):** applied only if judge vote ≥0.6, token coverage ≥0.45 and length ≤0.9 of sources; high-importance sources need unanimity; originals archived for rollback. An empirical screen, not a guarantee.
- Optional reversible SUPERSEDE (preliminary evaluation only).

## Results

| Comparison | Effect (evidence recall@5) |
|---|---|
| Full stack vs bare cosine (1,905 LoCoMo pairs) | +11.92 pp; descriptive composite, no statistics, includes BM25 |
| Verified self-feedback vs no-feedback hybrid (58.82%) | +1.50 pp (CI 0.41–2.59); multi-hop +7.17 |
| Oracle feedback vs same | +1.84 pp; multi-hop +8.05 |
| LongMemEval-S, feedback inactive, BM25 off | +0.20 pp (no-harm) |

- Consolidation (100 merges): recall 58.82%→59.08%, active store −1.42%, 0/100 audited losses (95% upper bound 2.95%; one 7B auditor); uncertified merge lost 18/100.
- End-to-end accuracy, Llama-3.1-70B: LoCoMo 58.70 vs LiCoMemory 62.99, Mem0 53.22, Zep 40.30; LongMemEval-S 81.20 vs LiCoMemory 69.20.
- End-to-end accuracy, GPT-4o-mini: much weaker. LoCoMo 41.23 vs Mem0 54.68 and MemOS 58.30; LongMemEval-S 52.50 vs LiCoMemory 73.80.

## Caveats

- Baseline numbers appear borrowed from published LiCoMemory results, not re-run.
- No standalone BM25 or raw-history dense+rerank baseline.
- Feedback and merge effects are never measured on answer accuracy.
- Internal inconsistencies (e.g. MMR λ 0.05 vs 0.1) and the appendix says the consolidation numbers cannot be regenerated from supplied files.
- Needs repeated queries over a shared store; confident wrong answers can reinforce bad memories.
- Code stated at github.com/AnandMayank/MEMOIR (contents not checked).

## Source

- `raw/research/weekly-2026-11-29/03-memoir-paper.md` — arXiv 2611.07631 (captured 2026-11-29). Primary.
- `raw/research/weekly-2026-11-22/03-memoir-agent-memory.md` — emergent.sh news summary (captured 2026-11-22). Secondary, superseded.

## Related

- [[conflicts/verbatim-vs-extracted-memory]] — gated merge as a hybrid stance
- [[memory/memory-architectures]] — usage-feedback lifecycle instance
- [[memory/mem0]] — compared in the paper's QA table
- [[memory/raw-rag-baseline]] — counterpoint evidence; MEMOIR does not compare
- [[memory/longmemeval]] — cold-start benchmark in the evaluation
- [[memory/agent-memory-gem]] — revision/forgetting operators parallel the merge gate
- [[memory/forge-decision-context]] — both revise how memory is surfaced at use time
