# lk_dengue_weather_model

Dengue outbreak weather-risk model for Sri Lanka MOH regions.

> 📖 **Methodology:** [README.methodology.md](README.methodology.md)

_Last updated: 12 December 2026 · 333 regions with model results._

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
| Medawachchiya | LK-71 | 2.09 | 42.6 | 35.3 | 26.7 |
| Thamankaduwa | LK-72 | 2.08 | 38.9 | 35.5 | 26.9 |
| Puttalam | LK-62 | 2.07 | 61.0 | 31.8 | 27.3 |
| Cheddikulam | LK-43 | 2.02 | 39.1 | 35.1 | 27.0 |
| Thirappane | LK-71 | 1.92 | 49.7 | 34.6 | 25.9 |
| Kandawalai | LK-45 | 1.85 | 21.5 | 35.9 | 27.9 |
| Thanamalwila | LK-82 | 1.83 | 49.0 | 34.6 | 25.8 |
| Kekirawa | LK-71 | 1.77 | 54.5 | 34.3 | 25.3 |
| Mallavi | LK-44 | 1.76 | 31.5 | 35.0 | 27.2 |
| Welikanda | LK-72 | 1.73 | 36.2 | 35.6 | 26.2 |
| Lankapura | LK-72 | 1.71 | 31.5 | 35.8 | 26.5 |
| Rambewa | LK-71 | 1.64 | 35.5 | 35.2 | 26.4 |
| Giribawa | LK-61 | 1.62 | 42.8 | 33.6 | 26.8 |
| Medirigiriya | LK-72 | 1.61 | 33.1 | 35.7 | 26.1 |
| Vavunathivu | LK-51 | 1.61 | 30.3 | 36.2 | 26.1 |
| Galgamuwa | LK-61 | 1.61 | 53.3 | 33.2 | 25.8 |
| Rajanganaya | LK-71 | 1.60 | 42.2 | 33.7 | 26.6 |
| Polpithigama | LK-61 | 1.59 | 57.0 | 33.3 | 25.3 |
| Wellawaya | LK-82 | 1.57 | 43.9 | 35.1 | 25.2 |
| Manthai East | LK-44 | 1.56 | 29.9 | 34.9 | 27.0 |

> **Note:** Risk scores are weather-only (composite z-score of lagged
> meteorological predictors). Full GLM-based dengue
> incidence prediction requires historical case data (not yet integrated).

---

## Model Validation

Composite weather-risk score vs reported cases/100k (333 regions with available case data).

| Metric | Value |
|---|---:|
| Pearson *r* | -0.1436 |
| Spearman ρ | -0.2691 |
| *p*-value (Pearson) | 0.009 |
| Regions (*n*) | 333 |

![Predicted vs Actual Cases](images/correlation.png)

![Confusion Matrix](images/confusion_matrix.png)

![Confusion Map](images/confusion_map.png)

### Top 10 False Positives (high predicted risk, low actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Medawachchiya | Anuradhapura | 2.09 | 0.0 |
| Thamankaduwa | Polonnaruwa | 2.08 | 0.0 |
| Puttalam | Puttalam | 2.07 | 0.0 |
| Cheddikulam | Vavuniya | 2.02 | 0.0 |
| Thirappane | Anuradhapura | 1.92 | 0.0 |
| Kandawalai | Kilinochchi | 1.85 | 0.0 |
| Thanamalwila | Monaragala | 1.83 | 0.0 |
| Kekirawa | Anuradhapura | 1.77 | 0.0 |
| Mallavi | Mullaitivu | 1.76 | 0.0 |
| Welikanda | Polonnaruwa | 1.73 | 0.0 |

### Top 10 False Negatives (low predicted risk, high actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Kundasale | Kandy | -0.94 | 34.0 |
| Udunuwara | Kandy | -1.27 | 21.2 |
| Pitakotte | Colombo | -0.95 | 21.1 |
| Menikhinna | Kandy | -1.11 | 20.8 |
| Yatinuwara | Kandy | -0.72 | 20.2 |
| Kandy Four Gravets & Gangawata Korale | Kandy | -1.80 | 19.7 |
| Ja-Ela | Gampaha | -0.95 | 19.6 |
| Maharagama | Colombo | -0.95 | 18.6 |
| Boralesgamuwa | Colombo | -0.95 | 18.6 |
| Kolonnawa | Colombo | -0.92 | 16.3 |

---

## Score Threshold Analysis

Proportion of MOH regions with ≥ 10 actual cases/100k among all regions with predicted risk score above a given threshold.

![Score Threshold vs High-Risk Proportion](images/precision_curve.png)

False positive rate (FPR) and false negative rate (FNR) for classifying regions as high-risk (≥ 10 cases/100k) at each threshold.

![FPR and FNR vs Threshold](images/fpr_fnr_curve.png)

ROC curve with AUC = 0.2496.

![ROC Curve](images/roc_curve.png)

---

## Forward-Looking Forecasts

Dengue weather-risk scores projected 2 and 4 weeks ahead, using the same lagged meteorological predictors applied to already-recorded historical weather.  All three maps (current + forecasts) share an identical colour scale so regional risk levels are directly comparable.

### 2-Week Forecast (21 December 2026)

![2-Week Forecast Risk Map](images/forecast_map_2w.png)

### 4-Week Forecast (4 January 2027)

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
