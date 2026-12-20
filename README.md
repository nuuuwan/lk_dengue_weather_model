# lk_dengue_weather_model

Dengue outbreak weather-risk model for Sri Lanka MOH regions.

> 📖 **Methodology:** [README.methodology.md](README.methodology.md)

_Last updated: 20 December 2026 · 333 regions with model results._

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
| Wellawaya | LK-82 | 2.22 | 97.7 | 35.0 | 24.7 |
| Ratnapura | LK-91 | 2.19 | 225.4 | 26.3 | 22.0 |
| Thanamalwila | LK-82 | 2.13 | 104.6 | 34.0 | 24.7 |
| Girandurukotte | LK-81 | 2.02 | 70.2 | 36.2 | 25.3 |
| Buttala | LK-82 | 1.98 | 92.4 | 34.9 | 24.6 |
| Sevanagala | LK-82 | 1.82 | 98.9 | 33.5 | 24.7 |
| Lahugala | LK-52 | 1.79 | 70.8 | 36.0 | 24.9 |
| Mahaoya | LK-52 | 1.78 | 56.8 | 36.7 | 25.3 |
| Anamaduwa | LK-62 | 1.73 | 106.9 | 32.0 | 25.0 |
| Kataragama | LK-82 | 1.67 | 85.1 | 34.8 | 24.5 |
| Embilipitiya | LK-91 | 1.66 | 94.6 | 33.7 | 24.6 |
| Kuruwita | LK-91 | 1.65 | 147.1 | 29.7 | 23.7 |
| Thamankaduwa | LK-72 | 1.63 | 61.2 | 35.0 | 25.8 |
| Wilgamuwa | LK-22 | 1.62 | 71.4 | 34.7 | 25.3 |
| Rajanganaya | LK-71 | 1.59 | 86.3 | 33.2 | 25.2 |
| Mahiyanganaya | LK-81 | 1.58 | 62.0 | 36.0 | 25.0 |
| Chenkalady | LK-51 | 1.56 | 45.7 | 36.3 | 25.8 |
| Minipe | LK-21 | 1.55 | 71.9 | 34.3 | 25.4 |
| Kotawehera | LK-61 | 1.54 | 102.5 | 32.2 | 24.8 |
| Dimbulagala | LK-72 | 1.53 | 54.8 | 35.2 | 25.9 |

> **Note:** Risk scores are weather-only (composite z-score of lagged
> meteorological predictors). Full GLM-based dengue
> incidence prediction requires historical case data (not yet integrated).

---

## Model Validation

Composite weather-risk score vs reported cases/100k (333 regions with available case data).

| Metric | Value |
|---|---:|
| Pearson *r* | -0.1075 |
| Spearman ρ | -0.24 |
| *p*-value (Pearson) | 0.050 |
| Regions (*n*) | 333 |

![Predicted vs Actual Cases](images/correlation.png)

![Confusion Matrix](images/confusion_matrix.png)

![Confusion Map](images/confusion_map.png)

### Top 10 False Positives (high predicted risk, low actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Wellawaya | Monaragala | 2.22 | 0.0 |
| Ratnapura | Ratnapura | 2.19 | 0.0 |
| Thanamalwila | Monaragala | 2.13 | 0.0 |
| Girandurukotte | Badulla | 2.02 | 0.0 |
| Buttala | Monaragala | 1.98 | 0.0 |
| Sevanagala | Monaragala | 1.82 | 0.0 |
| Lahugala | Ampara | 1.79 | 0.0 |
| Mahaoya | Ampara | 1.78 | 0.0 |
| Anamaduwa | Puttalam | 1.73 | 0.0 |
| Kataragama | Monaragala | 1.67 | 0.0 |

### Top 10 False Negatives (low predicted risk, high actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Kundasale | Kandy | -1.32 | 34.0 |
| Udunuwara | Kandy | -2.23 | 21.2 |
| Pitakotte | Colombo | -0.35 | 21.1 |
| Menikhinna | Kandy | -1.52 | 20.8 |
| Pathadumbara | Kandy | -1.08 | 20.6 |
| Yatinuwara | Kandy | -1.46 | 20.2 |
| Kandy Four Gravets & Gangawata Korale | Kandy | -3.10 | 19.7 |
| Ja-Ela | Gampaha | -0.30 | 19.6 |
| Maharagama | Colombo | -0.35 | 18.6 |
| Boralesgamuwa | Colombo | -0.35 | 18.6 |

---

## Score Threshold Analysis

Proportion of MOH regions with ≥ 10 actual cases/100k among all regions with predicted risk score above a given threshold.

![Score Threshold vs High-Risk Proportion](images/precision_curve.png)

False positive rate (FPR) and false negative rate (FNR) for classifying regions as high-risk (≥ 10 cases/100k) at each threshold.

![FPR and FNR vs Threshold](images/fpr_fnr_curve.png)

ROC curve with AUC = 0.2512.

![ROC Curve](images/roc_curve.png)

---

## Forward-Looking Forecasts

Dengue weather-risk scores projected 2 and 4 weeks ahead, using the same lagged meteorological predictors applied to already-recorded historical weather.  All three maps (current + forecasts) share an identical colour scale so regional risk levels are directly comparable.

### 2-Week Forecast (28 December 2026)

![2-Week Forecast Risk Map](images/forecast_map_2w.png)

### 4-Week Forecast (11 January 2027)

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
