# Analog IMC LLM read-noise threshold (simulation)

A pre-registered, simulation-only study (1 509 simulated chips, 568 conditions, seven unmodified 0.8-9B-parameter LLMs, five memory-technology presets) claims each LLM of 2B parameters or more has a sharp per-access read-noise threshold: GSM8K accuracy is flat below it and collapses above it. Unretrained checkpoints would survive analog in-memory computing (IMC) only if array read noise is low enough. No hardware is measured. FeFET read noise, the deciding parameter, is a bracketed literature estimate, not a measurement.

## Setup and boundary

- **Everything is simulated.** Simulated tile 256x256; weights quantised to cell precision (8x1 bits SRAM/CMOS, 2x4 bits FeFET/ReRAM/PCM); stuck cells, programming error, tile-gain variation, drift, DAC, additive per-access read noise on each tile's partial sum, one ADC per tile and column with reference frozen on 256 calibration prompts. All linear layers including the output head are analog; embeddings, normalisation and attention over the KV cache stay digital.
- **Read noise** (sigma_read) = random, per-access noise added each time the array is read, expressed here dimensionless relative to input norm. It differs from programming error, which is a static weight offset fixed at write time.
- **Only read noise is set from a literature survey.** Programming error, stuck-at rate, tile-gain spread and drift are the authors' estimates, unchecked against measurements.
- **Accuracy boundary:** GSM8K exact-match on 819 held-out problems, retained fraction R = A_analog / A_clean, inference only, mostly 3-5 chips per condition. Survive = R >= 0.9; degraded = 0.5 <= R < 0.9; fail = R < 0.5.

## Evidenced (in simulation)

- **Thresholds** (FeFET dose curve, one month after programming; x50 = sigma_read where R = 0.5): 1.50e-3 (Qwen3.5-2B), 2.67e-3 (4B), 2.84e-3 (9B), 4.98e-3 (Qwen2.5-7B), 2.84e-3 (Dream-7B), 6.13e-3 (LLaDA-8B). x90 (R = 0.9): 2.09e-3 (4B), 2.50e-3 (9B), 4.50e-3 (Qwen2.5-7B), 2.38e-3 (Dream-7B), 3.86e-3 (LLaDA-8B). Qwen3.5-0.8B never reaches R = 0.5; even with 8-bit weights and no device error it retains only 0.27.
- **Cliff steepness:** Qwen3.5-2B retains 0.77 at 1.25e-3 and 0.02 at twice that; Qwen2.5-7B retains 0.93, 0.47, 0.00 at 2.5, 5, 7.5e-3. Collapse spans a two- to three-fold rise in read noise.
- **Size buys tolerance only to about 4B parameters in SNR units:** SNR at x50 is 8.3 (2B), 4.1 (4B), 4.3 (9B), 3.3 (Qwen2.5-7B), 5.1 (Dream-7B), 2.9 (LLaDA-8B). Decoder class alone does not predict tolerance: Dream-7B is much less tolerant than its parent Qwen2.5-7B, confounded with 4-8x more noisy accesses per answer.
- **Survival map at sourced presets:** 19 of 20 conditions (models of 4B or more on SRAM, CMOS, ReRAM, FeFET) survive; Dream-7B on ReRAM is undetermined. At stress read noise (>= 1e-2 for FeFET/ReRAM/PCM) 21 of 21 conditions hit the accuracy floor.
- **Example R at one month, sourced:** Qwen3.5-9B 1.00 (0.98-1.01) SRAM, 0.98 (0.97-1.00) FeFET, 0.98 (0.96-0.99) ReRAM (2-bit cells sliced four ways, 8-bit DACs, frozen ADC references).
- **FeFET margin is thin:** sourced FeFET read noise is 1.74e-3; Qwen3.5-4B margin x90/sigma_read there is 1.20 (1.14-1.34), the smallest of any sourced verdict. If FeFET read noise sits at the top of its documented range, predicted R is 0.00-0.63 (FeFET) and 0.40-0.86 (ReRAM); no model of 4B or more survives.
- **Converters:** DAC knee (R = 0.5) at 5.9-6.8 bits across five models; 7-8 DAC bits and 5-8 ADC bits keep 90% of clean accuracy; at 6 DAC bits no model retains more than 0.68.
- **Ageing:** FeFET retention loss is about 2.2% scale factor after a month; 14 of 14 comparisons equivalent to fresh, with or without renormalisation. PCM read noise grows 1.65x after a month and 1.82x after a year even with renormalisation (sourced PCM 2.5e-3 to 4.1e-3); 0 of 14 comparisons equivalent to fresh after a month.
- **Silent failure:** at the cliff Qwen3.5-9B and Qwen2.5-7B still end 0.92 and 0.91 as many answers normally as clean while retaining 0.00 and 0.47 accuracy. A gibberish detector stops half the answers only at sigma_read 6.0-7.6e-3, 1.3-4.3x above x50. Output form cannot monitor an analog LLM.
- **Placement:** at sigma_read 2.5e-3 all-analog Qwen3.5-2B has R = 0.02; keeping MLPs digital raises it to 0.72 (0.68-0.76). Keeping Qwen3.5-4B full-attention layers digital (7% of analog parameters) raises R from 0.66 to 0.79.
- **Validation anchors:** simulator knee for Qwen2.5-7B agrees within 0.09 bit with AIHWKit-Lightning; reproduces a prior off-the-shelf result at 63.6% vs 58.5 +/- 8.1%.

