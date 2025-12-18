# Credit_Risk_prediction_Project

#### Try here:
[Credit_risk_prediction](https://huggingface.co/spaces/WajeehaAhmadAbbasi/Credit_Risk_Prediction)

---

# Credit Risk Prediction using German Credit Data

## 📌 Project Overview

This project aims to predict **credit risk** (Good or Bad) for loan applicants using the **German Credit Dataset**. Accurate credit risk assessment helps financial institutions minimize default losses and make data-driven lending decisions.

Multiple machine learning classification models were implemented, evaluated, and compared. While some models achieved slightly higher accuracy, **Gradient Boosting demonstrated the most balanced and reliable performance across multiple evaluation metrics**, making it the most suitable model for this problem.

---

## 🎯 Problem Statement

Given applicant information such as financial status, employment, housing, and loan details, the task is to classify applicants into:

* **Good Credit Risk**
* **Bad Credit Risk**

---

## 🗂 Dataset Description

### Features

| Feature          | Description                      |
| ---------------- | -------------------------------- |
| Age              | Age of the applicant             |
| Sex              | Gender of the applicant          |
| Job              | Employment category              |
| Housing          | Housing status (own, rent, free) |
| Saving accounts  | Savings account balance          |
| Checking account | Checking account balance         |
| Credit amount    | Loan amount requested            |
| Duration         | Loan duration (months)           |
| Purpose          | Purpose of the loan              |
| Risk             | Target variable (Good / Bad)     |

---

## 🎯 Target Variable

* **Risk**

  * `Good` → Low risk applicant
  * `Bad` → High risk applicant

---

## 🔄 Data Preprocessing

* Handled missing values in **Saving accounts** and **Checking account**
* Encoded categorical variables using appropriate encoding techniques
* Scaled numerical features (**Age**, **Credit amount**, **Duration**)
* Split data into training and testing sets

---

## ⚙️ Machine Learning Models Implemented

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* XGBoost
* **Gradient Boosting**

---


## 🏆 Best Model: Gradient Boosting

### 🔹 Why Gradient Boosting Was Selected

Although Random Forest and Logistic Regression achieved slightly higher accuracy, **Gradient Boosting provided the best balance between precision, recall, and F1-score**, which is critical in identifying **high-risk (Bad) applicants**.

---

## 📈 Evaluation Metrics Used

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## 🛠 Tech Stack

* **Programming Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost
* **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run the Project

1. Clone the repository

   ```bash
   git clone <repository-url>
   ```
2. Install required libraries

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook or Python script to train and evaluate models

---

## 📌 Key Learnings

* Credit risk problems require **metric-aware evaluation**, not just accuracy
* Ensemble models outperform single classifiers
* Gradient Boosting provides strong generalization on tabular financial data

---

## 🔮 Future Improvements

* Hyperparameter tuning using GridSearchCV / Optuna
* Model explainability with SHAP or LIME

---

## 👤 Author

**Wajeeha Ahmad**
Aspiring AI Engineer & Data Scientist



