
# Consumer Sentiment Analytics Using Machine Learning

## Machine Learning for Managers (MLM) — 2026

**Institution:** FORE School of Management

**Group:** 8

**Group Identity:** 068_083_113_116

**Project Status:** Analytical Implementation Complete — Final Submission Preparation

---

## 1. Group Members

| S.No. | Name | Enrollment Number |
|-------|------|-------------------|
| 1 | Ashim Aakash Roy | 075068 |
| 2 | Kartik Sagar | 075083 |
| 3 | Yash Soni | 075113 |
| 4 | Aanchal Chopra | 075116 |

---

## 2. Project Overview

This repository contains two academic projects undertaken
as part of the Machine Learning for Managers (MLM) course
at FORE School of Management.

The projects utilize Michigan Consumer Surveys Microdata
to analyze consumer sentiment, identify consumer segments,
extract latent factors, develop predictive models and
generate actionable managerial insights.

The repository follows a modular approach to minimize
code duplication and ensure reproducibility across
individual and group-level analyses.

---

## 3. Dataset

**Dataset:** Michigan Consumer Surveys Microdata (1978–2025)

**Source:** Kaggle

**Dataset Link:**
https://www.kaggle.com/datasets/jamesbailey0/michigan-consumer-surveys-microdata-1978-2025

### Sampling Configuration

| Member | Random State | Sample Size |
|--------|--------------|-------------|
| Ashim | 68 | 5001 |
| Kartik | 83 | 5001 |
| Yash | 113 | 5001 |
| Aanchal | 116 | 5001 |
| Combined Group | 6883113116 | 20004 |

The combined sample size represents the number of records
before data cleaning and duplicate assessment.

Both projects will utilize the same reproducible samples.

---

## 4. Project 1 — Unsupervised Machine Learning

### Objectives

- Identify meaningful consumer segments.
- Analyze consumer sentiment patterns.
- Compare clustering algorithms.
- Identify latent factors using PCA.
- Develop managerial recommendations.

### Algorithms

- K-Means Clustering
- DBSCAN
- Spectral Clustering
- Principal Component Analysis (PCA)

### Evaluation

- Silhouette Coefficient
- Davies-Bouldin Index
- Cluster Profiling
- Explained Variance
- Eigenvalues and Factor Loadings
- Computational Performance

---

## 5. Project 2 — Supervised Machine Learning

### Objectives

- Develop predictive models using consumer survey data.
- Compare supervised learning algorithms.
- Evaluate model performance and generalization.
- Identify important predictive variables.
- Generate actionable managerial insights.

### Algorithms

- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Random Forest
- Extreme Gradient Boosting (XGBoost)

### Evaluation

- Confusion Matrix
- Accuracy
- Precision
- Recall
- Specificity
- F1-Score
- ROC-AUC
- K-Fold Cross-Validation
- Ensemble Evaluation
- Computational Performance

Classification predicts durable-goods purchasing attitudes (DUR), while regression estimates respondent-level consumer sentiment (ICS). Regression performance is evaluated using MAE, MSE, RMSE, R-squared and cross-validation.

---

## 6. Technologies and Tools

- Python
- Google Colab
- Google Drive
- GitHub
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## 7. Repository Structure

    group8_mlm_project_consumer_sentiment_analytics/
    |
    |-- dataset/
    |-- documentation/
    |-- project_1_unsupervised_learning/
    |-- project_2_supervised_learning/
    |-- README.md
    |-- requirements.txt
    |-- .gitignore

---

## 8. Variable Naming Convention

Individual variable prefixes:

- ar068_
- ks083_
- ys113_
- ac116_

Group-level variable prefix:

- ar068_ks083_ys113_ac116_

Individual random states are derived from the last three
digits of the respective enrollment numbers.

---

## 9. Reproducibility

- Consistent random-state configuration
- Reusable analytical functions
- Documented preprocessing methodology
- Standardized model evaluation
- Version-controlled project development
- Protection against data leakage

---

## 10. Documentation

The repository will maintain documentation covering:

- Dataset description and data dictionary
- Statistical analysis
- Model evaluation
- Individual contributions
- AI prompt logs
- Managerial insights and recommendations

---

## 11. Academic Purpose

This repository is maintained for academic learning,
collaborative development and research purposes as part
of the Machine Learning for Managers course at
FORE School of Management.
