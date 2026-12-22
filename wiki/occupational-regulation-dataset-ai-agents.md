# Collecting Occupational-Regulation Data with AI Agents

Un-refereed arXiv preprint (2612.33717; Macháček, Hájková and Růt, Czech Government Analytical Unit). The authors build an LLM-agent pipeline that collected structured entry-regulation data for 53 professions across 48 jurisdictions (2,544 pairs; about USD 2,000; 16 hours) and validate it against an 18-pair hand-built reference set, where the default model answered 90% of 300 questions correctly. They argue agents can replace human annotators for measuring regulation. The unit measured is the regulatory regime (a rule-set governing entry), not an organisation. The page's value for this wiki is the instrument and its validation design, not the licensing findings.

**Evidence tier note.** (a) for the pipeline validation: 18 profession x country pairs, hand-verified reference, four models compared. (b) for the hierarchical regime/track/activity schema, which is a data model and a design conclusion. The descriptive licensing findings are unvalidated beyond the 18-pair sample and, by the authors' own account, partly agent artefacts. Authors are a government analytical unit evaluating their own pilot; no independent replication.

## Claim

- A detailed data schema embedded in the agent prompt, a clean-context subagent for reserved activities, and a second pass that may not add facts beyond the research report together yield traceable, accurate output. The authors' headline is a cautious yes: agents can reliably collect detailed regulatory data.
- The substantive findings on regulation are descriptive, not causal. The licensing-effects literature the paper cites (wage premia, employment losses; Kleiner and Soltas, Koumenta and Pagliero) is secondhand context. The wiki does not hold those sources and should not file this page under licensing-effects evidence.

## Method

- **[model]** Data model: a regime (a separately regulated area of activity within an occupation x country pair) holds qualification tracks and reserved activities. Fields cover regulation type ordered from discretionary licence through automatic licence, certification and registration to unregulated; regulated entity (individual or business); title protection separate from activity reservation; mandatory chamber membership and fee; multiple parallel qualification tracks (education level, field, practice years, exam); reserved activities with threshold and constraint fields; regional versus national level; other entry requirements. The authors concede the regime/specialization line and the occupation-boundary line are arbitrary.
- Pipeline: a regime-list step with justification and rejected candidates; a research report; a schema-fill step with no outside knowledge, so every value traces to the report and to legislation; explicit "not found" nulls, no aggregate score.
- Validation design: atomic key facts from a hand-verified reference, auto-generated questions, LLM-judge scoring, and a two-stage check that separates regime-identification errors from detail errors so one miss does not double-count.

## Evidence

- **[empirical]** Reference set: 6 professions x 5 large countries (18 pairs), verified against primary sources by four annotators (April to June 2026). 300 evaluation questions; four models compared; two judge runs per model, with the judge flipping 1 to 3 of 300 verdicts.
- **[empirical]** Default model (Claude Sonnet 5.5, medium effort): 90% of questions correct, 23 of 23 regimes identified. A weaker model scored 55%, failing on reservation thresholds and tracks.
- **[empirical]** Error audit of the default model's 29 errors: 17 are retrieval gaps already missing from the research report; the rest are classification or recording errors.
- **[empirical]** Cost: USD 0.783 per pair, USD 1,992 total (72% tokens, 28% search). Fixed cost is large (a four-person team over several months built the tool and reference); marginal cost per added pair is low.
- **[empirical]** Failure modes named: hallucinated facts and sources; genuine source with unsupported claim; over-inclusion (an unneeded hair-braiding regime in Czechia); classification drift in borderline cases (German Approbation as discretionary); inconsistent analytical decisions across countries.
- **[empirical]** Descriptive findings, unvalidated: Austria-Hungary successor states license 49 to 52 of 53 professions, Nordic and English-speaking states fewer. Legal advice is reserved in Czechia, Hungary, Croatia and Romania but open in Poland and the Nordics. Architect-mandatory thresholds vary from 40 m2 (Wallonia) to 600 m2 or 3 storeys (Ontario). The unregulated-regime split for nurses, pharmacists and vets, and counts such as 153 reserved activities for Canadian nurses, are admitted agent artefacts.
- **[wiki synthesis]** The threshold boundary of the reserved-activity monopoly is a concrete, measurable "scope of monopoly" variable that the wiki's register lacks.

## Scope conditions

