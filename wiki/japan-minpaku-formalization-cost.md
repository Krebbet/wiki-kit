# The Cost of Formalization: Japan's Minpaku Licence and Tokyo Airbnb Listings

Un-refereed arXiv preprint (2612.32321, Hanazawa, Kuno, Otani, Yamagishi, Coles and Shen, 22 December 2026). Japan's 2018 Minpaku Law created a two-tier licensing regime for short-term rentals: a capped Minpaku registration (180 nights a year) or an uncapped Hotel licence. Using a de-identified Airbnb platform panel (2016-2025) and a structural model, the paper estimates that formalization imposed private costs of about US$31,084 (Minpaku) and US$42,154 (Hotel) a year on incumbent Tokyo listings, more than six times their potential profits. 92.1% of the incumbent cohort left the platform. The cost figures and counterfactuals are model-derived, not observed. Two authors are Airbnb employees.

**Evidence tier note.** Mixed: (a) for the descriptive panel facts, (b) for the cost levels and every counterfactual (a static structural model: logit demand, pricing under night caps, multinomial status choice). Source character: applied-micro structural estimation, not a reduced-form causal estimate. There is no untreated comparison group, because the rule applied to everyone.

## Claim

**[model]** Formalization costs, mostly non-statutory, sort suppliers into Minpaku, Hotel or exit. "Cost" is profit-equivalent: it bundles building modifications, fire-safety equipment, administrative time, uncertainty and access to an eligible property. The second claim is that the night cap, not the fixed cost, limits operating scale, while the lower-tier option mainly widens participation.

## Mechanism

**[model]** Pre-reform operating histories identify demand and marginal cost, so the model can compute the profit a listing could earn under each status, including for listings that exited. Observed post-reform choices then identify the fixed costs that rationalise them. The estimates depend on the structural assumptions: a static model, perfect foresight on the aggregator, logit shocks, and a parameter (rho) mapping flow profit to payoff.

## Evidence

- **[empirical]** Cohort: listings active in at least 6 months of FY2017, Tokyo's 23 wards. Outcome is platform participation at an April 2019 snapshot: 92.1% not on the platform, 5.5% Minpaku, 2.4% Hotel. The paper itself notes this does not show whether properties left accommodation supply.
- **[empirical]** 65-70% of formal April 2019 listings were new entrants, so incumbents were only about 30-35% of the formal stock. Minpaku nights bunch at the 180-night cap.
- **[empirical]** Nights per formalized supplier: 179 (capped Minpaku), 249 (uncapped), 267 (no Minpaku). The cap binds operating size.
- **[empirical]** Corroboration: a 2022 Japan Tourism Agency survey puts startup spend under JPY 3m (about US$27,300) for over half of registered Minpaku, the same order of magnitude as the model.
- **[model]** Minpaku cost is about 74% of Hotel cost despite "no application fee": a nominally intermediate legal status is not an economically intermediate path.
- **[model]** Cost and profit are almost uncorrelated (-0.038 and 0.041). Formalization selects on cost, not productivity, so it need not retain the best suppliers.
- **[model]** Counterfactuals: a lower-tier route roughly doubles formal participation relative to Hotel-licence-only (3.8% to 8.7%). Removing the night cap lifts participation only modestly (8.7% to 9.9%) but raises nights by 58.9%. Without Minpaku, total nights are 35.2% lower, prices 15.6% higher and surplus 38.4% lower. Without the cap, surplus is 31.6% higher.
- **[model]** A heavier neighbour-notification burden is associated with about US$2,667 more cost per score point. This rests on n=38 location groups with one significant coefficient, and the authors call it descriptive.
- **[empirical]** A Monte Carlo check recovers the estimator's parameters (bias at most 0.0067, 100 replications). It uses simulated data only, so it validates the estimator and not the model's fit to Tokyo.

## Scope conditions

Tokyo's 23 wards; one platform; an incumbent cohort active in FY2017; a snapshot in April 2019, in the period when the 180-night cap applied (June 2018 to June 2019); a market that later expanded (2019-2024) and was hit by COVID. Ward ordinances varied: 18 of 23 wards added rules, with effective caps from 0 to 180 nights by ward and zoning. Hotel licences are barred from residential-only zones. The platform was required to display registration numbers and deactivated unregistered listings from June 2018. Excluded: listings with missing status, Economic Zoning and Event Minpaku. Non-Anglosphere (Japan) evidence. Findings cannot be assumed to hold for other cities, platforms or licensing systems, or for hosts who never used the platform.

