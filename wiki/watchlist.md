---
setup_approved: 2026-08-19
seeded: false
last_reviewed: 2026-12-24
---

# Watchlist

Persistent radar for this wiki: things identified as worth tracking but not yet captured into a page. Populated by `/weekly-brief` (up to 10 entries per run as surplus beyond the ≤5 captures) or by hand. **Intentionally empty at setup** — do not pre-seed.

**Format:** under each section header, one bullet per item: `- <title> — <≤12-word why / status>`. No URLs, no multi-sentence descriptions. This is a scannable ledger, not a summary.

**Lifecycle:** added by the weekly brief or by the user; promoted to full ingest when ≥2 watchlist entries converge on a theme, when an item becomes load-bearing for one of the four standing questions, or when the user tags it. Captured items get struck through with a `*(captured YYYY-MM-DD)*` note and removed within a few weeks. Retired silently after 90 days without promotion.

**Sections:** created on first use. Expected shapes for this wiki — *Devices & materials*, *Chips & systems*, *Algorithms & toolchains*, *Benchmarks*, *Players & funding*, *Programmes & policy*. The brief adds under the most relevant existing header; if none fits, it creates a new one.

---

## Devices & materials

- OTTER 2T1R TaOx RRAM in 28 nm CMOS (NCE, 2026-12-02, doi 10.1088/2634-4386/aec985) — measured co-integration; IOP capture abstract-only, find arXiv/PDF
- Noise-enabled event-domain computing for memristive hardware (arXiv 2611.35442) — device noise as softmax/firing; measured vs simulated unclear
- Spintronic vortex-MTJ extreme learning machine (NCE aec986, 2026-12-02) — simulation only; low priority
- HippocamPEX (arXiv 2611.05415, 2026-11-05) / HippocamFLEX FPGA prototype (2610.40932) — mixed-signal hippocampal architecture; silicon not verified

- Noh et al. ECRAM Tiki-Taka (Sci. Adv. eadl3350) — ⚠️ science.org hangs; array-scale ECRAM primary (single-device STP source now in [[devices/ecram-short-term-plasticity-neuron]])
- Tiki-Taka retention-aware zero-shifting — same paper, same access problem
- Li et al. in-situ defect-tolerance training — **read this to settle [[conflicts/analog-onchip-training-viability]]**
- A fabricated CurFe/ChgFe FeFET array with endurance and retention data
- Event-camera survey Fig. 6 & 7 (power-vs-latency across ~15 accelerators) — lost to pymupdf; needs marker re-capture

