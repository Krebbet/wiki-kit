# Court Procedure and Judicial Timeliness

A regression-discontinuity study of 652,170 Italian small-claims cases (Justices of Peace, Turin district, 1995-2017; Journal of Institutional Economics, 2026, peer-reviewed) finds that crossing the EUR 1,033 line, which adds a EUR 200 fee and an administrative fee check, lengthens disposition by about 120 to 156 days. Freeing judges from legal-justification duties below EUR 1,100 (*equità*, equity judgment) did not speed cases and may have slowed them, a result the robustness checks show to be fragile.

**Evidence tier note.** (a) for the two discontinuity estimates, with serious identification limits below; (b) for every behavioural mechanism offered. The captured text lacks the coefficient table for the main estimates and the online appendix, so several robustness results rest on the authors' prose.

## Findings

- **[empirical]** Fee line (EUR 1,033): about **+120 days** in the preferred donut specification, +156 with a wider excluded window, +121 dropping round-number heaps. Placebo thresholds at EUR 1,200 and 2,000 show nothing. Mean disposition across the sample is 175 days.
- **[empirical]** Discretion line (EUR 1,100): preferred estimate about **−49 days** for cases above the line (formal-law cases resolve faster). It falls to about −34 dropping further heaps, shrinks sharply with case-type controls, and loses significance in one narrow-bandwidth specification. The effect comes mainly from tort cases and may be compositional.
- **[model]** Untested explanations for the discretion result: ready-made legal rules lower decision cost; procrastination without a deadline; interest sorting; reputational perfectionism.

## Threats to identification

1. **Manipulation.** Claim values heap heavily at EUR 1,032, just under the fee, and interviewees confirm values can be adjusted. A donut design drops the heap but does not undo strategic sorting. **[wiki synthesis]** Treating assignment at 1,033 as quasi-random is the weakest step.
2. **Overlapping cutoffs.** The two lines are EUR 67 apart and the smallest optimal bandwidth exceeds EUR 200, so each estimate uses data around the other. The authors say the two may be impossible to separate.
3. **Bundling.** The fee and the administrative step switch on together.
4. **Representation.** The right to appear without a lawyer also changes at 1,100, and attorney counts jump slightly at both lines.
5. **Outcome.** Decision quality is not measured. Faster may be worse.

## Reading for the wiki

**[wiki synthesis]** The sturdier result is a case of [[red-tape]]: a step that does not contribute to adjudication carries a large delay. It does not show the step is worthless, since the fee raises revenue and removal was never observed. The result against expectation, that more discretion did not mean faster decisions, is too fragile to carry a design rule. The authors' caution against expecting the 2021 rise of the *equità* ceiling to EUR 2,500 to cut delay extrapolates beyond both the data and the local support of the design. The bunching parallels [[threshold-manipulation-in-colombian-procurement]], with users sorting around the line instead of officials. Compare [[multitask-incentive-theory]] on measuring timeliness while quality goes unmeasured. Public courts only; silent on private organisations. No existing page is contradicted.

## Source

- `raw/research/weekly-2026-12-01/05-adjudication-procedures-judicial-timeliness.md` (Journal of Institutional Economics, Cambridge Core S1744137426100824, 2026).

## Related

- [[red-tape]] — burdensome steps and delay.
- [[threshold-manipulation-in-colombian-procurement]] — bunching below a legal line.
- [[multitask-incentive-theory]] — measured versus unmeasured outputs.
- [[reform-levers]] — procedural redesign, untested as a removal.
- [[dimensions-of-institutional-variation]] — discretion versus justification requirement.
- [[ordeal-mechanisms-and-welfare-targeting]] — fees and hurdles that shape who enters a process.
