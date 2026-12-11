# HZO Nanolaminate BEOL FeCAPs with Capacitive Readout

IBM Research Europe–Zurich compares a solid-solution Hf0.5Zr0.5O2 (HZO) film against fine-period (0.5 nm) and coarse-period (1.7 nm) HfO2/ZrO2 nanolaminates in BEOL-compatible, WOx-integrated ferroelectric capacitors (FeCAPs). The authors claim the fine-period laminate gives about 25% higher remanent polarization and a 66% larger capacitive memory window at a selected bias. All evidence is from single capacitors on a blanket Si/SiO2 wafer in a research cleanroom: no arrays, no CMOS, no network or task.

## Terms

- **FeCAP**: two-terminal ferroelectric capacitor (not a transistor); cross-point compatible.
- **BEOL** (back end of line): the metal/interconnect layers built after the transistors; limits process temperature, stated here as roughly 400 °C or below.
- **2Pr**: twice the remanent polarization, i.e. the total switched charge density between the two polarization states.
- **PUND**: positive-up-negative-down pulse test; separates switching charge from leakage and linear dielectric response.
- **Wake-up**: cycling needed before the polarization loop opens fully; pristine loops here are pinched.
- **Capacitive memory window (CMW)**: difference in small-signal capacitance between the two polarization states, read at subcoercive bias (too low to switch the film). Here expressed in units of full-stack relative permittivity.
- **ms-FLA**: millisecond flash-lamp anneal, used to crystallize the film within the BEOL budget.

## Device

~10 nm HfO2/ZrO2 layer grown by plasma-enhanced ALD at 300 °C. Stack: 10 nm Al2O3 barrier, 30 nm TiN bottom electrode, 1 nm Al2O3 scavenging barrier, ~10 nm HZO, 2 nm WOx, 10 nm TiN + 50 nm W top electrode. Three variants: SS (solid solution Hf0.5Zr0.5O2), NL1 (10x[0.5 nm ZrO2/0.5 nm HfO2]), NL2 (3x[1.7 nm ZrO2/1.7 nm HfO2]). Crystallized by ms-FLA: 375 °C preheat, 20 ms, 70 J cm^-2 pulse under a 20 nm W cap. Pads are 20 and 40 µm radius. Readout is capacitive; the authors propose partial switching to encode analog weights, but no analog levels are demonstrated.

## Evidenced (capacitor-level measurements)

Electric fields are nominal, E = V/13 nm over the full 1 nm Al2O3 + 10 nm HZO + 2 nm WOx stack, so they include 3 nm of non-HZO oxide.

- 2Pr after wake-up (PUND, ±4.5 V, 1 kHz, five capacitors per configuration): SS 29.0 µC cm^-2; NL1 36.1 µC cm^-2 (about 25% above SS); NL2 24.5 µC cm^-2 (15% below SS). Nonmonotonic in period.
- Coercive fields: SS +2.10 / -1.74 MV cm^-1; NL1 +2.19 / -1.81 (within 5% of SS); NL2 +1.90 / -1.46 (mean magnitude about 13% lower). Loop-center offset 0.18 (SS), 0.19 (NL1), 0.22 (NL2) MV cm^-1.
- Low-bias 2Pr at about 2 V (1.5 MV cm^-1): NL1 18, NL2 13, SS 11 µC cm^-2 (NL1/SS about 1.6, narrowing to about 1.2 at 4.6 V). Source figure is in Supporting Information, which was not available to the wiki.
- CMW (1 kHz C-V, one 40 µm-radius device per configuration, SS and NL1 only): zero bias 0.48 (SS) vs 0.60 (NL1), +25%; at +0.72 V subcoercive bias 1.39 (SS) vs 2.31 (NL1), +66%.
- Endurance (bipolar triangular ±3.0 V, 100 kHz, to 10^8 cycles; diagnostics at ±3.5 V, 1 kHz): mean normalized 2Pr at 10^8 cycles about 70% (SS), 98% (NL1), 105% (NL2) of each device's post-wake-up value. Device count not stated in the text.
- Wake-up: 1000 cycles each at ±3.5, ±4.0, ±4.5 V, 1 kHz, or 1000 cycles at ±4.5 V; comparable final 2Pr. Data from four 20 µm capacitors per chip.
- GIXRD (SS and NL1 only): main o(111)/t(011) peak near 2θ about 30.5°, FWHM 1.50 ± 0.01° (SS) vs 1.36 ± 0.01° (NL1), about 10% narrower. Monoclinic area about 4% (SS) vs about 3% (NL1), indicative only.
- STEM grain size: median about 6–7 nm (NL1) vs 12–13 nm (SS) in final devices, but the ordering reverses after the crystallization stage, so no consistent trend.
- Not reported: retention, on/off ratio, number of conductance levels, linearity, device-to-device variability beyond ±1σ bands, energy per operation.

