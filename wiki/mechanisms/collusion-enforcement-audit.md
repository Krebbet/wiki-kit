# Collusion Enforcement Audit

Tran and Yu (UMass, arXiv 2610.28787) propose a counterfactual "paired deviation" audit that tests whether cartel-like prices from LLM and RL agents are actually enforced by punishment. Applied to small RL-trained LLMs in a stylised trading market and a two-firm logit-Bertrand pricing game, it finds that most cartel-like outcomes are habits, deterrence, or thin by-product punishment, so outcome indices alone cannot identify collusion.

## Audit method (four parts)

1. **Paired deviation test.** Clone the market, force one agent to deviate for one period, and compare the rival's response against an undeviated copy under shared sampling seeds. Same-vs-same agreement of rival actions is 94-98% on vLLM-served models but only 23-45% via the OpenAI API, so the test needs controllable sampling.
2. **Placebos.** Lone agent, myopic agent (gamma = 0), and no-rival prompt, to separate habit from response to a rival.
3. **Scale sweeps.** Rescale currency or book depth. A true equilibrium keeps its collusion index; a fixed-markup or anchored rule does not. This part is outcome-only.
4. **Positive controls.** Agents told to punish, and tabular Q-learners, confirm the audit detects punishment when it exists.

## Findings

- Self-play yields fixed rules that ignore the rival.
- Against a punisher, agents learn to be deterred. Against a cheater, they learn to match price cuts (tit-for-tat) but not the costly price war, which they rarely try; war is learned only where forced.
- Matching agents can enforce, but thinly: 4 of 9 seeds, and only against large cuts (a 10% cut loses in 4 of 9 seeds, a ~16% best-response cut in 7 of 9).
- Tabular Q-learners enforce in the pricing game only.
- Prompted LLMs: 1 of 9 punish in pricing. Cartel-like outcomes come from depth-blind or anchored rules. What agents write about price wars often does not match what they do.

## Code and cost

Code and data: https://github.com/fatebreaker/rl-trading-collusion. Reported experiment cost about $245 in API calls.

## Limitations

- Small open models (Qwen3-0.6B/8B, Mistral-7B, gpt-oss up to 120B) and four OpenAI API models; no other frontier providers or tool-using agent scaffolds.
- Stylised markets: Kyle trading model with a fixed market-maker rule, and a Calvano-style two-firm pricing game. Punishment results are specific to these and to the prompts; trading levels are sensitive to wording.
- Negotiation, longer memories or explicit coordination devices may enable collusion not seen here.
- Preprint, not peer-reviewed. Transfer to deployed pricing systems is unestablished.

## Design input *(editorial, not source content)*

- The test needs counterfactual access (forcing a deviation and replaying under fixed seeds). Outsiders observing market prices lack it, so it fits regulator-mandated audits or simulation of a candidate algorithm, not crowdsourced observation.
- The scale-invariance screen is outcome-only and cheap: it can flag rule-based pricing from price data alone, though it cannot show enforcement.
- Positive controls and placebos are the part worth copying into any collusion-detection sandbox (see [[algorithmic-collusion]]).

## Detector validity against causal controls (Gopikrishnan 2026)

arXiv 2612.08633 tests collusion detectors in a simulated LLM double auction (competitive price $90, joint-profit $100) against two controls: **talk without action** (sellers message each other, but messages cannot reach price decisions) and **harm without agreement** (no messaging; every seller gets the same private margin instruction).

- Talk without action: mean price $86.83, yet both message-judge variants flagged 6/6 runs.
- Harm without agreement: mean $95.73 vs $87.71 with communication off; the price screen flagged 6/6, the moderate reasoning judge 6/6, the strict one 0/6.
- The price screen also missed 26 of 65 coordinated runs. Combined price-and-talk rules had 0/5 false positives but caught under half of coordinated runs.
- None of the detectors tests whether messages caused the pricing. Doing so needs intervention on the channel, hence access to the agents *(synthesis)*.

Limits (author): one model and market for the new cases, 6 games per control, hackathon-origin preprint; the strict judge's rejection of talk-without-action follows from the design. It does not show that collusive talk is lawful or weak evidence in general. Code: https://github.com/saihariG/talk-without-action.

## Source

- `raw/research/weekly-2026-10-26/07-enforcing-the-cartel.md`
  - **Origin:** arXiv 2610.28787, Tran and Yu, UMass.
  - **Audience:** AI-safety, algorithmic-collusion and evaluation researchers.
  - **Purpose:** methodological audit plus empirical evidence on what RL teaches LLM agents in markets.
  - **Trust:** preprint, not peer-reviewed; authors self-flag limitations. Moderate-high on method, low-moderate on real-world transfer.

- `raw/research/weekly-2026-12-14/05-talk-is-not-coordination.md` — arXiv 2612.08633, Gopikrishnan (Univ. of Maryland; Apart Research sprint). Audience: AI-safety researchers, auditors. Purpose: test detector validity. Trust: medium-low preprint; pre-registered, code released.

## Related

- [[algorithmic-collusion]] — parent page; enforcement-vs-outcome section
- [[oblivious-algorithmic-collusion]] — rival-ignoring rules also give cartel-like outcomes without enforcement
- [[learning-rate-delegation-pricing]] — learning dynamics as a determinant of supracompetitive outcomes
- [[pricing-algorithm-taxonomy]]
- [[fairness-testing-algorithmic-pricing]] — audit statistics for pricing algorithms
- [[dp-audit-methodology]] — audit method with positive controls
- [[transparency-tools]] — audit analogue; contrast: needs counterfactual access
- [[consumer-ai-assistant-market-simulation]]
- [[agent-mediated-negotiation-empirics]]
- [[buyer-cartels-antitrust]] — what counts as evidence of agreement, buyer side