- Cross-family comparison (PCM / FeFET / MRAM / ECRAM) — no captured source covers it; RRAM-only so far
- Rao et al. 2048-level (11-bit) 256×256 foundry-CMOS memristor array — RTN denoising; cited secondhand only
- STELLAR chip (Zhang et al.), 160k cells monolithic CMOS — cited secondhand; primary not captured
- Nature Materials: high-accuracy memristor analogue computing (s41563-026-02600-y) — ⚠️ paywalled, abstract-only capture
- Adv. Intelligent Systems: memristors for IMC and SNNs (aisy.202500806) — ⚠️ Cloudflare bot-wall, capture failed twice
- TetraMem/UMass hyperdimensional in-memory computing, Nat. Comms. s41467-026-76067-5 — 95.24% accuracy, ~90% resource reduction claimed; ⚠️ abstract-only capture twice (incl. `--js`), no boundary stated, real MX100 hardware kit so worth a retry
- Nanoparticle Networks for Neuromorphic Computing (arXiv:2607.27844) — physical-substrate device, SiO₂-thickness-tuned memory type
- IOP NCE Vol. 6: nanofluidic memristive reservoir computing (Kinavuidi et al., art. 014021) — publication date inside/outside this week's window unconfirmed
- Mott/CDW device family (1T-TaS2) — in-scope, uncaptured; anchor on device-level oscillator work (Liu/Balandin/Khitun), not the atomic-scale characterization-only source that surfaced it
- KAIST noise-tunable memristor "probabilistic neuron" — noise-as-resource vs noise-as-defect framing is interesting, but source is a two-sentence relay with zero numbers, no primary access (Wiley-blocked)
- Nb:SrTiO3 resistive switching mechanism study (arXiv:2608.23430) — new oxide/interface family, mechanism-focused not breakthrough-numbers
- Half-unit-cell (6Å) 2D Ga2O3 ferroelectricity, 0.8V switching, BEOL-compatible on Si (Nature Electronics, doi 10.1038/s41928-026-01694-1) — ⚠️ paywalled, abstract-only capture per structural check; strong scope-fit (CMOS-voltage-scale, BEOL-integrated) if the body can ever be obtained
- RACE-AIMC: risk-aware ensemble inference across heterogeneous analog IMC accelerators (arXiv:2609.03149) — statistical framework for device-to-device variability, not a measured chip; touches the [[../devices/memristor-array-integration-gap]] theme
- Nature Electronics News & Views on a room-temperature correlated-microwave-signal thin-film magnetic source — low confidence on neuromorphic relevance from abstract alone; needs the underlying paper's title/abstract to judge oscillator/coupled-oscillator-computing fit
- Humidity-responsive Ni₂P₂O₇ memristor for non-contact sensory neuro-electronic applications (press-release relay, ScienceDirect journal/date unconfirmed, 2026-09-24) — porous oxide, humidity-modulated switching, retention over hundreds of cycles, >97% classification accuracy claimed; primary not yet captured, treat figures as unverified
- Nature Electronics: large-scale stretchable neuromorphic circuit for on-body edge computing (doi s41928-026-01639-8) — 10,000-transistor/cm² stretchable OECT array with synaptic programming/retention, on-body health-data demo; ⚠️ likely hits the wiki's known nature.com structural-paywall capture failure, publication date inside/outside this week's window unconfirmed
- Lead-free perovskite-inspired chalcogenide memristors (arXiv:2609.40300) — new material family; numbers not yet read
- Tampere capacitive in-memory computing perspective (via Semiconductor Engineering) — device-to-systems; may be a review
- IOP NCE: neuromodulable current-mode silicon neuron, 180 nm CMOS (doi 10.1088/2634-4386/aeaf14, 2026-10-15) — experimentally verified silicon, open access; ⚠️ iopscience article page bot-walled (678-byte capture), retry or find arXiv/PDF
- Monolithic 3D memristor–TFT reservoir computing (Nat. Comms. s41467-026-78364-5, 2026-10-03) — likely hardware-measured; abstract not read
- Solution-processed Ti/Pt/NiOx/Ag RRAM, 30 intermediate states (arXiv:2610.14322) — ≈5-bit, 1000 s stable; single device, no array/endurance
- Programmable memristive circuits as Ising pseudospins (arXiv:2610.15346) — measured order, learning results device-calibrated simulation
- Cross-layer printed-memristor stateful-logic adders (arXiv:2610.20109) — 2n+6 cycles claimed; measured-vs-simulated split unstated
- ReS2/hBN/InSe van der Waals floating-gate optoelectronic synapse (arXiv:2610.34738) — on/off >10⁶, retention >10⁴ s, single device
- KCuCl3-x memristors (arXiv:2610.35436) — ~99% MNIST in simulated training only
- Ag/SiOx/Pt volatile memristor relaxation timescales (NCE aebe57, 2026-11-05) — Al2O3 interlayer extends retention to seconds; ⚠️ iopscience Radware wall (659 B)
- Spintronic skyrmion-synapse DCGAN (NCE aebe56) — 6-bit synapse, 0.192 pJ domain-wall Leaky ReLU; likely model-level simulation
- Single-Josephson-junction reservoir computing (NCE aeb825) — numerical simulation only, cryogenic
- MoS2 flake Schottky-barrier memristive behaviour (arXiv 2611.12484) — single exfoliated device; unread
- KCuCl3-x lead-free memristors, forming-free gradual switching (2610.35436) — device-level; unread
- TiOx/NiOx heterojunction synaptic learning (2610.11992) — device-level; unread
- Diffusive memristor arrays with SoC (Nat. Mater. s41563-026-02815-z) — 28×14 array; ⚠️ paywalled
- 4 K 3-bit HZO FeCAP in-memory computing (arXiv 2611.23489) — captured, not ingested; small arrays, endurance >1e9
- Monolayer hBN atomristor (Nat. Commun. s41467-026-79568-5) — device-level; unread
- Superconducting LIF neuron, 4.2 K measured chips (NCE aec588) — page may be bot-walled
- Tunneling ferroelectric resistance, NdNiO3 metallic-ferroelectric junction (arXiv 2612.10779) — thin-film device; loosely neuromorphic
- Sol-gel Ag/VO2/Si memristive synapse (arXiv 2612.16514) — single device, 200 cycles; routine
- Hybrid-perovskite opto-ionic physical reservoir, nine decades of time (arXiv 2612.17082) — measured substrate; phenomenological model
- Ultra-small MTJs by electrodeposition (arXiv 2612.28240) — <10 nm electrical diameter, TMR >100%; MRAM process, yield unreported
- High-resistance low-current memristor arrays for IMC (Nature Materials, 2026-12-14) — paywalled; find arXiv version
- Nature Electronics: fully integrated memristor compute-in-memory for parallel LLM retrieval augmentation (doi 10.1038/s41928-026-01763-5, 2026-12-21) — title suggests integrated chip; abstract unread, nature.com 503 + likely paywalled
- Nature Electronics: unified memory framework for the "entropy wall" in probabilistic AI (s41928-026-01741-x, 2026-12-21) — device type/measured status unverified
- Aqueous-operable organic neuromorphic devices for biointerfaced sensing (Nat. Commun. s41467-026-80856-3, 2026-12-22) — CC BY-NC-ND; abstract unread
- STAR astrocyte-inspired repair for memristive crossbars (NCE aed03b, 2026-12-17) — stuck-at-fault recovery on EqProp learning; likely simulation
- Self-oscillatory device stability mapping via impedance spectroscopy (NCE aed24a, 2026-12-22) — measured thyristor S-type NDR; device physics, no chip
- YIG magnon parametric generation for reservoir computing (arXiv 2612.39127) — measured thin-film delay line, 2 kHz linewidth; no network task
- Chemomechanical artificial synapses (Research Square preprint, 2026-12-18) — device-level; unread
- Reconfigurable neuromorphic hypervision hardware system (Nano Research, 2026-12-21) — hardware system; measured-vs-simulated unchecked

