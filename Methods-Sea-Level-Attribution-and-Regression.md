# Methods: Sea Level Attribution and Regression

Scripts: `06_GLORYS12V1_Predictors_and_Attribution.ipynb`, `07b_Spatial_Structure_and_Predictors.ipynb`, `07c_GLORYS_Cell_Sensitivity.ipynb`

## 1. Sea level data

GLORYS12V1 monthly sea surface height above geoid (`zos`), 1/12 degree, 1995-2025, subset to the Kenyan coast (Table B1). Coastal ocean pixels and their monthly series are stored in `Outputs/GLORYS_attribution/ke_GLORYS_coastal_pixels_monthly_1995_2025.csv`.

## 2. Predictors

For each coastal cell, sea level predictors are computed from the monthly series, for example mean sea level, linear trend and variability (standard deviation of anomalies). List the final predictors used here:

| Predictor | Definition | Units |
|---|---|---|
| `[PREDICTOR 1]` | | |
| `[PREDICTOR 2]` | | |

## 3. Attribution to transects

Each DSAS transect is linked to a GLORYS cell through a reference point. Where a transect midpoint fell on land or outside valid ocean cells, a documented exception rule was applied. QC reports:

- `Master_raw/Sea_Surface_height/GLORYS_DSAS_Reference_Point_QC.html`
- `Master_raw/Sea_Surface_height/GLORYS_DSAS_Midpoint_Exceptions_QC.html`
- Figure S4 and Table B2

## 4. Correlation

Pearson and Spearman correlations between WLR and each predictor, with influence diagnostics (stage 21a-b).

- `Section_4.2.3_Correlations.csv`, `stage21a_*`, `stage21b_*`

## 5. Ordinary Least Squares (OLS)

OLS regression of mean WLR on sea level predictors (Figure 8), with diagnostics:

| Diagnostic | Output |
|---|---|
| Coefficients and fit | `stage22a_ols_coefficients.csv`, `stage22a_ols_model_fit.csv`, `Section_4.2.3_OLS_results.csv` |
| Heteroskedasticity and normality | `stage22b_heteroskedasticity_normality.csv` |
| Influence (Cook's distance) | `stage22b_influence_*`, `stage22b_largest_cooks_distance.csv` |
| Residual spatial autocorrelation | `stage22b_residual_moran.csv`, `Section_4.2.3_OLS_residual_Morans_I.csv` |
| Leave-one-cell-out stability | `stage22c_*` |
| Multicollinearity (VIF) | `stage22d_combined_model_vif.csv` |
| Robust (HC3) standard errors | `stage22d_conventional_vs_hc3.csv`, `stage22d_hc3_slope_summary.csv` |
| Null assumption and rook sensitivity | `stage22e_*` |
| Component variance decomposition | `stage22f_*` |

## 6. Spatial lag model

Where OLS residuals were spatially autocorrelated, a spatial lag model accounted for dependence between neighbouring units. Results: `Section_4.2.4_Spatial_lag_model.csv`.

## 7. Geographically Weighted Regression (GWR)

GWR allows the sea level relationship to vary along the coast, testing whether it is stronger locally than coastwide. Results: `Section_4.2.5_GWR.csv`.

## Interpretation (under review)

The coastwide association between sea level variability and shoreline change is weak, but the local models indicate that sea level variability is a significant driver at particular sites. Other drivers discussed in the manuscript (sediment supply, river regulation, mangrove loss, coastal structures, reefs and development) were not statistically tested in this study.
