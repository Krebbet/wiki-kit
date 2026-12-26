# Why Do So Few Tokens Suffice for On-Policy Distillation? (NormProxy)

He, Su, Lv, Yang and Jiang (Alibaba Qwen BU, arXiv:2612.40441) show that in sampled-token on-policy distillation (OPD) a few high-gradient-norm tokens carry most of the net full-OPD gradient (top 5% by norm: over 90%), and select them without per-token backprop using NormProxy. At a 1% budget NormProxy rivals full OPD's final score on math, code and function calling. Single preprint, one teacher-student pair per task, no seeds or variance reported.

## Method

Advantage $A_t = \log p_T(t) - \log p_S(t)$ (stop-gradient) on the sampled token; loss $-\frac{A_t}{N}\log p_{S,\theta}(y_t|s_t)$. Token contribution to the full response gradient $G$ and net projection of a subset $S$:

$$c_t = \frac{\langle g_t, G\rangle}{\|G\|^2}, \qquad C(S) = \sum_{t\in S} c_t$$

The logit gradient is $-\frac{A_t}{N}(e_{y_t} - p_S(\cdot|s_t))$, so its $\ell_1$ norm gives the score

$$q_t = |A_t|\,(1 - p_S(t))$$

Top-$q$ tokens per batch keep their signed advantage and their $1/N$ weight. Teacher probabilities still need the OPD forward passes.

## Findings

- ~90% of tokens have gradient norm below 1% of $\|G\|$. Larger gradients align better with $G$.
- At 5% budget NormProxy recovers 84.1-96.1% of the top-norm tokens and 87.4-99.4% of net projection.
- NormProxy ranks first in mean Macro at Top1 (one token per batch) and 0.1% on all three tasks. At 50%, every selector including Random is within ~1 point of full OPD.

| Final Macro | Full OPD | Random 1% | NormProxy 1% |
|---|---|---|---|
| Math | 51.90 | 52.57 | 53.91 |
| Code | 68.49 | 65.08 | 67.92 |
| Function calling | 76.15 | 60.76 | 76.26 |

Training-mean scores stay slightly below full OPD (51.34 vs 52.68; 65.49 vs 66.65; 74.98 vs 75.48).

**NormProxy factor ablation** (Table 2, 0.1% budget, final / mean):

| Task | $\lvert A\rvert$ only | $1-p_S$ only | NormProxy |
|---|---|---|---|
| Math | 48.38 / 48.67 | 50.19 / 49.25 | 51.14 / 50.37 |
| Code | 66.82 / 62.89 | 64.02 / 61.72 | 68.33 / 64.19 |
| Function calling | 75.18 / 73.49 | 72.75 / 72.88 | 75.26 / 73.84 |

**Update decomposition.** Splitting each sparse AdamW update into parts parallel and orthogonal to the full-OPD update: parallel-only never loses more than 0.80 mean-Macro points (18 method-task comparisons); orthogonal-only stays near initial on code and falls below initial in 11/12 math and function-calling runs. Selector gains are mostly the full-OPD direction, not a different route. The decomposition needs the full update, so it is diagnostic only.

**What the key tokens are.** Early in the response (first third: 37.9% math, 42.2% code, 54.5% function calling); over-represented in math strategy selection (22.5% of top-5% vs 14.2% of all), code planning (47.1% vs 32.9%) and tool-call delimiters (62.4% vs 21.7%; falls to ~43-46% later in training); mean student entropy several times the task mean. Descriptive, not causal.

## Conclusion and limitations (authors)

Sparse selectors tend to overlap with NormProxy and preserve the full-OPD direction; their gains come mainly from the component parallel to it. Stated limitations: one teacher-student pair per task (dependence on the capability gap untested); selection happens only after all responses in a batch are generated, so a smaller budget does not necessarily shorten training.

## Caveats (reader)

- Random at 1% already beats full OPD's final math score, so math final-score differences of this size look like noise.
- Small competition-math pool (90 problems across AIME and HMMT).
- Selector/NormProxy overlap evidence is correlational (above Random in 44/60 comparisons).
- **Tension with [[ier-gradient-reliability-opd]].** Here IER alone at 0.1% reaches 40.39 final Math Macro vs 51.90 for full OPD (62.98 vs 68.49 code; 74.94 vs 76.15 function calling), whereas that page reports IER alone approaching or exceeding full OPD at 0.1% on its Qwen3 pair. Protocols differ (per-batch quota, per-response minimum removed, $1/N$ loss weight, different pairs and benchmarks).
- No single-sample, transfer or compositionality test. Token-level supervision efficiency only.

## Relation to the wiki

- [[opsa-teacher-free-self-adaptation]] — OPSA finds high-log-prob sampled tokens contribute nothing. The $(1-p_S)$ factor makes that expected from logit-gradient size alone; it does not by itself show the teacher is dispensable ($A_t$ is still teacher-supplied). See [[../../conflicts/opsa-vs-opd-pattern-transfer]].
- [[scout-opd-student-capability]] — also a very small set of high-entropy positions.
- [[mopd-gradient-diagnosis]] — AdamW and averaging effects on OPD gradients.
- [[gift-gradient-informed-filtering]] — gradient-component decomposition for filtering.
- [[agentic-opd-react-patterns]] — token-selection rule comparison.
- [[../rlvr-mechanics/high-entropy-minority-tokens]] — RLVR counterpart.

## Source

- `raw/research/weekly-2026-12-25/05-sparse-opd-gradient-analysis.md` — https://arxiv.org/abs/2612.40441 (HTML capture, truncated in Section 6, equations stripped)
- `raw/research/weekly-2026-12-25/05-sparse-opd-gradient-analysis.pdftotext.txt` — `pdftotext -layout` of https://arxiv.org/pdf/2612.40441 (full paper; used for equations, Table 2, limitations, conclusion)

## Related

- [[_overview]] — theme overview.
- [[ier-gradient-reliability-opd]], [[opsa-teacher-free-self-adaptation]], [[scout-opd-student-capability]], [[mopd-gradient-diagnosis]], [[gift-gradient-informed-filtering]], [[agentic-opd-react-patterns]]
- [[../rlvr-mechanics/high-entropy-minority-tokens]]
- [[../../conflicts/opsa-vs-opd-pattern-transfer]]
- [[../weekly-briefs/2026-12-25]] — brought in by the 2026-12-25 weekly sweep
