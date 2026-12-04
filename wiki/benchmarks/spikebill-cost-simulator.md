# SpikeBill: chip-system cost simulator and the 45 nm accounting gap

SpikeBill (arXiv 2611.39354, Oh and Lee, Seoul National University) is an open, simulation-only energy/latency estimator for SNNs on Loihi-class multi-chip systems. Its headline: three published spiking transformers would cost 30-78x their reported 45 nm operation-count energy on a modelled Loihi 2-class system (10-26x at the most favourable floor), mainly because every synaptic event reads its weight from on-chip memory. **Every number on this page is simulated; the source has no silicon measurements of its own.** The ratio is chip estimate / paper's own estimate, not SNN vs ANN. Appendices (B-I, Tables 8, 12-14) were not read at ingest; the source was read to roughly line 842 of 1727.

## What it models

*Boundary throughout: modelled chip system, per-inference energy, inference only; excludes host, I/O and embedded-processor power.*

- Expected-count aggregation, no spike-level simulation. Energy = synaptic + neuron + network + static terms; step time = max(slowest core, busiest link, co-processor) + barrier.
- Inputs: NIR, JSON, Python builder, or traced PyTorch. Unicast, tree multicast and chip-broadcast modes. Includes a GPU functional simulator with chip vs framework activity semantics.
- Chip files: Loihi 1 (values from SANA-FE silicon calibration) and a "Loihi-2-class" chip with 8-bit weights.
- Scale (simulated tool runtime): 3.35e8 neurons on 1406 chips estimated in 3 min (179 s on eight workers, including mapping and balancing). Claimed 57-3268x faster than SANA-FE for the cost given activity (App. B.6, not read).
- Nominal Loihi 2 parameters (assumed/fitted, see below): synaptic event 23.1 pJ (11.7-35.5), neuron update 33.3 pJ, static power 0.23 W/chip (0.15-0.55), multi-chip barrier 14.3 us (a Loihi 1 proxy), 8192 neurons/core.

## The 30-78x finding

Simulated, ImageNet, T=4, Loihi 2 nominal, mJ/image (Table 2):

| Model | Reported (45 nm) | Chip estimate | Ratio (range) | Joint 5-95th pct | Chips |
|---|---|---|---|---|---|
| SDT V1 | 4.5 | 353 | 78x (38-266x) | 69-180x | 164 |
| Spikingformer | 7.5 | 317 | 42x (20-202x) | 39-121x | 168 |
| SDT V2-31M | 32.8 | 970 | 30x (15-97x) | 26-68x | 189 |

- Floor ("no real mapping reaches": every weight stored once, all parameters favourable): at least 10-26x.
- Authors' reproduction of the papers' formula gives 4.2, 7.5, 22.4 mJ: reproduces two of three.
- Breakdown: a synaptic event is about 23 pJ vs 0.9 pJ for a 45 nm add (~26x); multiplied across events this gives 21-24x. Neuron + network adds 1.2-1.4x; static power adds 1.3-1.4x. In the chip estimate synaptic events are 50-61% of energy and static power 26-30%.
- Ranking reverses: SDT V1 is cheaper than Spikingformer as reported (4.5 vs 7.5 mJ) but costlier on chip (353 vs 317 mJ). A 45 nm count does not even rank models correctly.
- Other points (simulated):
  - SpikeGPT (216M params, 16 chips): 3.59 mJ/token (1.84-11.4). 88% synaptic events. Only 3.2e-5 of synaptic events are spike-driven; linear layers read a real-valued residual stream, costed as graded spikes, and depend on an assumed co-processor.
  - SDT V2-55M: 506 chips, 2.51 J/image (1.34-13.6), 10.7 ms; busiest link 94.1 us/step vs busiest core 20.0 us; static power about half of energy. Placement search could cut EDP by up to 38%, so the numbers are upper estimates.
  - Framework (training-style) firing rates raise energy 74-80% on a DVS conv net, 13-31% on a trained 3-layer conv SNN, under 1% on an MLP. Accuracy (94.1% vs 92.2% MNIST) does not reveal it.
- Survey (authors): of 17 SNN papers 2023-2026, 13 use the 45 nm operation-count convention; none reports neuromorphic-hardware measurement.

## Validation and its limits

