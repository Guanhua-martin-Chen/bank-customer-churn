# Bank Customer Churn Prediction

A supervised-learning project for ranking bank customers by churn risk. The workflow emphasizes leakage-safe preprocessing, stratified evaluation, imbalance-aware metrics, and interpretable model comparison.

## Results

| Metric | Random Forest result |
| --- | ---: |
| Dataset size | 10,000 customers |
| Cross-validated ROC-AUC | 0.856 |
| Untouched test ROC-AUC | 0.870 |
| Test PR-AUC | 0.714 |
| Test balanced accuracy | 0.724 |
| Test precision (churn) | 0.818 |
| Test recall (churn) | 0.475 |
| Test F1 (churn) | 0.601 |

Random Forest was selected by training-fold ROC-AUC and evaluated once on the untouched test split. Logistic Regression and K-Nearest Neighbors provide transparent comparison baselines.

## What the project demonstrates

- Data-quality audit and exploratory analysis
- Removal of identifiers before modeling
- Leakage-safe `ColumnTransformer` and model pipelines
- Stratified train/test splitting and cross-validation
- Grid search across Logistic Regression, KNN, and Random Forest
- ROC-AUC, PR-AUC, recall, F1, balanced accuracy, and confusion-matrix reporting
- Permutation importance for model interpretation

## Repository structure

```text
.
├── bank_customer_churn.ipynb   # Complete analysis with saved outputs
├── data/
│   └── README.md               # Local data instructions
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab bank_customer_churn.ipynb
```

The notebook downloads the dataset to `data/bank.data.csv` when the file is missing. You can also set `BANK_CHURN_DATA_PATH` to another local path.

## Limitations

- This small public benchmark does not contain longitudinal customer behavior.
- Feature importance indicates predictive contribution, not causal churn drivers.
- A real retention program requires threshold selection using customer value and intervention cost.
- Deployment would also require calibration, fairness analysis, drift monitoring, and retraining policy.

## License

The project code is available under the [MIT License](LICENSE). The dataset is excluded from version control and remains subject to its original terms.
