# Kaggle Playground Series S6E12: Predicting Employee Attrition

Competition: [kaggle.com/competitions/playground-series-s6e12](https://www.kaggle.com/competitions/playground-series-s6e12)
(metric: ROC-AUC; the competition runs until 2026-12-31, so everything here is a **public-board** state of 2026-12-04).

## Notebook

[S6E12 | EDA, OOF Bank, Best Public Score Explained](https://www.kaggle.com/code/asteriospanoras/s6e12-eda-oof-bank-best-public-score-explained)
(46 votes on 2026-12-04). Source: [`notebooks/s6e12-eda-oof-bank-best-public-score-explained/`](notebooks/s6e12-eda-oof-bank-best-public-score-explained/latest-2026-12-04.ipynb),
outputs stripped.

A starter notebook: an EDA page drawn by one call of the [Kaggle Notebook Style Kit](../../datasets/README.md), an honest
baseline whose out-of-fold and test predictions are written in the community fold convention (so others can stack on
it), a drivers section (permutation importance, a SHAP-style beeswarm and partial dependence on an untouched fold) and
an explanation of the best public score.

Companion dataset: [S6E12 Starter Assets](https://www.kaggle.com/datasets/asteriospanoras/s6e12-starter-assets), the
out-of-fold bank and public members that the notebook stacks. On 2026-12-04 Kaggle lists 15 notebooks by 15 other
authors that attach it as an input ([evidence/EXTERNAL_MENTIONS.md](../../evidence/EXTERNAL_MENTIONS.md)).

## Scores, and whose they are (public board, read 2026-12-04)

Read with `kaggle competitions submissions -c playground-series-s6e12`:

| Date (2026-12) | Public AUC | What the submission was |
|---|---:|---|
| 01 | 0.83711 | my first stack (CV 0.83548) |
| 01 | 0.83830 to 0.83859 | my stacks of 14 to 52 members (own members plus public members of others, credited); OOF 0.83723 for the 52-member stack |
| 02 | 0.83875, 0.83876, 0.83879 | **unchanged public submission files of goodpjw2008, Sofiya Maslennikova and Kaliden Aiarys**, credited in the notebook |
| 02, 03 | 0.83883, 0.83886 | **unchanged files of Kaliden Aiarys and Kydyrbek Kozykorpesh** |
| 04 | **0.83888** | **unchanged `submission.csv` of Naji's public notebook** (its title states 0.83888), credited |

On 2026-12-04 this put the team at rank 43 of 670 on the public board (top public score 0.83945). **That score is
Naji's file, not a model of mine**: my own best stack scored 0.83859. The notebook's purpose is the explanation, the
reusable bank and the page style, and I make no claim about the private result, which does not exist yet.
Differences of a few units in the fifth decimal are inside the public-board noise measured in my S6E11 notebook.
