# Wiki Index

Neuromorphic computing end to end: materials and devices, spiking neural networks, the chips and sensors that integrate them, and the industry deciding when any of it becomes commercially viable.

Catalog of all pages in this wiki. Updated on every ingest.

---

## Overview & meta

| Page | Summary |
|---|---|
| [[viability-ledger]] | **Start here.** Per-technology and per-application commercial-viability status, the blocker gating each, and the leading indicator that would move it. Synthesis over everything below. |
| [[reference-sources]] | The radar — watched feeds, journals, conferences, vendors, programmes and benchmarks, plus this wiki's scope, selection priority and brief conventions. Consulted by `/weekly-brief`, evolved by `/lint`. |
| [[watchlist]] | Identified-but-not-yet-captured ledger. Weekly-brief overflow lands here; entries graduate to full pages when they become load-bearing. |

---

## Players & industry

| Page | Summary |
|---|---|
| [[players/roster]] | Who is in neuromorphic hardware and what each has in hand versus on paper. Silicon-in-hand vs paper-only, with last-verified dates. |
| [[players/intel-loihi2]] | Intel Loihi 2 — the field's most-used research platform, INRC-gated, not for sale. Graded 32-bit spikes (not 1-bit) invalidate Loihi-1-calibrated energy models. **Lava SDK archived 2026-05-13.** Hala Point's 15 TOPS/W contradicts Intel's own 20 petaops / 2,600 W arithmetic (≈7.7). |
| [[players/ibm-northpole]] | IBM NorthPole — brain-inspired, fully digital, **not spiking**, no off-chip DRAM. 3B-param LLM at 28,356 tok/s on 16 cards. Every headline multiplier (46.9×, 72.7×, 25×) cites an unnamed GPU. |
| [[players/brainchip]] | BrainChip (ASX:BRN) — Akida AKD1500 shipping from GlobalFoundries 22FDX into defence and wearables; first 2,000-unit production batch shipped 1H CY2026. Yield below expectations, revenue up 19%/loss up 28% YoY. The wiki's strongest "actually shipping" datapoint. |

---

## Devices & materials

