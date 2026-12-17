# Diabetes Risk Classification with Random Forest and XGBoost

Two Jupyter notebooks, one co-written with ChatGPT and one with Claude, that clean a diabetes screening dataset (776 patient records, 8 input features, 1 binary outcome), train and tune a Random Forest and an XGBoost classifier, and evaluate them with the same metrics so the two tools can be compared.

## What's in the repo

| File | Purpose |
|---|---|
| 25036293_chatgpt.ipynb | ChatGPT-built classifier pipeline |
| 25036293_claude.ipynb | Claude-built classifier pipeline |
| MLNN_assignment_data_2026A.xlsx | The dataset |
| requirements.txt | Python dependencies |

## What the code does

1. **Loads** the Excel file (sheet `Data`, header on the second row) and renames the columns to short snake_case names.
2. **Cleans** the data by parsing unit tags (mg/dL, mmHg, kg/m2), comma decimals, quoted numerics and sentinel codes (-999, "zero", "?", "missing"), normalises twelve outcome-label variants into a binary target, removes 8 exact duplicate records and sets biologically impossible values (zeros in five columns, ages of -25 and 500) to missing for KNN imputation. All 768 unique rows are retained; no row is lost to formatting.
3. **Explores** the data with three plots: class balance, feature distributions by outcome class, and a correlation matrix.
4. **Trains** Random Forest and XGBoost inside a sklearn Pipeline (scaler, KNN imputer, model) so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with RandomizedSearchCV (50 configurations) and 5-fold stratified cross-validation scored by ROC-AUC, and compares two train/test split fractions, 75/25 and 70/30.
6. **Evaluates** with confusion matrices, ROC and Precision-Recall curves, ROC-AUC per boosting round with an early-stopping check, learning curves, a 20-seed split study, permutation importance, bootstrap 95% CI and a decision-threshold sweep.

## How to run

### Google Colab

Open the notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session, then choose Runtime > Run all. Takes 2 to 4 minutes end to end.

### Local

```
pip install -r requirements.txt
jupyter notebook
```

Place the xlsx next to the notebooks and run each notebook top to bottom.

## Reproducibility

Random seeds are fixed in both notebooks (seed 97), every split is stratified on the outcome label, and the imputer and models are refitted inside each fold. Running either notebook top to bottom regenerates every figure and produces the same numbers reported in the accompanying write up (small third-decimal differences can arise from multithreaded tree training).
