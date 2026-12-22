# Mass Privatization Auction Design

Un-refereed single-author arXiv preprint (2612.30923, Rom, USC, December 2026). It proposes a two-round mechanism for privatizing a country's state firms. Investors bid cash first in an ascending clock auction, which prices every firm. Insiders (managers and workers) then bid points in a proportional auction with a price floor, and a fund holds the rest. Four propositions are proved. A simulation of an artificial economy, set against a rebuilt model of the Russian voucher system, gives outsiders 77% of their points' value against 32%. The design has not been tested on real data.

**Evidence tier note.** (b): a formal model with derived results (Props 1-5 and one corollary) plus an agent-based simulation of one uncalibrated economy. The simulation settings are "not estimated from the data of any country". The Russian comparator is a rebuild from secondhand rules (Boycko-Shleifer-Vishny; Black-Kraakman-Tarassova), calibrated on only two points. No pilot, lab experiment or field data tests the design. Nothing here is tier (a) about the design's effects.

## Claim and mechanism

**[model]** The central claim is that ordering matters. If investors with cash bid first, every firm has a price before any voucher is spent, and each later step is tied by rule to that price. The Russian failure, in the author's account, was that "no firm had a price when citizens bid for it". The mechanism has four parts:

- **[model]** An ascending clock auction makes truthful bidding dominant, so competing bids reveal value (Prop 1).
- **[model]** A published price floor in the proportional auction removes the Russian incentive to keep other bidders away. A point can buy at most 1+mu times what it buys at the floor (Prop 2).
- **[model]** Equal-share settlement leaves every non-bidding citizen with the same value per point (Prop 3).
- **[model]** An accounting identity gives the exact trade-off between insiders' premium and outsiders' value: r-bar_out = r-bar/(1+psi(R-1)) (Prop 4). It needs no auction rule. It is the paper's most transferable piece, since it applies to any outcome under any system.

The outsider protection runs through the fund. The insiders' discount is paid by the fund, whose per-point value falls one-for-one with the insiders' gift.

## Proved, assumed, simulated

**Proved (appendix, short and checkable).** **[model]**
- Prop 1: truthful bidding is dominant in the clock auction under private values, and the winner pays the second-highest value.
- Prop 2: the insiders' share is bounded, and the cap factor is 1.45 at base sizes.
- Prop 3: citizens collectively end with 1 - tau*a of firm value, which is 92.5% at base sizes.
- Prop 4: the identity above.
- Prop 5 and Corollary 1: existence and bracketing of an equilibrium crowding level in round 2.
- The block rule w = delta*(1-a-phi)*psi, which sets the insiders' block from a chosen "deal" instead of arbitrarily.

**Not derived.** **[model]** Round 2 has no dominant strategy: joiners whose valuation ratio lies in (1, 1+mu] have no dominant bid. Behaviour there is assumed, not solved.

**Assumed.** **[model]**
- One share, one price at the cash price (no control premium or minority discount).
- Private values and no collusion among investors.
- At least two bidders per firm. With one bidder the price is just the reserve.
- Cash is worth lambda = 1.5 to citizens.
- Insiders join with probability 0.8, with lognormal valuations.
- Joiners expect crowding of 1.16.

**Simulated only.** **[model]** The headline numbers come from one artificial economy (100,000 citizens, 20 firms), with robustness over 20 draws and 84 design cases (28 of them Russian variants). They are model output, not observation.

| Result (simulation) | Design | Russian system |
|---|---|---|
| Outsiders' value per point | 0.765 | 0.325 |
| Insiders' premium R | 2.05 | 7.89-9.28 |
| Insiders' payment as share of value received | 43.2% | 9.4% |
| Insiders' final share of all firms | 24.9% | 51-60% |
| Gini rise | 0.061 | 0.315-0.343 |
| Cash raised, share of firm value | 30% (state keeps 7.5%) | 6%, nothing to state |

**[model]** The headline 77% vs 32% depends on weighted assumptions the paper itself names. The largest is that the cash part of the insiders' price in the Russian system is counted as nothing. If insiders had paid 92% of the cash part, the Russian premium would equal the design's. The Russian insiders' block (51%) is also larger than the design's (25%). The fairer comparison uses equal-size 50% blocks, where outsiders get 0.564 vs 0.416, roughly a third more. About two thirds of the gap from 0.863 to 0.416 is block size alone. The author reports that the accounting invariants hold to 15 decimals in every run. That checks the code, not the world.

**[wiki synthesis]** The proofs and the Prop 4 identity are the sturdy part. The simulated gap between the systems is largely a function of the author's calibration choices about the comparator.

## Russian failures the design targets

The following is the paper's own account, taken from the secondary literature, not a wiki finding:
- No price discovery.
- Vouchers sold at about 60% below face within two months, bought by large investors and by managers using company money.
- Insiders' stake fixed by option and book value, not by auction.
- Manipulation to deter bidders (late announcements, remote venues, cut phone lines, armed guards).
- Insiders ending with 60-65% of the typical firm.
- Concentration.
- The state receiving next to nothing.

**[wiki synthesis]** In wiki terms these are valuation failure, capture of the sale process by managers, principal-agent drift and entry deterrence. The design's exclusion rules (investors barred from buying points; officers barred from bidding for their own firm) are anti-capture rules.

