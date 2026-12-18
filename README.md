# Los Angeles Property Value Prediction

**An end-to-end regression case study on 77,613 Zillow property records.** The project estimates residential **tax-assessed value**, not sale price, and compares how three models perform on the same held-out split.

**By Derek Okuhama · Boston University DX603 · Team coursework**

[Results](#results) · [Workflow](#workflow) · [Run the analysis](#run-the-analysis) · [What I would change](#what-i-would-change)

## Results

![Held-out mean absolute error: gradient boosting $167k, linear regression $201k, random forest $212k.](model-comparison.svg)

| Model | Tuned CV MAE | Held-out MAE |
| --- | ---: | ---: |
| **Gradient boosting** | $165,469 | **$167,013** |
| Linear regression | $199,648 | $201,314 |
| Random forest | **$164,395** | $212,292 |

Lower is better. MAE is the average absolute dollar error. These are the metrics recorded in the original milestone, rounded to the nearest dollar. The gradient-boosting model achieved **R² = 0.58** on **15,361** held-out properties. It improved CV MAE by **$5,221** over its untuned baseline. Random forest had the lowest CV error but the highest test error, so I would audit the train/test transformations before attributing the gap to overfitting.

## Workflow

| Stage | What the team did |
| --- | --- |
| Explore | Audited missingness, data types, redundant fields and the right-skewed target. Plotted relationships with living area, lot size and year built. |
| Clean | Started with 77,613 rows and 55 columns. Removed missing targets, excluded the top 1% of assessed values and removed sparse or redundant fields. The modeling dataset retained 76,802 rows and 14 base predictors. |
| Engineer | Tested property age, living area per room, log lot size and bathroom-to-bedroom ratio. Boosting kept nine features, including age and the bathroom-to-bedroom ratio. |
| Compare | Used repeated 5-fold cross-validation to compare models and randomized search to tune the tree ensembles. Evaluated the resulting models on a held-out 20% split. |
| Interpret | Finished living area accounted for about 54% of the boosting feature-selection importance; latitude, longitude and ZIP code together accounted for about 22%. These are model importance scores, not causal effects. |

## Run the analysis

| File | Purpose |
| --- | --- |
| [01-exploratory-analysis.ipynb](01-exploratory-analysis.ipynb) | Data audit, charts, initial cleaning and candidate features |
| [02-model-training.ipynb](02-model-training.ipynb) | Final preprocessing, model comparisons, tuning and held-out evaluation |
| [requirements.txt](requirements.txt) | Python dependencies |

From the repository folder:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open the first notebook for the exploration and the second for modeling. Use **Restart Kernel and Run All Cells** in each notebook; the modeling notebook also runs on its own because it reloads and preprocesses the raw data. It can take a while: several configurations are evaluated over repeated folds.

The notebooks look for `zillow_dataset.csv` in their working directory and try the original course source if it is absent. If the source is unavailable, place an authorized copy of the original course subset next to the notebooks. The target is `taxvaluedollarcnt`. Raw and cleaned property data are not included in this repository. Notebook outputs were cleared for publication; the comparison above records results from the original project rather than a new run.

## What I would change

The original notebook imputed and clipped features before the train/test split. Some feature selection also happened outside the cross-validation folds. Those choices can make evaluation look better than it is. I’d fit imputation, clipping and feature selection inside a pipeline within each fold, select the model without consulting the final test set, and test on a geographically distinct holdout. The reported results do not establish accuracy for the high-value properties excluded from the study.

This was an academic prototype, not an appraisal tool or a deployed model.
