# Employee Attrition Prediction & Analytics

Predicting and explaining employee attrition using the IBM HR Analytics dataset — combining
Python-based machine learning (Logistic Regression, Decision Tree, SHAP) with an interactive
Power BI dashboard.

## Overview

This project analyzes 1,470 employee records to answer two questions:
1. **Why do employees leave?** (exploratory analysis + SHAP explainability)
2. **Who is likely to leave next?** (a trained classification model)

Findings are delivered three ways: a Jupyter notebook (analysis + model), a Power BI dashboard
(interactive visuals), and a PDF report (written recommendations for HR).

## Key Findings

| Factor | Finding |
|---|---|
| Overtime | 30.5% attrition if working overtime vs. 10.4% if not — the single strongest driver |
| Salary | Lowest income quartile: 29.3% attrition vs. highest quartile: 10.3% |
| Department | Sales (20.6%) and HR (19.0%) exceed the 16.1% company average; R&D is lowest (13.8%) |
| Promotions | Employees who left had, on average, gone longer since their last promotion |

## Model Performance

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression (primary) | ~0.75 | ~0.40 | ~0.77 | ~0.53 | ~0.81 |
| Decision Tree | — | — | — | — | — |

*(Exact figures in `reports/model_accuracy_report.csv`. Logistic Regression was selected as the
primary model for its higher ROC-AUC and recall — catching actual leavers matters more than raw
accuracy in a retention use case.)*

## Repository Structure

```
├── data.csv                          # Cleaned dataset used for modeling
├── notebooks/
│   └── HR_Attrition_Model.ipynb      # Full EDA + model training + SHAP analysis (with outputs)
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix   # Power BI dashboard (add this file manually — see below)
├── reports/
│   ├── Attrition_Prevention_Suggestions.pdf   # Written recommendations for HR
│   ├── model_accuracy_report.csv              # Accuracy/precision/recall/F1/ROC-AUC comparison
│   ├── classification_reports.txt             # Full sklearn classification reports
│   └── shap_feature_importance.csv            # Ranked SHAP feature importances
├── charts/                           # All exported chart images (EDA, confusion matrix, SHAP)
└── PROJECT_NOTES.md                  # Explanation notes — methodology, decisions, Q&A
```

> **Note:** The `.pbix` Power BI file is not included in this repo by default (GitHub doesn't
> render `.pbix` previews, and the file may be large). Add it to `dashboard/` yourself before
> pushing if you want it included — see steps below.

## Dataset

[IBM HR Analytics Employee Attrition dataset](https://github.com/IBM/employee-attrition-aif360) —
1,470 employees, 35 original features (31 after removing constant/ID columns). No missing values.

## Tools Used

- **Python:** Pandas, Seaborn, Matplotlib, Scikit-learn, SHAP
- **Power BI:** Interactive dashboard (2 pages — Overview & Deep Dive)

## How to Reproduce

1. Open `notebooks/HR_Attrition_Model.ipynb` in Jupyter or Google Colab
2. Run all cells (Runtime → Run all in Colab) — it downloads the dataset automatically
3. Open `dashboard/HR_Attrition_Dashboard.pbix` in Power BI Desktop to explore the dashboard

## Methodology Summary

- 80/20 stratified train/test split
- Categorical features label-encoded; numeric features standardized for Logistic Regression
- `class_weight="balanced"` used on both models to address the 84/16 class imbalance
- SHAP `LinearExplainer` used on the Logistic Regression model for per-prediction explainability

See `PROJECT_NOTES.md` for the full methodology writeup, including why each modeling decision was made.
