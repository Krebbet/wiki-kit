# Firefly — multiplier-free spiking SSM on the MindCore FPGA prototype

Stony Brook / SUNY Korea (arXiv 2612.36394, AAAI-27) present Firefly, a 73k-parameter spike-driven state-space model for ECG/EEG classification whose parallel-scan training and sequential integer inference evaluate the *same* recurrence (no train–deploy gap), deployed bit-exact on **MindCore**, an academic spiking SoC. **MindCore here is an FPGA prototype (Xilinx ZCU104, 100 MHz), not taped-out silicon.** The paper's "1–3 orders of magnitude lower energy" headline is a 45 nm op-count estimate; the only measured energy is FPGA-fabric dynamic power, about four orders of magnitude higher in absolute terms and unreconciled in the paper.

## Evidenced (on device)

- Firmware is bit-exact against the authors' **own integer reference** (labels, spike payloads, logits, membrane state) over full test sets: PTB 9,368, ADFTD 14,648, PTB-XL 39,550 samples. Not bit-exact against FP32: int8 vs FP32 −0.19 / +0.26 / −0.83 pp (PTB / ADFTD / PTB-XL).
- Latency/power (ten runs × 100 samples; PMBus VCCINT minus 1.16 W idle): PTB multiplier-free 0.44 s/sample, 183 mW, **80.7 mJ dynamic**, 87.41% accuracy; ADFTD 63.2 mJ (54.29%); PTB-XL 54.0 mJ (72.18%). Including the static rail, PTB is 594 mJ/sample, 86% static.
- Architecture: 2×2 mesh, host + three Ibex RV32IMC PEs (128 KiB RAM, 16-lane vector unit, spike×int8 matvec each). 53% LUT, 92% BRAM, 16 DSPs. Speedups: vector kernel 2.37×, channel-parallel 2.4–2.7×, multiplier-free total 8.38× — all **vs Firefly's own scalar layer-partitioned mapping**.
- Recurrent state needs int16 (int8 state → 65.87% on PTB); 98.6% of weight ops are accumulate-only; mean firing 16%; 13 syncs/sample vs 1,200 for a state-dependent gate.

## Claimed / estimated

- Per-inference 45 nm op-count (EMAC 4.6 pJ, EAC 0.9 pJ, no data-movement term): 3.13 µJ (PTB multiplier-free) vs iTransformer 58.5, MTST 2,997, Reformer 1,161, Medformer 1,770, SpikeMamba 4.69 µJ. These are estimates, with the same accounting the wiki already flags in [[snn/snn-energy-hardware-realistic]] and [[benchmarks/spikebill-cost-simulator]].
- Measured Jetson Orin comparison (batch 1; precision/protocol unstated): Firefly 80.7 mJ dynamic is 2.7–6.7× lower than MTST/Reformer/Medformer but **2.2× higher than iTransformer** (the paper's own wording).

## Comparison honesty

- "+6.8 pp over SpikeMamba on PTB" uses the selected checkpoint (87.18 vs 80.34); multi-seed mean gives +6.1. Checkpoint selection rule and baseline seeds not stated. SpikeMamba is from overlapping authors and has higher macro-F1 on PTB (86.72 vs 84.61); Firefly trails Medformer on macro-F1 for ADFTD and PTB-XL.
- "7.8–8.1× faster than SpikeMamba" compares a vectorised channel-parallel kernel to SpikeMamba's scalar port with no parallel path — an enabling-architecture result, not iso-kernel.
- "Multiplier-free" applies to the spike core; the prototype still uses DSPs and RV32IMC cores (*my observation, not the paper's*). Accuracy on ADFTD (54%, 3-class) is clinically unusable; no clinical claim is made.

## Tension with existing pages (synthesis)

16% firing over 250–300 steps is far outside the [[snn/snn-energy-breakeven-conditions]] win region, yet the op-count estimate shows large savings — the two analyses are not capacity-matched, so not a direct contradiction. Feeds [[conflicts/snn-energy-payoff]] as another case where the estimated and measured figures diverge by orders of magnitude.

## Maturity and signal

FPGA prototype, three public benchmarks, 3 PEs (scaling beyond untested). No commercial partner; Korean government funding. Code released (GitHub Brain-Inspired-Computing-Lab/Firefly); MindCore RTL/firmware availability, training hyperparameters not stated. Wearable ECG/EEG motivation only; no ASIC plan.

## Source

- `raw/research/weekly-2026-12-24/02-firefly-spiking-ssm.md` (arXiv 2612.36394)

## Related

- [[snn/snn-energy-hardware-realistic]] — op-count vs measured accounting
- [[snn/snn-energy-breakeven-conditions]] — spike-rate/timestep regime
- [[conflicts/snn-energy-payoff]] — open energy-payoff dispute
- [[benchmarks/spikebill-cost-simulator]] — same 45 nm constants, 30–78× cost correction
- [[snn/spiking-mmwave-isac-fpga]] — FPGA dynamic-vs-static analogue
- [[snn/snn-training-surrogate-gradients]] — train–deploy gap theme
- [[chips/loihi2-distributed-seismic-encoder]] — same-week measured-vs-baseline case
- [[../weekly-briefs/2026-12-24]] — brought in by the 2026-12-24 weekly sweep
