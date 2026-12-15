# Consumer-Facing Dynamic Pricing

[[dynamic-pricing-overview|Dynamic pricing]] has been standard in airlines and hotels for decades and has spread across ride-sharing, online retail, live-events ticketing, theme parks, sports, and — most recently and controversially — quick-service restaurants. This page catalogues industry-by-industry deployment with specific companies, numbers, and consumer-backlash moments as named in the wiki's sources.

## Airlines

- Standard industry practice for decades. Prices adjust in real time based on demand, capacity, timing, and competition. *(Wikipedia; NBER.)*
- **Delta** announced plans to expand AI-driven dynamic pricing from 3% to 20% of domestic flights during 2025. *(Wikipedia.)*
- Recent industry framing (OAG, 2025) emphasises shopping-data-driven "dynamic offers" rather than fare-class adjustment.

### April 2026 — JetBlue surveillance-pricing inflection event

The week of **April 21, 2026** crystallised the contested-claim status of whether US airline RM systems use individual identity features. Sequence:

- A JetBlue customer (X user *@nuggetsince94*) tagged the airline over a **$230 fare increase in one day** while booking travel to a funeral. JetBlue's social media reply, since deleted, advised: *"try clearing your cache and cookies or booking with an incognito window. We're sorry for your loss."* The deleted-tweet incident was screenshotted and circulated; primary source: *Fortune*, April 21 2026.
- **JetBlue's official statement** denied surveillance pricing: *"JetBlue fares on JetBlue.com and our mobile app are not determined by cached data or other personal information. Pricing is based on real-time availability and is managed through our reservation system. Fares can change at any moment as seats are purchased or as inventory is adjusted based on demand, and are not guaranteed until a purchase is completed."*
- **Within 24 hours**, a federal class-action complaint was filed in US District Court alleging surveillance pricing on commercial aviation — the first such filing for the airline sector.
- **FTC Chair Andrew Ferguson** directed staff to examine whether new disclosure rules are needed for airline pricing personalisation (statement to Senate Commerce Committee).
- **Multi-state legislative response**: surveillance-pricing prohibition / disclosure bills introduced in **NY, NJ, AZ, PA**. California Attorney General Rob Bonta's surveillance-pricing sweep (announced Jan 27 2026 under CCPA purpose-limitation theory) is now also referenced as targeting airline pricing on state filings.
- *(Source: `weekly-2026-04-27/04-04-jetblue-surveillance-pricing-class-action.md` — Fortune, April 21 2026.)*

#### May 2026 build — *Phillips v. JetBlue Airways Corporation* (ClassAction.org coverage)

The May 11 capture (`raw/research/weekly-2026-05-11/03-jetblue-class-action.md` — ClassAction.org, published April 29 2026) confirms case details that the original Fortune coverage did not name:

- **Case caption:** *Phillips v. JetBlue Airways Corporation*, filed April 22, 2026, **1:26-cv-02405** (US District Court). 45-page complaint.
- **Proposed class scope:** *"all natural individuals in the United States who used JetBlue's website and/or mobile application and whose communications and/or data were shared with third parties during the applicable statutory period."* National class, not jurisdiction-limited.
- **Named third-party vendors:** **PROS Holdings, Inc.** and **FullStory, Inc.** The complaint alleges PROS *"using an algorithm to set prices based on consumer behavior."* PROS Holdings is one of the eight recipients of the FTC's July 2024 surveillance-pricing 6(b) orders (see [[surveillance-pricing-retail]]) — *the same vendor surfaces in both the FTC inquiry and the JetBlue civil complaint*.
- **Causes of action framing:** the complaint distinguishes the *(legal)* practice of dynamic pricing from the *(allegedly illegal)* underlying conduct of "secretly collecting consumer data without consent." Verbatim from the complaint: *"surveillance pricing is not illegal, [but] 'secretly' collecting consumer data without consent is."* — privacy-tort theory, not antitrust or price-discrimination theory.
- **Cookie-consent contradiction:** the complaint highlights JetBlue's own privacy policy noting *"aspects of the airline's website will not function properly unless a consumer accepts all cookies and tracking technologies"* — alleging coerced consent.
- **Procedural state:** filed, not certified; class certification has not been ruled on. JetBlue has denied surveillance pricing.

