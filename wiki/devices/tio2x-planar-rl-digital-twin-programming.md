# RL digital-twin programming of a planar TiO2-x memristor

A PPO reinforcement-learning agent is pretrained on a VTEAM-based digital twin (a phenomenological, single-state-variable memristor model) of one four-terminal planar TiO2-x memristor, then fine-tuned on the real device. It programs 32 linear conductance levels in 45.3 write pulses on average, about 13x fewer than the authors' own feedforward-pulse scheme (~600 pulses). Everything on hardware is one device (plus one unseen validation device). Crossbar inference impact is simulated only. Maturity: method demonstrated on one device (Univ. of Osaka, arXiv 2611.36947).

## Device

- **Structure (evidenced, paper supplementary S1):** epitaxial TiO2-x film on insulating rutile TiO2(001), pulsed laser deposition at 500 C, O2 partial pressure ~1e-4 Pa. Four Pt electrodes, SiO2 passivation, e-beam patterned; electrode spacing scale bar 25 um. Research-lab planar device, not CMOS-integrated; no node, fab or BEOL (back-end-of-line metal stack) path. The authors say process immaturity limited device count and uniformity.
- **Mechanism:** bulk-type (non-filamentary) 2-D redistribution of oxygen vacancies in the film plane. Conductance changes gradually with pulse history instead of through a filament forming or rupturing. Write pulse Vw on T2/T4, T1/T3 grounded, read at 0.1 V on T1. Positive Vw potentiates (raises conductance), negative depresses.
- **Rig:** Keithley 3706A switch matrix plus Keysight B1500A or B2900 SMU (source-measure unit); room temperature, ambient air. Write pulses are 2 s long, a bench-rig choice, not a device limit.

## Method

- **Twin:** VTEAM with a custom exponential window f(x,V) = exp(-gamma x + h|V|), fitted by Differential Evolution to 12 voltage trajectories (0.3-7 V, 200 pulses each, constant-amplitude trains only). Uniform additive noise stands in for cycle-to-cycle variability. The authors admit simulated episode lengths are near-deterministic across seeds, so the twin does not reproduce real variability.
- **Task:** traverse L=32 linearly spaced conductance levels from the high-resistance state (HRS) without skipping. Potentiation only; the depression fit was too poor for RL demonstration.
- **Agent:** PPO (stable-baselines3) with a 2-layer Transformer feature extractor (64-d). Observation is the last 4 steps of [normalised resistance, applied voltage, normalised level index]. Action is a discrete choice among 12 write voltages. Reward is a step penalty plus an exponential level-success term plus movement, jump and terminal penalties, scheduled over a 5-stage curriculum: four simulation stages, then one hardware stage. Three curricula (A/B/C) trade accuracy against efficiency. Sim stages are ~80% of all training steps; on-device fine-tuning is ~5e4 steps.
- **Novelty (synthesis):** systems integration, not a new mechanism. The parts are standard (VTEAM, PPO, curriculum, sim-to-real, AIHWKit). The new pieces are an open Gymnasium-compatible measurement-plus-RL stack, curriculum reward scheduling, and an analysis of twin error by voltage regime. The "first integrated" claim is the authors' ("to the best of our knowledge") and is unverified.

## Measured numbers and boundaries

All hardware figures are single-device. No array or chip was measured.

| Quantity | Value | Boundary |
|---|---|---|
| Conductance window | G_HRS ~0.885 mS to G_LRS ~0.962 mS | Single device; programming window 1040-1130 ohm |
| Span, on/off, per-level step | ~77 uS, ~1.09, ~2.4 uS at L=32 | Author-derived (summary reader), not stated in the paper |
| Twin R2, full range | 0.807 potentiation, 0.452 depression | Single device, Fig. 3c |
| Twin R2, 1040-1130 ohm window | 0.958 potentiation, 0.896 depression | Same; inside the programming window only |
| Twin R2 per voltage (potentiation) | 0.79-0.98 for 0.75-7.0 V; <= 0.54 for \|V\| <= 0.5 V (some negative) | Poor at low amplitude |
| Rollout reward, 32 levels (Curriculum A) | 32 sim; 15.3 direct hardware transfer; 30.2 after fine-tuning | Max 32 under an overshoot-only metric; not comparable to training reward |
| Overshoot events per episode | 0.601 direct; 0.203 fine-tuned | Hardware |
| Episode length | 63.0 steps sim; 45.3 steps hardware (fine-tuned) | Hardware figure is the 45.3 pulse count |
| Programming accuracy (A / B / C) | 0.82 / 0.85 / 0.89 | 200 episodes, unseen device, after adaptation; Eq. 14 = mean of 1 - \|G - G*\|/dG, i.e. ~0.18 level-spacing mean error for A (author-derived reading) |
| Mean pulses (A / B / C) | 45.3 / 124.0 / 208.4 | Same |
| Baseline FFP (feedforward pulse) | ~600 pulses, "highest accuracy" | Authors' own prior scheme, same device; accuracy value not extracted (may be in Fig. 6/7) |
| Pulse efficiency | ~1.4 pulses/level; ~13x fewer than FFP (600/45.3 = 13.2) | One 32-level ramp from HRS, one read per write; excludes HRS reset and training cost |
| Speed | 200 eval episodes: 3.6-5.8 s sim vs 29-40 h device, ">1e4-fold" | Wall-clock per episode only; excludes NN update compute and ~5e4 on-device fine-tuning steps |
| Inferred bench time (author-derived, to check) | ~10-15 s per hardware step; ~1 week for 5e4 steps | Rough inference by the summary reader, not in the paper |
| Simulated crossbar inference (AIHWKit) | MNIST (LeNet-5) 98.85%; CIFAR-10 (ResNet-18) ~95%; GTSRB (ResNet-18) ~98% | Simulation; 32-level quantisation, weights sampled from measured per-level conductance distributions, N=200 per method, differential G+/G- pairs, 16-bit ADC and read noise modelled; Ideal/FFP/A/B/C within <0.3% on MNIST and CIFAR-10, converging on GTSRB |
| Caltech-101 (ResNet-34, ~21M params) | Monotonic degradation with placement imprecision | Exact values plots only (Fig. 7b) |