## Chips & systems

- Weebit Matrix ReRAM in-memory-compute research kit (Weebit Nano, ~2026-11-25) — dev kit; ~80x power claim is third-party projection, boundary unstated
- Sperm-whale always-on cochlea+FPGA SNN pipeline (NCE aeb826, 2026-11-30) — edge detection; field results unverified
- ~~BrainChip Sept-quarter 4C~~ *(captured 2026-11-26)*
- SpikePID (arXiv 2611.00104) — small SNN on low-resource FPGA, drift-chamber cluster counting; niche
- IEDM 2026 (Dec 12–16) Neuromorphic & Novel Computing papers / ISSCC 2027 (Feb 14–18) program — not yet public

- IBM NorthPole *Science* paper (doi 10.1126/science.adh1174) — ⚠️ science.org hangs; primary for the 25× claim
- NorthPole IEEE HPEC 2024 paper (modha.org) — likely names the unnamed GPU baselines
- Intel's replacement SDK + next-generation Loihi — announced, undated, unshipped
- TianjicX (Science Robotics, scirobotics.abk2948) — ⚠️ science.org hangs
- Lynxi — commercialising the Tianjic lineage; entirely unresearched
- iniVation, CelePixel, Sony IMX636 — event-sensor vendors, unresearched

- ~~Loihi 2 / Hala Point — named repeatedly, never sourced directly~~ *(captured 2026-08-20, [[chips/loihi2-persistent-monitoring]] — Hala Point itself still unsourced)*
- Innatera Pulsar / T1 current status — only source is ~2 years stale; did Q2-2025 high-volume happen?
- SynSense Xylo Audio 2 — the wiki's best measured result; no vendor-primary source captured
- Analog IMC competitors (EnCharge, Mythic, Rain, Axelera) — in scope, entirely unresearched
- Fault-Tolerant Spike-Time Interface for Approximate Agreement in Distributed Neuromorphic Systems (arXiv:2608.18151) — multi-chip fault tolerance, less-common angle
- EventKitchen stereo event-camera dataset (arXiv:2608.04865) — new benchmark-adjacent dataset, modest novelty
- MorphAtt spiking-ViT attention accelerator (arXiv:2609.33207) — 32 nm synthesis only, 20–29 TOPS/W claimed, no tape-out
- RISP open-source neuroprocessor (arXiv:2609.38432) — synchrony-loop simulation; open-source, simulation-focused
- Benchmarking SNNs across sensing modalities on edge devices (arXiv:2609.00026) — open framework, NeuroBench-adjacent
- Zephyr: SNN audio denoising on an FPGA PE array (arXiv:2609.37711) — FPGA, unread
- Neuromorphic PRNG on a low-power FPGA (arXiv:2610.00719) — 3.24 mW at 120 kb/s, measured
- FerroNDS: neural dynamical systems on ferroelectric compute-in-memory (IOP NCE aeac81, 2026-10-14) — 14.7 nJ/neuron/inference at 10 kHz, simulation only (LTspice-fitted behavioral models)
- Graded-spike SNN accelerator on ZCU102 FPGA (IOP NCE aeaf15) — 251 FPS, 54.96 GOPS/W on DVS-Gesture; measured-vs-estimated unstated
- STISA single-shot SNN FPGA accelerator (arXiv:2610.19973) — no methodology in abstract; may be a late upload of a 2026 TCAS-I paper
- UnO-NeSy neuro-symbolic FeFET in-memory system (arXiv:2610.26530) — likely circuit-level simulation; unread
- PSA pruning-friendly sparse SNN conv accelerator (arXiv:2610.21313) — FPGA/ASIC-sim unclear
- BrainChip AKD1500 SPI co-processor chip (2026-10-22) — MCU-class Akida; only a third-party forecast quoted
- SpikeAid streaming spiking hearing aid (arXiv:2610.24696) — application-level; hardware unstated
- Hardware-matched SNNs for Purkinje-cell spike classification (arXiv:2610.37104) — MCU + SKY130 circuit; silicon-vs-simulation unstated, battery life estimated
- FPGAFly: 166.7k-neuron fruit-fly connectome on one FPGA (arXiv:2610.38118) — abstract unread; no energy figures verified
- Memristor accelerator for depression detection, CNN-LSTM (arXiv:2610.39420) — measured vs simulated unknown; vs CPU/GPU baselines
- ChroNoC network-on-chip (arXiv:2610.34083) — one-line summary only; unread
- SpikePose lightweight video pose estimation (arXiv 2611.06594) — hardware unstated; unread
- Fast local learnable SNN via neural-activity synchronization (arXiv 2611.11053) — algorithm-level; unread
- SpikeAD multiplication-free spike-controlled architecture (2611.00112) — small-object detection; hardware basis unread
- Compiling Constraints into Neuromorphic Ising Machines (2611.25352) — compiler angle; likely simulation/FPGA
- Xylo Audio 2 rover integration (arXiv 2611.27953) — captured, not ingested; proof of concept
- Diffusion LMs on 16-chip 28nm eFlash AIMC (arXiv 2611.32223) — captured, not ingested; mostly simulation
- Differential-time SNN accelerators (arXiv 2611.32758) — ASAP7 synthesis vs Loihi; no silicon
- SynSense Speck vs GPU energy post (2026-11-23) — vendor claim; underlying paper not located
- SHARP event-driven FPGA accelerator for dendritic recurrent SNNs (arXiv 2612.15178) — FPGA, not silicon; argues SNN sparsity fails on GPUs
- TU/e AI-agent-designed RISC-V + SNN accelerator (Tech Xplore, 2026-12-10) — passed prefab checks, not fabricated; university-release relay
- iHW INFERTRON 28 nm, YOLO at 0.5 W (Seoul Economic Daily, 2026-12-10) — company claim; spiking nature unclear
- BrainChip AKD2500 tape-out — still unconfirmed in ASX/press as of 2026-12-10; Dec-2026 target is BrainChip's
- SpiNNaker 2 dynamic neural manifolds, closed-loop control (NCE, 2026-12-11, doi 10.1088/2634-4386/aecdb1) — on-chip, but simulated maze; no energy figures
- TetraMem MLX300 12 nm analog-IMC tapeout (2026-10-27) — 50-80 TOPS/W is a target; foundry unnamed
- UCSC/Intel billion-parameter LLM on Loihi 2 press release (news.ucsc.edu, 2026-12-18) — ~100 tok/s at 2.5 W claimed; capture 403, paper paywalled (see Algorithms entry)

