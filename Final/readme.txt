<div align="center">

# 🧠 Stroke Risk Prediction
## Classification & Ensemble Pipeline

### ITAI 1371 · Final Group Project

*A leakage-free machine-learning pipeline for predicting patient stroke risk.*

</div>

---

## 📌 Project at a Glance

This project builds on our midterm data-cleaning audit to classify stroke risk:

- **0** = No Stroke
- **1** = Stroke

It evaluates six classifiers, compares ensemble approaches, and investigates a deterministic diagnostic rule.

| 2,000 | 21 | 6 | 70 / 15 / 15 |
|:---:|:---:|:---:|:---:|
| **Patients** | **Engineered Features** | **Classifiers** | **Train / Validation / Test** |

---

## 📊 Dataset

| Detail | Information |
|:--|:--|
| **Source** | Google Sheets CSV export |
| **Total Records** | 2,000 patients |
| **Raw Features** | 14 |
| **Engineered Features** | 21 |
| **Target** | `Stroke` |
| **Positive Cases** | 102 patients (5.10%) |
| **Training Set** | 1,400 patients (70%) |
| **Validation Set** | 300 patients (15%) |
| **Test Set** | 300 patients (15%) |

---

## 🔬 Pipeline

### 1 — Data Corrections

- Swapped rows where **diastolic pressure exceeded systolic pressure**
- Flagged blood-pressure ties as `NaN`
- Replaced BMI values below 15 with the **training median of 26.90**
- Applied scaling using the **training split only**
- Prevented information leakage during preprocessing

### 2 — Six Classifiers

| Classifier | Description |
|:--|:--|
| **Logistic Regression** | Linear baseline classifier |
| **Decision Tree** | Rule-based nonlinear model |
| **Random Forest** | Ensemble of decision trees |
| **Gradient Boosting** | Sequential boosted decision trees |
| **KNN** | K-nearest neighbors with `k=5` |
| **SVC** | Support vector classifier with probabilities enabled |

---

## 🏆 Key Findings

### Best Performing Models

- **Decision Tree**
- **Random Forest**
- **Gradient Boosting**

All three achieved **1.0000** accuracy on both the validation and test sets.

### Lowest Performing Model

**KNN**

- Test F1 score: **0.6400**
- Test recall: **0.5333**

---

## 💡 Rule Discovery

A deterministic rule was found:

```text
Age > 60
AND Blood_Pressure_Systolic > 150
AND Smoking = 1
