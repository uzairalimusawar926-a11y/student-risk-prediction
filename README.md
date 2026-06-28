# Student Academic Risk Prediction 🎓

A machine learning project that predicts whether a student is **At Risk** or **Not At Risk** of serious academic underperformance — **before** their final result.

---

## 📌 Project Overview

Using the [UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance), this project compares six ML classifiers to identify students who may need academic support early, giving teachers and schools a chance to intervene before it's too late.

**Target:**
- `At Risk` → Final grade G3 < 8
- `Not At Risk` → Final grade G3 ≥ 8

**Accuracy target:** 93%+

---

## 🧠 Models Compared

| Classifier | Notes |
|---|---|
| Logistic Regression | Baseline linear model |
| K-Nearest Neighbors (KNN) | Distance-based |
| Decision Tree | Interpretable tree structure |
| Random Forest | Ensemble of trees |
| SVM | RBF kernel |
| Gradient Boosting | Sequential ensemble |

---

## 📁 Repository Structure

```
student-risk-prediction/
├── Student_Academic_Risk_Prediction_Colab.ipynb   # Main notebook
├── requirements.txt                                # Python dependencies
├── .gitignore                                      # Files to ignore
└── README.md                                       # This file
```

> **Note:** `student_academic_risk_best_model.pkl` (saved model) is excluded from version control via `.gitignore` due to file size. Run the notebook to regenerate it.

---

## ⚙️ Setup & Usage

### Run on Google Colab (Recommended)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

1. Upload `Student_Academic_Risk_Prediction_Colab.ipynb` to Colab
2. Run all cells — the dataset is downloaded automatically from UCI

### Run Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/student-risk-prediction.git
cd student-risk-prediction

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook Student_Academic_Risk_Prediction_Colab.ipynb
```

---

## 📊 Features Used

The model uses information available **before** the final exam:

| Feature | Description |
|---|---|
| `G1`, `G2` | Grades from previous periods |
| `studytime` | Weekly study time (1–4 scale) |
| `failures` | Number of past class failures |
| `absences` | Number of school absences |
| `internet` | Internet access at home |
| `schoolsup` | Extra educational school support |
| `famsup` | Family educational support |
| `higher` | Wants to pursue higher education |
| `course` | Math or Portuguese |
| `avg_previous_grade` | Mean of G1 and G2 *(engineered)* |
| `grade_progress` | G2 − G1 *(engineered)* |
| `currently_passing` | G2 ≥ 10 *(engineered)* |
| `absence_pressure` | Absences / (avg grade + 1) *(engineered)* |

---

## 🔍 Key Results

The notebook produces:
- Accuracy comparison table and chart across all 6 classifiers
- Confusion matrix for the best classifier
- Top 15 most important features (via Random Forest)
- Live prediction demo with custom student inputs

---

## 📦 Dataset

**Source:** UCI Machine Learning Repository  
**Name:** Student Performance Dataset  
**Link:** https://archive.ics.uci.edu/dataset/320/student+performance  
**Subjects:** Mathematics & Portuguese Language  
**Total records:** ~1,044 (combined)

The dataset is downloaded automatically when you run the notebook — no manual download needed.

---

## 🛠️ Tech Stack

- Python 3.x
- scikit-learn
- pandas / numpy
- matplotlib / seaborn
- joblib

---

## 💡 Why This Matters

Schools can identify at-risk students **before** the final exam instead of waiting until they fail, allowing timely academic intervention.