## Algorithms & toolchains

- NIR2FPGA: NIR to FPGA dataflow compiler (arXiv 2612.04296) — toolchain; results unread
- SPARC task-free class-incremental SNN learning, local rule (arXiv 2611.38823) — simulation only
- Calcium-based Hebbian STDP rule (NCE ae978d, 2026-11-27) — local rule, likely simulation
- Frequency-selective spiking reservoirs with resonate-and-fire neurons (arXiv 2610.37906) — reportedly beats LIF reservoirs on ten benchmarks; no hardware evidence
- RobustNCL fault-tolerant neuromorphic continual learning (arXiv 2610.31954) — injected faults, simulation

- Systematic surrogate-gradient function comparison — the 2019 "doesn't much matter" claim is still uncontrolled
- **SNN training energy vs ANN training energy** — no source in this wiki addresses it
- Any network trained on a *fabricated* analog array rather than simulation calibrated to one
- MatMul-free / attention-free architectures on neuromorphic substrates — the one measured win
- DCLL-family local learning rules beyond DVS-Gestures scale

- LoAS, SpikeX, Bishop — specialized sparse-event accelerators; the η≈1 target
- SATA and SpikeSim — open benchmarking harnesses, likely to recur across sources
- NIR (Neuromorphic Intermediate Representation) — gates NeuroBench's closed-algorithm category
- TTFS coding — the one SNN coding scheme that wins most capacity-matched configs
- A²SG: Adaptive Asymmetric Surrogate Gradients (arXiv:2606.11236) — claims ~6× lower training compute overhead vs a leading comparator
- AIGOR modular event-driven SNN inference architecture (arXiv:2607.03191) — compiler/architecture toolchain contribution
- "Time to standardize event-based vision processing" (Nature Sensors, s44460-026-00100-9) — proposed Event-SP standardization framework for event cameras
- IOP NCE Vol. 6: structural plasticity (Jadia et al., art. 014020) — publication date inside/outside this week's window unconfirmed
- Syn2Logic: end-to-end neuromorphic design automation (arXiv:2608.25536) — compiler/toolchain, unverified vs a real chip
- NeuRehab: RL+SNN rehab automation framework (IOP NCE, art. ae9215) — claims deployment on dedicated low-power hardware, measured-vs-simulated unverified
- Free-probability kernels for zero-rollout reservoir-computing hyperparameter selection (arXiv:2608.20998) — RC toolchain maturity angle
- Gradient-tunneling STDP-compatible feedback learning for neural microcircuits (arXiv:2609.08070, submitted Nature Machine Intelligence) — on-chip/local-learning weight-transport angle, simulation-only, comparable-not-breakthrough vs leading SNN online methods
- NMTK (NeuroMorphicToolKit) v0.6.5 — single-maintainer first public release claiming near-universal SNN-framework interop (snnTorch/Brian2/Lava/Nengo/Rockpool/PyNN/Akida via NIR); ⚠️ treat as unverified until independent adoption is seen, not an established toolchain like snnTorch/Rockpool/Nengo
- SNN streaming qubit readout (arXiv:2610.02129) — novel application; hardware path unclear
- Controllable stochastic quantization encoding for robust SNNs (arXiv:2610.01558) — adversarial robustness, no hardware
- MTLiquid multi-task liquid neural networks (arXiv:2609.33232) — no hardware or code stated
- CAFE differential encoding for FeFET compute-in-memory (arXiv:2610.19697) — variation robustness, reads as simulation; two independent survey signals
- Hybrid LIF-ABRF SNN spike detection for brain-machine interfaces (IOP NCE aea4ec) — 4.3× less memory; algorithm-level
- SpikeDuet follow-up: ANN and neuromorphic baselines on the same MCU — would size the SNN-energy gap
- Power-of-two LIF neurons (arXiv:2610.33658) — modeled energy only, no hardware
- EventCLR contrastive self-supervised few-shot event vision SNN (NCE aebe58) — software only
- Deep spiking Q-networks, encoding vs energy trade-offs (NCE aebaba) — game environments; energy basis unread
- Recurrent modular SNN reinforcement learning (arXiv 2611.14262) — simulation; unread
- AdaS-ViT test-time adaptive routing for spiking ViTs (2611.23728) — "ultra-high" energy claim; boundary unread
- EM-SDTrack spike-driven event-camera tracking (2611.22700) — software; energy basis unread
- Scenario-aware adaptive neuromorphic multimodal fusion (2611.07830) — unread
- ChronoProp timestep-decoupled SNN training (arXiv 2611.34381) — simulation; memory/time gains claimed
- Error tolerance of analogue in-memory inference across ImageNet classifiers (arXiv 2612.05118) — likely analysis/simulation; pairs with the LLM read-noise page
- 16 spike encoders for IMU activity recognition, NeuroBench metrics (NCE, 2026-12-11, doi 10.1088/2634-4386/aecdb0) — simulation; 10-30x energy is estimated, boundary unstated
- Incremental predictive coding under analog non-idealities (NCE, 2026-12-01, doi 10.1088/2634-4386/aecaf5) — simulation; bears on analog on-chip training conflict
- ITL-RSTDP reward-modulated STDP engine (arXiv 2612.24685) — FPGA; measured-vs-synthesis unstated
- ClockRace learned-lag-clock SNN on NeuroBench/event cameras (arXiv 2612.34537) — 94.18% keyword accuracy claimed; simulation only
- SEAL single-event in-sensor visual localization architecture (arXiv 2612.14425, 2026-12-09) — event-vision hardware; title only, status unknown
- MatMul-free LLM on Loihi 2, journal version (Nature Comput. Sci., 2026-12-16, doi 10.1038/s43588-026-01089-4) — paywalled; check vs existing Loihi 2 page

