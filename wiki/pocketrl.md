# PocketRL: RLVR for a 7B model on one RTX 5090

arXiv:2611.37942 (DualverseAI; Chung, Du; 27 Nov 2026). Open RLVR codebase that trains a 7B model on one RTX 5090 (27B on four) by combining activation-fitted gradient compression (ActGRA) with BF16 weights plus a 4-bit rounding remainder. Claims 84% persistent-memory reduction (113 to 18 GiB at 7B) and a 7B run for $4.71. All numbers are self-reported and no independent reproduction exists (paper was 8 days old at capture).

## Method
- ActGRA: per linear layer, the gradient is projected onto a rank-r basis Q fitted to input activations via a Halko randomized range finder (one QR). S = GQ is computed without materialising G. Basis refit every 8 updates, first moment re-expressed in the new basis (as in Flora). Rank 128 on attention and MLP matrices.
- Optimizer: Adam variant with compressed first moment and [[logra]]'s RowAdam scalar-per-row second moment. No predicted-KL controller (worse with ActGRA: 65.9 vs 68.2 MATH-500).
- Quantized rounding remainder: weights stay BF16; rounding error is kept as a signed 4-bit count with stochastic rounding (2.5 bytes/weight; the 1.5B main runs use 8-bit). Training and inference share the same BF16 weights.
- Base RL: Dr. GRPO, constant LR 1e-6, 16 prompts x 8 responses.
- Retention theory: random basis keeps r/k of gradient norm; fitted basis is bounded via Halko Thm 9.1.

## Results
- Qwen2.5-Math-7B persistent memory: 113 GiB to 18 GiB; optimizer state 56.74 to 0.61 GiB.
- Cost, 100 RL steps: 7B on one 5090 takes 2.2 h / $1.40 vs next cheapest Oat at $6.42. 27B on 4x5090 costs $23.59 vs LoGRA on 8xH100 at $102.82; other codebases OOM at 27B on 8x5090. 7B on one H100: 1.8 h vs TRL 4.6 h. Costs use averaged rental quotes from 25 Nov 2026 (5090 at $0.645/h).
- Accuracy (avg@8, 6 math sets, 3 seeds): 7B ActGRA 43.0 (0.2) vs LoGRA 41.8 vs Dense 40.1; 1.5B 32.9 vs 32.5 vs 30.3. MATH-500 at 7B: 79.9 vs 77.6 vs 76.1. The authors hypothesise the low-rank restriction regularises against reward noise.
- Against released models from the same base: 7B mean 42.1 at $4.71 (released models mean $598). It is mid-pack, below Oat-Zero 45.0 and ExGRPO 45.2 and above PRIME-Zero 42.5 and SimpleRL-Zoo 41.1, but 11-18x cheaper.
- 27B (Qwen3.8-27B, 100 steps): MATH-500 80.85 to 94.3, six-set avg 47.9 to 64.7, $23.53, 9.1 h. There is no baseline RL run at 27B, so the gain is not attributable to ActGRA.
- Gradient retention at rank 128: ActGRA 45.5% vs random 7.3%. Swapping in a random basis drops MATH-500 68.2 to 55.4 (1.5B); dropping the remainder drops 69.05 to 60.9. Rank 32 vs 128: 67.7 vs 68.2. LR 1e-5 collapses. LoRA matches ActGRA on accuracy (68.8) but OOMs on one 5090 at 7B.

## Applicability and caveats
- Single-consumer-GPU RLVR research and budget post-training of 7B-27B models. The BF16 plus 4-bit remainder trick is orthogonal and reusable wherever low-LR BF16 updates underflow.
- Math only, Qwen family only. Costs depend on volatile rental prices, and released-model baseline costs are partly extrapolated.
- The 5090 class is assumed; peak at 7B is 22.5 GiB.
- Low-rank updates matching or beating dense supports the low-dimensional-update picture in [[reasonmaxxer]] and [[conflicts/sparse-policy-selection-vs-gradient-cancellation]].
- Mild tensions with [[logra]]: that page reports no benefit from refreshing projections and a necessary predicted-KL controller; PocketRL refits the basis and is stable without a controller. The basis type differs, so these are not direct conflicts.
- The core finding was produced by an autonomous agent on rStation, then human-verified and re-run by the authors, which is relevant to [[ai-agents-open-ended-research]].

## Reproducibility
Code is open (github.com/dualverse-ai/pocketrl). Three seeds (42, 7, 101), full hyperparameters, eval protocol (Thinker suite, 1,547 questions) and cost methodology are disclosed. Release of PocketRL-7B weights is not confirmed in the text. Training time is consistent across tables (500 updates at 7.3 h vs 2.2 h per 100 steps).

## Source
- `raw/research/weekly-2026-12-05/04-pocketrl.md`
- https://arxiv.org/abs/2611.37942

## Related
- [[logra]] - closest prior work; PocketRL swaps its random projection for an activation-fitted basis.
- [[eggroll]] - memory-efficient large-model RL (ES alternative).
- [[deletion-tuning]] - tiny-footprint parameter-efficient tuning.
- [[reasonmaxxer]] - low-rank sufficiency for RL gains.
- [[conflicts/sparse-policy-selection-vs-gradient-cancellation]]
- [[es-solution-coverage]] - another route to RL under limited memory.
- [[llamarl]] - RL infrastructure at the hyperscale end.
- [[spurious-rewards-rlvr]] - same Qwen2.5-Math-7B testbed and noisy-reward regularisation idea.
- [[ai-agents-open-ended-research]]
- [[argus-agentic-runtime]] - autonomous research platform analog.
