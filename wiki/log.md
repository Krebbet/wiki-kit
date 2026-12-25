# Wiki Log

Append-only chronological record of wiki activity.

---

## [2026-08-19] bootstrap | neuromorphic materials, SNNs, and industry viability

Initial bootstrap. Cloned wiki-kit `main` @ `dd10a69` onto branch `neuromorphic-wiki`.

Schema and commands tailored for neuromorphic computing end to end — devices and materials (RRAM/PCM/FeFET/MRAM/ECRAM/Mott/2D/photonic), spiking algorithms and toolchains, chips and event sensors, and the industry around them. Scope explicitly includes non-spiking analog in-memory compute where it competes for the same edge sockets, and excludes conventional digital accelerators except as baseline.

Wiki organised around four standing questions: who the main players are, what research actually matters, when neuromorphic materials become commercially viable (and what gates each date), and where the money and deployments are.

Filled: `wiki/CLAUDE.md` (domain, goal, audience, tone, source types), and all five DOMAIN-SLOT regions — `research.md` authoritative-sources + source-type-notes, `ingest.md` takeaway-prompts, `lint.md` domain-lint-checks + trend-radar sweep, `query.md` answer-tone. The ingest takeaway template is device-aware: it forces measured numbers with their measurement boundary, a maturity-ladder position, a baseline-honesty check, and stated blockers.

Created beyond the template (bootstrap no longer seeds these, but `/weekly-brief` halts without them): `wiki/reference-sources.md` with a seeded-but-unverified radar of ~40 sources, and `wiki/watchlist.md` with `setup_approved: 2026-08-19`. Also `wiki/weekly-briefs/` and `wiki/lint-reports/`.

Toolchain verified on this clone: `capture_pdf --engine pymupdf` and `capture_url` both produce real captures; `pytest` 93 passed / 2 failed, both network smoke tests — stale `yt-dlp` (YouTube transcript capture broken) and a stdout-pollution bug in `capture_pdf`. Both logged to `master_notes.md` as kit-scope, `Status: open`.

Not yet done: no crontab entry for `/weekly-brief` (Tue and Thu slots are free); radar sources unverified until the first sweep.

Ready to receive first source.

## [2026-08-20] research + ingest | neuromorphic commercial viability

First content run. `/research neuromorphic commercial viability` → 10 candidates shortlisted, all 10 approved for capture, 8 usable.

**Captures.** 6 HTML via `capture_url`, 4 arXiv PDFs via `capture_pdf --engine marker` on CPU (`CUDA_VISIBLE_DEVICES=""` — sudo unavailable to confirm GPU safe-mode clock caps, so marker was kept off the card). `audit_captures`: 0 issues.

**Three failures, both reported as success by the tooling:**
- Wiley (Adv. Intelligent Systems, aisy.202500806) — Cloudflare "Just a moment…" challenge, 755 bytes, exit 0, failed identically with `--js`.
- Nature Materials (s41563-026-02600-y) — exit 0 and 86 KB, but title + abstract + `## Access options` + references, **no body**. Size heuristics cannot catch this.
- Both quarantined to `raw/research/neuromorphic-commercial-viability/.failed/` with a README, and watchlisted rather than ingested.

**Ingest.** 8 subagents, one per source, all schema-valid on first pass. Subagent quality was high and materially improved the result: one caught OCR exponent corruption in an energy table and transcribed only the clean multipliers; one caught a 28 nm vs 65 nm inconsistency between a table caption and the experimental setup; one reconstructed a trade-press article's ~April 2024 vintage from internal evidence after finding no publication date in the capture, and correctly re-scoped every forward-looking claim in it.

**Aggregation was overridden on one point.** The mechanical aggregator returned `conflicts: []` and paired the two SNN-energy papers as merge candidates. But those two do not contradict each other — one finds claims inflated (10–83× claimed vs 1.3–25× measured), the other finds SNNs usually lose outright under capacity matching. Complementary, not opposed. The real conflict is those two **jointly against the vendor claims in the same batch** (Innatera's unbaselined "500× less energy", BrainChip's boundary-free sub-watt figures). Filed that way, with a NeuroBench system-track submission as the stated resolution condition.

**Pages written (10):** `players/roster`, `players/brainchip`, `devices/memristor-device-engineering`, `devices/memristor-array-integration-gap`, `devices/cmos-rram-beol-integration`, `snn/snn-energy-hardware-realistic`, `snn/snn-energy-breakeven-conditions`, `benchmarks/neurobench`, `conflicts/snn-energy-payoff`, `viability-ledger`.

