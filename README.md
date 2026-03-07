# 💰 Loan Status Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Numpy](https://img.shields.io/badge/Numpy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Finance](https://img.shields.io/badge/Finance-AI-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

> Predicting **loan approval status** using machine learning classification — identifying whether a loan application will be approved or rejected based on applicant financial and demographic data.

---

## 📌 Overview

Loan status prediction is a critical problem in the **financial services and banking industry**. This project builds a machine learning pipeline to automate loan approval decisions based on applicant data — reducing manual review effort and improving consistency in credit decisions.

This type of model is widely used in:
- 🏦 **Automated loan underwriting systems**
- 💳 **Credit risk assessment pipelines**
- 📊 **Financial decision support systems**
- 🔐 **Regulatory compliance & fair lending (ECOA, Regulation B)**

---

## 🎯 Problem Statement

Given applicant information:

| Feature | Description |
|---------|-------------|
| `Gender` | Applicant gender |
| `Married` | Marital status |
| `Dependents` | Number of dependents |
| `Education` | Education level (Graduate/Not Graduate) |
| `Self_Employed` | Self-employment status |
| `ApplicantIncome` | Applicant monthly income |
| `CoapplicantIncome` | Co-applicant monthly income |
| `LoanAmount` | Loan amount requested (in thousands) |
| `Loan_Amount_Term` | Loan repayment term (in months) |
| `Credit_History` | Credit history record (1 = good, 0 = bad) |
| `Property_Area` | Property location (Urban/Semiurban/Rural) |

**Predict:** `Loan_Status` — **Y** (Approved) or **N** (Rejected)

---

## 🔍 Key Insights from EDA

- 💳 **Credit History** is the strongest predictor of loan approval
- 💵 **Higher combined income** (applicant + co-applicant) increases approval chances
- 🎓 **Graduates** have a slightly higher approval rate than non-graduates
- 🏙️ **Semiurban** applicants have a higher approval rate than rural or urban

---

## 🧠 ML Models Used

| Model | Description |
|-------|-------------|
| **Logistic Regression** | Baseline — interpretable binary classifier |
| **Decision Tree** | Rule-based classification |
| **Random Forest** | Ensemble method for improved accuracy |
| **SVM** | Support Vector classifier for margin-based classification |

---

## 📊 Model Performance

| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~80% |
| Decision Tree | ~78% |
| Random Forest | ~83% |
| **SVM** | **~83%** ✅ |

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| ML Models | Scikit-Learn (Logistic Regression, Random Forest, SVM) |
| Data Processing | Pandas, NumPy |
| Preprocessing | Label Encoding, Missing Value Imputation |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Dataset | Loan Prediction Dataset (Kaggle / Analytics Vidhya) |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Run the Notebook
```bash
jupyter notebook "loan status prediction.ipynb"
```

### Dataset
The **Loan Prediction Dataset** is available on Kaggle:
👉 https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset

---

## 💡 Key Steps in the Notebook

- ✅ Loading and exploring the loan dataset
- ✅ Handling missing values (income, loan amount, credit history)
- ✅ Feature encoding — Label Encoding for categorical variables
- ✅ EDA — visualizing loan approval patterns across features
- ✅ Training and comparing multiple ML classifiers
- ✅ Model evaluation with **accuracy score & cross-validation**
- ✅ Predicting loan status for new applicants

---

## 🔬 Connection to Real-World Finance AI

This project directly reflects the type of financial ML work I do at **Fifth Third Bank**:
- **Credit risk classification** — mirrors fraud detection and anomaly detection pipelines
- **Feature engineering** on financial data — income, credit history, loan terms
- **Regulatory awareness** — loan models must comply with **Regulation B (ECOA)** & **fair lending** laws
- **Automated decision systems** — reducing manual review in financial workflows

---

## 🤝 Connect With Me

<p>
  <a href="https://www.linkedin.com/in/bharathi-d-72b78a1bb/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin"/>
  </a>
  <a href="mailto:bharathidonku@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Say%20Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/BharathiDonku7">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

---

<p align="center"><i>"Building AI that's not just powerful, but trustworthy."</i></p>
