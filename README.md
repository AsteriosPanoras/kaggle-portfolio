# Asterios Panoras: Kaggle portfolio

**[Kaggle profile](https://www.kaggle.com/asteriospanoras)** · Notebooks Master (11 silver, 4 bronze medals, rank 138 of 56,271) · Datasets Expert (rank 130 of 12,870) · December 2026

My public Kaggle work: notebooks, datasets and writeups, with links so that every claim can be checked. I care most about whether a result holds outside the public leaderboard.

## Competition results

| Result | Competition | More |
|---|---|---|
| Bronze medal, 456th of 7,275 teams | Enveda CASMI 2026: molecules from mass spectra | |
| 2nd of 28 teams | WUSTL Applications of Deep Learning: hotel guest satisfaction | [writeup](writeups/README.md) |
| 24th of 1,070 teams | Soil grain size from photographs | [writeup](writeups/README.md) |
| 134th of 3,768 teams (top 4%) | Playground S6E11: credit card fraud | [details](competitions/playground-s6e11/README.md) |
| 395th of 3,543 teams (top 12%) | ARC Prize 2026, ARC-AGI-2 | |

## Start here

- **[How much of the public top is real?](https://www.kaggle.com/code/asteriospanoras/s6e11-lb-0-95799-will-the-top-survive-private)** Leaderboard noise and nested cross-validation. When the competition closed, my best public score had the lowest private score of four of my submissions, and the cross-validated stack had the highest ([table](competitions/playground-s6e11/README.md#final-result-competition-closed-2026-11-30-read-on-2026-12-04)).
- **[Google quantum circuit compilation](competitions/google-qcc/README.md)** Exact circuit improvements, checked with the official verifiers. Other competitors reused them: 68 public notebooks by 49 other authors use or credit this work ([evidence](competitions/google-qcc/evidence/USES.md)).
- **[Which LLMs look alike?](https://www.kaggle.com/code/asteriospanoras/0-728-which-llms-look-alike-error-map-and-ideas)** Error analysis of a task that asks which model wrote a text.
- **[Breast cancer progression](https://www.kaggle.com/code/asteriospanoras/breast-cancer-progression-visual-guide-and-eda)** Visual guide and exploratory analysis.
- **[Re-select or Learn?](research/smart-buildings-sb26.md)** Code and data of my NeurIPS 2026 workshop paper on building control ([paper](https://openreview.net/forum?id=H3QYNyhOq5)).

## Datasets

- [Santa 2026: programs and experiments](https://www.kaggle.com/datasets/asteriospanoras/santa-2026-elf-programs-and-experiments): 219,033 downloads, attached by 39 notebooks of other authors (4 December 2026)
- [QCC Circuit Atlas](https://www.kaggle.com/datasets/asteriospanoras/qcc-circuit-atlas): every public circuit of the competition, deduplicated and credited, with tools
- [Notebook style kit](https://www.kaggle.com/datasets/asteriospanoras/kaggle-notebook-style-kit): chart functions, themes and templates (CC0)

All datasets: [datasets/README.md](datasets/README.md).

## What is mine and what is not

Several of my notebooks collect and re-verify the best public files of a competition. Those files belong to their authors and are credited in each notebook, so a high score in such a notebook is not my own gain. [CONTRIBUTIONS.md](competitions/google-qcc/CONTRIBUTIONS.md) lists exactly what I made, and [DETAILS.md](DETAILS.md) has the full record with dates, scores and reuse.

## Repository

| Folder | Contents |
|---|---|
| [competitions/](competitions/) | one folder per competition: README, notebooks, evidence |
| [writeups/](writeups/README.md) | solution writeups with public and private results |
| [datasets/](datasets/README.md) | links to my public datasets |
| [research/](research/smart-buildings-sb26.md) | the paper code |
| [evidence/](evidence/EXTERNAL_MENTIONS.md) | mentions outside Kaggle |

My code is under the [Apache License 2.0](LICENSE). Other people's work keeps its own licence; see the [credits](DETAILS.md#licence-and-credits).