**The through-line across all eight sources:** neuromorphic's efficiency problem is data movement and conversion, not arithmetic. Three independent routes converge on it — measured simulation, analytical modelling, and the analog device literature. The sharpest single number: dropping sparse-event routing overhead η from 12 to 1 flips an SNN from winning 1-of-12 configurations to 12-of-12.

**Standing-question status.** Always-on sparse sensing is viable now (Xylo: 60.9× less dynamic power than an Arduino at matched accuracy, boundary disclosed) and AKD1500 is shipping. General edge inference is not demonstrated and trends unfavourable under capacity-matched comparison. Analog CIM has no credible near-term date. And as of today **no vendor in this wiki has published an efficiency figure at a stated measurement boundary against a named baseline** — which is why the ledger tracks gates rather than dates.

**Radar evolved** on evidence: 4 sources promoted to `active`, Wiley `blocked`, nature.com flagged, 4 sources added, 2 local conventions learned.

## [2026-08-20] scheduling | weekly-brief cron installed

Branch `neuromorphic-wiki` pushed to origin (3 commits). `/weekly-brief` cron installed for **Thursday 23:13** local — slot picked to match the existing 23:13 group; the seven wikis on this machine now cover all seven days. Crontab verified byte-identical to the intended file after install, with a pre-change backup taken first.

One near-miss worth recording: the first generated cron line lost its `cd /home/david/code/wiki-neuromorphic &&` prefix, which would have run `git checkout neuromorphic-wiki` in `$HOME`. The shell tooling was stripping the literal `cd` token from the command string; the line had to be written via Python to survive intact. Caught before install by diffing the candidate file, not after. **Any future cron edit here should diff the candidate against `crontab -l` before and after installing.**

Not yet done: no manual `/weekly-brief` has ever run from this checkout, so the unattended path (capture tooling + SMTP delivery + Telegram) is unproven. The first Thursday firing is the real test. YouTube transcript capture remains broken (stale pinned `yt-dlp`) by explicit decision — the brief should skip video sources and say so.


## [2026-08-20] weekly-brief | first manual run (pre-cron validation)

First `/weekly-brief` run from this checkout, run manually ahead of the Thursday-23:13 cron to validate the unattended path (capture tooling, ingest, SMTP delivery, Telegram) before trusting it to fire alone. Trend scan dispatched 5 parallel source-cluster agents (arXiv/alphaXiv, venues/community, trade press, vendors, programmes/benchmarks) against the pinned watched sources in `reference-sources.md`. Overall a quiet week — most vendor/venue searches surfaced only out-of-window (pre-2026-08-13) items — but the literature and trade-press sweeps surfaced enough for a full 5-source capture batch.

**Two capture-tooling bugs hit and worked around, both logged to `master_notes.md` as kit-level (`Status: open`):**
- `capture_pdf --src <arxiv.org/abs/...>` silently captured the arXiv *abstract landing page*, not the paper — the tool needs the direct `/pdf/` URL. Caught because the resulting `.md` was suspiciously short (~170-184 lines) and an ingest subagent flagged the missing body; both affected sources (`beyond-peak-tops-per-watt`, `loihi2-acoustic-anomaly-detection`) were re-captured correctly and re-ingested.
- `capture_url` against a fully open-access Nature Communications article (no paywall, no `## Access options` marker) returned abstract + metadata only, identically with and without `--js`. Unlike the previously-documented paywall signature, this has **no textual tell** — the existing structural-paywall grep check would not catch it. That source (`tetramem-hdc-edge-ai`) was downgraded to a watchlist entry rather than ingested as a full page, per the "watchlist the citation rather than ingest an abstract" convention.

**Captures: 5 attempted, 4 usable, 1 watchlisted.** `audit_captures` flagged 8 broken image refs (pymupdf figure-extraction misses on the two re-captured arXiv PDFs) — cosmetic, text bodies intact (1426 and 587 lines respectively), not treated as capture failures.

