# Public Kaggle writeups

Three solution writeups, all public on Kaggle (profile page "Writeups (3)", read on 2026-12-04). Each one reports
its numbers on the public **and** the private part, including the ideas that did not hold.

| Competition | Writeup | Result stated by the writeup or the board | Link |
|---|---|---|---|
| Applications of Deep Learning (WUSTL, Fall 2026): hotel guest satisfaction, RMSE (lower is better) | *Everything I tried: a TabPFN stack, 2nd place* (published 2026-12-04) | 2nd place; my three final candidates scored **5.27027**, 5.27083 and 5.27222 on the private part (public 5.17138 to 5.18419); first place 5.04253 and third 5.475 (private). Seed bagging and fine-tuning gave no measurable gain on the private part. | [writeup](https://www.kaggle.com/competitions/applications-of-deep-learning-wustl-fall-2026/writeups/everything-i-tried-a-tabpfn-stack-2nd-place) |
| Soil grain size from photos | *GRAI3 plus two small stages: what transferred to the private set* | 24th place (as stated on the writeup card); post-processing on top of the host's GRAI3 baseline, with CV, public and private numbers for every idea | [writeup](https://www.kaggle.com/competitions/soil-grain-size-from-photos/writeups/grai3-plus-two-small-stages-what-transferred-to-t) |
| Madinah crowd gaps (MDA Ethical AI, KAUST Academy) | *Madinah crowd gaps: our solution, and what one recording can and cannot tell* | private 0.733 (safe pick) and 0.737 (risk pick) against a public 0.678; rank 109 on the private board (my own reading of the board on 2026-11-21; the competition's official rule averages public and private). The writeup is about how far one recording can be trusted. | [writeup](https://www.kaggle.com/competitions/MDA-Ethical-AI-KAUST-Academy/writeups/madinah-crowd-gaps-our-solution-and-what-one-rec) |

Notes on how to read these:

* The WUSTL first place (5.04253) is another team's; I do not know what it did.
* The Madinah public score fell apart on the private part (public top .47-.55 became private .68-.79), the same
  public-board lesson as in Playground S6E11 (see [competitions/playground-s6e11](../competitions/playground-s6e11/README.md)).
