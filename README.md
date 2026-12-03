# Machine Learning for Chemistry

A self-directed project applying predictive modelling to physical-chemistry data in Python (pandas, scikit-learn, matplotlib). The focus is less on fancy models and more on **evaluating models honestly** and using **chemical reasoning** to choose inputs and explain results.

> Started October 2026 as structured daily practice. Notebooks are written to be read top to bottom, with the reasoning alongside the code.

## Notebooks

| # | Notebook | What it covers |
|---|---|---|
| 01 | [Boiling points: alkanes and alcohols](notebooks/01_boiling_points_alkanes_alcohols.ipynb) | Exploration, plotting, baselines, train/test split, linear regression, predicting an unknown (1-nonanol) |
| 02 | [Calibration curve](notebooks/02_calibration_curve.ipynb) | Forward and inverse calibration with linear regression (Beer–Lambert framing) |
| 03 | [Haloalkanes: feature selection](notebooks/03_haloalkanes_feature_selection.ipynb) | Testing a chemistry-based hypothesis about which input predicts boiling point; extrapolation |
| 04 | [Evaluating models honestly](notebooks/04_model_evaluation.ipynb) | Split variability, 5-fold cross-validation, MAE and R², predicted-vs-real plots, random forest comparison |
| 05 | [Aqueous solubility from messy data](notebooks/05_esol_solubility_messy_data.ipynb) | Cleaning ~1,100 real compounds (duplicates, impossible values, text in number columns, missing-value codes), avoiding a hidden leakage column, linear vs random forest, cross-validation |

## Key results

**Haloalkane boiling points, 5-fold cross-validated MAE**

| Model | Inputs | MAE (°C) |
|---|---|---|
| Linear | molar mass | 34.2 |
| Linear | chain length | 19.3 |
| Linear | chain length + halogen (Br/Cl) | **6.3** |
| Random forest | chain length + halogen (Br/Cl) | 22.0 |

![Predicted vs real boiling points](images/predicted_vs_real.png)

*Left: using molar mass alone, bromo compounds are systematically over-predicted and chloro compounds under-predicted (two bands = a missing input). Right: adding chain length and halogen type collapses the points onto the diagonal.*

**Aqueous solubility (ESOL, 1,073 compounds after cleaning), log mol/L**

| Model | Test MAE | Test R² | 5-fold CV MAE |
|---|---|---|---|
| Baseline (training mean) | 1.71 | – | – |
| Linear regression | 1.00 | 0.62 | 0.93 |
| **Random forest** | **0.65** | **0.81** | **0.63** |
| *Delaney's ESOL equation (comparison only)* | *0.72* | *0.80* | – |

![Predicted vs real solubility](images/solubility_predicted_vs_real.png)

*With 1,000+ compounds and a non-linear target, the random forest wins, unlike on the 15-compound datasets. Predictions are pulled towards the middle, so the model is least reliable for the most and least soluble compounds.*

## What the project demonstrates

- **Hypothesis-led feature selection.** Predicted from intermolecular-force reasoning that molar mass would mislead for haloalkanes (bromine adds mass but little surface contact), then confirmed it: MAE fell from 34 °C to 6 °C.
- **Baselines and data leakage.** Every model is compared against a mean-prediction baseline computed on training data only.
- **Robust evaluation.** Showed that a single 3-compound test split can halve or double the apparent error, and used cross-validation instead.
- **Diagnosing failures from residual patterns.** Two bands → missing group variable; systematic curvature → straight-line model too rigid.
- **Knowing a model's limits.** Extrapolation beyond the training range, and why a random forest cannot predict outside the range of its training targets.
- **Cleaning messy data with justified decisions.** Found and fixed duplicates, text in a number column, impossible molecular weights (diagnosed from the chemistry) and a "99" missing-value code; dropped rows with a missing answer rather than inventing values.
- **Spotting hidden leakage.** Excluded a column containing another model's predictions, which had been fitted to the same measured values.
- **Matching the model to the data.** Linear regression won on small datasets with near-linear trends; a random forest won on 1,000+ compounds with a non-linear target.

## Data

- `data/alkanes_alcohols.csv`, `data/haloalkanes.csv`: straight-chain compounds with boiling points compiled from standard reference data (values approximate, to ~1 °C).
- `data/calibration_illustrative.csv`: five illustrative calibration standards (not measured data).
- `data/esol_messy_practice.csv`: the ESOL aqueous solubility dataset (J. S. Delaney, *J. Chem. Inf. Comput. Sci.* 2004, 44, 1000–1005), via the DeepChem/MoleculeNet distribution, **with problems deliberately added for cleaning practice**. It is not the original file.

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

## Next steps

- **Chemometrics:** PCA and PLS regression on near-infrared spectra, including spectral preprocessing (SNV, Savitzky–Golay derivatives).
- **Richer molecular descriptors:** compute descriptors directly from SMILES with RDKit (e.g. logP, aromatic proportion) to improve the solubility model.
- **Stricter validation:** scaffold-based splits for molecular data.
