# Methods: Shoreline Change (DSAS)

Software: USGS Digital Shoreline Analysis System (DSAS) in ArcGIS. Record the exact DSAS and ArcGIS versions here: `[DSAS VERSION]`, `[ARCGIS VERSION]`.

## Inputs

| Input | File |
|---|---|
| Shorelines with uncertainty | `Outputs/DSAS_Uncertainty/ke_shorelines_2000_2024_DSAS_READY.shp` |
| Baseline | `Master_raw/Satellite_Coastlines_GEE/Shorelines_2000_2024/baseline_coastal_v2.shp` |
| Transects | `Master_raw/DSAS_inputs/ke_transects_30mtr.gpkg` |

## Transect settings

| Setting | Value |
|---|---|
| Transect spacing | 30 m |
| Transect length | `[LENGTH] m` |
| Smoothing distance | `[VALUE] m` |
| Intersection rule | `[closest / farthest]` |
| Confidence interval | 90% |
| Uncertainty field | `uncertainty` (from step 05) |

Over 14,000 transects cover the coast.

## Change statistics

| Statistic | Meaning | Used for |
|---|---|---|
| NSM (Net Shoreline Movement) | Distance between the oldest and youngest shoreline, in metres | Figure 5, Table 1 |
| EPR (End Point Rate) | NSM divided by the time between them, in m/yr | Supporting |
| WLR (Weighted Linear Regression rate) | Regression slope through all shorelines, weighted by the inverse of their uncertainty, in m/yr | Primary rate for all statistics |
| WCI90 | 90% confidence interval of WLR | Classification of change |

## Classification of change

Each transect is classified by whether its WLR 90% confidence interval lies wholly below zero (erosion), wholly above zero (accretion), or overlaps zero (no statistically detectable change). Results:

- Per transect: `Outputs/Erosion_Geostats_summary/A_Shoreline/WLR_90CI_classification_by_transect.csv`
- Per zone: `WLR_90CI_classification_by_zone.csv`
- Coastwide: `WLR_90CI_classification_coastwide.csv`
- Manuscript tables: Table 1 (national) and Table 2 (zonal)

## Quality control

`07a_Geostatistics_Data_Preparation_QC.ipynb` audits placeholder values in raw DSAS regression output (`original_DSAS_regression_placeholder_audit.csv`), screens outliers using the 1.5 x IQR rule, and records the number of transects removed. The verified table is `Outputs/Geostatistics/Transect_Level/transect_analysis_QC_verified.csv`.

> Record the number of transects removed by IQR filtering here: `[N REMOVED]`.
