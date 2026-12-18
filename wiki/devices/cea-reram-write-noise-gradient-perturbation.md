# ReRAM write noise as gradient perturbation (CEA-Leti, IEDM 2026 press relay)

CEA-Leti, Université Paris-Saclay and Aix-Marseille Université will present at IEDM 2026 an on-chip learning scheme that uses the intrinsic write noise of ReRAM (resistive RAM) cells as a weight perturbation to estimate gradients, with no backward pass. The only source here is a press release relayed by EE Journal (dated 2026-12-14), not the paper. It claims 95 percent Omniglot accuracy after six updates per layer in hardware tests, but gives no array, device, energy, endurance or protocol details, so the measurement boundary of every figure is unstated.

## Source status

This is a press relay. The paper ("Exploiting ReRAM Write-Noise for Gradient Perturbation in Few-Update On-Chip Learning") was not read. Boundary details (array size, device stack, node, which steps ran on-chip, Omniglot protocol) are absent. Treat all numbers as claims.

## Mechanism (as described)

- Each weight write lands slightly off target because of natural cell variation. The chip runs its computation several times with these slightly different weights and records how a layer's activity and the network's overall error change. Their correlation gives the update direction. No backward pass, no derivatives.
- Claimed advantage: even in layer-wise training, backpropagation needs downstream-layer information; perturbation does not, so future systems may need to store less data ("potentially", not shown).
- Known drawback, stated in the relay: from scratch it needs about 10 times more updates than backpropagation, enough to wear out cells in one training session.
- Workaround: the most demanding training happens once, off-chip, via meta-learning adapted to ReRAM behavior. The chip then adapts to new tasks on its own from a handful of examples, so personal data stays on-device.
- Selective rewrite: only cells that land too far from target are rewritten, not the whole array.

## Evidenced / claimed

**Claimed, from hardware tests (boundary unstated):**
- 95 percent accuracy on Omniglot (handwritten characters never seen before) after six updates per layer. Number of classes, shots, runs and error bars are not given. Which parts ran on-chip versus off-chip or in simulation is not stated beyond the meta-learning being off-chip.
- Versus the team's earlier backpropagation-based ReRAM system: "similar accuracy" (no value), less than half the stored data, about 30 percent fewer writes per cell. Baseline configuration and whether these are hardware or simulation figures: unstated.
- Selective rewrite reduces programming operations versus standard backpropagation-based learning (no number).

**Claimed, from simulation:** the method works across a wide range of noise levels, and the devices' own variability already falls inside that range, so exceptionally uniform devices are not required. No range or accuracy values are given.

**Absent:** energy, latency, power, area, endurance counts, write-noise magnitude, conductance levels, retention and drift.

## Relation to the CwSG page

[[analog-local-learning-imperfect-synapses]] covers a related line (Renaudineau and CEA-Leti / Paris-Saclay / Aix-Marseille authors appear on both) that is simulation-only: CwSG trains in software with measured single-device PCM and filamentary-memristor conductance trajectories replayed. The present claim is a different algorithm, perturbation with a meta-learned start rather than a forward-only local rule with sign-only pulses, and it is described as run in hardware. (Synthesis) That makes it the first hardware-side claim among the two, but a thin one: no table, no protocol, no baseline numbers. The same-lineage reading is from author overlap, not stated in the relay. The two approaches share the stance of tolerating or using write noise instead of fighting it.

## (synthesis)

Does it move [[../conflicts/analog-onchip-training-viability]]? Not yet. It is a hardware claim for on-chip learning under write noise, but via a backprop-free, few-update, meta-learned scheme, not in-situ SGD (Position A's algorithm). It does not address Position B (response-function asymmetry) and gives no defect data. The 10x-update cost and the off-chip meta-learning dependency also show the scheme leans on preparation outside the chip. Recommend revisiting once the paper's measured details are available.

## Maturity and commercial signal

Research demonstration, presented at IEDM 2026. No product, customer or date. Generic application examples (wearables, drift-compensating sensors, robots recalibrating in the field). Funded by the European Research Council (Consolidator Grant DIVERSE, no. 101043854) and France 2030 (ANR-22-PEEL-0010). Named co-lead authors: Adrien Renaudineau (Paris-Saclay) and Matilde Piccoli (CEA-Leti).

## Source

- raw/research/weekly-2026-12-17/01-cea-reram-write-noise-iedm.md (EE Journal, "French Researchers Turn ReRAM Programming Noise into an Engine for On-Chip AI Learning", press release dated 2026-12-14). Press relay; paper not read.

## Related

- [[analog-local-learning-imperfect-synapses]] — simulation-only sibling work from an overlapping group
- [[../conflicts/analog-onchip-training-viability]] — in-situ versus alternative on-chip learning under non-idealities
- [[analog-training-nonidealities]] — device-level non-ideality effects on analog training
- [[memristor-array-integration-gap]] — simulation-versus-hardware gap
- [[cmos-rram-beol-integration]] — ReRAM integration context
- [[../chips/brainscales2-substrate-aware-training]] — off-chip preparation plus on-device adaptation, different substrate
- [[../players/roster]] — CEA-Leti / Paris-Saclay entry
- [[../weekly-briefs/2026-12-17]] — brought in by the 2026-12-17 weekly sweep
