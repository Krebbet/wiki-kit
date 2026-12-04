# α-In2Se3/graphene FeFET: retention vs temperature and graphite screening

First measured retention data in the wiki for a 2D van der Waals (vdW) ferroelectric: exfoliated ~20 nm α-In2Se3 on a graphene read channel. States relax in seconds to minutes at 300 K (τ ≈ 26 s) but hold below 100 K. A graphite electrode on the In2Se3 is calculated, not measured, to cut the depolarization field by about 66% and gives stable states at 300 K on one device, with no quantified room-temperature retention. Five hand-made lab devices, no integration path, no commercial signal.

## Stack

- Material: exfoliated ~20 nm α-In2Se3 (R3m; in-plane and out-of-plane polarization are coupled). A vdW ferroelectric is a layered crystal whose layers bond weakly, so it can be exfoliated and stacked without lattice matching. At ~20 nm this is not few-layer, so the "ultrathin, low-power" pitch is untested here.
- Read transducer: Hall-bar graphene channel. Polarization is read as the shift of the graphene Dirac point (the gate voltage of minimum conductance), ΔVd. Switching polarization changes graphene carrier density.
- Layout: graphene / optional hBN spacer / In2Se3 on a SiO2/Si++ back gate. D1, D3, D4 have the hBN spacer; D2 and D5 do not. D4 adds a graphite electrode directly on the In2Se3.
- Mechanism (authors' reading): the depolarization field (the field the polarization's own bound charge sets up against itself when electrodes screen it incompletely) plus thermally activated domain dynamics. The authors argue against charge trapping, based on cumulative pulse response.
- Fab: mechanical exfoliation and manual vdW transfer. No foundry, no CMOS or BEOL (back-end-of-line metal stack) path discussed. The channel is graphene, not a Si FET.

## Evidenced: retention by temperature

All data are single-device, lab bench, measured down to 1.6 K.

| Quantity | Value | Conditions |
|---|---|---|
| Polarization-induced charge Δσp, D1 | 0.008 µC/cm² (300 K) to 0.028 µC/cm² (50 K), ~4x | from ΔVd |
| Δσp, D2 (no hBN) | 0.13 µC/cm² | below 100 K |
| Relaxation time constant τ, D1 | ≈ 26 s | 300 K, fit R(t)=R0+A·exp(-t/τ) |
| τ, D1 | 588 s | 150 K |
| τ, D1 | ~2×10^4 s, ~99.9% retention | below 100 K, "over the measurement window" |
| PFM domain contrast | still present after 2000 s | zero bias, separate flake on Au/SiO2/Si; coercive voltages +0.5 V / -4.57 V; no decay quantified |

Caveats:
- The window length behind the <100 K figure is not stated, and that τ is extrapolated from near-saturated data.
- The cryogenic number is not product-relevant.
- D3 shows the same trend, but only in the supporting information, which was not available.
- D1 potentiation used -5 V, 200 ms pulses in steps of 10. ΔVd shrinks at slower back-gate sweep rates within ±30 V.

## Evidenced vs unquantified: room-temperature retention with graphite (D4)

- Measured: D4 Δσp ≈ 0.042 µC/cm² at 300 K, 5x D1's 300 K value. 100 pulses of ±3 V, 50 ms give stable high- and low-resistance states.
- The only retention figure is a "small decay rate of order ~10^4 s". It reads as a time constant, but there is no fit, no table and no on/off ratio.
- **D4 room-temperature retention has no quantified number.** There is no stated time window and no definition of the decay metric. There is also no D4 retention measurement across temperature.
- Attribution to screening is confounded. D4 is one device compared against D1-D3, and hBN, thickness, flake and gate geometry are not controlled.

## Calculated, not measured: graphite screening

- Unscreened D1: depolarization field 592 kV/cm. Inputs: P⊥ = 0.9 µC/cm² (theory), εFE = 17, 20 nm thickness.
- With graphite (ε_g = 3ε0, screening length ls ≈ 0.4 nm): ≈221 kV/cm, "roughly 66%" lower.
- All inputs are literature values, not extracted from these devices. The residual 221 kV/cm is still large.
- (synthesis) The calculation shows the direction of the effect. It does not show that this mechanism explains D4's behavior.

## MNIST "recognition probability"

- Method: a software 400-100-10 MLP (28x28 downsampled to 20x20) whose weights come from one device's measured conductance-vs-pulse table. Not spiking, no learning rule, no array, no energy figure. Degradation over time is simulated from the measured relaxation.
- D1: 20 conductance states, held ~5000 s at low T, decays rapidly at higher T. No percentage in the text.
- D2 at 100 K: 200 states (±5 to ±10 V crescent pulses, 50 ms, 30 s interval). ">99%" per-digit calibration probability, ">80%" recognition probability on extra handwritten samples. With 20 states under a different pulse scheme: 68%.
- D4 at 300 K: 200 and 20 states "comparable" to D2 at 100 K. No numbers in the text.
- Caveats: "recognition probability" is not a standard test accuracy. The test-set size is unstated and there is no software-ANN baseline, so none of these numbers can be placed in context. One device's table serves as every weight, so variability and crossbar effects are absent.

## Not reported

On/off ratio, endurance (cycles), variability beyond five devices, switching energy, switching speed beyond 50-200 ms pulses, conductance linearity or asymmetry, retention at 85 °C or any elevated temperature.

## Maturity and blockers

- Maturity: 5 hand-made exfoliated Hall-bar lab devices, below "small array". The paper itself presents a mechanism study with a thin neuromorphic add-on.
- Commercial signal: none. Academic (IIT Kharagpur, S.N. Bose Centre, NIMS, AFRL). Funding from India DST Nano Mission, AFOSR, JST CREST and MEXT WPI. No company, roadmap or dated claim.
- Stated blockers: fast room-temperature relaxation under weak screening, and weight drift against inference reproducibility. Stable states need cooling or screening.
- Implied but not stated: endurance, variability, scalable growth and transfer, CMOS integration.
- Integration path: none. Contrast [[hafnia-beol-synaptic-weights-xp018]], a CMOS-compatible ferroelectric synapse.
- Novelty: refines existing graphene/α-In2Se3 FeFET work (Wan et al. 2019; Nahid et al. 2024). The new parts are the temperature-dependent retention study, the graphite-screened device and the pulsed multilevel states.
- Reproducibility: no code or data release stated.

## Comparison to other wiki ferroelectrics

- [[fefet-analog-imc]] says no retention was measured there. This is measured FeFET-type retention, but on a different (2D) material, not Si or HfO2.
- [[hzo-ferroelectric-capacitor-reliability]] covers another polarization-loss mechanism (vacancy and electrode charge transfer). Both stories turn on interface and electrode screening.
- No retention comparison to HZO, other FeFET or memristor devices is made in the paper.

## Source

- raw/research/weekly-2026-12-03/04-in2se3-fefet-retention.md (Ghosh, Paul, ... Maity, Kochat; arXiv 2611.35698)

## Related

- [[fefet-analog-imc]]
- [[hzo-ferroelectric-capacitor-reliability]]
- [[hafnia-beol-synaptic-weights-xp018]]
- [[memristor-device-engineering]]
- [[memristor-array-integration-gap]]
- [[analog-training-nonidealities]]
- [[../viability-ledger]]
- [[../weekly-briefs/2026-12-03]] — brought in by the 2026-12-03 weekly sweep
