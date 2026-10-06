# Methods: Sea Level Attribution and Regression

Scripts: `06_GLORYS12V1_Predictors_and_Attribution.ipynb`, `07a`, `07b`, `07c`. Manuscript Sections 3.2, 3.3 and 4.2.3 to 4.2.5; Supplementary Method S1 Part B; Tables B1 and B2; Figures 8 and S4.

## 1. Data (Table B1)

| Item | Specification |
|---|---|
| Product / dataset | `GLOBAL_MULTIYEAR_PHY_001_030` / `cmems_mod_glo_phy_my_0.083deg_P1M-m` |
| DOI | 10.48670/moi-00021 |
| Variable | `zos`, sea surface height above geoid (m) |
| Period | January 1995 to December 2025, 372 monthly fields |
| Grid | 1/12° (about 9 km), geographic |
| Kenya subset | 27 × 32 grid positions; 474 valid ocean cells |

GLORYS12V1 is an eddy-resolving NEMO reanalysis that assimilates satellite and in situ observations; it is model-based rather than an independent measurement in every cell.

## 2. Predictors (per native cell, no interpolation)

Processing continued only if all 372 months were present and in order. Monthly values were averaged to annual means.

| Predictor | Definition | Units |
|---|---|---|
| Sea level trend | OLS slope of annual mean SSH against year: `SL_Trend = 1000 × beta` | mm/yr |
| Sea level variability | SD of detrended annual residuals: `SD[SSH(t) - (alpha + beta t)]` | m |

## 3. Attribution to transects (Table B2)

Cell polygons were rebuilt from grid centres (edges halfway between centres) with a `Pixel_ID` of the form `R###_C###`.

| Step | Transects | % |
|---|---|---|
| Midpoint within a valid cell | 12,102 | 97.17 |
| Offshore start point within a valid cell | 208 | 1.67 |
| Nearest valid cell (provisional) | 145 | 1.16 |
| **Total** | **12,455** | **100** |

All 145 nearest-cell cases resolved to cell `R028_C022` (at most 3.759 km from its boundary) and are kept as a flagged sensitivity class. Transects fall in **47 coastal cells**, holding 3 to 555 valid transects each (median 297).

QC: 372 months complete; 12,455 records preserved after every join; no missing predictors; 47 × 372 = 17,484 monthly records with no gaps or duplicates.

## 4. Avoiding pseudo-replication

Because predictors are constant within each cell, WLR was aggregated to **one value per cell** (mean and median, with SD and count). Inference uses 47 independent units rather than 12,455 transects sharing the same predictor values. Each predictor summarises 1995-2025, so its relationship with 2000-2024 WLR is a **cross-sectional spatial association**, not a temporal or causal test.

## 5. Results

### Correlation and OLS (four models)

| Response | Predictor | R² | p |
|---|---|---|---|
| Mean WLR | Sea level trend | 0.0014 | 0.805 |
| Mean WLR | Sea level variability | 0.0283 | 0.259 |
| Median WLR | Sea level trend | 0.0085 | 0.537 |
| Median WLR | Sea level variability | 0.0000 | 0.977 |

All Pearson tests p > 0.25; all Spearman tests p > 0.14. Residual Moran's I (k = 4): trend I = -0.009 (p = 0.404); variability I = -0.062 (p = 0.306); consistent at k = 2 and k = 6. Figure 8.

### Spatial Lag Model (k = 4)

| Predictor | ρ (p) | β (p) | Pseudo-R² |
|---|---|---|---|
| Sea level trend | -0.023 (0.912) | 1.624 (0.803) | 0.002 |
| Sea level variability | -0.127 (0.563) | -998.820 (0.178) | 0.039 |

Pseudo-R² is not directly comparable with OLS or GWR R².

### Geographically Weighted Regression

Cell centroids, spherical distances, adaptive bisquare kernel, bandwidth by AICc (mgwr): **46 of 47 cells** for both models, close to a global fit.

| Predictor | R² | Adjusted R² | Local coefficients | Sign split |
|---|---|---|---|---|
| Sea level trend | 0.053 | -0.026 | -4.56 to +9.52 (median -1.17) | 31 negative, 16 positive |
| Sea level variability | 0.045 | -0.027 | -671.75 to +492.95 (median -389.21) | 40 negative, 7 positive |

### Interpretation

Neither sea level trend nor interannual variability shows a detectable association with shoreline change at the native support of the predictors (OLS R² ≤ 0.028, p ≥ 0.26; SLM not significant; GWR adjusted R² < 0). This does not exclude sea level effects at finer scales or over longer periods, but at the scales resolved, shoreline change is more plausibly linked to local geomorphic and human factors.

## Output files

`Section_4.2.3_Correlations.csv`, `Section_4.2.3_OLS_results.csv`, `Section_4.2.3_OLS_residual_Morans_I.csv`, `Section_4.2.4_Spatial_lag_model.csv`, `Section_4.2.5_GWR.csv`; cell-level diagnostics `stage21*` (correlation stability) and `stage22*` (OLS coefficients, heteroskedasticity and normality, Cook's distance, leave-one-cell-out, VIF, HC3, null assumptions, component decomposition).

## Limitations

- About 9 km GLORYS cells versus 30 m transects: sub-grid sea level variability cannot be represented.
- The 1995-2025 predictor window is wider than the 2000-2024 shoreline period.
- Gridded sea level products carry about 10 cm uncertainty near the coast and tend to underestimate tide-gauge anomalies.
