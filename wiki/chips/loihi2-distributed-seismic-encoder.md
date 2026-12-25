# Loihi 2 — SNN edge encoder for distributed seismic inversion

George Mason, Virginia Tech and UNC Chapel Hill (ICCAD '26; arXiv 2612.40014, 2026-12-23) replace the CNN edge encoder of a distributed seismic full-waveform-inversion (FWI) pipeline with an LIF SNN on a physical Loihi 2 board. Energy is **measured on silicon** against a Raspberry Pi 5 CNN, and the paper reports three boundaries: 9× at chip, 3.4× at complete node, 31× dynamic-only. **Lead with 3.4×.** The wiki's third primary Loihi 2 measurement, and the first to report the chip → host → link → static decomposition itself.

## Setup (evidenced)

- Loihi 2 board holds at most **8 receivers** of the encoder; the deployed node needs 14. Board model, chip count, host CPU and software stack are not stated. Board idle ≈ 0.52 W (Table 4 caption). See [[players/intel-loihi2]].
- Workload: OpenFWI, all 10 sub-datasets; 1,000-step waveforms from 70 receivers → 70×70 velocity map. 5 edge nodes × 14 receivers; central attention fusion decoder inherited from prior CNN work. Encoder: conv stem (host) → encoding LIF → two ChannelLIF layers (Loihi 2) → membrane readout (host). Trained off-chip, surrogate gradients + BPTT, soft firing-rate cap. No on-chip learning.
- Baseline: dense fp CNN on a Raspberry Pi 5, energy from the on-board PMIC. Parameters matched within ~3% (13.99 M SNN vs 14.4 M CNN).

## Measured numbers (inference only, 8 receivers, per sample)

| Boundary | Loihi 2 SNN | Pi 5 CNN | Ratio |
|---|---|---|---|
| Chip total (neurocores + static board) | 17.65 mJ (2.85 dynamic + 14.80 static), 28.4 ms | 162.3 mJ whole board, 27.3 ms | ≈9× |
| Dynamic only | 2.85 mJ | ≈90 mJ (*derived*: total − idle × latency) | ≈31× |
| Complete node (host stem/readout 25.0 + link 5.5 + chip 17.65) | 48.2 mJ | 162.3 mJ | **3.4×** (5.6× dynamic) |

- The static floor is 84% of on-chip energy (14.80 of 17.65 mJ); dense host stages carry no sparsity and cap node gain.
- Chip gap shrinks with receivers: ~32× at 1 receiver, ~9× at 8 (Table 4). Unexplained latency jump 4.3 → 12.3 ms between 1 and 2 receivers.
- Firing rate 8.5% (6.4–12.4% across datasets), 125 pooled steps; 11.8× fewer synaptic ops than dense equivalent.
- Quality, mean SSIM over 10 sets: clean CNN 0.921 vs SNN 0.870; 20 dB 0.782 vs 0.853; 10 dB 0.613 vs 0.790. SNN wins 0/10 clean, 10/10 at 10 dB. Worst clean cases lose ~0.11–0.12 SSIM (CurveFault-B, Style-B). "94.1% of CNN quality" method unstated (ratio of means ≈94.5%).
- Autonomy (43.2 Wh, one window/s): Pi 5 ≈15.4–15.9 h vs Loihi 2 board ≈80–83 h, but **host draw excluded** — upper bound.

## Comparison honesty

- Baseline is a dense floating-point CNN on a general-purpose CPU; no int8 or sparsity-exploiting ANN, edge NPU or MCU. Pi 5 power barely moves with load (+12% for 7.8× MACs), so energy tracks latency: "energy proportionality, not speedup".
- 14-receiver figures (≈5 mJ vs ≈135 mJ dynamic) are **extrapolated**, not measured. Noise-augmented CNN training not stated — the noise crossover may partly reflect train/test mismatch. No error bars or run counts on energy.
- Runtime CNN/SNN switching controller evaluated in simulation only; data is simulated seismic, not field recordings.

## Tension with existing pages (synthesis)

Not a refutation of [[snn/snn-energy-breakeven-conditions]] (win at T ≤ 5, rate < ~5.7%): this win is at 8.5% over T=125, but against an unoptimised CPU baseline, and the temporal sparsity is data-driven. Same shrinking-ratio pattern as [[chips/loihi2-persistent-monitoring]], except the paper itself reports the whole sequence. Adds a measured datapoint to [[conflicts/snn-energy-payoff]]; it does not resolve it.

## Maturity and signal

Measured single-board prototype, one workload family, offline training. No company partner; NSF funding only. Loihi 2 access is INRC-gated, which blocks third-party replication; code/weights release not stated. Blockers named by the paper: 8-receiver board capacity, static floor, accuracy gap on complex scenes, ~4% firing-rate floor.

## Source

- `raw/research/weekly-2026-12-24/01-spikes-as-needed-loihi2-seismic.md` (arXiv 2612.40014)

## Related

- [[players/intel-loihi2]] — platform page; adds measured ~0.52 W board idle and 8-receiver mapping limit
- [[chips/loihi2-persistent-monitoring]] — sibling Loihi 2 measurement
- [[chips/loihi2-onchip-q-learning]] — sibling Loihi 2 measurement
- [[snn/snn-energy-hardware-realistic]] — measured-silicon counterpoint to simulator claims
- [[snn/snn-energy-breakeven-conditions]] — partial tension (see above)
- [[conflicts/snn-energy-payoff]] — new system-boundary evidence
- [[chips/firefly-mindcore-spiking-ssm]] — same week; op-count vs measured split
- [[../weekly-briefs/2026-12-24]] — brought in by the 2026-12-24 weekly sweep
