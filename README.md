# TeleConnect ML Assignment
Customer Churn Prediction and Revenue Forecasting using Supervised Learning.

## Dataset
- Source: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- 7,043 customer records with 21 features

## Installation & Setup
```bash
git clone https://github.com/PushkarRAJ2000/teleconnect-ml-assignment.git
cd teleconnect-ml-assignment
pip install -r requirements.txt
```

## How to Run
1. Download dataset from Kaggle and place in `data/raw/`
2. Run notebooks in order:
   - `notebooks/01_EDA.ipynb`
   - `notebooks/02_preprocessing.ipynb`
   - `notebooks/03_classification.ipynb`
   - `notebooks/04_regression.ipynb`
   - `notebooks/05_interpretation.ipynb`

## Results Summary
- Best Classifier: Random Forest (ROC-AUC: ~0.85)
- Best Regressor: Random Forest (R²: ~0.90)
- Key Insight: Month-to-month contract customers churn the most

## Project Structure
teleconnect-ml-assignment/
├── data/
├── notebooks/
├── models/
├── reports/
└── src/
## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn, Imbalanced-learn
- SHAP, Matplotlib, Seaborn