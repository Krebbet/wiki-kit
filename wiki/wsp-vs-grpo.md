# Weight-space programming vs GRPO: matched comparison

arXiv:2612.25872 (Ding et al., UTS). Agent-written weight edits mainly repair answer format and termination; they do not replace GRPO for reasoning post-training on 270M-4B base models.

## Method
- WSP as in [[weight-space-programming]] (Codex CLI + GPT-6 Astra, at most 50 forward calls) vs Dr. GRPO (rank-16 LoRA, KL to base, one epoch, one seed).
- Qwen2.5/3/3.5 and Gemma-3; GSM8K, MATH, BoolQ, ARC-Challenge; greedy, paired McNemar.
- Format-Content Split: strict gain = lenient-grader gain (content) + recovered correct-but-unparsed answers (format).

## Results
- Significant strict gains over base: GRPO 18/20 settings, WSP 12/20. GRPO significantly beats WSP in 13; the reverse in 1.
- On questions whose base answer already parsed: GRPO 12/20 significant gains, WSP 1/20.
- One or two embedding rows keep 57-99% of the gain in six ablated edits.
- Constrained decoding is not significantly different from WSP in seven small-Qwen settings.
- Cost per base model: GRPO $70-236, WSP $111-217 (list prices).

## Caveats
- One agent, one GRPO seed and recipe, models at most 4B. Lenient grader agreed with an LLM judge on 158/200 audited answers.
- Code and prompts stated as released (not checked); agent model is proprietary.

## Source
- `raw/research/weekly-2026-12-26/02-wsp-vs-grpo.md`
- https://arxiv.org/abs/2612.25872

## Related
- [[weight-space-programming]]
- [[deletion-tuning]]
- [[reasonmaxxer]]
- [[rlvr-incentivizes-reasoning]]
