# BrainScaleS-2 substrate-aware training (hxtorch)

Heidelberg extends the PyTorch-based hxtorch simulator with modular behavioral models of BrainScaleS-2 (BSS-2) analog non-idealities (noise, range saturation, weight discretization, spike loss, mismatch) plus a hardware-aware backward pass. It is a software framework on existing silicon. It reports no training-accuracy, convergence, energy or noise-magnitude results; the benefit of substrate-aware gradients is stated as "currently underway".

## Device

BSS-2 is a mixed-signal CMOS ASIC (HICANN-X) plus an FPGA for control and data transfer. Technology node and foundry are not stated in the source. There is no memristor or other emerging-device layer.
- Analog neuron circuits emulate time-continuous adaptive exponential integrate-and-fire (AdEx) dynamics, typically accelerated 1000-fold versus biological real time (chip-level configuration).
- Synapses have 6-bit digital weights, with separate excitatory and inhibitory synapses. Spike routing is digital.
- Observables (synaptic currents, membrane voltage, adaptation current) are read through on-chip parallel ADCs. The default chip-global column-parallel ADC sampling period is roughly 6.25 µs, used for hardware-in-the-loop (HW-ITL) training.

## Method

Time-discrete AdEx SNN simulation in hxtorch. BPTT is implicit in the autograd backward pass. Simulation time step is typically about 1 µs.

**HW-ITL training:** the forward pass runs on BSS-2. The recorded observables overwrite the simulated ones. The backward pass runs on the simulation's graph.

Modeled effects:
- **Mismatch (fixed-pattern):** circuit-to-circuit variation, modeled as Gaussian parameter deviations.
- **Temporal noise:** an Ornstein-Uhlenbeck process (mean-reverting random walk) plus observation noise. Sigma is extracted from resting-neuron recordings via covariance.
- **Range bounds:** dynamic and readout limits via `torch.saturate()` with a surrogate backward pass (default exponential roll-off).
- **Weight discretization:** rounding, with no gradient effect. Default weight bounds are +/-63 with step 1, in DAC increments (matches the synapse circuits). Weight saturation is also modeled.
- **Spike-event loss:** user-supplied one-hot event-processing functions.

Two modes:
- **Hardware-aware:** the backward pass accounts for the effects.
- **Hardware-unaware:** only the forward pass does. This is for co-design studies.

Just-in-time code generation assembles the simulation from per-module Boolean flags and runs it via Python `exec()`. Automated on-chip characterization routines are part of hxtorch.

## Evidence status

**Evidenced:** BSS-2 hardware traces were compared with simulated recreations only qualitatively. Fig. 3 shows a membrane trace judged by "qualitative similarity". Fig. 4 shows membrane saturation at both bounds. Only one of each upper or lower bound type is reachable and measurable in the recordings.

**Claimed, not shown:**
- "Faithful reproduction" of circuit-level temporal noise and saturation. This rests on visual similarity in single traces.
- That training can be made "robust". The source says it "promises to be made robust".
- That the effects apply across mixed-signal substrates. Validation is on BSS-2 only.

**Caveat:** the simulated noise uses parameters extracted from the same measurements it is compared against. It is a fit, not a held-out validation.

This is simulation and software work. No task, dataset or accuracy baseline is reported. Comparisons to DYNAP simulators (ARCANA, DynapSim: weight discretization and mismatch only), the BrainScaleS wafer-scale ESS, SIMBRAIN (memristor arrays), Compass and the NorthPole Validator are qualitative.

## Novelty and blockers

Novelty is a refinement and recombination. Closest prior work is the authors' own HW-ITL training, which injects measurements in the forward pass only. New here:
- dynamic and readout noise
- range bounds with surrogate backward passes
- event loss
- automated characterization
- the aware/unaware backward switch
- per-module runtime code assembly

Stated blockers:
- Convergence and accuracy benefits are unquantified.
- Scaling to larger networks needs runtime optimization, because behavioral simulation is slow.
- Multi-compartment neurons, plasticity and homeostasis are not covered.
- The event-routing fabric is abstracted away.
- Calibration cannot fully remove mismatch, because of finite parameter resolution, shared parameters and residual variation.
- Porting to the event-driven jaxsnn requires reformulating the noise models.

## Maturity and commercial signal

hxtorch is open source (electronicvisions/hxtorch). Full-pipeline runs need BSS-2 hardware access. There are no independent reproductions and no quantitative results to reproduce. There is no commercial signal: this is academic work (Heidelberg University), funded by EC Horizon Europe (EBRAINS 2.0) and the DFG STRUCTURES Excellence Cluster.

## (synthesis)

This supports, in mechanism terms, the view that analog non-idealities distort plain gradient training, and it defers the quantification. It makes no energy claim, so it is silent on the SNN energy payoff. As an off-chip or HW-ITL alternative to in-situ training, it has no evidence either way yet.

## Source

- raw/research/weekly-2026-12-10/01-bss2-substrate-aware-training.md ("A Composable Framework Enabling Substrate-Aware Training for Mixed-Signal Neuromorphic Hardware"). The summary does not give an arXiv id or URL.
- Code: https://github.com/electronicvisions/hxtorch

## Related

- [[brainscales2-chiplet-interconnect]] — same platform; scaling side versus this training and software side
- [[analog-training-nonidealities]] — device-level analog non-ideality effects on training
- [[snn-training-surrogate-gradients]] — surrogate backward passes
- [[../conflicts/analog-onchip-training-viability]] — in-situ versus off-chip or HW-ITL training
- [[dynapse-neuromodulation-gain-reservoir]] — another mixed-signal chip-in-the-loop setup
- [[memristor-array-integration-gap]] — simulation-versus-hardware gap
- [[../players/roster]] — Heidelberg / BrainScaleS entry
- [[../weekly-briefs/2026-12-10]] — brought in by the 2026-12-10 weekly sweep
