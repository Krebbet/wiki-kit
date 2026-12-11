# EDICT: event-driven RRAM-CIM for a binarized TTFS spiking network

EDICT (arXiv 2612.08117, DFKI / Bremen) is an architecture study of an event-driven RRAM compute-in-memory (CIM) design for a binarized time-to-first-spike (TTFS) SNN on MNIST. It claims 3.89x lower energy than time-stepped CIM and 69.3x lower power than an FPGA SNN core. **Every figure is simulation (NeuroSim V1.4 estimates plus Python); no device or silicon was measured**, and both headline ratios rest on authors-chosen or mismatched baselines.

## Design

- RRAM = resistive RAM: a cell whose conductance switches between a low-resistance state (LRS, G_ON) and a high-resistance state (HRS, G_OFF). Each binary weight uses a differential pair of cells in a crossbar: w = +1 as (G_ON, G_OFF), w = -1 as (G_OFF, G_ON). Column currents are differential and digitized by an ADC; a digital CMOS backend holds membrane potentials, thresholds, spike scheduling and output decoding.
- Cell model is NeuroSim's default 1T1R (one transistor, one resistor) RRAM. The source names no oxide stack, switching mechanism, node, foundry or BEOL (back-end-of-line) integration path.
- Algorithm: BS4NN (Kheradpisheh et al.): weights in {-1, +1}, non-leaky integrate-and-fire, at most one spike per neuron, TTFS input coding t_i = 255 - pixel (brighter spikes earlier). Network 784-600-10, MNIST. Trained offline, binary weights mapped directly, no on-chip learning.
- Additions over BS4NN: event-driven row activation (crossbar read only at times with at least one presynaptic spike); validation-guarded threshold calibration (digital registers only; 1000 calibration, 1000 validation samples); a near-threshold adaptive ADC (low resolution plus selective 11-bit refinement).

## Evidenced (simulation only; inference; 784-600-10 system level)

Event-driven vs time-stepped CIM, same NeuroSim model, estimated:

| Metric | Time-stepped | Event-driven | Ratio |
|---|---|---|---|
| Crossbar read cycles / inference | 510.00 | 100.90 | 5.05x |
| Latency | 1.785 ms | 0.453 ms | 3.94x |
| Energy | 1451.6 nJ | 372.9 nJ | 3.89x |
| Throughput | 560 FPS | 2207 FPS | 3.94x |

Crossbar-read reduction (5.05x) is not the system speedup (3.94x): ADC conversions, interconnect and digital neuron processing remain.

ADC resolution sweep, 11/10/9/8 bit (simulation, after threshold calibration): accuracy 99.96/95.48/91.39/83.69% (nominal 99.96/95.46/91.25/61.84%); latency 0.453/0.415/0.377/0.338 ms; energy 372.9/337.5/303.6/271.1 nJ; area 21.40/20.29/19.17/18.05 mm2. Energy drops only ~27% from 11 to 8 bit while accuracy collapses. Adaptive ADC (margin 8): ADC10 96.14% / 340.4 nJ; ADC9 92.24% / 308.5 nJ; ADC8 87.93% / 275.1 nJ, with 3.96-8.08% of conversions at high resolution. Area and worst-case latency stay bounded by the fixed ADC11 hardware.

Reliability (11-bit ADC, calibrated, 30 simulated realizations, mean / 5th percentile accuracy). Conductances are normalized with G_ON = 1, G_OFF ~ 0 (the "large ON/OFF-ratio limit"), so no real on/off ratio is modeled:
- Multiplicative Gaussian conductance variation: 5% 98.57/98.38%; 10% 98.04/97.72%; 20% 96.29/94.96%; 40% 87.92/80.92%.
- Drift (uniform 0 to d): 10% 99.02/98.76%; 20% 98.54/98.05%; 40% 97.12/95.92%.
- Stuck-at faults (LRS/HRS): 0.5% 98.70/98.42%; 1.0% 98.19/97.85%; 2.0% 97.41/96.80%.

