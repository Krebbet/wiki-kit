# Single-device physical reservoir from dual-gate WSe2 / MoS2 electric-double-layer transistors

An RIT / University of Pittsburgh preprint (arXiv:2612.19392, Dec 2026) asks how much temporal processing one physical reservoir can do before more devices, virtual nodes or a richer readout are needed. Using one dual-gate electric-double-layer transistor (EDLT) per task, it reports ~97% accuracy on single-heartbeat ECG arrhythmia classification when input timing is matched to the device's ion relaxation time (~76% when mismatched), ~95% when sped up to the emulated 72 Hz acquisition rate, and ~99% on dead-vs-normal and saturated-vs-normal neuron-fault detection in software-generated SNN spike trains. **Boundary, stated up front:** one exfoliated-flake device per channel material on a vacuum probe station, software readout, no array, no chip integration; separating all three SNN classes at once reaches only 66.8%.

## Device / material

- **EDLT:** a transistor gated through an electrolyte instead of an oxide. Applied gate voltage piles mobile ions against the channel surface (the electric double layer, EDL), which gates the channel strongly; when the pulse ends the ions drift back, so conductance decays. That decay is the reservoir's fading memory, and the response is nonlinear in the input (the two ingredients of a reservoir).
- **Volatile regime only:** the gate bias must stay inside the electrolyte's electrochemical window so charging is reversible (non-faradaic). Above it, electrochemical reactions give the nonvolatile changes used in ECRAM, which would break the fading memory (see [[ecram-short-term-plasticity-neuron]], same MoS2 / PEO:LiClO4 family, there exploited as short-term plasticity).
- **Dual-gate:** gate G1 carries the input pulses; gate G2 holds a constant bias that moves the operating point (the transfer-curve region where current responds most to G1) without enlarging the input amplitude. G2 is static during each run, so it adds no signal.
- **Stack:** exfoliated WSe2 (p-type; ClO4- accumulation induces holes) and few-layer MoS2 (n-type; Li+ induces electrons) on p-Si / 90 nm SiO2, Ti/Au contacts, PEO:LiClO4 polymer electrolyte (ether-oxygen to Li+ 20:1, ~1 um, drop-cast). Not a foundry process. WSe2 measured at 305-315 K, ~0.5 uTorr; MoS2 at 305 K, ~2 mTorr.
- **Relaxation time (tau):** time for the drain current to decay by ~63% after a pulse, from a stretched-exponential (Kohlrausch-Williams-Watts, KWW) fit. Measured at 305 K: 30.66 +/- 1.57 ms (WSe2), 281 +/- 4 ms (MoS2); ~7 ms for WSe2 at 315 K. Li+ relaxes ~9x slower than ClO4-, which the authors cite for the difference; it is not a design variable.

## Measured numbers

All experimental, single device per channel material, unless marked model.

**Operating point.** WSe2, VG2 = -3 V: threshold -1.86 to -1.55 V, ~20x more drain current in the operating range. MoS2, VG2 = 0.5 V: threshold 0.59 to -0.14 V, ~1.5x. Gate leakage IG1 1-40 pA (WSe2), 15-90 pA (MoS2). Cycle-to-cycle variation of the decay over three pulses: ~5% (WSe2), 3.4% (MoS2).

**ECG arrhythmia (WSe2).** MIT-BIH beats resampled to 72 Hz, 50 time steps each, from a shared 10,000-beat balanced set; 2,100 beats measured (instrument limit), 10/90 train/test split, 1,890 test beats. One drain-current sample per pulse, one readout weight and bias applied at every step, mean over 50 steps against one threshold.

| Condition (WSe2) | Pulse timing | Accuracy |
|---|---|---|
| Matched, 305 K | 30 ms ON / 30 ms OFF | ~97% (910 of 947 arrhythmic beats found; sensitivity 96.1%, specificity 98.3%, precision 98.3%, F1 97.2%) |
| Mismatched, 305 K | 30 ms ON / 60 ms OFF | ~76% |
| Real-time, 315 K | 7 ms ON / 7 ms OFF (~14 ms per step at 72 Hz) | ~95% |
| Same readout on raw input, no reservoir | n/a | ~53% (chance is 50%) |

Energy: ~30 uJ per heartbeat segment at 305 K and ~4.6 uJ in the 315 K real-time condition, **excluding temperature-control power**; the source does not give its derivation here.

**Model (COMSOL ion transport).** Modelled ion density vs measured current: R2 0.96, NRMSE 0.046 (ECG). Noiseless modelled accuracy ~96% (2,100 beats); with Gaussian noise of 0.8% of peak response (matched to the measured relative noise) ~87% on both 2,100 and 10,000 beats; mismatched ~72-73%. At 0.8% noise, OFF = 12 / 24 / 36 ms gives ~87 / 72 / 64%. The model understates the experiment (~87% vs ~97%); the authors say the noise is added only to compare timing conditions, not to reproduce experimental accuracy. Modelled relaxation time ~12 ms with one effective diffusivity (no ion-specific relaxation).

**SNN fault detection (MoS2).** Inputs are output spike trains of a 784-128-128-10 LIF network (snnTorch, MNIST), faults injected in software into output neurons: *dead* (never fires), *saturated* (always fires). Spikes are applied from an instrument as 2.5 V pulses, 100 ms ON / 100 ms OFF; each 50-step sequence is a 10 s window; 1,330 sequences per class measured, 10/90 split.

