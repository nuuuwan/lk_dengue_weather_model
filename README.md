# lk_dengue_weather_model

Dengue outbreak weather-risk model for Sri Lanka MOH regions.

> 📖 **Methodology:** [README.methodology.md](README.methodology.md)

_Last updated: 21 December 2026 · 333 regions with model results._

---

## Risk Map

The choropleth below shows a composite weather-risk score for each MOH
region, derived from the three lagged predictors in Erandi et al. (2021):
weekly rainfall (lag 10 w), mean max temperature (lag 16 w), and mean
min temperature (lag 13 w). Higher scores (red) indicate conditions
associated with higher dengue risk.

![Dengue Weather Risk Map](images/risk_map.png)

---

## Top 20 High-Risk Regions

Sorted by composite weather-risk score (descending).

| Region | District | Risk Score | Rainfall mm (−10w) | Max Temp °C (−16w) | Min Temp °C (−13w) |
|---|---|---:|---:|---:|---:|
| Kuchchaveli | LK-53 | 5.66 | 179.7 | 36.4 | 27.0 |
| Uppuveli | LK-53 | 4.97 | 170.8 | 36.1 | 26.6 |
| Trincomalee | LK-53 | 4.26 | 152.8 | 36.5 | 26.6 |
| Dehiyathakandiya | LK-52 | 4.16 | 149.8 | 35.9 | 27.2 |
| Padavi Sri Pura | LK-53 | 4.06 | 140.0 | 37.2 | 27.0 |
| Laggala-Pallegama | LK-22 | 3.90 | 187.9 | 33.4 | 24.1 |
| Thampalagamam | LK-53 | 3.89 | 152.4 | 36.2 | 26.0 |
| Kinniya | LK-53 | 3.72 | 141.8 | 36.5 | 26.6 |
| Cheddikulam | LK-43 | 3.44 | 130.8 | 36.7 | 27.0 |
| Medirigiriya | LK-72 | 3.44 | 136.5 | 36.7 | 26.4 |
| Kebithigollewa | LK-71 | 3.40 | 135.0 | 37.1 | 26.1 |
| Gomarankadawala | LK-53 | 3.34 | 135.0 | 36.6 | 26.3 |
| Kanthale | LK-53 | 3.29 | 134.6 | 36.7 | 26.2 |
| Puthukkudiyiruppu | LK-44 | 3.25 | 121.3 | 37.1 | 27.3 |
| Lankapura | LK-72 | 3.17 | 128.1 | 37.0 | 26.4 |
| Welioya | LK-43 | 3.15 | 123.4 | 36.6 | 27.2 |
| Vavuniya North | LK-43 | 3.11 | 123.4 | 36.8 | 27.0 |
| Dimbulagala | LK-72 | 3.08 | 119.0 | 36.8 | 27.4 |
| Buttala | LK-82 | 3.06 | 140.2 | 36.9 | 24.9 |
| Muthur | LK-53 | 3.01 | 127.3 | 36.4 | 26.6 |

> **Note:** Risk scores are weather-only (composite z-score of lagged
> meteorological predictors). Full GLM-based dengue
> incidence prediction requires historical case data (not yet integrated).

---

## Model Validation

Composite weather-risk score vs reported cases/100k (333 regions with available case data).

| Metric | Value |
|---|---:|
| Pearson *r* | -0.1576 |
| Spearman ρ | -0.2584 |
| *p*-value (Pearson) | 0.004 |
| Regions (*n*) | 333 |

![Predicted vs Actual Cases](images/correlation.png)

![Confusion Matrix](images/confusion_matrix.png)

![Confusion Map](images/confusion_map.png)

### Top 10 False Positives (high predicted risk, low actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Kuchchaveli | Trincomalee | 5.66 | 0.0 |
| Uppuveli | Trincomalee | 4.97 | 0.0 |
| Trincomalee | Trincomalee | 4.26 | 0.0 |
| Dehiyathakandiya | Ampara | 4.16 | 0.0 |
| Padavi Sri Pura | Trincomalee | 4.06 | 0.0 |
| Laggala-Pallegama | Matale | 3.90 | 0.0 |
| Thampalagamam | Trincomalee | 3.89 | 0.0 |
| Kinniya | Trincomalee | 3.72 | 0.0 |
| Cheddikulam | Vavuniya | 3.44 | 0.0 |
| Medirigiriya | Polonnaruwa | 3.44 | 0.0 |

### Top 10 False Negatives (low predicted risk, high actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Udunuwara | Kandy | -1.77 | 21.2 |
| Pitakotte | Colombo | -1.31 | 21.1 |
| Pathadumbara | Kandy | -2.09 | 20.6 |
| Yatinuwara | Kandy | -1.37 | 20.2 |
| Kandy Four Gravets & Gangawata Korale | Kandy | -2.89 | 19.7 |
| Ja-Ela | Gampaha | -1.35 | 19.6 |
| Ukuwela | Matale | -1.35 | 19.4 |
| Dompe | Gampaha | -1.07 | 18.9 |
| Maharagama | Colombo | -1.31 | 18.6 |
| Boralesgamuwa | Colombo | -1.31 | 18.6 |

---

## Score Threshold Analysis

Proportion of MOH regions with ≥ 10 actual cases/100k among all regions with predicted risk score above a given threshold.

![Score Threshold vs High-Risk Proportion](images/precision_curve.png)

False positive rate (FPR) and false negative rate (FNR) for classifying regions as high-risk (≥ 10 cases/100k) at each threshold.

![FPR and FNR vs Threshold](images/fpr_fnr_curve.png)

ROC curve with AUC = 0.2671.

![ROC Curve](images/roc_curve.png)

---

## Forward-Looking Forecasts

Dengue weather-risk scores projected 2 and 4 weeks ahead, using the same lagged meteorological predictors applied to already-recorded historical weather.  All three maps (current + forecasts) share an identical colour scale so regional risk levels are directly comparable.

### 2-Week Forecast (4 January 2027)

![2-Week Forecast Risk Map](images/forecast_map_2w.png)

### 4-Week Forecast (18 January 2027)

![4-Week Forecast Risk Map](images/forecast_map_4w.png)

### Change from Current — 2-Week Delta

Blue regions show a projected **decrease** in risk; red regions show a projected **increase**.

![2-Week Delta Map](images/forecast_delta_2w.png)

### Change from Current — 4-Week Delta

![4-Week Delta Map](images/forecast_delta_4w.png)

---

## Data Sources

- **Weather:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
  (ERA5 / ERA5-Land reanalysis, 0.1°–0.25° resolution)
- **Region boundaries:** Ministry of Health Sri Lanka (333 MOH regions)
- **Model:** Erandi et al. (2021), *Int. J. Dynamical Systems and Differential Equations*, Vol. 11, Nos. 5/6, pp. 462–472.