**Ingest — page plan (autonomous, no human gate):**
- NEW `[[chips/loihi2-persistent-monitoring]]` — the wiki's first primary Loihi 2 source, filling a named watchlist gap. Load-bearing finding: the paper's own "two orders of magnitude" headline is dynamic-energy-only (474–496×); the boundary-honest total-energy figure (same table, static power included) is 2.1–40.2×— a clean same-paper illustration of the measurement-boundary problem.
- EXTENDED `[[conflicts/snn-energy-payoff]]` — added that Loihi 2 illustration as new evidence, plus a new subsection on "Beyond Peak TOPS/W" (arXiv:2608.03514, MICRO 2026), a methodology paper generalizing this wiki's central efficiency-measurement conflict beyond SNNs to analog IMC and photonic computing.
- EXTENDED `[[players/brainchip]]` — BrainChip's Symphony Community Akida Bundle (IBM Spectrum integration), a software-orchestration commercial signal distinct from prior silicon/yield news.
- EXTENDED `[[devices/memristor-device-engineering]]` — a SAW-guided reconfigurable MoS₂ memristor (dual electrical/acoustic plasticity channels), sourced from a Semiconductor Engineering relay since the ACS Nano primary is paywalled with no preprint; flagged as a novelty note rather than a comparable table row given thin evidence.
- 10 overflow candidates added to `[[watchlist]]` (cap reached); one existing watchlist gap (Loihi 2) struck through as captured.

**Noteworthy noise, not signal:** three independent scan agents each separately surfaced and excluded the same SEO/content-farm claim of an "Intel Loihi 3" launch (8M neurons, 64B synapses, Q4 2026 availability) — no corroboration from intel.com or any primary source. Recorded here so it isn't accidentally re-surfaced as real in a future sweep. Similarly excluded: an unrelated "Neuromorphic Labs" seed round (AI-governance startup, name collision only) and unverified "IBM NorthPole 288-card" / "BrainChip Akida 2.0 in Mercedes-Benz" claims from the same low-quality sources.

Full brief: `wiki/weekly-briefs/2026-08-20.md`.

## [2026-08-21] research + ingest | seed sweep across six gap topics

Second content run, and the first to overlap with an autonomous one.

**Scope.** Six topics chosen against the four standing questions: incumbent chips, device families beyond RRAM, analog IMC competitors, event vision, SNN training methods, and China. 22 candidates shortlisted, 18 approved, **16 captured, 16 ingested**, all schema-valid.

**Captures.** 9 of 12 HTML succeeded. All 7 arXiv PDFs failed under marker: 6 of 7 lost to a 300 s timeout or SIGABRT while two other wikis ran concurrent marker jobs on the same box (16 cores, load 22–25). Re-ran with pymupdf per `research.md`'s own rule that the fallback is sanctioned once marker has failed on CPU — 6 of 6 succeeded, at the cost of figure binaries. One paper needed a 600 s retry. Audit: 9 issues, all broken image refs in pymupdf captures, explainable rather than silent.

**science.org is unusable.** Three DOIs, three hangs at exit 124, zero bytes — it never returns rather than refusing. Cost the wiki the NorthPole *Science* paper, TianjicX, and the ECRAM primary. The Open Neuromorphic fallbacks deliberately kept in the plan for exactly this carried the load.

**Pages (7 new + 1 conflict):** `players/intel-loihi2` (3-source merge), `players/ibm-northpole` (2-source merge), `devices/fefet-analog-imc`, `devices/event-cameras` (survey + vendor merge), `devices/analog-training-nonidealities` (2-source merge), `snn/snn-training-surrogate-gradients`, `snn/ann2snn-differential-coding`, and `conflicts/analog-onchip-training-viability`.

**Three sources were deliberately not made into pages** — Tianjic (7-year-stale community page, one hard number), EnCharge (one press release plus a ~2023 teaser), ECRAM (1.6 KB abstract relay). Each got a roster row or stub plus a watchlist entry instead. Every one of those was the ingesting subagent's own recommendation.

**The through-line got sharper.** Data movement dominates at every scale the wiki can now observe: ADC/DAC conversion in analog arrays, per-timestep memory traffic in digital SNN accelerators, NoC routing energy in the analytical model, chip-to-chip static power in a 24-chip LLM deployment (6.9× penalty), and static platform power in a 16-chip VPX box (16.05 W of 16.2 W with 74 of 2,048 cores used). And the SNN dividing line resolved: it is not spiking versus non-spiking, it is **whether the architecture contains a dense global mixing operation** — attention — that must be re-evaluated across timesteps.

**A correction to my own work.** `players/intel-loihi2` initially stated no measured Loihi 2 power figure existed in any captured source. The 2026-08-20 weekly-brief cron had already ingested one. Corrected, and the two findings converge: static power from underutilised chips swamps the dynamic-energy advantage, independently confirmed by an autoencoder on a 16-chip VPX board and an LLM on 24 chips.

**Also corrected: a subagent caught me.** I briefed the EnCharge ingest that EN100 uses charge-domain switched-capacitor compute. The source never says so — I had taken it from a search snippet, which this wiki's own rules forbid as a source. The agent refused to attribute it. The guardrail works on the orchestrator too.