**Doctrinal significance — standing template.** *(editorial.)* If the *Phillips v. JetBlue* class is certified, it establishes a procedural template for consumer-facing dynamic-pricing class actions premised on **browser-history / cookie-based price personalisation as a privacy harm**, distinct from the antitrust (RealPage / Live Nation) and consumer-protection-statute (DC AG Live Nation) doctrines documented elsewhere on this page. The privacy-tort framing matters because it lowers the standing threshold: rather than proving overcharge or market harm, the complaint anchors on undisclosed data-collection-for-pricing as the cognisable injury. Cross-link to [[browser-fingerprinting|JetBlue case section]] for the technical-mechanism layer.

**Tooling-hook framing.** A successful certification creates direct demand for a *"did this site price-discriminate against me?"* audit tool — i.e., a consumer-facing detector that captures the price shown to a user (with full cookie/IP/fingerprint state), compares it against the price shown to a control session (clean cookies / incognito / VPN), and produces an evidence record suitable for class-action enrolment. This is a Tier-1 build candidate adjacent to [[strategies/data-disruption-strategy-map|the strategy map's]] DSAR-coordination cluster — same legal-substrate (consumer-side evidence gathering for litigation amplification) but on the *detection* side rather than the *disclosure-request* side. The class-action's enrolment-recruitment apparatus would consume the tool's output directly.

**Doctrinal status.** Two positions stand:
- **JetBlue position**: airline RM uses no individual identity features; price changes are real-time inventory-driven (the long-documented Family 4 stochastic DP / yield-management family on [[pricing-algorithm-taxonomy|the pricing-algorithm-taxonomy page]]).
- **Class-action and state-AG position**: alleges surveillance / personalised pricing using cached browsing data; treats the question as open and triable.

The JetBlue case **does not resolve** the contested claim either way (no algorithm-disclosure has happened); but the formal institutional responses (federal class action, FTC examination, multi-state legislative stack) place the *"airline RM uses no individual identity features"* finding in **contested** rather than **settled** status. Cross-link [[pricing-algorithm-taxonomy|Family 4 contested-claim note]] for the algorithm-side flag.

**Pattern observation.** The **viral consumer event → 24h class-action filing → FTC chair statement → multi-state legislative stack** sequence compressed into roughly one week. Compared with the multi-year RealPage / Live Nation arcs (ProPublica 2022 → DOJ 2024 → settlement / verdict 2025–2026), this is a much faster activation curve for a counter-power response. *(editorial — pattern observation across § 2026 outcomes on this page.)*

## Hotels and hospitality

- Rooms priced in real time by occupancy, season, events, booking pace, and competitor pricing. *(Wikipedia; NBER.)*
- **Hilton** named as employing dynamic pricing across room types and regions, with event-driven adjustments (Wimbledon, Super Bowl). *(Wikipedia.)*

## Ride-sharing

- **Uber** surge pricing raises fares during high-demand / low-supply periods. Fares during a 2013 NYC snowstorm reached 8× normal rates, drawing public criticism (including from Salman Rushdie). *(Wikipedia.)*
- In 2015, following that backlash, Uber agreed to cap surge pricing during emergencies. *(Wikipedia.)*
- **Lyft** uses a similar surge mechanism. *(Wikipedia.)*

### Uber's Q1 2023 transition to per-trip dynamic pricing (UK)

From the FAccT 2025 participatory audit *"Not Even Nice Work If You Can Get It"* (arXiv 2506.15278, captured `raw/research/seller-algorithm-taxonomy/08-09-uber-algorithmic-pay-audit.md`). **Methodology:** 258 UK drivers submitted GDPR Article 15/20 DSARs to Worker Info Exchange, yielding **1.5M trips spanning 2016–2024**.

**What changed.** Pre-transition: *"Fares were a simple function of time and distance, with Uber taking a fixed percentage of the passenger's fare, first 20% and then later raised to 25%."* Post-Q1-2023: *"fares are no longer a simple function of time and distance. Instead the price the passenger pays and the fee the driver receives vary independently of each other, and are calculated dynamically based on location of pick up and drop off, time of day / week / year, probability of driver / passenger cancellation, and other factors undisclosed by Uber. This means that Uber's take rate (the percentage they keep) is no longer stable but varies trip-by-trip."*

**Measured outcomes for drivers (continuous-data 114-driver panel):**

| Metric | Pre-dynamic | Post-dynamic |
|---|---|---|
| Average inflation-adjusted pay/hour (ET working-time def) | £22.20 | £19.06 |
| Same panel, Uber's narrower time def | £37.01 | £35.91 |
| Median Uber take rate | 25% | 29% |
| Uber surplus per driver-hour on trip | £8.47 | £11.70 (+38%) |
| Drivers worse off | — | 93 / 114 |
| Pay predictability (R² of prior-year model) | 0.85–0.89 | **−54** |
| Weekly standby time | baseline | +1 hour, "most months since 2023, drivers spend more time waiting to be allocated their next job than they do on journeys with passengers" |

On take-rate extremes: *"On some trips the take rate is over 50%."* Only 46% of drivers maintained an average take rate ≥75% post-transition.

**Information-asymmetry structure.** *"The amount that a passenger pays for a trip is not available to drivers in the app, and Uber bars drivers from asking their passengers for this information directly, so it is not possible for drivers to work out Uber's cut on any given journey."* Post-Q1 2023, customer fares were also removed from drivers' weekly earnings report.

**Per-driver personalization confirmed on the pay side.** From Uber CEO investor-call statement (quoted in audit): *"point estimates for every single trip based on the driver... targeting of different trips to different drivers based on their preferences or based on behavioral patterns that they're showing us."* Audit empirical finding: drivers whose post-dynamic pay held up *"skew further right"* in acceptance-rate history — consistent with driver-suspicion that dispatch favours high-acceptance-rate drivers.

**Structural category on the [[pricing-algorithm-taxonomy|algorithm-taxonomy page]]:** Family 6 (per-trip opaque dynamic pricing). Distinctive feature: both sides of the market are algorithmic subjects. Disruption via DSAR coordination is the documented successful lever; see [[data-disruption-strategy-map|strategy map]].

## Online retail

- **Amazon** is the canonical example. By 2015, roughly one-third of its top 1,600 products were priced algorithmically. By 2018, the average Amazon product price changed every 10 minutes. *(Wikipedia; NBER; arXiv 2504.16592.)*
- In 2000, Amazon ran a controversial test offering different prices to different customers on DVDs — one of the earliest publicly-discussed personalised pricing experiments. *(Wikipedia.)*
- ProPublica reported that Asians were nearly twice as likely to be shown higher prices on SAT prep courses from The Princeton Review than non-Asians — an early landmark in algorithmic-pricing discrimination reporting. *(Wikipedia, via ProPublica citation.)*

## Live events and ticketing

- **Ticketmaster** adopted demand-based dynamic pricing for concerts in 2022. Resulting prices for high-demand artists were extreme — up to $600 for Blink-182 and $4,000–$5,000 for Bruce Springsteen. *(Wikipedia.)*
- The 2024 Oasis reunion tour triggered mass complaints in the UK and Ireland. UK Advertising Standards Authority complaints followed; the Competition and Markets Authority opened an investigation and concluded Ticketmaster "may have misled" fans about dynamic pricing disclosure. The European Commission opened a parallel investigation. *(Wikipedia.)*
- **FIFA** announced in May 2025 it would use dynamic pricing for the 2026 World Cup and the 2025 Club World Cup. *(Wikipedia.)*
- Multiple high-profile artists have publicly refused dynamic pricing: **Coldplay, Taylor Swift, Ed Sheeran, Iron Maiden, Robert Smith**. Crowded House (2020) publicly asked its promoter for refunds after discovering dynamic pricing was used without the band's approval. *(Wikipedia.)*
- An early 2012 example: **Heart of Midlothian FC** introduced dynamic pricing on season tickets and faced significant fan backlash. *(Wikipedia.)*

### 2026 Live Nation / Ticketmaster outcomes

Three distinct 2026 events established Live Nation/Ticketmaster as the canonical US live-events dynamic-pricing case:

- **March 2026: DOJ + several states settle for $280M.** Service-fee caps at certain amphitheatres; greater venue flexibility on promoters and ticket distributors. National Independent Venue Association called the settlement "not significant enough to call a slap on the wrist." *(NPR via [[regulatory-responses|§ 1]].)*
- **April 15 2026: 33 states + DC jury verdict.** Federal jury (SDNY, Judge Arun Subramanian) found Live Nation/Ticketmaster operated as a monopoly that harmed consumers and overcharged ticket buyers. The state-AG coalition declined the DOJ settlement and continued the trial — establishing state-AG-led monopolisation litigation as a viable counter-power path even when federal prosecutors settle short. Live Nation will appeal pending motions. *(NPR Apr 15 2026; see [[regulatory-responses|§ 3 State AGs]].)*
- **April 21 2026: DC AG $9.9M consumer-protection settlement.** Separate from the antitrust case. DC AG Brian Schwalb found Consumer Protection Procedures Act violations from 2015 to May 2025: deceptive low-price advertising that excluded mandatory fees until checkout; undisclosed fee purposes; and a fake-scarcity countdown clock (*"Tickets are selling fast"* on one-minute inactivity, regardless of actual demand). Settlement requires all-in pricing on the ticket-selection page + itemised fee disclosure. Up to $8.9M for affected DC consumers. *(Washington Times Apr 21 2026; see [[regulatory-responses|§ 3]].)*

**Doctrinal pattern:** antitrust liability and consumer-protection-statute liability ran in parallel against the same defendant — different doctrines, separate damages. The Ticketmaster fact-pattern (vertically-integrated platform, opaque dynamic pricing, dark-pattern UX, hidden fees) is now the canonical empirical anchor for both theories. The state-AG continuation pattern — declining a federal settlement to push for a jury verdict — is the load-bearing procedural innovation.

## Theme parks

- **Disneyland and Disney World** adopted dynamic pricing in 2016 — up to 20% peak-time increases. **Universal Studios** followed. *(Wikipedia.)*

## Professional sports

- Roughly two-thirds of MLB teams (including the **San Francisco Giants**) use dynamic pricing software from **Qcue**. NBA, NHL, and NCAA teams also named. *(Wikipedia.)*

## Quick-service restaurants

- **Wendy's** announced in 2024 a $20 million investment in AI-powered digital menu boards that would adjust burger prices by time of day. *(Wikipedia.)*
- The announcement triggered widespread consumer backlash; Wendy's subsequently clarified that the feature would be used only to *lower* prices during low-traffic periods. *(Wikipedia.)*

## Public transit and tolls

- **San Francisco Bay Bridge** peak tolls, **London congestion charge**, **Washington Metro** peak fares are all named as dynamic-pricing deployments. *(Wikipedia.)*

## Electricity

- **Griddy**, a Texas energy retailer using a pure real-time wholesale-price pass-through model, defaulted after the February 2021 Texas power crisis when wholesale prices spiked and customers received bills of thousands of dollars. *(Wikipedia; arXiv 2504.16592.)*

## Grocery and electronic shelf labels (ESLs)

- ESLs enable algorithmic pricing in brick-and-mortar stores. An NBER case study of 225 North American retail locations documented ESL deployment. *(NBER.)*
- Many regional grocery chains employ dynamic pricing on specific categories. *(Wikipedia; FTC 4–5 for the surveillance-pricing variant — see [[surveillance-pricing-retail]].)*

### Grocery delivery — Instacart surveillance pricing (Groundwork/CR Dec 2025; Instacart halt)

The first quantified field study of grocery-delivery surveillance pricing on the wiki. **Groundwork Collaborative + Consumer Reports**, December 2025: panel of **437 shoppers across 4 cities** added items to Instacart shopping carts; the prices displayed to each shopper were recorded and compared.

| Metric | Finding |
|---|---|
| Items offered at multiple simultaneous prices | ~73% |
| Average price differential (highest vs lowest, same item) | 13% |
| Maximum observed differential (same product, same store, same time) | **23%** |
| Projected annual cost to a typical family of four | **~$1,200** |

**Mechanism documented**: per-shopper item price tests — i.e. **personalised pricing** (individualised pricing using consumer signals to vary the displayed price), not uniform real-time dynamic pricing. The price differentials were observed for the same product at the same store at the same time, ruling out time-of-day / inventory-driven dynamic-pricing explanations.

**Behavioural state change.** Following the study's publication, **Instacart announced it was ending all "item price tests."** Carve-out: Instacart stated its retail and food-brand partners can still run *"different types of promotions and discounts"* on the platform — partner-level testing continues; only Instacart-level item-name-targeted price tests halted.

**Pattern observation.** This is the first wiki-captured instance of an empirical field study + AG enforcement letter combining to produce a documented platform behavioural change on personalised pricing. Pairs with the [[counter-power/regulatory-responses|NY Algorithmic Pricing Disclosure Act AG enforcement subsection]] (the AG demand letter post-dates the study) and with the broader [[surveillance-pricing-retail]] vertical landscape. Per the [[mechanisms/pricing-algorithm-taxonomy]], Instacart's mechanism sits in the **Family 5 / hub-and-spoke** territory (platform aggregator running price experiments across multiple retailer-partner inventories), distinct from the airline RM (Family 4) and Uber per-trip opaque (Family 6) families.

**State-legislative cluster update (May 2026).** **Connecticut SB4** (House-passed 141-6 May 4 2026; awaiting Governor Lamont) adds a third surveillance-pricing regime alongside NY APDA and Maryland HB0895 — explicitly covering *"retail sellers and third-party delivery services"* (the Instacart-class vertical). CT's distinctive feature is the **state-run cross-broker centralized deletion mechanism** (registry effective Jan 1 2027); the surveillance-pricing piece is a disclosure mandate similar to NY's, not a categorical ban. See [[counter-power/regulatory-responses|Connecticut SB4 subsection]] for full cross-state architecture comparison.

*(Source: `raw/research/weekly-2026-05-04/03-04-ny-ag-instacart-investigation.md` — NY AG press release citing the December 2025 Groundwork Collaborative + Consumer Reports field study. CT SB4 captured in `raw/research/weekly-2026-05-11/02-ct-sb4-passage.md`.)*

### Grocery loyalty profiles and municipal response (Kroger, Seattle; Sept 2026)

- **Kroger (CR, May 2025):** loyalty-data investigation; one shopper's state-privacy-law data request returned a 62-page profile with inferences on income, family size, education, gender.
- **CR / Groundwork / More Perfect Union multi-shopper method (Dec 2025):** nearly 400 consumers shopped the same Instacart basket simultaneously; same-product/same-store/same-time price differences up to 23%, over $1,200/year per family (CR's own figures, relayed second-hand; the 437-shopper Groundwork/CR panel above is the same study family). Instacart ended item price tests afterward. The synchronised-basket design is a replicable collective-audit template ([[tools/natural-price]] is its automated analogue).
- **Uber/Lyft (CR):** different prices for same-route rides ordered within minutes or seconds; advertised discounts off apparently inflated originals.
- **Policy follow-on:** Seattle CB 121267, first city-level personalised-pricing ban for groceries/essentials, passed Council pending signature. See [[regulatory/seattle-fair-pricing-and-transparency-act]]. Walmart's 2026-09-25 CEO pledge is the retailer-side voluntary counterpart ([[mechanisms/walmart-pricing-patents]]).

*(Source: `raw/research/weekly-2026-10-05/03-seattle-grocery-surveillance-pricing-ban.md`, Consumer Reports press release; advocacy source, trust medium.)*

**Update (Dec 2026):** New York City became the second US city with a personalised-pricing ban ([[regulatory/nyc-personalized-pricing-ban]]).

## Cross-industry consumer backlash as a pattern

Backlash moments surface recurrently across sources:
- Uber 2013 storm → emergency cap.
- Heart of Midlothian 2012 → fan revolt.
- Ticketmaster 2022–2024 → UK CMA and EU Commission investigations; artist defections.
- Wendy's 2024 → forced clarification.
- Crowded House 2020 → band demanded refunds.

These are individual episodes, not a coordinated movement. But they establish that dynamic pricing has recurring fairness and disclosure failure modes that surface as visible backlash — a useful signal for the counter-power question. See [[regulatory-responses]].

## Design-input candidates *(editorial — not source content)*

- **Dynamic-pricing disclosure browser.** Extension or mobile overlay that flags, at checkout, when a price is known to be dynamic for the sector (Ticketmaster, Uber, Amazon, etc.) and shows the price history for comparable transactions.
- **Event-backlash coordinator.** Ticketmaster's UK/EU trouble came from mass individual complaints amplified by media. A structured complaint-aggregation tool (one click, pre-drafted regulatory submission text, routed to the right regulator) would industrialise the episodic backlash pattern.
- **Sector refusal registry.** A simple public registry of artists, venues, sports teams, and restaurant chains that have publicly refused dynamic pricing — queryable by consumers before purchase, and by artists/venues considering their own policy.

## Source

- `raw/research/weekly-2026-10-05/03-seattle-grocery-surveillance-pricing-ban.md` — Consumer Reports, Seattle Fair Pricing and Transparency Act press release (Kroger, Instacart, Uber/Lyft grocery/ride sections).
- `raw/research/dynamic-pricing-landscape/03-wikipedia-dynamic-pricing.md`
  - **Origin:** Wikipedia (community-edited encyclopaedia).
  - **Audience:** general public.
  - **Purpose:** define the term and catalogue industry uses with citations to news coverage.
  - **Trust:** starting reference; industry claims and numbers above are traceable to Wikipedia's footnoted sources.
- `raw/research/dynamic-pricing-landscape/06-nber-algorithmic-pricing.md`
  - **Origin:** NBER working paper (Zeithammer et al.), 2024/2025.
  - **Audience:** academics, policymakers, pricing managers.
  - **Purpose:** survey algorithmic pricing implementation including industry case studies.
  - **Trust:** NBER working-paper tier.
- `raw/research/dynamic-pricing-landscape/07-hbs-dynamic-pricing-harm.md`
  - **Origin:** Harvard Business School working paper 22-050 (MacKay and Weinstein).
  - **Audience:** academics, legal scholars, policymakers.
  - **Purpose:** analyse consumer harm from algorithmic pricing and propose regulatory remedies.
  - **Trust:** HBS working-paper tier; used here for industry-deployment examples (Amazon, Uber, Lyft, hotels).
- `raw/research/weekly-2026-05-11/03-jetblue-class-action.md`
  - **Origin:** ClassAction.org news article (April 29 2026 — *Phillips v. JetBlue Airways Corporation*, 1:26-cv-02405).
  - **Audience:** prospective class members, plaintiff-side attorneys, consumer-protection press.
  - **Purpose:** report case caption, class scope, named third-party vendors, and the complaint's "clear your cache" admission anchor.
  - **Trust:** plaintiff-aligned secondary reporting on a court-filed complaint; case-caption / docket / vendor-naming claims are checkable against the public docket; allegations are unproven pending discovery and class certification.

## Related

- [[regulatory/seattle-fair-pricing-and-transparency-act]]
- [[mechanisms/walmart-pricing-patents]]
- [[dynamic-pricing-overview]]
- [[surveillance-pricing-retail]]
- [[rental-housing-algorithmic-pricing]]
- [[algorithmic-collusion]]
- [[regulatory-responses]]
- [[regulatory/ftc-personalized-pricing-policy]] — August 2026 FTC personalized-pricing disclosure policy statement
- [[regulatory/ftc-amazon-ad-auction-lawsuit]] — seller/advertiser-side extraction (Amazon ad-auction rigging); Doctorow's MFN-clause transmission-mechanism claim connects it back to consumer-facing price effects
