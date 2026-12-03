<div align="center">

# 🧠 Stroke Risk Prediction
### Classification & Ensemble Pipeline

**ITAI 1371 · Final Group Project**

*A leakage-free machine-learning pipeline for predicting patient stroke risk.*

</div>

---

## 📌 Project at a Glance

This project builds on our midterm data-cleaning audit to classify stroke risk (`0` = No Stroke, `1` = Stroke) from clinical and lifestyle features. It evaluates six classifiers, compares ensemble approaches, and investigates a deterministic diagnostic rule.

| **2,000** patients | **21** engineered features | **6** classifiers | **70 / 15 / 15** stratified split |
|:---:|:---:|:---:|:---:|
| Total records | From 14 raw features | Models evaluated | Train / validation / test |

## 📊 Dataset

| Detail | Information |
|:--|:--|
| **Source** | Google Sheets CSV export |
| **Total records** | 2,000 patients (14 raw features → 21 engineered features) |
| **Target** | `Stroke` — 102 positive cases (5.10% stroke rate) |
| **Stratified split** | 1,400 train (70%) / 300 validation (15%) / 300 test (15%) |

## 🔬 Pipeline & Key Findings

### 1 · Data corrections
Swapped rows where diastolic pressure exceeded systolic pressure, flagged ties as `NaN`, replaced BMI values below 15 with the training median (`26.90`), and scaled continuous features using the training split only.

### 2 · Six classifiers
Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, KNN (`k=5`), and SVC (`probability=True`).

### 3 · Model performance
- **Best:** Decision Tree, Gradient Boosting, and Random Forest — `1.0000` on validation and test.
- **Lowest:** KNN — test F1 `0.6400`, recall `0.5333`.

### 4 · Rule discovery
The rule `Age > 60 & Blood_Pressure_Systolic > 150 & Smoking = 1` matched `100.00%` of all 2,000 labels.

### 5 · Ensemble comparison
Compared Top-3 Soft Voting (`1.0000`) with Bayesian Model Averaging (BMA) and a 50-estimator `BaggingClassifier(GaussianNB)`.

## 👥 Team Contributions

| Team member | Contribution |
|:--|:--|
| **Great** | Midterm BP/BMI corrections, clinical feature engineering, Yeo-Johnson skewness check, and leakage-free 70/15/15 stratified split. |
| **Camila** | Trained all six required scikit-learn classifiers on the standardized training split. |
| **Danh** | Created the validation-vs-test dumbbell plot, generalization-gap heatmap, ranked comparison table, and Section 9 rule diagnostics. |
| **Karima** | Implemented Top-3 Soft Voting, Bayesian Model Averaging (BMA), and Bayesian Bagging (`GaussianNB`) comparison. |
| **Quan** | Authored the analysis report, four-slide presentation deck, reflection journal, and packaged the final repository. |

## 🗂️ Repository Structure

```text
YOURGroup_NAME_ML_ITAI1371_14599_FINAL/
├── README.md
├── requirements.txt
├── notebooks/
│   └── Final.ipynb
├── data/
│   ├── train_processed.csv
│   ├── val_processed.csv
│   └── test_processed.csv
├── reports/
│   ├── Stroke_Risk_Analysis_Report.pdf
│   ├── ModelDiscussionGuidelines_filled.xlsx
│   ├── model_comparison_table.xlsx
│   ├── model_comparison_table.csv
│   ├── validation_vs_test_plot.png
│   ├── validation_vs_test_heatmap.png
│   ├── section9_rule_diagnostics.png
│   ├── section9_decision_tree.png
│   └── section10_ensemble_bayesian_comparison.png
└── docs/
    ├── Stroke_Risk_Presentation_Deck.pdf
    └── Stroke_Risk_Reflection_Journal.pdf
```

## 🚀 Quick Start

1. Install the project dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Open `notebooks/Final.ipynb` in Google Colab or Jupyter and select **Run All** to reproduce the processed CSV splits, charts, and `ModelDiscussionGuidelines_filled.xlsx`.

---

<div align="center">

**Course:** ITAI 1371  ·  **Built with:** Python, scikit-learn, pandas, NumPy, matplotlib, and openpyxl

</div>
