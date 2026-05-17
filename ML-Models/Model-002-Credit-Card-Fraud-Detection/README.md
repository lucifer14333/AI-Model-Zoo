# Model 002 — Credit Card Fraud Detection

## 📌 Overview
Detect fraudulent credit card transactions using ML classification on imbalanced datasets with SMOTE oversampling.

## 🏷️ Domain
Finance / Fraud Detection

## 🛠️ Tech Stack
- Python, Scikit-learn, XGBoost, LightGBM
- Imbalanced-learn (SMOTE)
- Demo: Streamlit

## 📁 Structure
```
Model-002-Credit-Card-Fraud-Detection/
├── notebooks/      # Training & EDA notebooks
├── models/         # Saved model (.pkl)
├── src/            # Source code
├── data/           # Transaction data
├── app/            # Streamlit demo
└── README.md
```

## 🚀 How to Run
```bash
python src/train.py
python src/predict.py --input data/sample.csv
streamlit run app/app.py
```

## 📊 Results
| Metric | Score |
|--------|-------|
| Accuracy | TBD |
| Precision | TBD |
| Recall | TBD |
| AUC-ROC | TBD |

## 📜 Status
🔄 In Progress
