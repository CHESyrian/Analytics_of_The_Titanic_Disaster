# Analytics of the Titanic Disaster

End-to-end analysis of the classic [Kaggle Titanic](https://www.kaggle.com/c/titanic) competition: exploratory data analysis, leakage-safe feature engineering, and baseline predictive models.

**Data source:** [Kaggle Titanic — Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)

---

**WARNING : Download & Copy [CHE_Function.py](https://github.com/CHESyrian/CHE_Functions) Package to Python 'Site-Packages' Directory.**

---

## Project structure

```
artifacts/
├── Datasets/                          # Raw data, engineered features, model inputs, submissions
│   ├── train.csv                      # Training set (891 rows)
│   ├── test.csv                       # Test set (418 rows)
│   ├── gender_submission.csv          # Sample submission
│   ├── train_fe.csv / test_fe.csv     # After feature engineering
│   ├── train_model.csv / test_model.csv
│   ├── X_train_oh.csv / X_test_oh.csv # One-hot encoded features
│   ├── y_train.csv
│   └── submission_*.csv               # Model predictions for Kaggle
├── Kernels/                           # Analysis notebooks
│   ├── 01_titanic_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_baseline_models.ipynb
└── README.md
```

---

## Analysis pipeline

| Notebook | Purpose |
|----------|---------|
| **01 — Exploratory Data Analysis** | Business question, quality gates, missingness framework, univariate/bivariate EDA, executive summary. Associations only (no causal claims). |
| **02 — Feature Engineering** | Leakage-safe features: Title, Deck, FamilySize, Age/Fare/Embarked imputation, LogFare, bins, TicketGroupSize. Outputs `train_fe` / `test_fe`. |
| **03 — Baseline Models** | Gender baseline, Logistic Regression, Random Forest, HistGradientBoosting. Stratified 5-fold CV. Submissions written to `Datasets/`. Best CV ≈ 83.5% (HistGBM). |

Notebooks share a consistent maritime visual design system (gradient titles, section cards, color tokens).

---

## How to run

1. Place Kaggle `train.csv`, `test.csv`, and `gender_submission.csv` in `Datasets/` (already present in this project).
2. Run notebooks in order from the `Kernels/` directory (relative paths point to `../Datasets`).
3. Requirements (typical):
   - Python 3.10+
   - `pandas`, `numpy`, `matplotlib`, `seaborn` (≥0.14)
   - `scikit-learn`

```bash
# From Kernels/
jupyter notebook 01_titanic_eda.ipynb
# then 02_feature_engineering.ipynb → 03_baseline_models.ipynb
```

---

## Key design principles

- **Quality gates** before analysis and modeling
- **Missing-data framework** (not ad-hoc fills)
- **Leakage-safe** feature engineering (fit on train only)
- **Causal language discipline** — associations, not causal claims
- **Segmented error analysis** and executive summaries in each notebook
- Stratified cross-validation for model comparison

---

## Submissions

Model outputs are saved as:

- `submission_gender_baseline.csv`
- `submission_logistic_regression.csv`
- `submission_random_forest.csv`
- `submission_hist_gradient_boosting.csv`

Upload any of these to the [Kaggle competition](https://www.kaggle.com/c/titanic) to score.

---

## Notes

- Original competition data and evaluation metric (accuracy on the held-out test set) are defined by Kaggle.
- This repository focuses on reproducible analysis and clear documentation rather than leaderboard optimization alone.

---

# CreatedBy: `CHESyrian` WithHelp `Grok`
