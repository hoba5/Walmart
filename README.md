# Sales Forecasting 
**Task 3 @ Elevvo ML Internship**

---

## Instructions
- **Dataset (Recommended):** [Walmart Sales Forecast (Kaggle)](https://www.kaggle.com/)
- Predict future sales based on historical sales data.
- Create time-based features (e.g., day, month, year, lag values).
- Apply regression models to forecast next period's sales.
- Plot **actual vs. predicted** values over time.

### Bonus
- Use **rolling averages** and **seasonal decomposition**.
- Apply **XGBoost** or **LightGBM** with **time-aware validation** (e.g., expanding window / time series split).

---

## Dataset
- [Walmart Sales Forecasting](https://www.kaggle.com/datasets/aslanahmedov/walmart-sales-forecast)

---

## Notebook
- [sales_forecasting.ipynb](https://colab.research.google.com/drive/1OlWrfEW0XgIdByPSM_YjGwuPoHQdbwBe?usp=drive_link)
---

## Performance Comparison

| Model                           | Mean Squared Error | R² Score |
|---------------------------------|--------------------:|---------:|
| Linear Regression               |        51604955.08  |  0.919364|
| XGBoost                         |        29873611.01  |  0.953321|
| LGBM                            |        30840043.34  |  0.951810|
| XGBoost (Hyperparameter Tuned)  |        10,539,729.03|   0.97945|
| LGBM (Hyperparameter Tuned)     |        10,717,770.84|   0.97910|

