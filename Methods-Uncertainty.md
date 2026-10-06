# Methods: Positional Uncertainty

Scripts: `03_EOT20_Tidal_Uncertainty.ipynb`, `04_SRTM_Coastal_DEM_and_Slope.ipynb`, `05_DSAS_Shoreline_Uncertainty.ipynb`. Manuscript Section 2.2.2; Supplementary Method S1 Part A; Tables A1 and A2; Figure 3.

## Rationale

Each annual shoreline comes from a median composite of many scenes, so it has no single acquisition time or tide height. Instead of applying a tidal correction, EOT20 tide heights were predicted at the time of every contributing scene, and their spread was treated as vertical uncertainty. This was converted to a horizontal distance with the local cross-shore slope and combined with Landsat geometric error.

## 1. Tide model and validation

- **Model:** EOT20, 17 constituents (2N2, J1, K1, K2, M2, M4, MF, MM, N2, O1, P1, Q1, S1, S2, SA, SSA, T2), native grid 0.125°, run with pyTMD.
- **Gauge:** Mombasa (GLOSS 8, PSMSL 2183 Mombasa II), hourly UHSLC data in GESLA-2 format, 17 June 1986 to 31 December 1998, quality flag 1 only.
- The gauge lies outside the EOT20 ocean mask; the nearest valid cell is 12.02 km away, so a 20 km coastal extrapolation limit was used.
- Both series were centred on their own means because the gauge datum (PSMSL RLR) and EOT20 reference differ.
- Confidence intervals from a 48 h moving-block bootstrap (2,000 replicates).

**Table A1. EOT20 validation**

| Metric | Value | 95% CI |
|---|---|---|
| Paired hourly observations | 84,034 | |
| RMSE (m) | 0.080 | 0.078 to 0.082 |
| MAE (m) | 0.063 | 0.062 to 0.065 |
| Pearson r | 0.996 | 0.9954 to 0.9959 |
| R² | 0.991 | |
| Regression slope | 1.004 | |

## 2. Vertical tidal uncertainty

Tide was predicted at the gauge location for all contributing scene times. For year y:

```
U_eta,y = [ Q97.5(eta_y) - Q2.5(eta_y) ] / 2
```

U_eta ranged from **1.09 m (2006) to 1.34 m (2023)**. The same annual value was applied along the whole coast.

## 3. Cross-shore slope and horizontal conversion

- SRTM 30 m DEM sampled along the final DSAS transects (transect ends extended by 120 m for sampling only).
- Elevations every 15 m; straight line fitted over ±90 m around each shoreline crossing; the shoreline-facing (END-most) crossing kept per transect and year.
- 301,661 transect-year crossings; 253,849 with a sampled profile.
- Profile accepted if: at least 3 valid samples and 3 distinct elevations, elevation range above zero, R² ≥ 0.50, finite positive slope. **169,598 profiles (66.8%) passed.** No minimum-slope cut-off.

```
U_tide,i,y = |U_eta,y| / tan(beta_i,y)
```

## 4. Aggregation and total uncertainty

- Per shoreline feature, the median of accepted U_tide values was used (limits skew from very low slopes).
- Direct estimates for 805 of 1,263 shoreline features; the other 458 received the same-year median (flag `YEAR_MEDIAN_FALLBACK`).
- RMSE_y is the mean Collection 2 `GEOMETRIC_RMSE_MODEL` of the sensor contributing most scenes that year.

```
DSAS_uncy = sqrt( RMSE_y^2 + U_tide^2 )
```

The constant 15 m pixel-resolution term used in an earlier version was **dropped**, because U_tide is already a local, slope-dependent horizontal quantity.

DSAS weights each shoreline by `w = 1 / DSAS_uncy^2`.

## Table A2. Annual uncertainty summary

| Year | U_eta (m) | Shorelines with direct estimate | Median U_tide (m) | RMSE_y (m) | DSAS_uncy (m) |
|---|---|---|---|---|---|
| 2000 | 1.16 | 16 | 40.08 | 5.07 | 40.40 |
| 2001 | 1.25 | 24 | 56.01 | 4.95 | 56.22 |
| 2002 | 1.17 | 29 | 46.43 | 4.84 | 46.69 |
| 2003 | 1.19 | 38 | 52.45 | 5.00 | 52.69 |
| 2004 | 1.22 | 31 | 39.72 | 5.22 | 40.06 |
| 2005 | 1.24 | 31 | 51.39 | 5.03 | 51.64 |
| 2006 | 1.09 | 37 | 44.81 | 4.95 | 45.08 |
| 2007 | 1.18 | 33 | 46.19 | 5.44 | 46.51 |
| 2008 | 1.17 | 29 | 52.19 | 5.07 | 52.44 |
| 2009 | 1.24 | 35 | 53.59 | 4.93 | 53.81 |
| 2010 | 1.11 | 35 | 48.03 | 4.71 | 48.27 |
| 2011 | 1.23 | 43 | 46.51 | 4.85 | 46.76 |
| 2012 | 1.25 | 30 | 59.14 | 4.63 | 59.32 |
| 2013 | 1.21 | 34 | 53.25 | 7.26 | 53.74 |
| 2014 | 1.28 | 39 | 55.56 | 7.05 | 56.01 |
| 2015 | 1.24 | 32 | 50.07 | 4.75 | 50.30 |
| 2016 | 1.25 | 41 | 51.18 | 7.20 | 51.68 |
| 2017 | 1.24 | 28 | 54.81 | 4.73 | 55.01 |
| 2018 | 1.23 | 45 | 52.14 | 7.31 | 52.65 |
| 2019 | 1.28 | 38 | 67.57 | 7.26 | 67.96 |
| 2020 | 1.24 | 40 | 62.70 | 5.13 | 62.91 |
| 2021 | 1.21 | 24 | 54.30 | 7.62 | 54.83 |
| 2022 | 1.29 | 28 | 67.01 | 7.56 | 67.44 |
| 2023 | 1.34 | 20 | 56.77 | 7.68 | 57.29 |
| 2024 | 1.25 | 25 | 51.05 | 7.65 | 51.62 |

Total uncertainty ranges from about **40 m to 68 m per epoch**, dominated by the tidal term.

## Limitations

- U_eta derived at one location (Mombasa) and applied coastwide; along-coast differences in tidal range are not represented.
- EOT20 is astronomical tide only; wave setup, run-up, surge and other non-tidal effects are excluded.
- 30 m SRTM slopes describe coastal terrain around the shoreline rather than the intertidal beach face.