## Scope conditions

- **[model]** The paper models a hypothetical transition economy built on post-Soviet mass privatization, not any one country's data.
- **[model]** It applies to commercial firms passing a size test. It excludes shops, natural resources, utilities, land and housing, and assumes corporatization is done.
- **[model]** It needs investors with hard currency, at least two bidders per firm, no collusion, an honest operator, a preset citizen allocation, and outsiders who cannot judge firms.
- **[model]** The base settings (30/25/45 split, 20% lock, 25% tax, delta 2.5, insiders 20% of population) are chosen, not estimated.
- **[model]** Results are ratios of cash prices. They do not register losses from weak investor competition. With one bidder per firm, citizens and the state get little more than half the cash.
- **[model]** The fund's shares are valued at cash prices but would be sold later at unmodelled prices. A 10% discount cuts outsiders' value per point by 0.05, and about two thirds of an outsider's final value is fund points.
- Firm age and scale-driven behaviour are not addressed. Scale enters only as a design condition: many insiders per firm, so one insider's bid barely moves the price.

## Caveats

- Un-refereed, single author, no disclosed conflicts. The text's "tested the design" and "robust to luck and behavior" describe self-generated simulation under the author's own assumptions. Do not cite it as evidence that the design works in practice.
- Insider consent is the unsolved problem. Insiders can "stop a privatization", so they must be paid a premium. The paper cannot show that a premium of about 2 (against 7.9-9.3) would be enough, and the size of the insiders' block is a political choice the design cannot avoid.
- No post-sale outcomes are modelled: no output, productivity, investment, fund governance or control. The design says nothing on whether ownership change improved performance.
- Ideological position: market-design camp (Kagel-Bae, Bulow-Klemperer, clock auctions). It uses investor valuation as the anchor but is redistributionist in outcomes (equal per-point payout). It positions itself against Boycko-Shleifer-Vishny, who treated mass privatization mainly as politics and governance, and it treats the Russian record as a design failure.

## Reading for the wiki

**[wiki synthesis]** Dimensions this page adds to [[dimensions-of-institutional-variation]]:
- Sequencing of valuation before allocation, which looks new to the register.
- The price-setting rule in an allocation auction: quantity rationing with no price, a floor, or an ascending clock.
- The size of the insiders' block, which is also a power parameter.
- Who may bid, via exclusion rules.
- Investor competition per firm.

**[wiki synthesis]** On power, the design allocates decision rights over a one-time transfer. Outsiders lose any bidding role by construction and receive a rule-based equal outcome. Insiders' consent is bought through a block whose cost, by the Prop 4 identity, falls on outsiders. This is the same concentrated-costs, diffuse-benefits structure that [[political-economy-of-public-sector-reform]] describes, here stated as an exact frontier. The lock, the floor and the equal-share settlement are rule-based commitments the state cannot rewrite once published, which is the [[credible-commitment]] logic.

**[wiki synthesis]** On economic production, the paper measures distribution at cash prices only. It cannot speak to the China finding in [[soe-privatization-vs-restructuring-in-china]] that ownership change raised only labour-augmenting productivity, briefly. The two are not in tension.

**[wiki synthesis]** On public/private invariance, the paper does not claim to generalise. Whether valuation-before-allocation transfers to other non-market allocation settings (spectrum, public land, quota) is open. In [[reform-levers]] terms the design sits in the model-derived, simulated tier, with no randomised or quasi-experimental evidence.

## Source

- `raw/research/weekly-2026-12-22/03-mass-privatization-auction-design.md` (arXiv 2612.30923; un-refereed preprint; December 2026).

## Related

- [[dimensions-of-institutional-variation]] — candidate rows: sequencing of valuation and allocation; price-setting rule; insider-block size.
- [[reform-levers]] — where model-derived, simulated levers sit.
- [[property-rights-theory-of-the-firm]] — ownership as residual control; post-sale control is unmodelled here.
- [[agency-costs-and-ownership-structure]] — managers using company money and the 51% insider stake as an agency story.
- [[credible-commitment]] — the floor, lock and equal-share settlement as binding rules.
- [[regulatory-capture]] — bid suppression by insiders as capture of the sale process.
- [[rent-seeking-and-the-welfare-cost-of-transfers]] — the fixed-pie transfer and the political fight over block size.
- [[political-economy-of-public-sector-reform]] — the insider-consent problem as concentrated costs and diffuse benefits.
- [[soe-privatization-vs-restructuring-in-china]] — the other privatization source; productivity outcomes this paper does not model.
- [[developmental-state-and-embedded-autonomy]] — rule-based allocation versus performance conditions on capital.
- [[state-demand-and-preferential-allocation-in-hungarian-construction]] — post-communist preferential allocation, same family of failure.
- [[threshold-manipulation-in-colombian-procurement]] — bid manipulation near rules.
- [[eligibility-requirements-and-procurement-corruption-risk]] — single bidding as a competition proxy.
- [[information-institutions-and-the-regulatory-charge]] — another model-tier, un-refereed mechanism-choice paper.
- [[organizational-lifespan-as-commitment]] — another formal-model-only preprint with the same citation caution.
- [[isomorphic-mimicry-and-capability-traps]] — adopting voucher forms without the price-discovery function.
- [[open-questions]] — whether reform design can be tested before implementation.
