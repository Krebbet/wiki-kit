# RSI-Exam 1.0

Benchmark (arXiv:2612.12838, UNC and many institutions) of 80 tasks (35 public, 45 private) where an agent gets up to 12 h to improve a working research method, scored once on hidden inputs. Best of 19 model-harness systems averages 48.7/100 (starter = 0, reference = 60); every system loses score from visible to hidden data.

## Results
- GPT-6.2 Astra (Codex) 48.7, Claude Fable 5.2 47.2, Claude Opus 5.5 45.5; best open-weight Kimi K3.1 Pro 35.6.
- Visible-to-hidden relative drop 8.1-20.4% (mean 14.2%); smallest for Opus 5.5 (8.1%).
- Three repeats of one system: mean SD 0.08, though some tasks move >20 points.
- Score correlates more with cost (0.67) than output tokens (0.29).
- Top-5 vs bottom-5 systems (of 40 coded rollouts each) built a held-out selection eval 35 vs 9 times and checked run noise 30 vs 8, while trying a similar number of methods. Association only.
- Audit found no hidden-data reads or verifier edits.

## Caveats
- One harness per model. Reference anchor depends partly on the systems measured.
- Measures bounded artifact improvement by a fixed system, not self-modification.
- Code and public tasks claimed released; links not checked.

## Source
- `raw/research/weekly-2026-12-12/05-rsi-exam.md`
- https://arxiv.org/abs/2612.12838

## Related
- [[resolution-hypothesis]]
- [[evolutionary-search-eval-rigor]]
- [[ai-agents-open-ended-research]]
- [[self-evolving-agent-harness]]
- [[coevo-rsi]]
