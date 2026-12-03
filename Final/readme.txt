# 🧠 Stroke Risk Prediction — Classification & Ensemble Pipeline

### ITAI 1371 — Final Group Project







> A leakage-free binary classification pipeline predicting patient stroke risk across six classifiers, soft-voting and Bayesian ensembles, and a deterministic rule diagnostic.

---

## 📋 Project Overview

This project builds on our midterm data-cleaning audit to predict binary **Stroke** risk (`0` = No Stroke, `1` = Stroke) from clinical and lifestyle features. After fixing blood pressure inversions and implausible BMI values strictly on a stratified 70/15/15 split, we trained six classifiers, compared Validation vs. Test generalization using focused dumbbell and heatmap visuals, diagnosed why tree models hit `1.0000`, and evaluated Top-3 Soft Voting against a Bayesian Bagging ensemble.

## 📊 Dataset

| Detail | Information |
| :--- | :--- |
| **Source** | [Google Sheets CSV Export](https://www.google.com/search?q=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2F1wQTS2-bZKC2n17To2Smp1NAFMFeBEjh_rklu0wi7mu0%2Fexport%3Fformat%3Dcsv%26gid%3D1445603174) |
| **Total Records** | 2,000 patients (14 raw features → 21 engineered features) |
| **Target (`Stroke`)** | Binary (`102` positive cases, `5.10%` stroke rate) |
| **Stratified Split** | 1,400 Train (`70%`) / 300 Validation (`15%`) / 300 Test (`15%`) |

## ✨ Pipeline & Key Findings

| Stage | Summary |
| :--- | :--- |
| **1. Midterm Corrections** | Swapped `Diastolic > Systolic` BP rows, flagged ties as `NaN`, replaced `BMI < 15` with Train median (`26.90`), and scaled continuous features on Train only |
| **2. Six Classifiers** | Fitted Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, KNN (`k=5`), and SVC (`probability=True`) |
| **3. Best vs. Worst** | **Best:** Decision Tree, Gradient Boosting & Random Forest (`1.0000` Val & Test) · **Worst:** KNN (`0.6400` Test F1, `0.5333` Recall) |
| **4. Rule Discovery** | Confirmed `Age > 60 & Blood_Pressure_Systolic > 150 & Smoking = 1` matches `100.00%` of all 2,000 labels |
| **5. Ensembles** | Compared Top-3 Soft Voting (`1.0000`) against Bayesian Model Averaging (BMA) and a 50-estimator `BaggingClassifier(GaussianNB)` |

## 👥 Team Contributions

- **Great:** Midterm BP/BMI corrections, clinical feature engineering, Yeo-Johnson skewness check, and leakage-free 70/15/15 stratified split.
- **Camila:** Trained all six required `scikit-learn` classifiers on the standardized training split.
- **Danh:** Built the Validation vs. Test focused dumbbell plot, generalization-gap heatmap, ranked comparison table, and Section 9 rule diagnostics.
- **Karima:** Implemented the Top-3 Soft Voting ensemble, Bayesian Model Averaging (BMA), and Bayesian Bagging (`GaussianNB`) comparison.
- **Quan:** Authored the analysis report, 4-slide presentation deck, reflection journal, and packaged the final GitHub repository.

## 🛠️ Repository Structure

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

1. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

2. **Run the notebook:** Open `notebooks/Final.ipynb` in Google Colab or Jupyter and select **Run All** to reproduce the cleaned CSV splits, charts, and `ModelDiscussionGuidelines_filled.xlsx`.

---

**Course:** ITAI 1371 · **Built with:** Python, scikit-learn, pandas, NumPy, matplotlib, and openpyxl.