## Caveats

- **Un-refereed preprint.** Provisional; no peer review has tested the structural choices.
- **Airbnb-affiliated.** Two authors are Airbnb employees (disclosed), and the data come from Airbnb under a research agreement with only aggregate results reported. The framing is neutral to mildly pro-accessibility of formalization, with explicit disclaimers about not weighing regulatory benefits.
- **Cost levels are the weakest part.** Recovered marginal costs are negative for 12.8% of listings, the cost-versus-profit scale is tied to rho, and the post-COVID counterfactual entrant pool is built from later entrants. The "over six times profits" headline rests on these model-recovered levels.
- **Exit is confounded.** The "formalization as barrier" reading cannot be separated from the platform's June 2018 deactivation of unregistered listings. The paper does not say whether non-participating hosts exited or moved to other uses.
- **No welfare verdict.** Surplus counterfactuals exclude housing, neighbourhood, safety and fiscal effects. The authors state they do not assess whether the cap's benefits justify its costs. Table 7's ordinance correlates are explicitly descriptive.
- No lobbying or capture analysis. Hotel incumbents are protected by the higher-barrier tier, but the paper does not measure the rents.

## Reading for the wiki

**[wiki synthesis]** Dimensions this case speaks to, for [[dimensions-of-institutional-variation]]: (1) nominal versus economic intermediacy of a lower formal tier; (2) a scale cap on a formal status (180 nights versus none), which governs size rather than participation; (3) local-ordinance heterogeneity layered on a national rule; (4) the gap between the statutory fee and the full private compliance burden; (5) platform-mediated enforcement, where a private intermediary carries the licensing check.

**[wiki synthesis]** Closest parallel is [[capital-requirements-and-entrepreneurial-entry]]: another entry-requirement case from outside the Anglosphere, here with the cost measured at about six times profit. For [[reform-levers]], the lower-tier route and the cap are model-based levers, not experimentally tested ones. They are not tier-(i) evidence.

**[wiki synthesis]** On [[red-tape]]: the authors exclude safety benefits, so this is not a finding of pointless burden in Bozeman's sense, only of a large burden. The selection-on-cost result is a mechanism by which compliance costs can screen out productive suppliers, which resembles [[ordeal-mechanisms-and-welfare-targeting]]. The incumbent-protective Hotel tier is a possible [[regulatory-capture]] read-across, which the paper does not claim. The 18-of-23 ward add-ons are an instance of [[regulatory-accretion]] over a national baseline.

**[wiki synthesis]** Public versus private: the paper is silent. The regulated unit is a private actor facing a public licensing regime, so any extension to public bodies is an open question. The platform-outcome proxy ("left the platform" for "left supply") is a construct-validity issue of the kind in [[measurement-validity-framework]].

## Source

- `raw/research/weekly-2026-12-22/01-japan-str-license-formalization.md` (arXiv 2612.32321; un-refereed; 22 December 2026).

## Related

- [[capital-requirements-and-entrepreneurial-entry]] — entry requirement and entry rates; the closest parallel.
- [[red-tape]] — compliance burden and its benefits.
- [[regulatory-capture]] — incumbent-protective licensing tiers.
- [[regulatory-accretion]] — layered local rules over a national baseline.
- [[ordeal-mechanisms-and-welfare-targeting]] — burdens that screen participants.
- [[transaction-costs]] — fixed compliance cost as an entry cost.
- [[veto-points-and-bureaucratic-autonomy]] — ward-level ordinances as layered control (weak parallel).
- [[property-tax-enforcement-kenema-sierra-leone]] — compliance and legibility to the state.
- [[soe-privatization-vs-restructuring-in-china]] — another un-refereed structural estimate with selection and exit as the main channel.
- [[dimensions-of-institutional-variation]] — candidate rows from this case.
- [[reform-levers]] — model-based lever evidence.
- [[measurement-validity-framework]] — proxy outcome caveat.
