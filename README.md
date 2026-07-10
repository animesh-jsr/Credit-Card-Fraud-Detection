# 💳 Credit Card Fraud Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 📌 Project Overview

Credit card fraud has become a significant challenge for financial institutions due to the increasing number of digital transactions. Since fraudulent transactions represent only a tiny fraction of all transactions, detecting them is a highly imbalanced classification problem.

This project develops an end-to-end machine learning pipeline to identify fraudulent transactions using multiple classification algorithms and compares their performance. The best-performing model is saved for future prediction.

---

## 🎯 Objectives

- Detect fraudulent credit card transactions.
- Handle highly imbalanced data using **SMOTE**.
- Compare multiple machine learning models.
- Evaluate models using various performance metrics.
- Explain model predictions using **SHAP**.

---

## 📂 Dataset

The dataset used in this project is the **Credit Card Fraud Detection Dataset** from Kaggle.

**Download Link**

https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

> **Note:** The dataset is not included in this repository because it exceeds GitHub's file size limit.

After downloading, place the dataset inside a folder named:

```
data/
└── creditcard.csv
```

---

# 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- SHAP
- Joblib
- Jupyter Notebook

---

# 📊 Machine Learning Workflow

```
Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Exploratory Data Analysis
    │
    ▼
Feature Scaling
    │
    ▼
Train-Test Split
    │
    ▼
SMOTE
(Imbalanced Data Handling)
    │
    ▼
Model Training
(Logistic Regression,
Decision Tree,
Random Forest,
XGBoost)
    │
    ▼
Model Evaluation
    │
    ▼
SHAP Explainability
    │
    ▼
Save Best Model
```

---

# 🤖 Models Used

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

---

# 📈 Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------|---------:|----------:|--------:|---------:|--------:|
| XGBoost | 99.84% | 52.47% | 86.73% | 65.38% | **97.88%** |
| Logistic Regression | 97.42% | 5.80% | **91.84%** | 10.92% | 96.99% |
| Random Forest | **99.94%** | **83.67%** | 83.67% | **83.67%** | 96.04% |
| Decision Tree | 99.70% | 34.08% | 77.55% | 47.35% | 88.65% |

---

# 📊 Project Results

✔ Successfully handled highly imbalanced data using **SMOTE**

✔ Compared multiple classification algorithms

✔ Achieved **97.88% ROC-AUC** using XGBoost

✔ Used **SHAP Explainability** to interpret feature importance

✔ Saved the trained model using Joblib

---

# 📷 Project Outputs



## ROC Curve

> Add image here

```
images/Screenshot 2026-07-010 145143.png
```

---

## SHAP Summary Plot

> Add image here

```
images/Screenshot 2026-07-010 145742.png
```

---

## Feature Importance

> Add image here

```
images/Screenshot 2026-07-010 151043.png
```

---

# 📁 Project Structure

```
Credit_Card_Fraud_Detection/
│
├── images/
├── model/
│   └── credit_card_fraud_model.pkl
│
├── notebook/
│   └── Credit_Card_Fraud_Detection.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/animesh-jsr/Credit-Card-Fraud-Detection.git
```

Move into the project directory

```bash
cd Credit-Card-Fraud-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

# 📌 Future Improvements

- Hyperparameter tuning using Optuna
- Deploy using Streamlit
- Real-time fraud prediction API
- Docker containerization
- CI/CD pipeline using GitHub Actions

---

# 👨‍💻 Author

**Animesh Kumar**

- GitHub: https://github.com/animesh-jsr
- LinkedIn: https://www.linkedin.com/in/animeshnit

---

## ⭐ If you found this project useful, consider giving it a star!
