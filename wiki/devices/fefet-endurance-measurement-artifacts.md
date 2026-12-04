# FeFET Endurance Measurement Artifacts

Zilberman, Dahan et al. (Technion + GlobalFoundries Dresden, arXiv 2612.01721) show that FeFET endurance extracted with destructive bipolar readout can be inflated by orders of magnitude (apparent endurance >1e8 cycles) by an unoptimized inter-pulse delay or pulse amplitude. They propose a validation protocol (a unipolar-read diagnostic, delay/voltage sweeps, subthreshold-swing tracking). Evidence is single discrete 28 nm FeFETs at 300 K; no arrays. Treat any FeFET endurance number reported without its pulse scheme and timing as unverified.

## Mechanism

- Device: n-type FeFET (a transistor whose gate dielectric is ferroelectric; polarization reversal shifts the threshold voltage Vt, which is the stored state). Stack: TiN / ~10 nm Si-doped HfO2 / ~0.8 nm SiO2 interfacial layer (IL) / p-Si body, on GlobalFoundries 28 nm bulk and triple-well (TW) processes. Test devices W=L=0.5 um (most figures) and 1 um (Fig. 9).
- Reliability is limited by charge trapping at the SiO2:HfO2 interface and in the HfO2. Trapped charge also shifts Vt, so memory-window (MW = HVT - LVT, the high- and low-Vt state separation) loss mixes real degradation with reversible trapping.
- Bipolar readout (BR): the readout itself applies opposite-polarity pulses. It is destructive, and it traps and detraps charge. Combined with a short inter-pulse delay tD, detrapping between cycles can be incomplete or complete, so measured MW closure depends on timing, not only on the device.
- Mechanism (partial switching vs detrapping) is **inferred** from Vt and subthreshold-swing (SS, mV/dec of gate voltage per decade of drain current) trends. It is not measured directly. No trap-density extraction (SS is used qualitatively only).
- Naming used below: BW = bipolar write, UW = unipolar write, BR/UR = bipolar/unipolar read. The BW-UR scheme is the proposed diagnostic.

## Quantified sensitivities

All values are single-device, 300 K bench measurements. Endurance is defined as the cycle count at which MW falls to 50% of initial (Vt extracted at ID = 1e-7 A, compliance 1e-6 A, VD = 0.2 V, tRAW >= 1 s). tRAW is the delay before read-out after the stress pulses (the summary does not expand the symbol, so treat this reading as an assumption).

| Knob | Condition | Result | Status |
|---|---|---|---|
| Inter-pulse delay tD | Fig. 8: tD = 10 ms, 1 ms, 1 us; VP=4.5 V, VN=-4.8 V, tRAW=3 s, 50 ns triangular pulses, TW 0.5 um | Cutting tD by 4 orders of magnitude raises apparent endurance by roughly 4 orders. At tD = 1 us only small SS degradation after 1e8 cycles. | Evidenced. Per-tD endurance values are on plots only; the text gives just the "four orders" claim. |
| Negative amplitude VN | Fig. 9: 1 um, VP=4.5 V, tRAW=3 s | VN=-3.5 V closes MW within ~1e4 cycles by symmetric HVT/LVT convergence, with negligible SS degradation. VN=-4 V keeps ~50% of initial MW beyond 1e4 cycles, with pronounced SS degradation. | Evidenced. |
| Sampling VGS (current-based MW) | Fig. 7, compliance 1e-6 A | At VGS=0 V state separation vanishes after ~1e2 cycles. At VGS=1.25 V it persists to ~1e4 cycles. | Evidenced. |
| Read scheme | Fig. 5: VP=4.5 V, VN=-3.5 V, tD=1 us, tRAW=3 s | BW-BR shows prolonged apparent endurance. BW-UR shows rapid MW closure. SS degradation in BW-BR especially after 1e8 cycles. | Evidenced; no cycle counts in text. |
| Unipolar write | Fig. 4: 0.5 um, +/-4.5 V, tP=tN=tD=10 us, tRAW=1 s | Under positive-pulse (PRG) cycling, 1e1 to 1e8 cycles: LVT-curve SS rises 160 to 220 mV/dec, HVT-curve SS 140 to 235 mV/dec. ERS cycling gives ~20 mV/dec SS rise (LVT only). In UW-UR at ~1e8 cycles Vt after PRG exceeds Vt after ERS (state reversal). | Evidenced. |
| Pulse rise/fall time | Fig. S5: 50 ns vs 500 ns triangular, VP=4.5 V, VN=-4.8 V, tD=1 us | 50 ns gives substantially longer apparent endurance. | Plots only; no numbers in text. |
| Process flavor | Fig. 10: 28 nm TW vs bulk, 0.5 um, VP=4.5 V, VN=-4.8 V, tD=1 us, tRAW=3 s | TW looks more durable. Authors attribute this probably to longer detrapping time in TW, not true superiority. | Plots only; attribution is the authors' inference. |
| Readout order | Fig. S4: VP=5 V, VN=-5 V, tP=tN=100 us, tD=1 s, tRAW=3 s | PN vs NP order: negligible difference. | Evidenced. |

