# Rights à la Carte

Un-refereed arXiv preprint (2612.02510, Aidt, Gatsou, Langtry & Wochner, 3 December 2026). A formal model of a ruling elite that extends property rights to a subset of the non-elite, alone or bundled with political rights, to commit itself to tax-funded public goods rather than expropriation. Partial extension is enough: securing some agents induces investment by all, including the unprotected. The model is paired with V-Dem cross-country event studies (175 countries, 1789-2024) and three cases (married women's property acts in the US and England; China since 1978). The theory is the strong part. The empirics are descriptive and do not test the distinctive claim.

**Evidence tier note.** Mostly (b): a complete-information, one-shot formal model solved in closed form. The (a) content is descriptive: a V-Dem stacked event study, a US full-count census 1860-1920 county-border-pair design, and narrative cases. The authors call the cross-country evidence "descriptive" and the cases "illustrative". Unit of analysis is the whole state or society, not an individual institution.

## Claim

**[model]** An elite that would otherwise spend its whole state budget on a militia and expropriate the insecure can instead tax a larger, invested economy at maximum feasible rates. To do so it must commit not to expropriate, and it does that by changing its own payoffs, with no external constraint binding it. It extends rights only as far as the commitment condition G·E·(tau_d + tau_s·S/D) >= 1 just binds (Remark 1).

## Mechanism

**[model]** Setting: a unit mass of agents in three classes. The elite hold property and political rights and pay no tax. The secure hold property rights only. The insecure hold neither. The state is a fixed capacity budget split between a bureaucracy (taxes, public goods) and a militia (expropriation).

- Property rights shrink the pool the militia can expropriate.
- Political rights enlarge the elite, which dilutes each member's share of expropriated income. Here the franchise is a rent-dilution device, not an accountability channel.
- Crowding-in: investment by the insecure enlarges the tax base, so securing a subset is enough.
- Proposition 1: if tau_d − tau_s < 1/G, the elite unbundles (property rights only); otherwise it bundles. The tax-ceiling gap and the unit cost of public goods are the only parameters that decide the type.
- Productivity and baseline income affect only whether to extend, not the type or size of reform. A larger initial elite makes extension more likely and smaller (a narrow elite rarely shares, but then shares broadly).

**[wiki synthesis]** On this reading, "bundled" means enlarging the elite, not democratisation. The elite are accountable to no one, and non-elite welfare is not analysed: the non-elite are taxed at their ceiling while the elite consume the public goods tax-free.

## Model versus evidence

- **[empirical]** Stacked event studies on V-Dem find large "unbundled" property-rights jumps followed by higher tax revenue (% GDP, OECD, 1990-2024, 128 matched countries) and a higher public-goods orientation of spending. A linear probability model relates the share of bundled reforms to V-Dem fiscal capacity, with no identification.
- **[empirical]** US states: married women's property and earnings acts were followed by higher female labour-force participation, mainly among unmarried women. This is the strongest empirical piece (flat pre-trends, border-pair design).
- **[empirical]** England (keyword counts over four Hansard debates, LLM-assisted) and China (secondary-source narrative) are illustrations, not tests.
- **Mechanism gap.** Nothing tests investment by agents who are not themselves protected, the distinctive claim. The US result concerns the direct beneficiaries. "Stronger property rights raise activity and revenue" is predicted by almost any property-rights theory, so the event studies cannot separate a commitment-to-taxation channel from a general growth channel.
- **Era shift.** The source reports unbundled reforms as over three-quarters of large reforms before WWII and about 45% after (Fig. 1). Its Table D.2 counts about 93% unbundled before 1945 and, by implication, about 72% after. The figures use different windows (±5 years versus same year), so the headline prevalence of unbundling depends on the window.

## Scope conditions

- Model: complete information, one shot, linear public-goods technology, fixed state-capacity budget (no endogenous capacity growth), exogenous maximum tax rates, homogeneous elite preferences, absolute property-right protection, unanimity in the initial elite, no revolution threat. Newly enfranchised agents share the elite's preferences, which removes the redistributive conflict central to Acemoglu-Robinson and Boix.
- Data: V-Dem v15; "large" reform means at least one SD above the mean, worded three slightly different ways in the source. Tax revenue starts in 1990, so earlier reforms are tested on the public-goods measure alone. The US sample is white non-Hispanic women aged 16-31 in their birth state.
- Society-scale only. The source makes no claim about institutional age or organisational size. Whether a firm or agency analogue exists (partial security for some employees or suppliers to commit management against holdup of the rest) is open, not asserted. **[wiki synthesis]** Read-across to individual institutions is ours, and [[dimensions-of-institutional-variation]] D122 (V-Dem country scores are inadmissible at institution level) applies to every empirical claim here.

## Caveats

- **Un-refereed preprint**, a few weeks old at ingest.
- **V-Dem expert-coding circularity.** Treatment (the property-rights index) and outcome (public-goods orientation, ordinal IRT) come from the same expert-coding project, so correlated coder bias is a live concern. Reform timing is not exogenous. See [[v-dem-measurement-model]] and [[critiques-of-governance-indicators]].
- **Inconsistent definitions.** Unbundled is "no large political change within ±5 years" in one place and the bundled/unbundled split uses same-year in another. Reforms with a political change 1-5 years off are classed as neither in Table D.2 but as non-unbundled in Fig. 1. The "large reform" threshold is stated three ways.
- **Unreconciled China case.** The paper cites local-government competition that intensified expropriation of farmers and urban residents, without reconciling it with its claim that rights extension credibly removes expropriation.
- **Whiggish framing.** Win-win ("elites share because it enlarges their pie") gives no weight to cases where extension was followed by renewed expropriation. "Consistent with the theory" outruns what the tests can discriminate from rivals (Doepke-Tertilt on women's rights; Hansard debates that stress legal justice and family protection over fiscal motives).
- **Levers.** Descriptive prescription for rulers, not advice to reformers, and resting on theory plus non-causal event studies. Nothing here belongs in tier (i) of [[reform-levers]].

## Reading for the wiki

**[wiki synthesis]** Partial tension with [[credible-commitment]], not a contradiction. That page holds, after North, that self-restraint fails and only structural shackling secures commitment, but it already records self-restraint cases that meet this claim and files the dispute as open. This paper offers a mechanism for self-restraint that is not pure forbearance. Extending rights changes the elite's own payoffs, so it may be endogenous shackling. The paper does not argue that reconciliation, and a one-shot complete-information model does not model reneging. Record as a tension for the user, not a ruling.

**[wiki synthesis]** Closest to Besley and Persson's capacity-side account in [[endogenous-state-capacity]]: there the ruling group chooses fiscal capacity as an investment. Here the choice is joint with rights extension, and the militia/bureaucracy split is a fixed budget. Elite size E0 parallels the winning coalition in [[selectorate-theory-and-the-winning-coalition]]: raising the number sharing rents lowers per-capita expropriation payoffs. The unbundling frame comes from Acemoglu and Johnson in [[institutions-as-fundamental-cause]].

## Source

- `raw/research/weekly-2026-12-22/04-rights-a-la-carte.md` (arXiv 2612.02510; un-refereed; 3 December 2026).

## Related

- [[credible-commitment]] — the shackling-versus-self-restraint question; partial tension noted above.
- [[endogenous-state-capacity]] — Besley-Persson fiscal capacity as a ruling-group choice.
- [[institutions-as-fundamental-cause]] — holdup, commitment, and unbundling institutions.
- [[de-jure-vs-de-facto-power-and-captured-democracy]] — the Acemoglu-Robinson commitment problem runs the other way (elite property threatened); this paper removes preference divergence by assumption.
- [[selectorate-theory-and-the-winning-coalition]] — elite size and rent sharing.
- [[long-run-dynamics-of-political-and-economic-institutions]] — economic reform with or without political follow-through.
- [[v-dem-measurement-model]] — the instrument behind both sides of the event study.
- [[critiques-of-governance-indicators]] — same-source treatment and outcome, ordinal-as-cardinal.
- [[dimensions-of-institutional-variation]] — candidate rows: bundled/unbundled rights, rights-class tax ceiling.
- [[nation-building-and-education]] — another ruler conceding something other than the franchise.
- [[developmental-state-and-embedded-autonomy]] — growth under retained political control.
- [[regionally-decentralized-authoritarianism]] — China's economic decentralisation under political centralisation.
- [[soe-privatization-vs-restructuring-in-china]] — China's property-rights reforms and productivity.
- [[property-tax-enforcement-kenema-sierra-leone]] — micro-level fiscal capacity built on property.
- [[tax-authority-and-land-authority-divergence]] — property, land authority and the power to tax.
- [[reform-levers]] — no entry warranted.
