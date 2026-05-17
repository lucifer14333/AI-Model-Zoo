# Model 001 — AI Resume Intelligence

## 📌 Overview
AI-powered resume parser and scorer that extracts skills, experience, and education from PDF/text resumes and ranks candidates.

## 🏷️ Domain
NLP / HR Tech

## 🛠️ Tech Stack
- Python, Scikit-learn, NLTK, spaCy
- PDF parsing: PyPDF2, pdfplumber
- Demo: Streamlit

## 📁 Structure
```
Model-001-AI-Resume-Intelligence/
├── notebooks/      # Training & EDA notebooks
├── models/         # Saved model (.pkl)
├── src/            # Source code
├── data/           # Sample resumes
├── app/            # Streamlit demo
└── README.md
```

## 🚀 How to Run
```bash
# Train
python src/train.py

# Predict
python src/predict.py --input data/sample_resume.pdf

# Demo App
streamlit run app/app.py
```

## 📊 Results
| Metric | Score |
|--------|-------|
| Accuracy | TBD |
| F1-Score | TBD |

## 📜 Status
🔄 In Progress