**Radar fully verified.** 25 unverified sources checked, zero remain: 22 active, 21 probation, 3 blocked, 1 retired. Two rows had to be corrected after a WebFetch-based check produced false negatives — including marking Intel's own site `blocked`. Verify capturability with the capture tool, not WebFetch.

**Kit findings logged (3, all in the unattended path):** `capture_url` has no internal timeout so hostile hosts hang instead of failing; marker on CPU is not robust under machine contention and `/weekly-brief` has no fallback; and verification must use the capture tool rather than WebFetch. Combined with the weekly-brief run's own finding about open-access Nature Communications captures, that is four capture-layer issues worth a `/harvest`.

## [2026-08-27] weekly-brief | second run (first at the scheduled Thursday cadence)

**Scan.** Five parallel survey agents covered arXiv (cs.NE/cs.AR/cond-mat.mtrl-sci), community/toolchain sources, journals/venues, trade press, and vendors/programmes for the 2026-08-17 to 2026-08-27 window. Two surfaced candidates turned out to already be in the wiki — the BrainChip/IBM Symphony bundle and the TetraMem/UMass HDC item — both caught before capture by cross-checking against `log.md` and `watchlist.md`.

**Selection.** Four sources captured against the wiki's selection priority (measured silicon > viability-moving > conflict-resolving > wiki-fit): the Strathclyde/Edinburgh optoelectronic RRAM (2 independent signals — arXiv direct and a Semiconductor Engineering relay, both dated in-window), BrainChip's 1H CY2026 half-year filing, a KAIST noise-tunable memristor neuron (via relay, primary is Wiley-blocked), and an atomic-scale 1T-TaS2 charge-density-wave noise study for a proposed LIF emulator.

**Marker crashed on CUDA** (`unspecified launch failure`) capturing the TaS2 PDF — consistent with the known GPU VRAM degradation, not a code bug. Fell back to pymupdf per the wiki's own sanctioned-fallback rule; succeeded, 8 broken image refs (cosmetic, text intact), same signature as prior runs.

**Two of four sources downgraded after actually reading the captured text, not the survey snippet.** The KAIST item's "94.8%/95.0% accuracy" figures that the survey agent reported do not exist anywhere in the actual captured page — the KAIST paragraph is two sentences with zero numbers. The ingesting subagent refused to use the briefed figures and flagged the discrepancy explicitly; the orchestrator went further than the subagent's own "novelty note" recommendation and moved it to the watchlist instead of touching a wiki page, since it's thinner than this wiki's existing bar for relay-sourced novelty notes (compare last week's SAW/MoS2 item, which had concrete numbers). The TaS2 source turned out to be an atomic-scale STM characterization study on a bulk crystal with **no fabricated device** ("we did not fabricate a device") — the ingesting subagent itself recommended against a page and proposed a watchlist entry anchored on the stronger device-level prior work it cites instead. Both calls followed.

**Pages (1 new + 1 extend):** `devices/optoelectronic-rram-photonic-programming` (new) — the wiki's first optically-programmed RRAM source, photoionization-of-oxygen-vacancies mechanism, optical fading memory ~2500× the electrical relaxation time, explicitly caveated at "mechanism demonstration, not a system" maturity. `players/brainchip` extended with 1H CY2026 half-year P&L: revenue +19%/loss +28% YoY, first 2,000-unit AKD1500 production batch, LDA Capital financing facility concluded, two new IP-licensing counterparties (EDGEAI, ASICLAND). The cash balance in this filing (US$20,304,971 at 30 Jun 2026) matches the existing quarterly-rollup figure exactly — a same-number cross-check between two independently sourced BrainChip disclosures, not a coincidence to flag.

**A reconciliation the orchestrator deliberately did not compute:** the half-year P&L opex (US$13.6M/half) and the existing page's quarterly cash-flow outflow (~US$5.3M/quarter) are different accounting measures. Naively combining them to "update" the runway synthesis would have been exactly the kind of boundary-blurring this wiki exists to catch. Recorded as an explicit open question instead.

**8 watchlist additions** (below the 10 cap; no padding): Mott/CDW device family (anchored on TaS2 characterization plus the device-level prior work it cites), the thin KAIST relay, an Nb:SrTiO₃ resistive-switching mechanism paper, an unverified dorsaVi 22nm RRAM-CMOS tape-out claim (single small-cap-stock source — flagged, not trusted), a neuromorphic design-automation compiler (Syn2Logic), an SNN-on-hardware rehab framework (IOP NCE, hardware-deployment claim unverified), a reservoir-computing hyperparameter method, and a new event-camera benchmark dataset (ANTShapes).

Full brief: `wiki/weekly-briefs/2026-08-27.md`.


## [2026-09-17] weekly-brief | quiet week: 2 pages, 1 dropped paywalled source, 1 kit-level capture bug found

Third `/weekly-brief` run. A genuinely quiet week for the tracked sources — no candidate surfaced across ≥2 independent watched sources this run, consistent with the local convention that hardware fields move slowly. 5 survey subagents scanned aggregators, journals, trade press, vendors, and programmes/benchmarks; only a handful of in-window (2026-09-10 to 2026-09-17) candidates cleared the wiki-fit bar.

**3 captured, 1 dropped, 2 ingested.** Captured: an optoelectronic reservoir-computing arXiv paper (foundry Si3N4 true-time-delay chip), a Nature Electronics half-unit-cell 2D Ga2O3 ferroelectric BEOL-integration paper, and a BrainChip AKD1500 PCIe dev-card press release. The Nature Electronics capture hit the wiki's documented structural paywall signature (`## Access options` / "Buy this article", abstract-only body) and was dropped to the watchlist per existing convention rather than ingested thin.

**A capture-tooling bug found and worked around, not just documented.** The first attempt at the reservoir-computing paper (`capture_pdf --src <arxiv /abs/ URL>`) silently succeeded and passed `audit_captures` clean, but had actually captured only the arXiv abstract landing page — `_resolve_source()` has no Content-Type/magic-byte check, so pymupdf's tolerant format-sniffing opened the HTML as a 1-page "PDF." Re-run against the `/pdf/` URL produced the correct 21-page capture. Logged to `master_notes.md` (kit, open) with a proposed fix (Content-Type validation, auto `/abs/`→`/pdf/` normalization for arxiv.org).

**A stale-news near-miss caught before it entered the brief.** A survey subagent flagged an EnCharge AI "$100M raise, Sept 16 2026" item from a secondary outlet; verification showed the actual raise was announced February 2025 — the secondary source had re-reported old news with a new date. Dropped entirely, not even watchlisted, since there's no new signal.

**BrainChip's actual Sept 11 Q2 FY2026 investor webinar could not be cleanly captured** — two attempts via investing.com both hit HTTP 403. Substituted a same-day-relevant, cleanly-capturable primary source instead (brainchip.com's Sept 17 AKD1500 PCIe card press release) rather than force a stale or blocked source into the run; the investor-webinar content (yield status, AKD2500 tape-out schedule) is watchlisted with the capture failure noted, for a better-sourced retry.

