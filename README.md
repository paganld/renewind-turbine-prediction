# ReneWind — Wind Turbine Failure Prediction

**Predictive maintenance model for wind turbines using sensor data and machine learning**

Built by [Dwight Pagán-Lugo](https://github.com/paganld) · Machine Learning

---

## Overview

Renewable energy producers face significant costs from unplanned turbine downtime. This project builds a classification pipeline to predict turbine component failures before they occur, using sensor readings from operational wind turbines.

The analysis covers the full ML lifecycle: exploratory data analysis, feature engineering, model training and comparison, hyperparameter tuning, and business-impact evaluation.

## Approach

1. **Exploratory Data Analysis** — Distribution analysis, correlation mapping, class imbalance assessment
2. **Preprocessing** — Feature scaling, handling missing values, addressing class imbalance (SMOTE / class weights)
3. **Model Training** — Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost
4. **Evaluation** — Precision, Recall, F1-Score, ROC-AUC — optimized for recall (minimizing missed failures)
5. **Business Framing** — Cost-benefit analysis of false negatives (missed failures) vs. false positives (unnecessary inspections)

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3 |
| ML | Scikit-learn, XGBoost |
| Data | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |

## Key Insight

> In predictive maintenance, **recall matters more than precision** — a missed failure (false negative) costs orders of magnitude more than an unnecessary inspection (false positive). The model is tuned accordingly.

## How to Run

```bash
pip install scikit-learn xgboost pandas numpy matplotlib seaborn
jupyter notebook ReneWind_Analysis.ipynb
```

## License

MIT
