# Eligibility Requirements and Procurement Corruption Risk (Estonia)

Longobucco et al. (arXiv 2612.19432, un-refereed preprint) ask whether the text of a tender's eligibility requirements, read before any bid arrives, predicts single bidding. On 4,718 Estonian single-lot open tenders (2019-2022), embeddings of the unfilled ESPD self-declaration form (hankepass) predict single bids out of time modestly better than structured metadata (mean ROC-AUC 0.786 vs 0.770), mostly within sectors; zero-shot LLMs score at chance. The outcome is restricted competition, not proven corruption, and the tailoring mechanism the title implies is not tested.

**Evidence tier note.** (a) for the prediction result: observational, out-of-time expanding-window design (train 2019 to test 2020; 2019-20 to 2021; 2019-21 to 2022), five classifiers, three feature sets, paired stratified bootstrap (2,000 replicates) with Benjamini-Hochberg correction. (b) for the corruption mechanism, which is asserted from theory and not measured. The corruption framing in the title and abstract outruns the outcome variable; the authors concede this in their limitations.

## Claim and mechanism

**[model]** The buyer and a favoured firm collude; the buyer writes technical or professional-ability criteria so that only that firm qualifies ("fit for one"); other firms are deterred, and a single bid results. Single bidding is therefore a downstream red flag, and the eligibility text is an upstream one, available before bids.

**[wiki synthesis]** The institutional point is observability. The contracting authority holds the decision right over entry criteria, and bidders self-declare. Accountability is mostly ex-post (audit, review bodies). A text screen would move part of oversight ex-ante, which is useful only if audit capacity can act on a ranked list; the paper says oversight capacity is unknown and varies.

## Evidence

- **[empirical]** Sample: 4,718 of 26,486 Opentender tenders; single-bid share 17.1% (16.3% in 2019, 10.4% in 2020, 18.7% in 2021, 22.7% in 2022). Linkage to the register is by buyer and normalised title, not ID, so linkage error is possible.
- **[empirical]** Embedding (EMB, Qwen3-Embedding-8B) minus tabular (TAB: CPV division, buyer type, region, value) ROC-AUC: -0.008 in 2020 (q=0.481), +0.027 in 2021 (q=0.021), +0.030 in 2022 (q=0.005), +0.017 on average (q=0.008). The 2020 null is attributed to the small 2019 training set (1,070 tenders), untested.
- **[empirical]** Gains concentrate within sectors: TAB mostly separates sectors, while text separates tenders inside services such as architecture and engineering, IT, cleaning and repair. Where base rates are extreme (medical 48.2%, transport equipment 41.9%, construction 5.8%), no feature set ranks well (AUC 0.54-0.56). The abstract's "up to 0.25" is the single largest of four significant sector gains (sector 90, +0.248, q=0.014) among 22 tests on 69-375 tenders each; the typical gain is +0.017.
- **[empirical]** Flagging: 45% of flagged tenders end in a single bid against 17% at random; PR-AUC is 2.3-2.5x random. These depend on a yearly threshold, which the authors flag.
- **[empirical]** Zero-shot benchmark: two models (Gemma 3 4B, DeepSeek-V4.1-Flash), one fixed prompt, temperature 0, reasoning off, perform at chance. This shows the failure of that prompt and setting, not of LLMs in general. The "restrictiveness 1-5" rating is not validated against collusion.

## Caveats and scope

- Single bidding is also produced by thin markets and structural features; the model may learn those, so false positives are expected.
- Estonia only: small, digitised, low-corruption (CPI rank 14/180 in 2022), single-lot open procedures, with covid inside the window. The authors argue low corruption makes the signal cleaner; that is an assumption. Estonia has no statutory limit on single bidding, unlike Latvia and Finland, but the paper tests no effect of that design.
- No buyer-level variable enters the models, so the paper cannot say which buyers tailor, or whether tailoring repeats. The claim is buyer-level, the test is tender-level.
- Nothing is shown about behaviour after deployment. A published screen invites rewording (Goodhart); the paper does not discuss this.

## Reading for the wiki

**[wiki synthesis]** Beside [[threshold-manipulation-in-colombian-procurement]] this gives the wiki two un-refereed procurement papers that detect gaming of the buyer's discretion from observable records. Colombia measures manipulation at a legal line, ex-post, with strong identification and thin mechanism; Estonia predicts restricted competition ex-ante from documents, with weak mechanism too. Both leave unmeasured the rent and delivery cost.

**[wiki synthesis]** Under [[measurement-validity-framework]], single bidding conflates competition failure with corruption, and the link from restrictiveness to collusion is untested. Candidate rows for [[dimensions-of-institutional-variation]]: restrictiveness of entry criteria, ex-ante publication of decision criteria, and statutory restriction of single bidding. Open questions: would a published risk score change buyer wording, and does the result transfer to non-Estonian ESPD corpora or to private tendering (not addressed)?

## Source

- `raw/research/weekly-2026-12-15/01-estonian-procurement-eligibility-llm.md` (arXiv 2612.19432, https://arxiv.org/abs/2612.19432; un-refereed preprint; Horizon Europe BridgeGap funded).

## Related

- [[threshold-manipulation-in-colombian-procurement]] — ex-post bunching at legal cutoffs; same domain.
- [[measurement-validity-framework]] — the single-bid proxy.
- [[dimensions-of-institutional-variation]] — candidate rows.
- [[regulatory-capture]] — tailored eligibility as a capture channel at rule design.
- [[red-tape]] — entry burdens that serve a favoured party.
- [[rent-seeking-and-the-welfare-cost-of-transfers]] — the single-supplier rent.
- [[state-demand-and-preferential-allocation-in-hungarian-construction]] — CEE preferential allocation.
- [[incentives-under-multiple-principals]] — oversight body over buyers; ex-ante versus ex-post.
- [[critiques-of-governance-indicators]] — tender-level record versus perception indices.
- [[reform-levers]] — ex-ante screening as a lever.