**Pages (1 new + 1 extend):** `devices/optoelectronic-reservoir-computing-si3n4-ttd` (new) — the wiki's first reservoir-computing entry, explicitly not spiking, single-device academic bench system, feedback gain >40× below prior optoelectronic reservoirs, closed reproducibility. `players/brainchip` extended with the PCIe dev-card launch, framed explicitly as a go-to-market/accessibility move rather than a technical or production milestone, with the market-sizing figures tagged as third-party context rather than BrainChip-specific data.

**5 watchlist additions** (well below the 10 cap; a quiet week and a disciplined selection stayed disciplined rather than padding to 5 captures): the paywalled Ga2O3 ferroelectric paper, an analog-IMC-variability statistical framework (RACE-AIMC), a low-confidence Nature Electronics N&V item, an on-chip local-learning paper (simulation-only), and an unverified single-maintainer SNN toolkit release (NMTK) — flagged for the same legitimacy-skepticism reason as the 2026-08-27 KAIST figure-hallucination finding. The existing BrainChip-quarterly watchlist entry was updated in place with the Sept 11 webinar's headline claims and the capture-failure note, rather than duplicated.

Full brief: `wiki/weekly-briefs/2026-09-17.md`.

## [2026-09-24] weekly-brief | 4 captured, 1 duplicate caught, 1 fabricated figure caught before it entered a page

Fourth `/weekly-brief` run. 5 parallel survey subagents scanned aggregators/feeds, journals/venues, trade press, vendors/labs/foundries, and programmes/toolchains for the 2026-09-17 to 2026-09-24 window (one subagent, on the programmes/toolchains lane, initially misbehaved — reported it was "waiting for other background agents" instead of doing its own WebSearch scan; re-prompted twice before it delivered a real report). Genuinely thin week across most lanes, consistent with "hardware fields move slowly" — but four strong measured-hardware candidates cleared the bar.