Variation, drift and fault rates are assumed parameters, not measured device data. Endurance, retention time, conductance-level count/linearity, array size per crossbar and peripheral energy breakdown are not reported.

## Claimed, and boundary audit

- **"69.3x lower power vs FPGA"**: compares the RRAM compute-engine estimate (0.823 mW, 11-bit ADC, simulation) with the FPGA SNN-core power (57.0 mW) from the authors' own cited ISCAS 2026 paper (marked in press). Boundary mismatch: it is unstated whether the RRAM figure includes the CMOS backend, scheduler, buffers and interconnect. The whole-SoC FPGA row (72.0 mW, 51700 nJ, 0.718 ms, 1392 FPS) includes a RISC-V processor and memories the RRAM engine does not model, so it is not like-for-like either. Against the RRAM 372.9 nJ/inference, the SoC figure is ~139x by energy, but that inherits the same boundary problem (arithmetic from the table, not claimed by the source).
- **"3.89x vs conventional CIM"**: the baseline is a dense 255-step-per-layer execution the authors built on the same model, not a published design. A digital event-driven BS4NN, which would also skip empty steps, is not compared.
- **Accuracy 99.96% vs FPGA 97.0%**: same architecture and dataset should give similar accuracy; the 2.96-point gap is unexplained. No software baseline is given, the evaluation split is unclear, and thresholds are calibrated per simulated hardware realization. Lower-energy ADC rows are not iso-accuracy with the FPGA (the 10-bit row is 95.48% vs 97.0%).
- **3.9 pJ per active spike-event** (NeuroSim-derived, derivation not shown) sits in a table beside Valentian et al. 3.6 pJ/spike (described as measured chip, synapse-and-neuron level) and El Arrassi et al. 20 fJ/spike (RRAM-CIM). The paper itself says boundaries differ; the numbers cannot be ranked.

## Assessment

(synthesis) The value is the ADC-resolution and non-ideality tables, which show TTFS timing is fragile to ADC precision (8-bit nominal accuracy 61.84%), not the headline ratios. The reliability results use an idealized noise model (no HRS spread, read noise, IR drop or sneak paths mentioned) and are likely optimistic. Contrast measured analog-CIM silicon in [[megatron-pcm-cim-soc]] and real 1T1R integration evidence in [[../devices/cmos-rram-beol-integration]]. The dense-vs-event gap is the timestep data-movement term discussed in [[../snn/snn-energy-hardware-realistic]]. Novelty is a recombination; the calibration and adaptive ADC are the new pieces. No code released; no independent reproduction. Maturity: below single-device (nothing fabricated). Commercial signal: none; funding is DFG project PLiM and BMFTR project ExaVerse, no industry partners.

## Source

- `raw/research/weekly-2026-12-10/02-edict-rram-cim-tts-snn.md`: arXiv 2612.08117 (https://arxiv.org/abs/2612.08117)

## Related

- [[../conflicts/snn-energy-payoff]] — a new simulated N-fold-vs-FPGA claim with mismatched boundary
- [[../snn/snn-energy-hardware-realistic]] — timestep data-movement cost
- [[../snn/snn-energy-breakeven-conditions]] — sparsity-driven energy argument
- [[../devices/memristor-array-integration-gap]] — ADC cost and non-ideality modeling; EDICT models but does not measure
- [[../devices/cmos-rram-beol-integration]] — real 1T1R integration vs assumed NeuroSim cell
- [[../devices/fefet-analog-imc]] — simulation-only analog IMC with ADC cost counted
- [[megatron-pcm-cim-soc]] — measured analog-CIM silicon
- [[../snn/multi-depth-temporal-fusion]] — another simulation-only TTFS SNN
- [[../snn/spiking-mmwave-isac-fpga]] — FPGA as SNN baseline
- [[../benchmarks/neurobench]] — these energy numbers would not qualify as system-track measurements
- [[../weekly-briefs/2026-12-10]] — brought in by the 2026-12-10 weekly sweep
