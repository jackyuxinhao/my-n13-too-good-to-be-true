# Too good to be true: all studies significant

**The question:** Excess success: if a paper reports k studies and all are significant, is that more success than the studies' own power allows?

## What you see
The chart plots the chance that all k studies are significant (power multiplied k times) against k, with a line at 0.10 (an illustrative cut-off). The cards give one study's power, the joint chance for your k, and "1 in X". The aha: ordinary power looks fine one study at a time, but a clean sweep across many modest-power studies is rare, so a paper with one is surprising unless some results went unreported. This is a different question from a one-study power calculator: it is about the joint chance across a multi-study paper.

## The model
- Power of one study = P(|z| > 1.96) with noncentrality d*sqrt(n/2) (normal approximation, two-sided alpha .05).
- P(all k significant) = power^k (independent studies, same d and n).
- "1 in X" = 1 / power^k, rounded. All computed, nothing simulated.

## The evidence
- Francis, G. (2012). Too good to be true: Publication bias in two prominent studies from experimental psychology. *Psychonomic Bulletin & Review*, 19(2), 151-156. https://doi.org/10.3758/s13423-012-0227-9  — argues that more significant results than expected from power is evidence of publication bias (abstract confirmed; no number used).
- Schimmack, U. (2012). The ironic effect of significant results on the credibility of multiple-study articles. *Psychological Methods*, 17(4), 551-566. https://doi.org/10.1037/a0029487  — multiple modest-power studies rarely all come out significant (abstract confirmed; no number used).

## Number check (try these settings; the page must show this)
| Settings | Card / chart | Must show |
|---|---|---|
| start (d 0.5, n 25, k 5) | Power of one study | 42.4% |
| start | All 5 significant / That is about | 1.37% / 1 in 73 |
| d 0.5, n 65, k 5 | Power / All 5 significant | 81.3% / 35.6% |
| d 0.3, n 30, k 6 | All 6 significant | 0.01% |
| d 0.5, n 25, k 5 (independent check) | Power, then All 5 | 0.4239 and 0.0137, from Python `statistics.NormalDist`, closed form, no simulation code (1-Phi(1.96-ncp)+Phi(-1.96-ncp), then power^5) |

## Extend it (pick one; each is one prompt for the AI)
1. Easy: "Add a slider for alpha (0.01 to 0.10) and use it in the power formula instead of 1.96."
2. Medium: "Add a second chart series: the chance that at least k-1 of k studies are significant."
3. Harder: "Add a slider for the share of unreported studies and show P(a published paper reports k significant studies) when only significant studies are published."

## Limits of this simulation
- Assumes equal effect and equal n across studies, independent studies and no selective reporting.
- The 0.10 line is an illustrative threshold, not a result.
- A low probability signals a problem with the reporting, not which questionable practice caused it.