**4 captured, 4 ingested; 1 candidate corrected instead of captured.** Captured via arXiv PDF (`/pdf/` URL, not `/abs/` — see the capture-tooling note below): a BrainScaleS-2 chiplet-interconnect scaling paper (Heidelberg), a hippocampus-inspired neuronal-diversity SNN on real memristor hardware (GWU/GMU), an open 6,190-device memristor fabrication-to-modeling database (Edinburgh/Prodromakis), and ETHEREAL, the first event-driven GNN processor chip (TU Delft/KU Leuven/UZH/UPenn, TSMC 28nm academic shuttle). A 5th candidate — a BrainChip AKD1500 PCIe card press release, surfaced independently by two vendor-survey passes — turned out on inspection to be the *same* 2026-09-17 press release already ingested into `players/brainchip.md` the prior week, just via a different syndication URL (GlobeNewswire vs. brainchip.com). Corrected in place with a dedup note rather than double-counted as a new capture.

**A fabricated figure caught before it reached a page.** A vendor-survey subagent reported "$99 PCIe evaluation card" for the BrainChip item. Neither this week's nor last week's capture of that press release contains any price figure — the number does not exist in any source text. Caught by grepping the raw captures for "$99"/"price" before finalizing the edit, not by the ingest-subagent safeguard (which doesn't apply here, since the orchestrator was about to hand-write the number directly into a page edit rather than draw it from a validated ingest summary). Logged to `master_notes.md` as a new, more dangerous variant of the 2026-08-27 figure-hallucination finding — this time the injection point was the orchestrator's own edit, not a subagent's.

**A capture-tooling bug recurred, louder this time.** `capture_pdf --engine marker` against an `arxiv.org/abs/...` URL failed loudly with `No module named 'weasyprint'` (marker attempting to HTML→PDF-convert the abstract landing page) — the same `/abs/` vs `/pdf/` root cause logged 2026-09-17, but a hard failure under `marker` instead of a silent wrong-content success under `pymupdf`. Re-running against the `/pdf/` URL fixed all four captures. Logged as a follow-up to the existing open finding.

**Pages (3 new + 2 extend + 1 light cross-ref touch):** `chips/brainscales2-chiplet-interconnect` (new) — chiplet-based scaling design for analog BrainScaleS-2, phit-level mixed spike/config traffic; **every figure is pre-silicon simulation**, no chiplet fabricated, worst-case system MTBF drops to O(minutes) at 16×16-mesh scale. `chips/ethereal-event-gnn-processor` (new) — first event-driven GNN processor chip; silicon-measured 25.6 µs/1.7 µJ per event, but the "comparable accuracy" headline is simulated not chip-measured and trails an FP64 A100 baseline on every dataset shown — same comparison-honesty pattern already catalogued for SNN energy claims. `snn/hippocampus-bioinspired-memristor` (new) — a genuinely new category for this wiki: a biologically-parameterized, multi-neuron-type SNN tuned via Optuna to match resting-state dynamics, not trained to a task; mapped to 18,316 physical memristors on a bench prototyping board; its device-only power figure (DAC/ADC/IO explicitly excluded) reinforces `devices/memristor-array-integration-gap`'s existing finding. `devices/memristor-device-engineering` extended with an "Open characterization datasets" section — the database itself is Zenodo-restricted pending journal publication, flagged as data-pending-release. `players/brainchip` extended with the dedup correction above. `players/roster` given a light touch adding BrainScaleS-2/Heidelberg and the ETHEREAL consortium to "named but not yet researched."

**No conflicts opened.** All four sources were checked against open conflicts (`analog-onchip-training-viability`, `snn-energy-payoff`) and the wiki's existing claims; none contradicted anything on file. The hippocampus-memristor and BrainScaleS papers both reinforce (not extend, not resolve) the ADC/DAC-dominance finding via independent primary-source admissions of incomplete power accounting.

**4 watchlist additions + 1 in-place update** (well below the 10 cap): a humidity-responsive Ni₂P₂O₇ memristor (press-release only, primary unconfirmed), a paywall-risk Nature Electronics stretchable OECT circuit, Axelera AI's Europa AIPU launch (2 independent signals, digital-IMC edge competitor), and Mythic's Defense Advisory Board formation (viability signal, no technical content). The existing Lava-successor-SDK watchlist entry was updated in place with a new job-posting-level Intel hint rather than duplicated. Widely-circulating but unconfirmed "Loihi 3" specs (content-mill sources, self-contradicting) were explicitly **not** watchlisted, consistent with the 2026-08-20 precedent for excluding uncorroborated noise.

Full brief: `wiki/weekly-briefs/2026-09-24.md`.

## [2026-10-01] weekly-brief | 5 captured, 10 watchlisted, first PCM silicon and first spintronic entry

Fifth `/weekly-brief` run. 5 arXiv sources captured (marker, audit clean) and ingested: MEGATRON 28 nm analog-PCM CiM SoC, Loihi 2 on-chip Q-learning, V-MTJ/CMOS Izhikevich neuron, SpiNNaker event-camera pinball, multi-depth temporal fusion for local-rule SNNs. Candidates were each seen in a single source (arXiv listing pages); selection was on technical merit. Industry week was quiet (no new Intel/SynSense/Innatera/Prophesee items).

**Conflicts:** none opened. `snn-energy-payoff` extended with three new boundary-mismatch examples (Loihi 2 dynamic-only vs total, SpiNNaker estimated power, MEGATRON macro-level TOPS/W).

**Kit note:** `capture_pdf` needs an `arxiv.org/pdf/<id>` URL (the `/abs/` form fails with a missing-weasyprint error); `poetry` was not on cron-less PATH (`~/.local/bin`).

Full brief: `wiki/weekly-briefs/2026-10-01.md`.

## [2026-10-15] weekly-brief | 4 captured, 1 capture failed, 10 watchlisted, IGZO / HZO reliability / EqProp / log-domain learning pages

Survey: five parallel agents; vendors/trade-press, toolchains and programmes lanes returned nothing verifiable in the window (arXiv API 429-limited for one). Four arXiv papers captured via `capture_pdf --engine marker` (`/pdf/` URLs) and ingested; all four are device-level or simulation-only. `analog-onchip-training-viability` extended, not resolved.

**Skipped:** IOP NCE neuromodulable 180 nm silicon neuron (aeaf14) — `capture_url` returned 678 bytes (Radware wall); watchlisted.

Full brief: `wiki/weekly-briefs/2026-10-15.md`.

## [2026-10-22] weekly-brief | 4 captured, 8 watchlisted, local-learning / fault-recovery / NeuroML2Loihi / SpikeDuet pages

Survey: two scan agents (arXiv/journals, industry news). Industry lane verified only two dated BrainChip releases (Sequora IP 2026-10-14, AKD1500 SPI chip 2026-10-22), neither with a BrainChip-owned benchmark number — watchlisted, not captured. Four arXiv papers captured via `capture_pdf --engine marker` and ingested; audit clean. Only SpikeDuet (MCU) and NeuroML2Loihi (Loihi 2) report measured hardware; the analog local-learning and fault-recovery papers are simulation-only.

Full brief: `wiki/weekly-briefs/2026-10-22.md`.

## [2026-10-29] weekly-brief | 4 captured, 7 watchlisted, hafnia BEOL / TEXEL gas / Loihi birdsong / mmWave FPGA pages

Survey: two agents (arXiv/journals; industry). Industry lane verified nothing dated in the window (BrainChip Sept-quarter 4C not yet lodged as of search; brainchip.com/news showed no Oct 2026 items). arXiv lane covered only ~42 most recent API entries; journals/Crossref/IEDM not scanned. Four arXiv papers captured via `capture_pdf --engine marker` and ingested: ferroelectric hafnia synapses in BEOL of commercial 180 nm CMOS (single-device), TEXEL on-chip gas classification (chip-only dynamic energy), Loihi 1 birdsong axonal-delay matching, FPGA SNN for mmWave ISAC. No new conflicts opened.

Full brief: `wiki/weekly-briefs/2026-10-29.md`.

## [2026-11-05] weekly-brief | 3 captured, 7 watchlisted, HyVox / SOT-MTJ synapses / DYNAP-SE neuromodulation pages

Survey: three agents (arXiv/feeds; vendors/industry; journals/toolchains). Vendor and journal lanes verified nothing dated in the window (BrainChip Sept-quarter 4C still unlocated; IEDM/ISSCC programs not yet public). arXiv lane (API listing for "neuromorphic") yielded the captures: 2611.03735, 2611.08405, 2610.41265, via `capture_pdf --engine pymupdf` (audit reports missing image refs only; text intact). Pages: chips/hyvox-xylo-speaker-id, devices/sot-mtj-multiweight-wafer-scale-synapse, chips/dynapse-neuromodulation-gain-reservoir. No conflict files opened.

Full brief: `wiki/weekly-briefs/2026-11-05.md`.

## [2026-11-12] weekly-brief | 3 captured, 10 watchlisted, ECRAM STP neuron / IoT spike encoding / fly-connectome fault pages

Survey: three agents. Industry lane verified nothing dated in window (BrainChip Sept-quarter 4C only via an unverifiable Kalkine snippet); arXiv API returned empty bodies (rate-limited), so arXiv lane was rebuilt from the cs.NE listing (other listings returned error pages). Journals lane used Crossref for NCE. Captured: 2611.11317, 2611.06940 (marker), NCE aeb971 (capture_url, open access, full body). Skipped: NCE aebe57 (Radware wall, 659 B), NeuroBench 2.4.0 release (changelog only; watchlisted).

Full brief: `wiki/weekly-briefs/2026-11-12.md`.

## [2026-11-19] weekly-brief | Ninth-week sweep
Three arXiv captures (marker): 2611.18524 (EventSpikeSeg, GF180 mixed-signal architecture study, no silicon), 2611.00119 (device-informed STDP on threshold memristor, simulation), 2610.39688 (model-inversion privacy in memristive SNNs, simulation). Pages: chips/eventspikeseg-mixed-signal-gf180, devices/memristor-state-dependent-stdp, snn/memristive-snn-model-inversion-privacy. 8 watchlist additions. Industry/funding lane found nothing verifiable. Poetry venv lacked httpx; `poetry install` fixed it.

Full brief: `wiki/weekly-briefs/2026-11-19.md`.

## [2026-11-26] weekly-brief | 5 ingested, 10 watchlisted, BrainChip Sep-quarter primary / Sparxity / VO2 Mott / 3D-NAND CIM / STT-MTJ sensor

Survey: arXiv API query (200 newest) plus one industry/journal agent. Ingested: BrainChip Appendix 4C (ASX primary), Sparxity Series A release, VO2 Mott + spintronic neuron (Nature Nanotechnology, open), 3D-NAND analog CIM (arXiv 2611.27479), STT-MTJ sensory neuron (arXiv 2611.30740). Three further arXiv PDFs were captured and not ingested (over the 5-capture cap; watchlisted). One conflict file: brainchip-akd1500-2000-units.

Full brief: `wiki/weekly-briefs/2026-11-26.md`.

## [2026-12-03] weekly-brief | 4 ingested, 9 watchlisted, FeFET endurance artifacts / TiO2-x RL programming / In2Se3 retention / SpikeBill

Survey: three parallel agents (arXiv+aggregators, vendors, venues/toolchains). Ingested: FeFET endurance measurement artifacts (arXiv 2612.01721), RL digital-twin memristor programming (2611.36947), α-In2Se3/graphene FeFET retention (2611.35698), SpikeBill cost simulator (2611.39354). OTTER (NCE) dropped: IOP capture abstract-only. Vendor lane found no dated news in window.

Full brief: `wiki/weekly-briefs/2026-12-03.md`.


## [2026-12-10] weekly-brief | 5 ingested, 9 watchlisted, BSS-2 substrate-aware training / EDICT RRAM-CIM / HZO nanolaminate FeCAP / LLM analog read-noise / RTD optical cochlea

Survey: two agents (literature, industry). Ingested arXiv 2612.14934, 2612.08117, 2612.12871, 2612.13774, 2612.15185. No measured silicon among them. Industry lane quiet (no ASX/feed items after 2026-11-23). Full brief: `wiki/weekly-briefs/2026-12-10.md`.

## [2026-12-17] weekly-brief | 4 ingested, 9 watchlisted, CEA ReRAM write-noise / WSe2-MoS2 reservoir / FeFET-CAM delay element / snnTorch incident

Survey: three agents (arXiv+aggregators, industry, toolchains+journals). Ingested EE Journal relay of CEA-Leti IEDM paper, arXiv 2612.19392, 2612.28809, snnTorch issue #507. IEDM program/coverage not found; IOP/Nature items watchlisted (walled). Full brief: `wiki/weekly-briefs/2026-12-17.md`.

## [2026-12-24] weekly-brief | 2 ingested, 10 watchlisted, Loihi 2 seismic encoder / Firefly spiking SSM on FPGA

Survey: three agents (arXiv+aggregators, journals+venues, vendors+industry). Ingested arXiv 2612.40014, 2612.36394. Dropped: FeFET-CAM delay element (already ingested 2026-12-17), UCSC Loihi 2 LLM release (403). Nature/IOP items watchlisted (walled). IEDM/ISSCC coverage still not found. Full brief: `wiki/weekly-briefs/2026-12-24.md`.

## [2026-12-24] weekly-brief (second pass, gap sources) | 0 ingested, 3 watchlisted

Incremental re-run same day: two survey agents on sources the first pass missed (trade/vendors/IEDM; Open Neuromorphic/GitHub/new arXiv queries). Nothing new passing the threshold; CEA-Leti ReRAM item already ingested 2026-12-17. Semiconductor Engineering, Spectrum, Sparxity, IEDM program not retrievable via search. No captures; brief `2026-12-24.md` unchanged.
