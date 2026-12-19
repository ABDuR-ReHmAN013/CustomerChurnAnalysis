# Telecom Customer Churn Analysis

**Course:** Introduction to Data Science (CSC-487), BSCS Semester 6, Fall 2026
**Assignment:** Complex Computing Problem (Assignment 2)
**Author:** [AbdurRehman, 02-134241-013]

## Summary
A telecom provider is losing customers and cannot tell which ones will leave. This project audits the
Telco Customer Churn data, explores churn patterns, and builds two baseline classifiers
(Logistic Regression and K-Nearest Neighbors) evaluated on a held-out test set.

## Dataset
Telco Customer Churn (IBM sample data via Kaggle): 7,043 customers, 21 attributes, target `Churn` (26.54% Yes).
Download instructions: see [`data/README.md`](data/README.md). The CSV is not included in this repo.

## Repository structure
```
├── README.md
├── requirements.txt
├── .gitignore
├── data/README.md          # how to obtain the dataset
├── notebooks/Telecom_Customer_Churn_Analysis.ipynb
└── report/Telecom_Churn_Analysis_Report.pdf
```

## How to run
```bash
git clone <this-repo-url>
cd <repo-folder>
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/Telecom_Customer_Churn_Analysis.ipynb
```
Then use **Kernel > Restart & Run All**. A fixed `random_state=42` makes results reproducible.

## What the notebook does
1. **Problem definition and data understanding:** target, unit of analysis, error costs, workflow.
2. **Statistical and EDA reasoning:** class balance, mean/median/std, three churn hypotheses.
3. **Data quality and preparation:** duplicate/missing/type/category audit; 11 hidden blank `TotalCharges`
   values found; median vs zero imputation compared; stratified 80/20 split **before** fitting any transformer;
   scaling and one-hot encoding inside scikit-learn pipelines (no leakage).
4. **EDA and visual evidence:** seven visualizations.
5. **Modelling and evaluation:** Logistic Regression and KNN (k = 5), confusion matrices, precision, recall, F1, ROC-AUC.
6. **Interpretation:** model comparison, failure case, recommendations, limitations.

## Key results (held-out test set, 1,409 customers)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.806 | 0.657 | 0.559 | 0.604 | 0.842 |
| KNN (k = 5) | 0.764 | 0.553 | 0.575 | 0.564 | 0.789 |

Precision, recall and F1 are for the churn class. Logistic Regression is the stronger overall baseline.

## Main findings
- Month-to-month customers churn at 42.71% vs 2.83% for two-year contracts.
- Customers without online security (41.77%) or tech support (41.64%) churn far more than those with them (about 15%).
- Churners have much shorter tenure than retained customers.
- These are associations, not proof of causation.

## Limitations
Single public sample; prediction date unknown (possible temporal leakage); the missing-value comparison reused
the test set; k was not tuned; default 0.5 threshold. Next steps: cross-validation, tuning k, threshold selection.

## Links
- Report: `report/Telecom_Churn_Analysis_Report.pdf`
- Demo video (3-5 min): [add link]

## Reproducibility notes
Python 3.10+; libraries in `requirements.txt`; random seed 42.