- Occupational entry regulation only, from legislative sources on the open web. Recognition of foreign qualifications, grandfathering, employee authorisation and career grades are excluded.
- Validation sample is five large, well-documented countries and six professions; the authors call it an upper bound for smaller countries and rarer professions.
- Snapshot: data collected 28-29 November 2026; reference compiled April to December 2026. One agent framework, one model family at one price point.
- The 53-profession list derives from the EU regulated-professions database, which the paper says has overlapping and uneven-width categories. A pilot "entry-barrier years" indicator exists but is unvalidated and unreported.
- The generalisation claim is about method (any domain with public information and definable units), not about institutions. The schema has no counterpart for within-organisation rules.

## Caveats

- **Un-refereed preprint**, authored by the unit that will use the tool to find regulatory-simplification candidates; a deregulation-leaning use case, though the paper states the views are not the office's official position. The literature review leans toward rent-seeking and information-asymmetry readings, with the quality-assurance rationale given one paragraph.
- **LLM-judge self-preference is untested.** The judge model is also one of the four models evaluated, so a judge favouring its own family's output cannot be excluded.
- Validation measures recall of key facts only. False or redundant additions are not measured (stated limitation), and cross-country consistency of analytical decisions is not tested.
- The authors' claim that the benchmark is "close to saturation" is strong for 18 pairs. Attribute it; do not adopt it.
- No evidence is offered that using the data to simplify regulation works.

## Relevance to measuring institutions

**[wiki synthesis]** A candidate third worked run of [[measurement-validity-framework]] on a new instrument class (agent-collected, document-scored regime data). Conceptualisation is the regime/specialization/occupation boundary; measurement is schema plus extraction; validation is the nugget benchmark. The admitted gaps map onto the framework's failure modes: no consistency test across countries (a reliability gap) and no check for false additions (a precision gap).

**[wiki synthesis]** Against [[critiques-of-governance-indicators]]: the traceable value-to-report-to-legislation chain, explicit nulls and absence of an aggregate score sidestep several misuse modes in the raw data. They would return for any index later built from it. In contrast with perception-based instruments ([[governance-indicators-and-their-construction]], [[v-dem-measurement-model]]), this is de jure, document-sourced, non-aggregated coding; the multi-run judge-stability check parallels V-Dem's reliability concern, with models as coders.

**[wiki synthesis]** A direct precedent for automating document-scored coding such as the 24-provision scheme in [[corporate-governance-index-and-firm-control-rights]], and a document-only counterpart to the live-respondent [[world-management-survey]]. Like [[worldwide-bureaucracy-indicators]], it has no organisation identifier. Regional regimes are recorded rather than collapsed, which bears on the level-of-analysis question in [[open-questions]].

**[wiki synthesis]** Candidate rows for [[dimensions-of-institutional-variation]], pending an overlap check against existing formalisation and discretion rows: licence-discretion ladder, regulated entity, mandatory self-regulating-body membership, threshold-bounded scope of reservation, regime multiplicity. Descriptively the data touch [[regulatory-capture]] and [[rent-seeking-and-the-welfare-cost-of-transfers]] (licensing as supply restriction; the Olson and Stigler asymmetry is named, not tested) and could in principle underpin a [[regulatory-accretion]] test, which has not been run. The secondhand claim that licensed workforce share rose from under 5% in the early 1950s to about 22% is not verified here.

## Source

- `raw/research/weekly-2026-12-22/02-occupational-regulation-ai-agents.md` (arXiv 2612.33717; un-refereed; December 2026).

## Related

- [[measurement-validity-framework]] — the construction-audit frame this instrument is run through.
- [[critiques-of-governance-indicators]] — misuse modes that do and do not apply to raw regime data.
- [[governance-indicators-and-their-construction]] — perception-based aggregation versus document-based coding.
- [[v-dem-measurement-model]] — reliability of multiple coders; here the coders are models.
- [[worldwide-bureaucracy-indicators]] — coarse country x sector instrument without an organisation identifier.
- [[corporate-governance-index-and-firm-control-rights]] — the wiki's other document-scored instrument.
- [[world-management-survey]] — live-respondent contrast.
- [[dimensions-of-institutional-variation]] — candidate register rows from the regime schema.
- [[open-questions]] — level-of-analysis loss in indicators.
- [[regulatory-capture]] — licensing as a supply restriction favouring incumbents.
- [[rent-seeking-and-the-welfare-cost-of-transfers]] — the cost side of entry barriers.
- [[regulatory-accretion]] — corpus-scale growth of licensing; dataset could support a future test.
- [[capital-requirements-and-entrepreneurial-entry]] — sibling entry-barrier evidence page; this is the measurement side.
- [[reform-levers]] — data-to-simplification prescription, with no evidence it works.
- [[ai-and-the-organisation-of-knowledge-work-in-legal-services]] — shared legal-services domain.
- [[eligibility-requirements-and-procurement-corruption-risk]] — another case of measuring an institutional feature from legal text.
