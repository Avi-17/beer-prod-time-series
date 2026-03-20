# 🍺 Monthly Beer Production Forecasting — Time Series Analysis

A complete end-to-end time series forecasting project on monthly beer production data from Australia (1956–1995), covering EDA, stationarity testing, SARIMA modelling, and future forecasting.

---

## 📌 Project Overview

This project applies classical time series techniques to forecast monthly beer production. The dataset contains 476 monthly records and exhibits strong seasonality and a long-term trend — making it an ideal candidate for SARIMA modelling.

**Key Questions Answered:**
- Is there a trend in beer production over time?
- What months consistently produce the most/least beer?
- How accurately can we forecast future production?

---

## 📂 Repository Structure

```
beer-ts-project/
├── notebook.ipynb                        ← Main Colab notebook (with all outputs)
├── data/
│   └── monthly_beer_prod_in_austr.csv    ← Dataset
└── README.md
```

---

## 📊 Dataset

| Property | Detail |
|---|---|
| Source | Kaggle : Monthly Beer Production, Australia |
| Period | January 1956 — August 1995 |
| Frequency | Monthly |
| Records | 476 |
| Target Column | `MONTHLY_BEER_PROD` (Megalitres) |

---

## 🔬 Methodology

### 1. Exploratory Data Analysis (EDA)
- Raw time series visualization
- Seasonal decomposition (Trend + Seasonality + Residual)
- Monthly distribution boxplots
- Yearly average trend analysis

### 2. Stationarity Testing
- Augmented Dickey-Fuller (ADF) Test
- First differencing and seasonal differencing (lag=12)
- Visual verification of stationarity

### 3. ACF & PACF Analysis
- Autocorrelation and Partial Autocorrelation plots
- Used to identify SARIMA (p, d, q)(P, D, Q, m) parameters

### 4. Train / Test Split
- 80% Train / 20% Test (time-ordered, no shuffling)
- ~381 training samples, ~96 test samples

### 5. SARIMA Modelling
- `auto_arima` used to find optimal parameters (AIC-based)
- SARIMAX from `statsmodels` used for fitting
- Residual diagnostics to validate model fit

### 6. Forecasting
- Test set evaluation with MAE, RMSE, MAPE
- 24-month future forecast with 95% confidence intervals

---

## 📈 Results

| Metric | SARIMA |
|---|---|
| MAE | *(see notebook)* |
| RMSE | *(see notebook)* |
| MAPE | *(see notebook)* |

> All plots, model summaries, and forecast outputs are embedded directly in `notebook.ipynb` — no need to re-run to view results.

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `pandas`, `numpy` | Data handling |
| `matplotlib`, `seaborn` | Visualization |
| `statsmodels` | Decomposition, ADF Test, SARIMA |
| `pmdarima` | auto_arima parameter search |
| `scikit-learn` | Evaluation metrics (MAE, RMSE) |

---

## ▶️ How to Run

Just open `notebook.ipynb` directly on GitHub. All outputs, plots, and model results are already rendered.

---

## 📋 Notebook Structure

| Block | Description |
|---|---|
| Block 1 | Install & import libraries |
| Block 2 | Load & preprocess data |
| Block 3 | EDA + Visualization |
| Block 4 | Stationarity check (ADF test + differencing) |
| Block 5 | ACF & PACF analysis |
| Block 6 | Train / Test split |
| Block 7 | SARIMA modelling (auto_arima + fit) |
| Block 8 | Model evaluation + future forecast |
| Block 9 | Residual diagnostics |

---
