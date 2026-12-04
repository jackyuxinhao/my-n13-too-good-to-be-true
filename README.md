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

## My extension
**What changed:** a fourth slider, *Non-significant studies left unreported* (0-100%, start 0%), adds a file drawer. Each non-significant study is left unreported with that probability; significant studies are always reported. Two new cards and a third chart line show how often a *published* paper that reports k studies shows all k significant, and how many studies were left out on average. A fourth preset, "File drawer: only significant published", sets the slider to 100%.

**Why:** the original page shows that a clean sweep is rare when every study is reported. The extension shows the other half of Francis's and Schimmack's argument: selective reporting is what makes a clean sweep common in print.

**The model:**
- A reported study is significant with probability q = power / (power + (1 - power)(1 - share)).
- P(published paper reports k significant studies) = q^k. At share 0% this equals power^k; at 100% it is 1.
- Unreported studies behind k reported ones (on average) = k * h / (1 - h), with h = (1 - power) * share, the chance that a run study is left unreported (the researcher keeps running studies until k are reported).
- New reference: Rosenthal, R. (1979). The "file drawer problem" and tolerance for null results. *Psychological Bulletin*, 86(3), 638-641. https://doi.org/10.1037/0033-2909.86.3.638 (DOI confirmed; no number used).

**Number check for the extension** (independent check: Python `statistics.NormalDist`, closed form):
| Settings | Card | Must show |
|---|---|---|
| start (d 0.5, n 25, k 5, unreported 0%) | Published paper: all 5 significant / Unreported studies | 1.37% / 0 (same as the original page) |
| d 0.5, n 25, k 5, unreported 50% | Published paper / Unreported studies | 7.48% / 2 |
| d 0.5, n 25, k 5, unreported 80% | Published paper / Unreported studies | 30.05% / 4.3 |
| d 0.5, n 25, k 5, unreported 100% | Published paper / Unreported studies | 100% / 6.8 |
| d 0.3, n 30, k 6, unreported 80% | Published paper / Unreported studies | 3.63% / 10.2 |