## Claimed

- Fine-period lamination improves polarization and capacitive window at matched thickness and anneal; mechanism (nucleation/interface effect) is hypothesized, not shown. Layering in NL1 was not resolved (intermixing vs resolution limit).
- Late-cycle NL1 behavior (dip, then rise with added leakage and asymmetry) is attributed by the authors to a non-switching charge contribution.
- A milder ms-FLA step might be possible thanks to the polarization margin: "to be verified".
- Applications (in-memory computing, embedded nonvolatile storage) are authors' speculation. No customer or product named; funding is EU/Swiss public (CONCEPT 101135946, TOPOCOM 101119608, FIXIT 101135398).

## Caveats

- The 66% CMW gain is one device pair at a selected bias; the zero-bias gain is 25%. NL2 is absent from CMW and GIXRD.
- Endurance is normalized to each device's own start. A final 98–105% hides leakage-inflated 2Pr growth, which the authors concede; the same artifact class as in [[fefet-endurance-measurement-artifacts]].
- The BEOL claim rests on 300 °C ALD and a transient flash; the 375 °C preheat is close to the stated ~400 °C limit.
- Stated blockers: crystallization pathway unresolved (phase, strain, oxygen vacancies, grain boundaries not separated); interfacial Al2O3/WOx layers add equivalent oxide thickness; built-in offset about 0.2 MV cm^-1; wake-up required; SS fatigue to about 70% at 10^8 cycles. The 36.1 µC cm^-2 figure is not compared with other HZO results in the source.
- Supporting Information is available only on request; no code or data release; single group, no independent reproduction.

## (synthesis)

- Refinement, not a step change. Closest prior work is the same group's BEOL HfO2/ZrO2 nanolaminate synaptic weights (Bégon-Lours et al., Adv. Electron. Mater. 2024) and Hamming-Green et al. (EDTM 2024). New here: a systematic period comparison at matched thickness and ms-FLA conditions, with capacitive-readout evidence.
- Like [[memristor-array-integration-gap]], this is capacitor-level evidence with no array or peripheral data; it does not move any commercial-viability date. It shows capacitive (not resistive) readout of ferroelectric HZO being pursued in BEOL.
- Within 10^8 cycles measured directly, SS fatigue is real; compare the reliability framing in [[hzo-ferroelectric-capacitor-reliability]].

## Source

- raw/research/weekly-2026-12-10/03-hzo-nanolaminate-beol-fecap.md (arXiv 2612.12871, https://arxiv.org/pdf/2612.12871)

## Related

- [[hzo-ferroelectric-capacitor-reliability]]
- [[hafnia-beol-synaptic-weights-xp018]]
- [[fefet-endurance-measurement-artifacts]]
- [[memristor-array-integration-gap]]
- [[cmos-rram-beol-integration]]
- [[fefet-analog-imc]]
- [[../weekly-briefs/2026-12-10]] — brought in by the 2026-12-10 weekly sweep