Not reported: retention, on/off ratio, linearity, energy, analog-level variability. Temperature: 300 K only; the authors caution that low-temperature endurance may be inflated (slower detrapping), but did not measure it.

## Validation checklist

Assembled from the ingest summary of the paper's protocol (the summary does not reproduce the paper's Table 1 verbatim, so this is a reading guide, not the paper's table).

1. State the full pulse scheme: write polarity (BW vs UW), read polarity (BR vs UR), amplitudes VP/VN, pulse widths, rise/fall times.
2. State the inter-pulse delay tD and the delay before read-out (tRAW). Sweep tD; an endurance number that scales with tD is a detrapping artifact.
3. Run a unipolar-read (BW-UR) diagnostic alongside bipolar read. A large gap between BW-BR and BW-UR endurance flags masking.
4. Sweep pulse amplitude (especially VN). A MW that closes at one VN and survives at another is a window-closure or partial-switching signature, not a lifetime.
5. Track SS alongside MW. Negligible SS change with MW closure vs pronounced SS change with retained MW indicate different failure modes (Fig. 9).
6. Report the VGS used for current-based MW and the compliance current (Fig. 7).
7. Publish transfer curves, not only the extracted MW.
8. Report temperature. Low-T results may be inflated.

## Honesty and maturity

- **Evidenced:** the tD, VN, VGS and read-scheme dependences above, on one stack, from one group.
- **Inferred:** the partial-switching vs detrapping mechanism; the TW-vs-bulk attribution.
- **Claimed about others:** the authors critique unnamed conventional BW-BR tests (Table 1 cites refs 25, 26, 29, 30, 39, 40) as potentially inflated. They did not re-measure other groups' devices, so this is inferential. One earlier study (Yurchuk 2016, ref 20) found the opposite tD dependence; the authors reconcile it via asymmetric pulses (VN=-6 V, VP=4 V) but did not test that.
- Limits: one fab and stack (SiO2-IL FeFET), 300 K, SS qualitative only, several endurance values on plots only. No code; data on request.
- Maturity: single discrete devices on a 28 nm foundry process. Methodology paper; no array, chip or inference/training numbers.
- Novelty is refinement, not a new device. Closest prior work: Phadke et al. 2025 (IEEE TED 72, 2312), Beyer et al. IMW 2024, Kleimaier NVMTS 2024, and the authors' own DRC 2025 and EDTM 2024 work.

## Blockers

- Limited FeFET endurance (charge trapping at the SiO2:HfO2 interface) remains the key reliability bottleneck; the paper's conclusion calls it "a primary bottleneck to commercial adoption". Non-SiO2 or no-IL stacks reportedly endure better (cited, not measured here).
- No standardized reporting of pulse schemes, timing, readout protocol and transfer curves, so cross-study benchmarks are unreliable.
- Microscopic trap location and mechanism unresolved; no quantitative trap density.

## Why it matters for this wiki's FeFET claims

- (synthesis) [[fefet-analog-imc]] reports no endurance, so no number there is invalidated. But any FeFET or HZO endurance figure that enters the wiki from a single-tD, bipolar-readout measurement should carry this caveat until the protocol is stated.
- (synthesis) Cross-paper endurance tables, such as the single-device comparison in [[memristor-device-engineering]], mix protocols; the caveat applies in spirit even for non-FeFET families.
- [[hzo-ferroelectric-capacitor-reliability]] also finds inter-pulse-delay dependence of ferroelectric degradation, but on capacitors and with a different stated mechanism. Do not merge the two findings.
- Read hafnia-synapse endurance claims in [[hafnia-beol-synaptic-weights-xp018]] against the checklist above.
- Commercial signal is thin: GlobalFoundries Dresden co-authors, so the stack is the GF 28 nm FeFET platform. No product, customer, roadmap date or funding claim in the paper. Funding: Israel Science Foundation, RBNI, EU NextGenerationEU / BMWK / Saxony "EuroFoundry" IPCEI-ME/CT.
- Leading indicator for [[../viability-ledger]]: adoption of a standardized endurance protocol (tD sweep, unipolar-read diagnostic, SS tracking) in FeFET papers.

## Source

- `raw/research/weekly-2026-12-03/01-fefet-endurance-artifacts.md` -- Zilberman, Dahan et al., "Separating Measurement Artifacts from Endurance Degradation in HfOx-Based FeFETs", arXiv 2612.01721 (capture title "(untitled)").

## Related

- [[fefet-analog-imc]] -- simulation-only FeFET IMC design with no endurance figure
- [[hzo-ferroelectric-capacitor-reliability]] -- delay-dependent degradation in capacitors
- [[hafnia-beol-synaptic-weights-xp018]] -- hafnia ferroelectric synapse
- [[memristor-device-engineering]] -- single-device endurance comparison
- [[memristor-array-integration-gap]] -- device-to-system reliability gap
- [[../viability-ledger]] -- FeFET endurance blocker
- [[../players/roster]] -- GlobalFoundries as FeFET foundry platform
- [[../players/brainchip]] -- shares GlobalFoundries as foundry (weak link)
- [[../reference-sources]] -- IEDM/IRPS/IMW venues for FeFET reliability
- [[../weekly-briefs/2026-12-03]] — brought in by the 2026-12-03 weekly sweep
