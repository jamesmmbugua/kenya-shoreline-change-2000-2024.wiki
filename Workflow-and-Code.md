# Workflow and Code

Run the scripts in numbered order. Each step reads from `Master_raw/` or an earlier step's outputs and writes to `Outputs/`.

```
01 GEE shoreline extraction ---> 01b scene metadata ---> 02 sensor summaries (RMSE_y)
        |
        v
03 EOT20 tidal uncertainty (U_eta)  +  04 SRTM slope
                         |
                         v
        05 DSAS uncertainty (U_tide, DSAS_uncy)
                         |
                         v
        DSAS v6.2.86 (ArcGIS Pro): 12,455 transects at 30 m
                         |
                         v
        06 GLORYS12V1 predictors and attribution (47 cells)
                         |
                         v
        07a QC and aggregation ---> 07b Moran's I, LISA, OLS, SLM, GWR
                                           |
                                           v
                                  07c cell-level sensitivity
                         |
          08 site validation        09 map figures
```

## Script names used in the Supplementary Material

| Repository file | Name in Supplementary Material |
|---|---|
| `01_GEE_Shoreline_Extraction_2000_2024.js` | `GEE_Shoreline_Extraction_2000_2024.js` |
| `01b_GEE_Export_Scene_Metadata.js`, `02_Landsat_Scene_Metadata.ipynb` | `export_scene_metadata_full.js`, `Inspect_Scene_Metadata.ipynb` |
| `03_EOT20_Tidal_Uncertainty.ipynb` | `01_EOT20_Tidal_Uncertainty_extraction.ipynb` |
| `04_SRTM_Coastal_DEM_and_Slope.ipynb` | `02_SRTM_Slope_Development_and_Transect_Extraction.ipynb` |
| `05_DSAS_Shoreline_Uncertainty.ipynb` | `DSAS_Uncertainty_Production.ipynb` |
| `06_GLORYS12V1_Predictors_and_Attribution.ipynb` | `3.2_Analysis_of_predictor_variables GLORYS12V1_Kenya_Data.ipynb` |
| `07a`, `07b`, `07c` | Data preparation, Section 4.2 and Stage 14 geostatistics notebooks |
| `08_Site_Validation.ipynb` | `4.2.6_Site_validation.ipynb` |

## 01_GEE_Shoreline_Extraction_2000_2024.js
- **Inputs:** Landsat C2 L2 (Landsat 5, 7, 8, 9)
- **Steps:** QA masking; scaling; annual median composites (January to December); conditional SLC-off gap fill; AWEI_nsh; edge-based Otsu threshold with -0.2 lower bound; connected-component and morphological filtering; `reduceToVectors()`
- **Outputs:** 25 annual shorelines, sensor log, 2015 AWEI QC histograms; Table S1, Figure S1
- **Details:** [Methods: Shoreline Extraction](Methods-Shoreline-Extraction)

## 01b_GEE_Export_Scene_Metadata.js and 02_Landsat_Scene_Metadata.ipynb
- **Outputs:** `scene_metadata_full_2000_2024.csv`; `Outputs/Landsat_sensor_summary/` including `year_geometric_rmse_majority_sensor.csv` (RMSE_y)
- **Feeds:** Table S2, Figure S2, total uncertainty

## 03_EOT20_Tidal_Uncertainty.ipynb
- **Inputs:** EOT20 (17 constituents), Mombasa gauge, scene timestamps
- **Steps:** gauge QC; EOT20 validation (84,034 paired hours; block bootstrap CIs); tide at each of 5,331 scene times; annual U_eta
- **Outputs:** `Outputs/EOT20_PMSL_tide/`, Table A1

## 04_SRTM_Coastal_DEM_and_Slope.ipynb
- **Outputs:** SRTM DEM and slope rasters (WGS 84 and UTM 37S), overview figures; Figure S3

## 05_DSAS_Shoreline_Uncertainty.ipynb
- **Steps:** sample SRTM along transects (15 m steps, ±90 m fit around each crossing); profile QC; U_tide per crossing; median per shoreline feature with same-year fallback; DSAS_uncy = √(RMSE_y² + U_tide²)
- **Outputs:** `Outputs/DSAS_Uncertainty/`, Table A2

## DSAS run (external)
- **Software:** USGS DSAS v6.2.86
- **Outputs:** `Master_raw/Transect_rates/ke_30mtr_transects_dsas_uncy.gpkg`
- **Details:** [Methods: Shoreline Change (DSAS)](Methods-Shoreline-Change-DSAS)

## 06_GLORYS12V1_Predictors_and_Attribution.ipynb
- **Steps:** completeness check (372 months); annual means; per-cell OLS trend and detrended SD; cell polygons; hierarchical attribution (midpoint, start point, nearest cell)
- **Outputs:** `Outputs/GLORYS_attribution/`, Tables B1 and B2, Figure S4

## 07a_Geostatistics_Data_Preparation_QC.ipynb
- **Steps:** exclude 3 sentinel records (12,452 valid WLR); flag 2,896 IQR outliers (retained); aggregate WLR per GLORYS cell (mean, median, SD, count)
- **Outputs:** `Outputs/Geostatistics/Transect_Level/`

## 07b_Spatial_Structure_and_Predictors.ipynb
- **Steps:** Global Moran's I (k = 2, 4, 6, 8); LISA; Pearson and Spearman; OLS with residual Moran's I; SLM; GWR
- **Outputs:** `Outputs/Erosion_Geostats_summary/`, `Outputs/Tables/Text_statistics/`, Figures 6 to 8

## 07c_GLORYS_Cell_Sensitivity.ipynb
- **Steps:** Queen and Rook contiguity, component structure, sparse cells, leave-one-cell-out, local Moran with FDR, OLS diagnostics, HC3, VIF
- **Outputs:** `Outputs/Geostatistics/GLORYS_Cell_Level/`

## 08_Site_Validation.ipynb
- **Steps:** match sites to transects within 150 m; confusion matrix; kappa; locality bootstrap; Jonckheere-Terpstra; sensitivity; Kruskal-Wallis; chi-square
- **Outputs:** `Outputs/Site_validation/`, Tables S3 to S5, Figures 9 and 10

## 09_Shoreline_Maps_Figures_4_5.ipynb
- **Outputs:** Figure 4 (shorelines, baseline, transects) and Figure 5 (NSM map and transect-ordered profile)
