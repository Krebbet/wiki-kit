# FeFET CAM time-domain delay element (28 nm)

A measured 28-nm CMOS delay element for time-domain Hamming-distance search: a two-FeFET CAM cell gates the footer transistor of a current-starved inverter and carries no stage current. On a fabricated two-element chain with a 2-bit time-to-digital converter, it resolves Hamming distance with a measured step of about 130 to 155 ps (the same group's earlier 28-nm design: 1.3 ns). This is a small circuit and **adjacent to, not core to, neuromorphic**: it is associative search, not spiking or synaptic compute. No energy, array-scale, cross-die variability or endurance data are given.

## Terms

- **CAM (content-addressable memory):** memory searched by content; a query is compared against all stored words in parallel. Approximate CAMs return the number of mismatching bits, the **Hamming distance (HD)**.
- **Time-domain CAM:** HD is read as a delay (each mismatching bit adds one delay step) instead of a match-line voltage. Voltage-domain readout splits a fixed headroom among HD levels, so levels crowd as words lengthen; delay is not headroom-limited.
- **Footer gating:** the pull-down NMOS at the bottom ("foot") of a current-starved inverter (CSI) limits how fast the output discharges. Here the CAM cell sets that transistor's gate voltage, so it modulates delay without passing the current itself.
- **TDC (time-to-digital converter):** turns a measured delay into a digital code; here 2 bits, resolving HD 0, 1, 2.

## The circuit

Each delay element (DE) is a CSI with a leakage-path NMOS (gate bias V_leak) in parallel with the footer NMOS, followed by an output inverter. The two FeFETs hold complementary threshold-voltage (V_T) states and connect the bit lines to the footer gate; on a search the footer gate follows the XNOR of stored bit and query. Match: footer conducts, short delay t_dL. Mismatch: footer nearly off, only the leakage path conducts, long delay t_dH. A ternary query Q = 0.5 puts both bit lines at an intermediate level and yields roughly half a step, counted as half a mismatch. Chain delay: N*t_dL + HD*Delta_s, with Delta_s = t_dH - t_dL. A higher V_leak lowers the step.

Writes use one word-line pulse of +4 V (low-V_T) or -4 V (high-V_T) with bit lines at V_SS.

## Evidenced (measured, circuit level, fabricated 28-nm PoC chip)

Boundary: two-DE chain plus 2-bit TDC. Not an array.

- Binary queries: TDC returns the correct HD for all 16 stored/query combinations; steps 155 and 142 ps.
- Ternary queries (V_DD = 0.9 V, higher V_leak than the binary run): five HD levels in 0.5 increments; adjacent level means 68, 68, 64, 59 ps apart (about 65 ps); step about 130 ps. 36 combinations x 100 pulses, 16 GSa/s scope, edges interpolated at 50 % of swing.
- Spread: per-level edge-time standard deviation 11 to 13 ps; within one combination 6 to 10 ps rms; combination means within one level spread about 9 ps rms.
- Misplacement: 0 of 1600 pulses (binary) and 28 of 3600 pulses (all five levels) fell beyond the midpoint between adjacent level means.
- Lowering V_leak at three values raised the step monotonically to about 177 ps.

## Claimed / proposed (not demonstrated)

- An M x N array of DE chains with one TDC per row, where the earliest arriving pulse marks the nearest word. Only the building block was measured.
- The step "does not shrink as the word grows" is argued from the delay-domain principle, not shown on long chains.
- Application fit (few-shot learning, recommendation, retrieval-augmented generation) is motivation cited from other work.

## Comparison (Table I of the source; measured delay step)

| Work | Node | Memory | Integration | Step |
|---|---|---|---|---|
| This work | 28 nm | FeFET | fully integrated PoC | 130 ps (65 ps at 0.5 HD) |
| Earlier 28-nm design by the same group (TCAS-I 2026) | 28 nm | FeFET | fully integrated PoC | 1.3 ns (XOR-based) |
| FeFET time-domain fabric (TCAD 2025) | device only | FeFET | discrete elements | over 0.5 us |
| Ferroelectric memcapacitor CAM (AEM 2025) | device only | ferroelectric capacitor | discrete elements | 20 ns |
| Nearest-Hamming search memory (JSSC 2012) | 180 nm | SRAM | fully integrated | 953 ps |

Caveat: delay step only, across different nodes and integration levels. No energy, area or per-word latency comparison, and none against voltage-domain or digital CAMs.

## What is not shown

- Energy per search or per DE, and TDC cost.
- Array scale: longer chains, accumulated delay variation, total search latency.
- Cross-die or cross-chip variability, temperature or supply sweeps (one V_DD = 0.9 V ternary run is reported).
- Endurance and retention of the FeFETs.
- Bias values beyond V_DD, and any code or data release.

The design removes FeFET drain-current variation from the delay but **not** FeFET V_T variation: on a match, the low-V_T FeFET still sets the footer gate level, so V_T spread shifts t_dL.

## (synthesis)

The result is a step-size improvement (130 to 155 ps versus 1.3 ns) from a circuit change at the same node, not a new device. The wiki's FeFET page covers simulated MAC arrays ([[fefet-analog-imc]]); this adds measured FeFET silicon in the same node class, for search instead. Whether it matters for neuromorphic depends on associative memory (few-shot or episodic lookup) becoming a workload for these chips; this source does not address that.

## Source

- `raw/research/weekly-2026-12-17/04-fefet-cam-delay-element-28nm.md` — "A 28-nm Delay Element With a Footer Gated by a FeFET CAM Cell for Time-Domain Hamming-Distance Search", arXiv:2612.28809 (Technion; GlobalFoundries Fab1 Dresden). Captured with marker. Summary: `raw/research/weekly-2026-12-17/.ingest/04-fefet-cam-delay-element-28nm.summary.md`.

## Related

- [[fefet-analog-imc]] — simulation-only FeFET MAC arrays; this page is measured FeFET search circuitry
- [[fefet-endurance-measurement-artifacts]] — read any future FeFET endurance number for this circuit against it
- [[memristor-array-integration-gap]] — array-scale and converter-overhead gap; TDC cost here is unreported
- [[../weekly-briefs/2026-12-17]] — brought in by the 2026-12-17 weekly sweep
