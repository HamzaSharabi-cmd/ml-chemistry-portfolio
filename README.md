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

## What the project demonstrates

- **Hypothesis-led feature selection.** Predicted from intermolecular-force reasoning that molar mass would mislead for haloalkanes (bromine adds mass but little surface contact), then confirmed it: MAE fell from 34 °C to 6 °C.
- **Baselines and data leakage.** Every model is compared against a mean-prediction baseline computed on training data only.
- **Robust evaluation.** Showed that a single 3-compound test split can halve or double the apparent error, and used cross-validation instead.
- **Diagnosing failures from residual patterns.** Two bands → missing group variable; systematic curvature → straight-line model too rigid.
- **Knowing a model's limits.** Extrapolation beyond the training range, and why a random forest cannot predict outside the range of its training targets.

## Data

- `data/alkanes_alcohols.csv`, `data/haloalkanes.csv`: straight-chain compounds with boiling points compiled from standard reference data (values approximate, to ~1 °C).
- `data/calibration_illustrative.csv`: five illustrative calibration standards (not measured data).

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

## Next steps

- **Chemometrics:** PCA and PLS regression on near-infrared spectra, including spectral preprocessing (SNV, Savitzky–Golay derivatives).
- **Larger, messier data:** aqueous solubility of ~1,100 compounds (ESOL), with RDKit molecular descriptors and missing-value handling.
- **Stricter validation:** scaffold-based splits for molecular data.
