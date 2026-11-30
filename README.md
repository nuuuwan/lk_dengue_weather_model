# lk_dengue_weather_model

Dengue outbreak weather-risk model for Sri Lanka MOH regions.

> 📖 **Methodology:** [README.methodology.md](README.methodology.md)

_Last updated: 30 November 2026 · 333 regions with model results._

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
| Kuruwita | LK-91 | 1.85 | 240.3 | 30.0 | 23.8 |
| Kiriella | LK-91 | 1.71 | 240.3 | 29.8 | 23.6 |
| Dehiovita | LK-92 | 1.69 | 241.9 | 29.8 | 23.5 |
| Sammanthurai | LK-52 | 1.61 | 50.6 | 36.1 | 25.8 |
| Kandawalai | LK-45 | 1.49 | 3.3 | 35.8 | 27.5 |
| Vavunathivu | LK-51 | 1.39 | 22.4 | 36.2 | 26.3 |
| Puthukkudiyiruppu | LK-44 | 1.35 | 8.0 | 36.0 | 26.9 |
| Kiran | LK-51 | 1.34 | 22.5 | 35.9 | 26.4 |
| Bingiriya | LK-61 | 1.32 | 102.0 | 32.2 | 26.1 |
| Lunugamvehera | LK-33 | 1.32 | 33.8 | 35.5 | 26.2 |
| Padukka | LK-11 | 1.31 | 224.4 | 29.2 | 23.7 |
| Pelmadulla | LK-91 | 1.30 | 235.5 | 29.1 | 23.3 |
| Mahaoya | LK-52 | 1.27 | 17.2 | 36.0 | 26.3 |
| Kataragama | LK-82 | 1.27 | 22.9 | 36.3 | 25.9 |
| Karaithivu | LK-52 | 1.26 | 51.3 | 34.4 | 26.2 |
| Ampara | LK-52 | 1.26 | 42.0 | 34.9 | 26.2 |
| Ninthavur | LK-52 | 1.26 | 51.3 | 34.4 | 26.2 |
| Lahugala | LK-52 | 1.26 | 16.6 | 36.1 | 26.2 |
| Ingiriya | LK-13 | 1.25 | 223.9 | 29.2 | 23.5 |
| Madurawala | LK-13 | 1.23 | 194.4 | 29.5 | 24.3 |

> **Note:** Risk scores are weather-only (composite z-score of lagged
> meteorological predictors). Full GLM-based dengue
> incidence prediction requires historical case data (not yet integrated).

---

## Model Validation

Composite weather-risk score vs reported cases/100k (333 regions with available case data).

| Metric | Value |
|---|---:|
| Pearson *r* | -0.0343 |
| Spearman ρ | 0.024 |
| *p*-value (Pearson) | 0.533 |
| Regions (*n*) | 333 |

![Predicted vs Actual Cases](images/correlation.png)

![Confusion Matrix](images/confusion_matrix.png)

![Confusion Map](images/confusion_map.png)

### Top 10 False Positives (high predicted risk, low actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Kuruwita | Ratnapura | 1.85 | 0.0 |
| Kiriella | Ratnapura | 1.71 | 0.0 |
| Dehiovita | Kegalle | 1.69 | 0.0 |
| Sammanthurai | Ampara | 1.61 | 0.0 |
| Kandawalai | Kilinochchi | 1.49 | 0.0 |
| Vavunathivu | Batticaloa | 1.39 | 0.0 |
| Puthukkudiyiruppu | Mullaitivu | 1.35 | 0.0 |
| Kiran | Batticaloa | 1.34 | 0.0 |
| Bingiriya | Kurunegala | 1.32 | 0.0 |
| Lunugamvehera | Hambantota | 1.32 | 0.0 |

### Top 10 False Negatives (low predicted risk, high actual cases)

| Region | District | Risk Score | Cases/100k |
|---|---|---:|---:|
| Thirukkovil | Ampara | 0.44 | 80.6 |
| Kundasale | Kandy | -1.66 | 34.0 |
| Udunuwara | Kandy | -2.37 | 21.2 |
| Menikhinna | Kandy | -1.83 | 20.8 |
| Pathadumbara | Kandy | -1.74 | 20.6 |
| Yatinuwara | Kandy | -1.75 | 20.2 |
| Kandy Four Gravets & Gangawata Korale | Kandy | -3.10 | 19.7 |
| Ukuwela | Matale | -1.43 | 19.4 |
| Harispattuwa | Kandy | -1.70 | 15.7 |
| Badulla | Badulla | -3.34 | 13.2 |

---

## Score Threshold Analysis

Proportion of MOH regions with ≥ 10 actual cases/100k among all regions with predicted risk score above a given threshold.

![Score Threshold vs High-Risk Proportion](images/precision_curve.png)

False positive rate (FPR) and false negative rate (FNR) for classifying regions as high-risk (≥ 10 cases/100k) at each threshold.

![FPR and FNR vs Threshold](images/fpr_fnr_curve.png)

ROC curve with AUC = 0.4837.

![ROC Curve](images/roc_curve.png)

---

## Forward-Looking Forecasts

Dengue weather-risk scores projected 2 and 4 weeks ahead, using the same lagged meteorological predictors applied to already-recorded historical weather.  All three maps (current + forecasts) share an identical colour scale so regional risk levels are directly comparable.

### 2-Week Forecast (14 December 2026)

![2-Week Forecast Risk Map](images/forecast_map_2w.png)

### 4-Week Forecast (28 December 2026)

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
