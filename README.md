# Solar Energy Production Forecasting

**An ML pipeline that forecasts monthly energy production for each solar site, compares five models with time-series cross-validation, and explains its predictions with SHAP.**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://solar-energy-forecasting-dtkj7bqmeebp5knkjhgdap.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-LightGBM-189FDD)
![SHAP](https://img.shields.io/badge/Explainability-SHAP-8A2BE2)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

**Live demo:** [Open the dashboard](https://solar-energy-forecasting-dtkj7bqmeebp5knkjhgdap.streamlit.app/)

---

## The problem

Solar operations teams need to know how much energy each site should produce next month: to plan maintenance, set expectations with owners, and spot underperformance early. Fixed "expected production" estimates ignore each site's real history, and checking sites one by one is slow.

## What it does

| Capability | How |
|---|---|
| **Compares 5 models** | Linear Regression, Random Forest, Gradient Boosting, XGBoost, LightGBM |
| **Cross-validates** | 5-fold `TimeSeriesSplit`, scored on RMSE and MAE |
| **Selects automatically** | Lowest cross-validated RMSE wins and is retrained on all data |
| **Forecasts per site** | Monthly production for the rest of the year, with a ±15% planning range |
| **Explains predictions** | SHAP feature importance shows what drives each forecast |
| **Visualizes results** | Interactive Streamlit dashboard |

**Data:** 6 anonymized sites with 12+ months of actuals, 349 site-months of production (Apr 2016 – Jan 2026), 26 engineered features.

---

## Results

| Model | RMSE (kWh) | MAE (kWh) |
|---|---|---|
| **Random Forest** ✅ | **786** | **516** |
| Gradient Boosting | 860 | 542 |
| XGBoost | 955 | 595 |
| LightGBM | 1,011 | 706 |
| Linear Regression | 49,656 | 26,656 |

Cross-validated averages over 5 time-series folds. **Random Forest** was selected, with a mean absolute error of about 516 kWh against an average site-month of about 3,350 kWh. Linear Regression is included as a baseline and shows why non-linear models are needed here.

**What drives the forecast (SHAP, mean |value|):**

1. `expected_kwh`: the engineering baseline for the site and month
2. `lag_1m`: last month's actual production
3. `lag_12m`: production in the same month last year (seasonality)
4. `roll_avg_3m`: recent 3-month trend
5. `month_cos`: position in the year

This helps answer the key operations question: *is a site low because of the season, or because something is wrong?*

---

## Architecture

```mermaid
flowchart LR
    A[Monthly production<br/>+ alert history] --> B[Feature engineering<br/>26 features]
    B --> C[5 models<br/>TimeSeriesSplit CV]
    C --> D[Select best<br/>lowest RMSE]
    D --> E[Retrain on all data<br/>best_model.pkl]
    E --> F[Forecasts<br/>± 15% range]
    E --> G[SHAP<br/>feature importance]
    F --> H[Streamlit dashboard]
    G --> H
```

### Features

| Type | Features |
|---|---|
| Calendar | month, quarter, year, month sin/cos, season flags |
| Baseline | expected kWh, 3-, 6- and 12-month expected rolling averages |
| History | 1-, 3-, 6- and 12-month lags; 3-, 6- and 12-month rolling averages |
| Equipment alerts | historical alert count, critical-alert flag, inverter / string / grid fault counts, average alert impact |

Sine and cosine encoding keeps December and January next to each other, and the alert features let the model learn that sites with recurring faults tend to underproduce.

---

## Dashboard

The [live dashboard](https://solar-energy-forecasting-dtkj7bqmeebp5knkjhgdap.streamlit.app/) shows:

- **Quick summary:** headline numbers across sites
- **Forecast vs actual:** per-site production history and forecast with its range
- **Model comparison:** which model won and by how much
- **Feature importance:** SHAP drivers of the forecast
- **Site performance:** how each site compares with its expected production

---

## Tech stack

| Layer | Tools |
|---|---|
| Language | Python 3.11+ |
| Models | scikit-learn, XGBoost, LightGBM |
| Validation | `TimeSeriesSplit` (5 folds), RMSE, MAE |
| Explainability | SHAP (`TreeExplainer`) |
| Data | pandas, NumPy |
| Visualization | Streamlit, Plotly, Matplotlib |
| Persistence | joblib |

---

## Project structure

```
solar-energy-forecasting/
├── forecasting_pipeline.py      # Features, model comparison, selection, forecasts, SHAP
├── dashboard.py                 # Streamlit dashboard
├── data/
│   ├── ml_ready_sites.csv       # Model input: sites with 12+ months of actuals
│   └── master_final.csv         # Full dataset
├── models/
│   └── best_model.pkl           # Winning model + feature list
├── outputs/
│   ├── model_evaluation.csv     # RMSE / MAE for all 5 models
│   ├── forecasts_2026.csv       # Monthly forecast per site with range
│   └── shap_values.csv          # Feature importance
└── requirements.txt
```

---

## Getting started

```bash
git clone https://github.com/geetabhimsenmaharana/solar-energy-forecasting.git
cd solar-energy-forecasting

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python forecasting_pipeline.py     # trains, compares, forecasts, writes outputs/
streamlit run dashboard.py         # opens http://localhost:8501
```

---

## Roadmap

- [ ] Prediction intervals from quantile regression instead of a fixed ±15% range
- [ ] Weather inputs (irradiance, cloud cover, snow)
- [ ] Recursive multi-month forecasting that feeds predictions back in as lags
- [ ] More sites as their history passes 12 months
- [ ] Link with anomaly detection: flag sites that fall below their forecast range

---

## Data note

All sites are anonymized (`Site_001`, `Site_002`, …). No addresses or customer details are included.

## Related projects

- [Solar Site Anomaly Detection](https://github.com/geetabhimsenmaharana/solar-anomaly-detection): flags and ranks underperforming sites

## Author

**Geeta Bhimsen Maharana**, Automation & AI Engineer  
[LinkedIn](https://www.linkedin.com/in/geetabhimsenmaharana/) · [GitHub](https://github.com/geetabhimsenmaharana)