- Vs SANA-FE: 8 held-out Loihi 1 configs within 0.25% energy and 6.2% latency. Shared activity and parameters, so this tests event counting, not accuracy. SANA-FE itself is within 2.7-11.7% energy and 3-24% latency of Loihi 1 silicon (cited, not the authors' measurement).
- Vs finer simulators (packet-level, BookSim2): step-time error 59% low (4-flit router queues) to 45% high (light load); median within +/-5% with ample buffers. The 4-flit test failed. Several passes are post-hoc (2 virtual channels: 30/36 vs 15/36 pre-registered; 16-flit queues; latency fix after the busiest-link term). Network term invalid for router queues under 16 flits; Loihi's router is unpublished.
- Loihi 2 transfer: PilotNet and LCA fitted ratio 1.15 (pass). N-DNS audio denoiser fails: predicted dynamic power 0.16-0.31 mW vs published 3.48 mW, 11-22x too low. Authors attribute it to omitted I/O and processor power (untested).

## Loihi 2 energy model caveat

Loihi 2 per-event energies are not public. SpikeBill uses Loihi 1 energies times one factor s = 0.65 (range 0.33-1.0), fitted to a single published PilotNet run. Chip-to-chip hop energy (36 pJ, range 3.6-360 pJ) is assumed. This is in tension with [[../players/intel-loihi2]], which argues that graded 32-bit spikes invalidate Loihi-1-calibrated energy models. The N-DNS miss is partial evidence for that tension. (synthesis) The Loihi 2 results rest on one calibration point; I/O-heavy workloads are lower bounds. Static share on measured Loihi 2 workloads is 58-88% (cited from other papers), so the static term is not minor at low utilisation.

## Honesty

Largely honest. Authors state the 45 nm numbers "correctly count a different quantity", that results compare on a stated chip file rather than predict measured power, and that nothing bears on the papers' ANN comparisons (no ANN baselines estimated). Caveats: models are mapped to hypothetical Loihi-2-class chips the papers never targeted; spiking-attention products assume a co-processor neither Loihi chip has; static energy counts every powered chip (authors call this conservative for back-to-back inference). Authors disclose Claude Code use for implementation and drafting.

## Maturity

Simulation only: open-source software with partly post-hoc validation against other simulators. No silicon, no chip measurement; below single-device rung. No funding or commercial players; no roadmap dates claimed.

## Blockers

- No own silicon validation; Loihi 2 energies from one fitted scale factor.
- Hop energy assumed; barrier is a Loihi 1 value; co-processor parameters assumed.
- No I/O, embedded-processor or host terms (about 0.5 W/chip in a published 24-chip model, per App. G, not read).
- Mapper not optimal; mean-rate evaluation understates latency (10% energy, 28% latency gap on SDT V1 over 5,000 images).
- Large recurrent, audio and event-camera models untested.

## Reproducibility

Apache-2.0, released by the authors under `snuhcs/spikebill` on GitHub (full URL in the source page). Includes chip files, docs, packet-level simulator, tests and a model zoo with rates; one script recomputes 98 printed numbers. Pre-registered pass conditions, partly post-hoc as above.

## Source

- `raw/research/weekly-2026-12-03/03-spikebill.md` — arXiv 2611.39354, Oh and Lee (Seoul National University). Simulation only; appendices not read.

## Related

- [[../conflicts/snn-energy-payoff]] — new evidence on the claimed side's accounting boundary
- [[../snn/snn-energy-hardware-realistic]] — same finding family, different method
- [[../snn/snn-energy-breakeven-conditions]] — spiking Llama-2 7B losing by 3.8x; SpikeBill has chip-level costs but no ANN comparison
- [[../snn/ann2snn-differential-coding]] — transformer SNNs and the energy accounting convention
- [[../players/intel-loihi2]] — modelled target; unpublished per-event energies, graded spikes
- [[../chips/loihi2-persistent-monitoring]] — static-power share and dynamic-only boundary
- [[../chips/loihi2-onchip-q-learning]] — dynamic-energy headline vs board-level total
- [[../chips/neuroml2loihi-celegans]] — Loihi 2 on-chip energy comparison caveats
- [[../chips/neuromorphic-fault-recovery-migration]] — another simulator-only Loihi-class study
- [[neurobench]] — SpikeBill estimates what NeuroBench measures
- [[../snn/spike-encoding-iot-sensing]] — 45 nm arithmetic estimates ranking differently from measured energy
- [[../weekly-briefs/2026-12-03]] — brought in by the 2026-12-03 weekly sweep