## Claimed (device target, exploratory)

- Every model of 4B or more is predicted to retain R >= 0.9 if read noise one month after programming is at most 1.45-2.09e-3 (set by Qwen3.5-4B; x90 95% CI 1.99-2.34e-3).
- Documented read-noise ranges at one month (1e-3): SRAM/CMOS [0.20, 2.00], ReRAM [0.33, 3.30], FeFET [0.55, 5.50], PCM after a month of drift [2.80, 9.06]. The target covers 86-100% of the SRAM/CMOS range, the lower 64-80% of ReRAM, the lower 42-58% of FeFET and none of PCM (log scale). The FeFET and ReRAM "sourced" values are centres of bracketed ranges, not measurements; the authors say so. A measured per-access SNR exists only for charge-domain SRAM and one PCM chip.
- The dose curve classifies 37 of 42 above-floor conditions correctly vs 29 for a held-out shared SNR threshold (difference 8, 95% CI 1-15); vs an in-sample shared threshold 31 (difference 6, CI -1 to 13, unresolved). Declared after the data were in, not pre-registered; all 5 misses under-predict. The threshold is extrapolated from FeFET dose curves to other technologies.
- Chip disagreement monitor (exploratory): flags 72% (67-75%) of wrong answers at 95% specificity, at double the inference cost.
- Chip-to-chip spread is indistinguishable from re-read spread (median accuracy std 0.011 vs 0.010, p = 0.15), but the test has only 27% power at 0.010.

## Energy estimate (component model, not a chip measurement)

Authors estimate analog 102-386x lower energy per generated token than an A100 at small batch (total board energy, measured 1.03-45.2 J/token for clean models) with mid-range constants, and 20-73x with pessimistic ones. Modelled terms are dynamic only and omit static power, elementwise ops, interconnect, control and weight loading; the authors state each omission favours analog. 90-95% of modelled analog energy is digital KV-cache memory traffic; converters are 0.4-5%. Fabricated analog chips spend 35-62% of energy on omitted parts; at 35% the mid-range ratio would be 36-135x (exploratory). Holding the whole model in arrays needs about 1,700-1,900 chips of a published 64-core design. Treat 102-386x as an upper-bound component ratio, not a system claim; it is dominated by the assumed memory energy per bit.

## Boundary with the wiki's converter finding

The 0.4-5% converter share applies to modelled dynamic energy with attention kept digital. [[memristor-array-integration-gap]] records ADC/DAC above 70% of system power in memristor arrays. Different workload and scope, so this is a boundary difference, not a contradiction.

## Gaps and blockers

- Per-access read noise is the least documented parameter; no measured value for FeFET or ReRAM macros at LLM tile sizes. The decisive next step is a read-noise measurement on such a macro.
- Programming-error tolerance on realistic heavy-tailed LLM weights is untested; four registered hypotheses failed. Single primary benchmark (GSM8K). Pre-registration is self-registered. No independent reproduction reported; code and presets are released by the authors.
- PCM fails for most models after drift-driven read-noise growth that renormalisation does not fix.

## (synthesis)

The paper turns "does an LLM survive analog IMC" into a single measurable device number. For FeFET the margin to the 4B-model threshold is 1.20x on a bracket centre, so the verdict hinges on an unmeasured quantity. Maturity: simulation only, below single device on the ladder for this claim. No commercial signal.

## Source

- `raw/research/weekly-2026-12-10/04-llm-analog-imc-noise-threshold.md` — "Can LLMs Survive Analog In-Memory Computing Without Retraining?", https://arxiv.org/pdf/2612.13774 (arXiv 2612.13774). Pre-registered simulation study; code at github.com/AntonioFariaIPCA/analog-llm-survival. Energy appendix and later appendices were not read in full in the ingest summary.

## Related

- [[fefet-analog-imc]] — FeFET analog IMC, also simulation-only; this page supplies the LLM read-noise margin
- [[memristor-array-integration-gap]] — periphery and converter overhead; boundary difference noted above
- [[analog-training-nonidealities]] — hardware-aware training vs the training-free route studied here
- [[../chips/megatron-pcm-cim-soc]] — PCM compute-in-memory silicon; this study predicts PCM fails for most LLMs after drift
- [[3d-nand-analog-cim]] — measured analog CIM macro; no per-access read-noise figure to compare
- [[../snn/snn-energy-hardware-realistic]] — hardware-realistic energy accounting
- [[../conflicts/snn-energy-payoff]] — component-estimate vs total-board-energy dispute pattern
- [[../viability-ledger]]
- [[../weekly-briefs/2026-12-10]] — brought in by the 2026-12-10 weekly sweep