| Task | Experiment (MoS2) | Readout alone, no reservoir | Model, 2,560 per class (readout alone) |
|---|---|---|---|
| Normal vs dead | ~99.1% | 94.9% | 95.6% (92.5%) |
| Normal vs saturated | ~99.5% | ~99.9% | 99.8% (100%) |
| Normal / dead / saturated | ~66.8% (model 67.3%) | 57.3% (1,330); 64.7% (2,560) | n/a |

Modelled **parallel** reservoirs, each at a different VG2 (model only, not built): three-class accuracy ~67% to 82-85% with 4-7 reservoirs (1,330 per class); ~71% to 81% with 5 reservoirs on the full set, no further gain beyond that.

## Evidenced, claimed, synthesis

- **Evidenced (single device, measured):** timing matching moves ECG accuracy from ~76% to ~97% with device, inputs and readout unchanged; a reservoir-less readout sits at ~53%; ~95% at the 72 Hz-matched rate at 315 K; ~99% on each binary fault task.
- **Evidenced (model):** the ion-transport model tracks the measured current (R2 0.96-0.98); noise-matched model reproduces the direction of the timing effect on the full 10,000-beat set.
- **Claimed:** the physical basis is ion accumulation and relaxation (supported by the model fit); room-temperature real-time operation is possible through electrolyte or polymer design (not shown); the readout could be an accumulator, min/max detectors and a comparator (the readout here is software); first use of reservoir computing, software or physical, for neuron-fault detection in a separate SNN.
- **(Synthesis)** The saturated-fault result does not show reservoir value: the raw-spike readout scores ~99.9% against ~99.5% with the reservoir. The reservoir helps measurably only for dead faults (94.9% to ~99.1%) and the three-class task. The authors' own explanation is that a saturated neuron adds many spikes to sparse normal activity, so that fault is easy.

## Not shown

- **No array, no integration:** one WSe2 device and one MoS2 device give all classification results; nothing is connected to a sensor front end, an SNN chip or readout circuitry. Online SNN monitoring is explicitly not demonstrated.
- **Not patient-level:** train/test splitting is by heartbeat; the dataset does not identify patient or recording, so generalization to unseen patients is untested.
- **Energy:** the ~30 / 4.6 uJ figures leave out temperature control, and the real-time condition needed 315 K. No system-level energy.
- **Endurance and long-term stability:** not measured. The authors observe months-scale crystallization of PEO:LiClO4 under the microscope and expect it to lower ion mobility and drift the baseline, unquantified. Runs needed a 10-60 min VG2 hold first, and the slow baseline was high-pass-filtered in ECG post-processing.
- **Variability:** only cycle-to-cycle (3.4-5% over three pulses). No device-to-device data; the Supporting Information (hysteresis, temperature-dependent relaxation, run-to-run repeatability) is not in the captured file.
- **Speed:** the measured runs took ~150 s (matched), ~225 s (mismatched) and ~35 s (real-time) per 50 heartbeat segments; MoS2 SNN windows are 10 s each.

## Baseline and comparison honesty

Controls inside the paper are good: same device, inputs and readout with only timing changed, plus a no-reservoir baseline. Table 1 compares against 14 digital and physical RC systems (for example CMOS chip, 640 nodes, 97.3% experimental; memristor, 2 nodes, 98.3% modelled; memristor, 30 nodes, 99.2% experimental), but the authors state accuracies depend on labeling, patients, splits and data preparation and list them "as reported"; the comparison is on implementation requirements (nodes, mask, preprocessing, readout, real-time), where this work uses 1 node, no mask, only waveform preparation and a linear readout. Treat accuracy columns as non-comparable; this is the same cross-paper problem [[../benchmarks/neurobench]] exists to close. Several comparison rows are model-only.

## Commercial signal

None. Academic; funded by the US NSF (Award 2544262) with Penn State MRSEC support for some authors. No company, product or date.

## Reproducibility

Methods give device recipe, electrolyte recipe, voltages, pulse timings, SNN training settings and COMSOL parameters. No code or data availability statement was found in the captured text, and no independent replication is cited.

## Source

- `raw/research/weekly-2026-12-17/03-reservoir-wse2-mos2-edl.md` — Manimaran, Sarawate, Modi, Liang, Heil, Li, Ukwuaba, Fullerton-Shirey, Merkel, Xu, "Single-Device Physical Reservoir Computing for Physiological Sensing and Neuromorphic Hardware Monitoring," arXiv:2612.19392. Primary, academic preprint.

## Related

- [[optoelectronic-reservoir-computing-si3n4-ttd]] — the other physical-reservoir page: a photonic delay loop that needs time-multiplexed virtual nodes; this one uses a single ionic device with no virtual nodes. Different mechanism, same "how little hardware does a reservoir need" question.
- [[ecram-short-term-plasticity-neuron]] — same MoS2 / PEO:LiClO4 ionic-gating family; there the volatile transient is a synaptic short-term-plasticity element, here a reservoir.
- [[../snn/fly-connectome-snn-fault-assessment]] — neuron-fault (dead / saturated) effects on SNN accuracy; this page proposes a physical monitor for such faults.
- [[../chips/neuromorphic-fault-recovery-migration]] — recovery of diagnosed permanent neuron faults; a detector like this would sit upstream, but no such coupling is shown.
- [[memristor-array-integration-gap]] — the same single-device-to-array gap applies here.
- [[../benchmarks/neurobench]] — contrast for the non-comparable accuracy claims.
- [[../weekly-briefs/2026-12-17]] — brought in by the 2026-12-17 weekly sweep
