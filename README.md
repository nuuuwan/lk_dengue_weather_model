# lk_dengue_weather_model

Dengue outbreak weather-risk model for Sri Lanka MOH regions.

> 📖 **Methodology:** [README.methodology.md](README.methodology.md)

_Last updated: 30 December 2026 · 333 regions with model results._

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
| Chankanai | LK-41 | 2.69 | 166.2 | 33.8 | 27.8 |
| Sandilipay | LK-41 | 2.69 | 166.2 | 33.8 | 27.8 |
| Narammala | LK-61 | 2.30 | 226.3 | 32.8 | 23.8 |
| Kobeigane | LK-61 | 2.21 | 191.6 | 34.3 | 24.7 |
| Alawwa | LK-61 | 2.19 | 231.6 | 32.0 | 23.9 |
| Tellipalai | LK-41 | 2.14 | 141.7 | 34.2 | 27.7 |
| Kuliyapitiya | LK-61 | 2.14 | 199.2 | 33.6 | 24.6 |
| Kayts | LK-41 | 2.14 | 164.3 | 31.9 | 28.1 |
| Katupotha | LK-61 | 2.13 | 190.0 | 34.7 | 24.3 |
| Karaveddy | LK-41 | 2.06 | 139.0 | 34.5 | 27.6 |
| Panduwasnuwara | LK-61 | 2.06 | 187.6 | 34.3 | 24.6 |
| Gampaha | LK-12 | 1.99 | 227.6 | 31.1 | 24.3 |
| Manthai East | LK-44 | 1.98 | 141.6 | 36.8 | 25.4 |
| Kopay | LK-41 | 1.95 | 159.5 | 32.9 | 27.2 |
| Uduvil | LK-41 | 1.94 | 140.2 | 34.0 | 27.5 |
| Kilinochchi | LK-45 | 1.91 | 127.8 | 36.4 | 26.4 |
| Weerambugedara | LK-61 | 1.85 | 195.8 | 33.9 | 23.9 |
| Mahara | LK-12 | 1.82 | 223.6 | 31.0 | 24.2 |
| Puthukkudiyiruppu | LK-44 | 1.78 | 130.3 | 37.2 | 25.4 |
| Anamaduwa | LK-62 | 1.78 | 176.2 | 33.7 | 25.1 |

> **Note:** Risk scores are weather-only (composite z-score of lagged
> meteorological predictors). Full GLM-based dengue
> incidence prediction requires historical case data (not yet integrated).

---

## Model Validation

Composite weather-risk score vs reported cases/100k (333 regions with available case data).

| Metric | Value |
|---|---:|
| Pearson *r* | -0.0632 |
| Spearman ρ | -0.03 |
| *p*-value (Pearson) | 0.250 |
| Regions (*n*) | 333 |

![Predicted vs Actual Cases](images/correlation.png)

![Confusion Matrix](images/confusion_matrix.png)

![Confusion Map](images/confusion_map.png)

### Top 10 False Positives (high predicted risk, low actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Chankanai | Jaffna | 2.69 | 0.0 |
| Sandilipay | Jaffna | 2.69 | 0.0 |
| Narammala | Kurunegala | 2.30 | 0.0 |
| Kobeigane | Kurunegala | 2.21 | 0.0 |
| Alawwa | Kurunegala | 2.19 | 0.0 |
| Kayts | Jaffna | 2.14 | 0.0 |
| Kuliyapitiya | Kurunegala | 2.14 | 0.0 |
| Tellipalai | Jaffna | 2.14 | 0.0 |
| Katupotha | Kurunegala | 2.13 | 0.0 |
| Karaveddy | Jaffna | 2.06 | 0.0 |

### Top 10 False Negatives (low predicted risk, high actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Thirukkovil | Ampara | -0.57 | 80.6 |
| Kundasale | Kandy | -1.98 | 34.0 |
| Udunuwara | Kandy | -2.46 | 21.2 |
| Menikhinna | Kandy | -2.17 | 20.8 |
| Pathadumbara | Kandy | -2.42 | 20.6 |
| Yatinuwara | Kandy | -1.65 | 20.2 |
| Kandy Four Gravets & Gangawata Korale | Kandy | -3.43 | 19.7 |
| Ukuwela | Matale | -1.64 | 19.4 |
| Harispattuwa | Kandy | -2.37 | 15.7 |
| Badulla | Badulla | -4.29 | 13.2 |

---

## Score Threshold Analysis

Proportion of MOH regions with ≥ 10 actual cases/100k among all regions with predicted risk score above a given threshold.

![Score Threshold vs High-Risk Proportion](images/precision_curve.png)

False positive rate (FPR) and false negative rate (FNR) for classifying regions as high-risk (≥ 10 cases/100k) at each threshold.

![FPR and FNR vs Threshold](images/fpr_fnr_curve.png)

ROC curve with AUC = 0.4224.

![ROC Curve](images/roc_curve.png)

---

## Forward-Looking Forecasts

Dengue weather-risk scores projected 2 and 4 weeks ahead, using the same lagged meteorological predictors applied to already-recorded historical weather.  All three maps (current + forecasts) share an identical colour scale so regional risk levels are directly comparable.

### 2-Week Forecast (11 January 2027)

![2-Week Forecast Risk Map](images/forecast_map_2w.png)

### 4-Week Forecast (25 January 2027)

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
