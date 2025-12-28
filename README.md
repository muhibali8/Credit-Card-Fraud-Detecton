## Author - Syed Muhib Ali Jaffri
Machine Learning Practitioner

Focus: Applied ML & Real-world Problems

# 💳 Credit Card Fraud Detection

## Project Overview
This project focuses on detecting fraudulent credit card transactions using machine learning.  
The dataset is **highly imbalanced**, making it a real-world and challenging classification problem.

I built and evaluated multiple models and finalized an **XGBoost Classifier** with proper handling of class imbalance.

---

## Dataset
- Source: Kaggle – Credit Card Fraud Detection
- [Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- Transactions are anonymized (PCA-transformed features)
- Target column:
  - `Class = 1` → Fraud
  - `Class = 0` → Normal transaction
- Severe class imbalance (only ~0.17% fraud cases)

---

## Models Used
- Logistic Regression (baseline)
- XGBoost Classifier (final model)

---

## Techniques Applied
- Train-test split
- Feature scaling using `StandardScaler`
- Handling class imbalance using `scale_pos_weight`
- Threshold tuning
- Evaluation using:
  - Confusion Matrix
  - Recall, F1-score
  - ROC-AUC score
- Hyperparameter tuning (XGBoost)
- Confusion matrix heatmap
- Cross validation (for both models)
---

## Final Model Performance (XGBoost)
- **ROC-AUC:** `0.91`
- **F1-score (test):** `0.88`
- **Recall (test):** `0.83`
- Strong fraud detection while controlling false positives

---

## Key Insights
- Accuracy alone is misleading for imbalanced datasets
- ROC-AUC is critical for evaluating fraud models
- XGBoost with imbalance handling significantly outperformed baseline models

---