| Page | Summary |
|---|---|
| [[devices/cea-reram-write-noise-gradient-perturbation]] | CEA-Leti IEDM 2026 claim: ReRAM write noise as gradient perturbation, 95% Omniglot after six updates/layer in hardware tests; press relay only, boundary unstated. |
| [[devices/wse2-mos2-edl-single-device-reservoir]] | One WSe2 EDL transistor as physical reservoir: ~97% ECG arrhythmia accuracy when input timing matches ion relaxation; single device, no array. |
| [[devices/fefet-cam-time-domain-delay-element-28nm]] | Measured 28-nm FeFET-CAM-gated delay element for Hamming-distance search; ~130-155 ps step; two-element chain only, adjacent to neuromorphic. |
| [[devices/fefet-endurance-measurement-artifacts]] | FeFET endurance from destructive bipolar readout can be inflated by orders of magnitude via inter-pulse delay and amplitude; validation checklist. |
| [[devices/tio2x-planar-rl-digital-twin-programming]] | RL agent trained on a TiO2-x digital twin programs 32 conductance levels in 45.3 pulses (~13x fewer than authors' own scheme); single device, crossbar simulated. |
| [[devices/in2se3-graphene-fefet-retention-screening]] | First measured retention for a 2D ferroelectric (α-In2Se3/graphene): τ≈26 s at 300 K, stable below 100 K; graphite-screening gain is calculated only. |
| [[devices/memristor-device-engineering]] | Material families, switching mechanisms, and the four engineering levers (doping, electrodes, interface layers, pulse protocol). Single-device comparison table — endurance to 10¹², 11-bit conductance resolution. First open characterization dataset (6,190 devices, 161K experiments) — access pending Zenodo release. |
| [[devices/memristor-array-integration-gap]] | Why those device numbers don't survive to system level: ADC/DAC >70% of system power, static leakage, the energy-precision trade-off, and eleven itemized lab-to-fab blockers. The most load-bearing device page for the viability question. |
| [[devices/fefet-analog-imc]] | FeFET analog in-memory compute — polarization switching, multi-level storage, analog shift-add. 14.47 TOPS/W with the ADC counted. Advantage erodes 1.56× → 1.37× at system level. **Simulation only; no endurance, retention or measured variability.** |
| [[devices/analog-training-nonidealities]] | Why plain gradient descent fails on analog devices: response-function asymmetry, not defects. Analog SGD collapses below 15% where Tiki-Taka holds 97%. A device engineered for symmetry measures 61% skew on real silicon. |
| [[devices/event-cameras]] | Event-based vision sensors — the front end that makes workloads natively sparse. Real commercial parts from 3 mW to 12 W. Named automotive design wins (vendor-claimed). The processing gap: most pipelines densify events back into frames. |
| [[devices/cmos-rram-beol-integration]] | Inserting RRAM into commercial CMOS BEOL without a foundry embedded-RRAM PDK. 16×16 1T1R validated on 180 nm; larger arrays structural only. Evidence the foundry gate is tractable, not that it's solved. |
| [[devices/hafnia-beol-synaptic-weights-xp018]] | ETH Zurich 2-terminal ferroelectric hafnia synapses post-processed onto commercial XFAB 180 nm CMOS; NMOS survive a 500 °C anneal. Single-device evidence only; MNIST results are software simulation. |
| [[devices/optoelectronic-rram-photonic-programming]] | Optoelectronic RRAM (ORRAM) — memristive cells written with light, not voltage. 32-device IGZO array, µLED-array optical SET / electrical RESET, optical fading memory ~2500× longer than electrical relaxation. Academic-only; no endurance, retention, or CMOS-integrated ORRAM yet. |
| [[devices/optoelectronic-reservoir-computing-si3n4-ttd]] | Foundry-fabricated Si3N4 true-time-delay chip closes a delayed-feedback reservoir computer's loop, at feedback gain >40× below prior optoelectronic reservoirs. Single device, bench system, no code/data release. Not spiking; the wiki's first reservoir-computing entry. |
| [[devices/vmtj-cmos-izhikevich-neuron]] | The wiki's first spintronic entry: voltage-controlled MTJ + 22 nm CMOS Izhikevich-style neuron, 145 fJ/spike. Device data measured, circuit and spike-reduction (88.6%) claims simulated / software-proxy. |
| [[devices/sot-mtj-multiweight-wafer-scale-synapse]] | UT Austin + imec elongated SOT-MTJs on a 300 mm MRAM line: up to 8 resistance levels in the *best single device*, TMR cut to 30–45%. Simulated MNIST 96.1% (all devices at 8 states) vs 48.6% best case with measured spread. **No endurance/retention measured.** |
| [[devices/igzo-2t0c-multilevel-readout]] | IGZO 2T0C four-level memory: re-estimating thresholds from ~8 reference devices cuts misclassification 4.3% → 0.15%. **Isolated-TFT DC sweeps only** — no cell, pulse or array data; reference-cell overhead ≥12.5%. |
| [[devices/hzo-ferroelectric-capacitor-reliability]] | 5 nm HZO capacitor: polarization loss depends on access rate (delay between pulses), attributed to vacancy-to-electrode electron transfer. Single stack, 10¹⁰-cycle figure extrapolated; capacitor not FeFET. |
| [[devices/two-state-synapse-equilibrium-propagation]] | Volatile + non-volatile synapse carrying EqProp's free/nudged comparison; matches EqProp on MNIST (≈2.0% error) in software. Device spec only; code released. |
| [[devices/analog-local-learning-imperfect-synapses]] | CwSG: layer-local, sign-only analog learning, simulated on measured PCM/FM device trajectories; beats BP under write noise, no array demo. |
| [[devices/reciprocal-tau-cell-log-domain-learning]] | Log-domain CMOS equilibrium circuit with exact latched gradient; Iris 90% and mismatch recovery 53–63% → 88–96%. **SPICE only, SKY130, no silicon.** |

---
| [[devices/ecram-short-term-plasticity-neuron]] | MoS2/PEO:LiClO4 ECRAM volatile conductance decay used as short-term plasticity in a delay-feedback LIF neuron. Only the single device (3 devices) is measured; ~2 pJ circuit energy (inconsistent with ~8 pJ Monte Carlo) and network results are simulated. |
| [[devices/memristor-state-dependent-stdp]] | Hybrid local-STDP + threshold-memristor state update: 95.15% MNIST / 85.92% Fashion-MNIST in HSPICE-compact-model simulation; update asymmetry collapses learning; training-time faults absorbed. Simulation only. |
| [[devices/vo2-mott-spintronic-lif-neuron]] | VO2 Mott LIF neuron writing spikes into a racetrack/SOT-MTJ without amplifier or ADC. Measured device pair; 51.9 nJ calculated; MNIST and array results simulated. |
| [[devices/3d-nand-analog-cim]] | IBM/Micron hybrid-bonded 3D NAND analog CIM macro: measured, 4.8M weights/mm² (estimated area), ≤4.2 TOPS/W tile; headline and accuracy operating points differ. |
| [[devices/stt-mtj-magnetic-sensory-neuron]] | 40 nm MRAM-process STT-MTJ as magnetic sensor and spike encoder: measured devices; 10×10 array and 90.7% accuracy simulated. |
| [[devices/hzo-nanolaminate-beol-fecap-capacitive-readout]] | IBM Zurich HfO2/ZrO2 nanolaminate FeCAPs, BEOL-compatible WOx stack; capacitor-level, no array data. |
| [[devices/analog-imc-llm-read-noise-threshold]] | Simulation-only: per-access read-noise threshold decides whether unretrained LLMs survive analog IMC. |
| [[devices/rtd-resonate-and-fire-optical-cochlea]] | RTD resonate-and-fire neuron (bench, MHz); GHz 25-channel cochlea is simulation only. |

## Chips & systems

| Page | Summary |
|---|---|
| [[chips/loihi2-distributed-seismic-encoder]] | Loihi 2 SNN edge encoder for distributed seismic inversion vs Raspberry Pi 5 CNN, measured on silicon: 9× chip, 31× dynamic, but only 3.4× at complete-node boundary; 8-receiver board limit, 84% static floor. |
| [[chips/firefly-mindcore-spiking-ssm]] | Spiking SSM bit-exact on the MindCore FPGA prototype (not silicon). "1–3 orders lower energy" is a 45 nm op-count estimate; measured FPGA dynamic energy 54–81 mJ/sample, 2.2× worse than iTransformer on Jetson. |
| [[chips/loihi2-persistent-monitoring]] | Intel Loihi 2 — acoustic anomaly detection on a 16-chip VPX system. The wiki's first primary Loihi 2 source. Headline "two orders of magnitude" efficiency claim is dynamic-energy-only (474–496×); boundary-honest total-energy figure is 2.1–40.2×. |
| [[chips/loihi-birdsong-axonal-delays]] | Loihi 1 (not 2) birdsong syllable recognition by axonal-delay template matching. 8.71 J / 0.75 W is Loihi network only, no CPU baseline; ~17 ms/syllable is throughput; no numeric on-chip WER. |
| [[chips/texel-gas-classification]] | Groningen TEXEL mixed-signal chip, fly-inspired 1-bit Hebbian gas classifier: 74.6% at 482 nJ/inference (dynamic, read-out only) and 27 µW static; "matches SVM" holds only for a 64-bit read-out; no on-chip baseline. |
| [[chips/hyvox-xylo-speaker-id]] | UMass HyVox: SynSense Xylo Audio 3 + STM32L476 speaker ID. Measured 3.8 mJ total / 1.63 mJ dynamic per 3-s window, 5.8× / 13.5× below int8 ANNs on a different MCU; idle 2.30 mW and non-iso-accuracy caveats. |
| [[chips/eventspikeseg-mixed-signal-gf180]] | Mixed-signal GF180 architecture study for event-camera segmentation: 143,824 weights but 30.98 M resident membrane states; module-level simulation (41.7 µW core, 3.3 pJ read), 24.26% vs 26.22% mIoU calibrated forward pass. No silicon. |
| [[chips/dynapse-neuromodulation-gain-reservoir]] | INI DYNAP-SE chip-in-the-loop neuromodulation: +17.3 pp on binary SHD, but only +4.7 ± 7.7 pp (n.s.) over a retrained readout. Off-chip modulator; no energy numbers. |
| [[chips/brainscales2-chiplet-interconnect]] | Heidelberg's chiplet-interconnect design for scaling analog BrainScaleS-2 past its area-constrained single die. Phit-level dynamic bandwidth partitioning for mixed spike/config traffic. **All figures are pre-silicon simulation**, no chiplet fabricated; worst-case system MTBF drops to minutes at 16×16-mesh scale. |
| [[chips/ethereal-event-gnn-processor]] | First event-driven GNN processor chip (TSMC 28 nm, academic shuttle) — processes DVS events natively as a sparse graph. Silicon-measured 25.6 µs / 1.7 µJ per event, but the "comparable accuracy" claim is simulated, not chip-measured, and trails an FP64 A100 baseline on every dataset shown. |
| [[chips/megatron-pcm-cim-soc]] | First measured PCM compute-in-memory silicon in the wiki: 28 nm FD-SOI SoC, 4Mi-cell analog PCM macro + RISC-V; 57.5 TOPS/W is macro-level with an unstated boundary. |
| [[chips/loihi2-onchip-q-learning]] | LANL on-chip Q-learning on one Loihi 2 board; ">1000x" dynamic-energy headline vs ~67x board-level total recomputed from the paper's table. |
| [[chips/neuroml2loihi-celegans]] | NeuroML→Loihi 2 compiler; 302-neuron C. elegans measured on-chip, energy comparison vs Jetson not like-for-like. |
| [[chips/neuromorphic-fault-recovery-migration]] | SpikeRelay: simulator-only (Loihi-class, 1,024 cores) permanent-fault recovery by migrating computation, not data; no hardware validation. |
| [[chips/spinnaker-event-pinball-closed-loop]] | Learning-free event-camera + SpiNNaker closed-loop pinball demonstrator; 148 µW is an assumed-per-event estimate, not a measurement. |
| [[chips/brainscales2-substrate-aware-training]] | Heidelberg hxtorch substrate-aware modelling for BrainScaleS-2; no quantitative benefit reported yet. |
| [[chips/edict-event-driven-rram-cim-ttfs-bs4nn]] | Simulation-only event-driven RRAM-CIM TTFS SNN; 69.3x power claim has a mismatched boundary. |

---

## Spiking neural networks

| Page | Summary |
|---|---|
| [[toolchains/snntorch-supply-chain-incident]] | Maintainers report six malicious commits in the snnTorch GitHub repo (from 2026-11-29), removed 2026-12-09; PyPI 1.0.0 stated clean; investigation open. |
| [[snn/snn-energy-hardware-realistic]] | Six SNN algorithm papers re-measured on hardware-realistic simulators. Every one overstates: 10–83× claimed vs 1.3–25× actual. The three omitted costs — timestep data movement, LIF overhead, crossbar non-idealities. |
| [[snn/snn-training-surrogate-gradients]] | How SNNs are trained at all. The Heaviside derivative annihilates gradients; surrogate gradients patch only the backward pass. Taxonomy of the four approaches, and why BPTT's O(NT) memory and non-local transport rule it out on-chip. 2019 vintage. |
| [[snn/ann2snn-differential-coding]] | Training-free conversion at T=4–8. CNNs reach the favourable regime; **transformers cross energy ratio 1.0 exactly where accuracy reaches parity** — the converted SNN costs more than the ANN. Multi-threshold neurons, not differential coding, do most of the work. |
| [[snn/snn-energy-breakeven-conditions]] | Capacity-matched analytical comparison against quantized ANNs. SNNs win only at T ≤ 5 and spike rate < ~5.7%; they lose on most realistic workloads, and by 3.8× on spiking Llama-2 7B. |
| [[snn/hippocampus-bioinspired-memristor]] | Biologically-realistic, neuronal-diversity CA3 hippocampal SNN (179 Izhikevich neurons, 3 cell types) mapped to a real 20,000-device memristor crossbar. Not task-trained — tuned via Optuna to match resting-state dynamics. Power figure explicitly excludes DAC/ADC/IO. |
| [[snn/multi-depth-temporal-fusion]] | Local-rule-only (STDP/R-STDP) TTFS convolutional SNN with multi-depth temporal fusion; simulation-only, code released, no energy numbers. |
| [[snn/spikeduet-mcu-sparse-snn]] | Measured CPU+accelerator co-execution of sparse SNNs on an EFR32MG24 MCU: 1.27–1.87× faster, 11–34% less energy than sparse-CPU; no ANN or neuromorphic baseline. |
| [[snn/spiking-mmwave-isac-fpga]] | 132-neuron SNN on a ZCU208 RFSoC FPGA for mmWave activity recognition: 3.4×/7.6× less PL dynamic energy than same-device ANNs, but over idle only, static power dominates, accuracy ~1.5 pt optimistic. FPGA, not neuromorphic silicon. |

---
| [[snn/spike-encoding-iot-sensing]] | Six IoT tasks, SNN input encoders: FP32 45 nm arithmetic energy estimates and measured Jetson AGX Orin rail energy rank encoders differently. No neuromorphic silicon measured. |
| [[snn/memristive-snn-model-inversion-privacy]] | SDMI model inversion on simulated memristive SNNs: threshold perturbations raise reconstruction SSIM up to 51.8%, weight noise lowers it 35.7%; variability is not inherently private. Simulation only. |
| [[snn/fly-connectome-snn-fault-assessment]] | Simulation-only (Brian 2) Drosophila-connectome LIF network under connection-row deletion: relay 0/48 vs proportional 11/48 collisions at 50% deletion; weak warnings (2/13), checker caught 81/87 corruptions. |

## Benchmarks

| Page | Summary |
|---|---|
| [[benchmarks/spikebill-cost-simulator]] | Open, simulation-only Loihi-class cost simulator: three spiking transformers cost 30-78x (10-26x floor) their reported 45 nm energy; no silicon. |
| [[benchmarks/neurobench]] | The field's MLPerf analogue, ~40 institutions. Defines the measurement boundary this wiki adopts: complexity metrics are **not** energy numbers; only system-track idle/active/dynamic power counts. Xylo 60.9× vs Arduino at matched accuracy. |

---

## Conflicts

| Page | Summary |
|---|---|
| [[conflicts/analog-onchip-training-viability]] | **Open.** Does in-situ training rescue imperfect analog arrays? The yield-economics argument rests on SGD-based training that fails on realistic response curves with no defects present. Resolution: read Li et al. and establish the actual update rule. |
| [[conflicts/snn-energy-payoff]] | **Open.** Vendor and algorithm-paper claims (10–100×) against hardware-realistic and capacity-matched accounting (1.3–25×, often worse than a quantized ANN). Separated by measurement boundary and baseline capacity. Resolution condition: a NeuroBench system-track submission. |
| [[conflicts/brainchip-akd1500-2000-units]] | **Provisionally resolved.** First 2,000 AKD1500: received in June (ASX primary) vs shipped in 1H (relay). |

---
