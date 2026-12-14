# CM2604 Machine Learning — Coursework Part 01

**Customer Churn Prediction using the Telco Customer Churn Dataset**

- **Name:** Thinugi Thinaya Perera
- **RGU ID:** 2522854
- **IIT ID:** 20250810
- **Module:** CM2604 Machine Learning (2026/2027, Semester 1)
- **GenAI category:** 5 (Full AI) — permitted for Part 01

## Overview
A binary classification project that predicts whether a telecommunications customer will
**churn**. A single notebook covers the full pipeline: EDA, cleaning, feature engineering,
encoding/scaling, and three tuned models (KNN, Logistic Regression, Random Forest) with
comparison, confusion matrices, ROC curves and feature importance.

## Repository structure
```
2522854 ML CW FINAL.ipynb          # the complete notebook (runs top-to-bottom)
2522854 ML CW FINAL Report.docx    # the written report
requirements.txt                   # Python dependencies
data/
  WA_Fn-UseC_-Telco-Customer-Churn.csv   # dataset (IBM Telco Customer Churn)
figures/                           # all plots saved by the notebook
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook "2522854 ML CW FINAL.ipynb"   # then Run All
```
The notebook loads the dataset from `data/`; if it is missing it downloads it automatically.
Running all cells regenerates every figure in `figures/`.

## Key result
Random Forest was selected as the best model: **test ROC-AUC 0.842**, **recall 0.79** on the
churn class. The main churn drivers are month-to-month contracts, low tenure, high monthly
charges, and the absence of online-security / tech-support services.

## Dataset
IBM Telco Customer Churn — 7,043 records, 21 attributes, binary `Churn` target.
Publicly available on Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