Not measured or not stated: endurance, retention, read disturb, programming energy, per-pulse latency beyond the 2 s write pulse, wafer-scale device-to-device variability, depression-direction RL results. No energy or TOPS/W figures.

## Comparison honesty

- **Baseline is the authors' own.** FFP is the same lab's prior scheme (Nanoscale Horiz. 2025), adapted to this device. No comparison against iterative write-and-verify (IWV) or other learned programmers, including Yang et al. (AICAS 2025, RL memristor control), on the same device; they appear only in related work.
- **The 13x headline is on insensitive tasks.** Parity with FFP holds for MNIST, CIFAR-10 and GTSRB, which the paper itself shows barely respond to placement error. On the one sensitive task (Caltech-101), Curriculum A is worse than FFP; the authors say so.
- **Training cost excluded.** The 45.3-pulse count leaves out ~5e4 on-device fine-tuning steps and the sim stages; FFP needs no RL training. Per-device cost-to-deploy is plausibly higher for RL (synthesis). Amortisation depends on policy transfer across devices, shown only for one unseen device on the same substrate.
- **Speedup is rig-limited.** It compares simulator wall-clock to a bench rig with 2 s pulses. Real memristor write speeds are far faster, so the >1e4-fold figure is partly a test-setup artefact.
- **Crossbar impact simulated only.** Weights are drawn from one device's measured distributions. No crossbar was built; wire resistance, IR drop, sneak paths and ADC/DAC cost are outside the placement-error analysis beyond AIHWKit defaults.

## Maturity and blockers

Maturity: single device (one lab-fabricated planar device plus one validation device); programming demonstrated on hardware, inference simulated. Below small-array level. Closer to "method demonstrated on one device" than to a deployable programming scheme. No commercial signal: academic work with no players, rounds or dates claimed.

Blockers stated by the authors:
- Twin fidelity: VTEAM neglects Joule-heating-assisted vacancy diffusion and models variability as additive uniform noise. Reliable only for potentiation, inside 1040-1130 ohm, at >= 0.75 V.
- Twin calibrated on constant-amplitude trains only; mixed-amplitude validity is assessed indirectly via transfer.
- Real sim-to-real gap: 15.3 vs 32 reward on direct transfer; ~5e4 on-device steps still needed.
- Potentiation only; bidirectional programming is future work.
- No wafer-scale validation; device-to-device variability untested. The claim that the Transformer history window can absorb device variation is argued, not shown.
- 32 levels cap accuracy on harder tasks (GTSRB bottleneck is quantisation, not placement).
- Generalisation to other device types is asserted, not tested.

Reproducibility: code and measurement data at github.com/DIAOZHUO/MemDigitalTwin (claimed available). Beyond reward tables and network structure, PPO hyperparameters were not in the text read. The physical device is not commercially available.

## Source

- `raw/research/weekly-2026-12-03/02-memristor-sim2real-rl.md` — Diao, Tohei, Sakai (Univ. of Osaka), "Digital Twin-Enabled Sim-to-Real Reinforcement Learning for Linear and Multi-Level Analog Memristor Programming", arXiv 2611.36947.

## Related

- [[memristor-device-engineering]] — material families and the pulse-protocol lever; this is a learned pulse protocol for a bulk-switching TiO2-x device
- [[memristor-array-integration-gap]] — device-level programming gains here do not address ADC/DAC cost, leakage or array blockers; another single-device-only datapoint
- [[analog-training-nonidealities]] — same nonlinear/stochastic update problem, handled here by closed-loop RL programming rather than a training algorithm
- [[cmos-rram-beol-integration]] — contrast: this device is not CMOS-integrated
- [[optoelectronic-rram-photonic-programming]] — another pulse-protocol-defined programming scheme at single-device academic status
- [[analog-local-learning-imperfect-synapses]] — alternative route: tolerate imperfect writes via the algorithm instead of programming precisely
- [[../chips/megatron-pcm-cim-soc]] — measured-silicon contrast; programming precision at array scale
- [[../chips/loihi2-onchip-q-learning]] — disambiguation: RL as on-chip task learning, not as a device programmer
- [[../viability-ledger]] — memristor/RRAM row: programming-cost blocker evidence, still single-device
- [[../weekly-briefs/2026-12-03]] — brought in by the 2026-12-03 weekly sweep
