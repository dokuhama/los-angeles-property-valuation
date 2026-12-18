# Los Angeles Property Value Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-Analytics-306998?logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-f37726?logo=jupyter&amp;logoColor=white" alt="Jupyter notebooks">
  <img src="https://img.shields.io/badge/scikit--learn-Regression-147c91" alt="scikit-learn: regression">
  <img src="https://img.shields.io/badge/Boston%20University-DX603-9e1b32" alt="Boston University DX603">
</p>

<p align="center"><strong>An end-to-end regression case study on 77,613 Zillow property records</strong><br>From exploratory analysis and feature engineering to model comparison and held-out evaluation.</p>

---

## Table of contents

- [About this project](#about-this-project)
- [Data sources](#data-sources)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [Key findings](#key-findings)
- [How to run](#how-to-run)
- [Notebook guide](#notebook-guide)
- [Limitations and next steps](#limitations-and-next-steps)

---

## About this project

Can routinely collected property data provide a useful first-pass estimate of a home's **tax-assessed value**? This project uses **77,613 Zillow property records** from the Los Angeles area to compare three regression models, identify which property characteristics matter most, and see where the estimates break down. The target is assessed value, not sale price or an appraisal.

## Data sources

The course-provided Zillow Prize subset contains **77,613 records and 55 columns**. The target, `taxvaluedollarcnt`, is the total tax-assessed value in dollars. Inputs include finished living area, rooms, year built, building quality, and location.

## Project structure

```text
los-angeles-property-valuation/
├── 01-exploratory-analysis.ipynb  # Data audit, plots, and feature exploration
├── 02-model-training.ipynb        # Regression, tuning, and held-out evaluation
├── model-comparison.svg           # Held-out error comparison
├── requirements.txt               # Python dependencies
└── README.md                      # Methods, results, and run instructions
```

---

## Methodology

| Stage | What we did |
| --- | --- |
| **Explore and clean** | Audited missingness, skew, and redundant fields. Removed identifiers and low-information variables, dropped rows without a target, excluded the top 1% of assessed values, and used median imputation and percentile clipping for predictors. Retained **76,802 records and 14 base predictors**. |
| **Engineer and select features** | Tested property age, square footage per room, log-transformed lot size, and bathroom-to-bedroom ratio. Gradient boosting retained **9 of 17 candidates**, covering about **95% of cumulative model importance**. Property age and bathroom-to-bedroom ratio made the final set. |
| **Train and tune** | Compared Linear Regression, Random Forest, and Gradient Boosting using **5-fold cross-validation repeated 5 times**. Used `RandomizedSearchCV` to tune the tree ensembles and mean absolute error (MAE) to compare models in dollars. |
| **Evaluate** | Compared test errors on a **20% split of 15,361 properties** and reviewed error by assessed-value band. |

---

## Key findings

![Held-out MAE: Gradient Boosting $167k, Linear Regression $201k, Random Forest $212k.](model-comparison.svg)

| Model | Tuned CV MAE | Held-out MAE |
| --- | ---: | ---: |
| **Gradient Boosting** | $165,469 | **$167,013** |
| Linear Regression | $199,648 | $201,314 |
| Random Forest | **$164,395** | $212,292 |

- **Gradient Boosting had the lowest held-out error.** Its test **RMSE was $246,382** and **R² was 0.58**. Random Forest scored slightly better in cross-validation but had a much larger test error. The model ranking changed depending on how it was evaluated.
- **Tuning mattered more than adding features.** Tuned Gradient Boosting improved cross-validation MAE by **$5,221** compared with its default baseline. Feature engineering alone improved it by only **$54**; reducing the feature set from 17 to 9 increased MAE by about **$226** at that stage.
- **Size and location did most of the work.** Finished square footage accounted for **53.8%** of the boosting feature-importance score. Latitude, longitude, and ZIP code together accounted for **about 22%**. These are measures of model reliance, not causal effects.
- **The overall MAE hid large differences by value band.** The milestone's error breakdown reported **$91,223 MAE** for homes assessed at **$200K–$400K**, versus **$385,311** for homes assessed above **$1M** in the filtered sample. That makes the model a starting point for review, not a substitute for an appraisal.

---

## How to run

From the repository root, install the Python dependencies and launch JupyterLab:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

From the repository folder, open a notebook and **Restart Kernel and Run All Cells**. The notebooks look for `zillow_dataset.csv` locally and try the original course source if it is absent. The modeling notebook can run on its own. No raw or cleaned property data is included. The results above are from the original milestone, not from a new run of the public notebooks.

## Notebook guide

| File | Contents |
| --- | --- |
| [01-exploratory-analysis.ipynb](01-exploratory-analysis.ipynb) | Data audit, visualizations, and exploratory preprocessing |
| [02-model-training.ipynb](02-model-training.ipynb) | Modeling data preparation, feature engineering, tuning, and evaluation |
| [requirements.txt](requirements.txt) | Python dependencies |

---

## Limitations and next steps

The original notebook fit some preprocessing before the train/test split and performed some feature selection outside the validation folds. The reported errors should not be treated as a fully independent estimate. Next, I would fit preprocessing and feature selection inside each fold, select the model before opening the final test set, and check performance on a geographic holdout and across value bands. The study does not establish performance on the upper tail excluded during cleaning.

## Author

Derek Okuhama · Boston University DX603 (team project)