## Benchmarks

- OpenEVA event-based asynchronous network benchmark (arXiv 2612.00784) — software benchmark; release unconfirmed
- ANTShapes: event-based neuromorphic object classification benchmark dataset (arXiv:2608.27150) — new dataset, modest novelty, NeuroBench-adjacent
- NeuroBench 2.4.0 (2026-11-10) — adds Keyword FSCIL leaderboard entry SNN-CL2N; changelog only, no numbers

## Players & funding

- BrainChip Q2 FY2026 investor webinar (11 Sept 2026) held — AKD2500 Dec-2026 tape-out on schedule, Akida 1500 25% inventory sold, ~$20M cash runway, yield issues still under investigation; ⚠️ every capture attempt (investing.com ×2) hit a 403 — only secondary-relay content available, no clean primary this run; next quarterly (Sept 2026) is still the yield/volume checkpoint
- TSMC 22 nm eRRAM — the only foundry-node claim in evidence; no independent benchmark
- dorsaVi 22nm RRAM-CMOS validation chip fab start — ⚠️ single small-cap-stock-tipster source (smallcaps.com.au), unverified against any primary; dorsaVi's known business is biomechanical sensors, not chips — treat as unconfirmed until a second source corroborates
- Axelera AI Europa AIPU launch (2026-09-15, syndicated through 2026-09-23) — 629 TOPS INT8 digital-IMC edge/enterprise accelerator, named OEM partners (Dell, Supermicro), $1.5B pipeline claimed; digital-IMC competitive baseline per [[reference-sources]], 2 independent signals (Axelera press room + trade-press syndication)
- Mythic Defense Advisory Board formation (2026-09-16) — analog compute-in-memory (APU) vendor building a US DoD/IC procurement channel; viability signal for a named analog-IMC competitor, no technical content
- BrainChip Sequora licensable gen-AI IP (2026-10-14) — state-space models to 3B params claimed; no benchmark, no licensee
- Unconventional AI $475M seed — undated in search; verify date and scope before use
- ~~BrainChip Sept-quarter 4C~~ *(captured 2026-11-26)*
- T-Systems–Sparxity letter of intent (2026-11-03) — deployment planned 2028; not captured
- BrainChip Private Suite always-on demos, CES 2027 (GlobeNewswire, 2026-12-09) — primary release; 403 on capture, body unread
- BrainChip new Chairman + Section 249D notice (ASX, 2026-12-17) — filing text unread; secondary relay says 5.14% holders seek board changes; AKD2500 tape-out still unannounced
- BrainChip new Independent Non-Executive Director (ASX, 2026-12-20) + App. 3Z director interest notice (2026-12-23) — headline only; governance churn continues, AKD2500 tape-out still unannounced

## Programmes & policy

- ~~NICE 2027 (Apr 6–8, Sussex): paper deadline 2026-11-11~~ *(deadline passed; accepted-paper list next)*

- Lava (Intel) successor SDK — still unannounced as of 2026-09-24. New weak signal this run: an Intel job posting (2026-09-23, "AI Software Development Engineer – Neuromorphic Computing") references building kernels for "current and next-generation neuromorphic hardware" and "future neuromorphic products" — job-posting-level only, no SDK name, no chip name, no ship date. Widely-circulating "Loihi 3" specs (8M neurons, 4nm) trace to content-mill sources that self-contradict by admitting no official product sheet exists — not corroborated, not elevated here.
- DARPA "Firefox" programme (proposers day held 2026-09-21) — solicits neuromorphic photonics, in-sensor computing, and analog/optical hardware; $4–7M across Phases 1–3; BCI-centric framing, borderline wiki-fit (photonics-adjacent rather than a core spiking chip programme) but a dated, named-owner leading indicator worth a second look if a concrete award follows

## Related

- [[reference-sources]] — where the radar's inputs come from
- [[index]] — wiki-wide page catalog
