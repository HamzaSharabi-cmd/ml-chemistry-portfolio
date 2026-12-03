# Learning log

Short daily sessions (15–30 minutes), each ending with a recall quiz, with a no-notes exam every five sessions.

| Sessions | Topic |
|---|---|
| 1–5 | pandas basics (loading, exploring, filtering, missing values), matplotlib scatter plots, baselines, train/test splits, linear regression, MAE, predicting an unknown |
| 6 | Rebuilt the full workflow from a blank notebook |
| 7–9 | New dataset (haloalkanes): adapting code to unfamiliar columns, feature selection, extrapolation and bias |
| 10 | `train_test_split`; how much one score depends on the split |
| 11–12 | Revision and Exam 1 |
| 13–14 | Cross-validation |
| 15–16 | Revision and Exam 2 |
| 17 | The create / fit / predict / score recipe, written from memory |
| 18 | Random forests, and when a simpler model wins |
| 19 | R² |
| 20 | Predicted-vs-real plots and reading error patterns |
| 21–23 | Review and Exam 3 |
| 24–35 | Consolidation week: full workflows from a blank notebook on three datasets; explaining each concept in my own words |
| 36–38 | Exam 3 retake (22.5/30, up from 12/30) |
| 39 | Predicted-vs-real plots from memory |
| 40–44 | Messy data: exploring, duplicates, text in number columns, impossible values, missing-value codes, missing-data decisions |
| 45–48 | Modelling the clean solubility data: excluding a leakage column, random forest vs linear, cross-validation, error patterns |

## Ideas I can explain

- Why models are tested on data they didn't train on, and what data leakage is
- Why a baseline is needed to interpret any error score
- Interpolation vs extrapolation, and why models are least reliable outside their data
- Bias as systematic error from a model's built-in assumptions (e.g. a straight line through a curve)
- Why a single score from a small test set is unreliable, and how cross-validation fixes it
- MAE vs R², and when to report each
- Why random splits can flatter chemistry models (similar molecules in train and test)
- Overfitting, and why adding an uninformative input can make a model worse
- How to decide between correcting, dropping or filling problem values, and why the answer column is never filled in
- Why a column containing another model's predictions can be leakage
