# Workflow and Code

Run the scripts in numbered order. Each step reads from `Master_raw/` or an earlier step's `Outputs/` folder and writes to `Outputs/`.

```
01 GEE shoreline extraction  ---> 01b scene metadata ---> 02 sensor summaries
        |
        v
03 EOT20 tides  +  04 SRTM slope  --->  05 DSAS uncertainty
                                              |
                                              v
                                   DSAS run (ArcGIS, 30 m transects)
                                              |
                                              v
                              06 GLORYS12V1 attribution to transects
                                              |
                                              v
                    07a QC  --->  07b spatial structure and predictors
                                         |
                                         v
                                07c GLORYS cell sensitivity
                                              |
                       08 site validation     09 map figures
```

## 01_GEE_Shoreline_Extraction_2000_2024.js

- **Platform:** Google Earth Engine Code Editor
- **Inputs:** Landsat Collection 2 surface reflectance, study area geometry
- **Main steps:** cloud masking; annual multi-sensor composites; Landsat 7 SLC-off gap filling; AWEI computation; water/land threshold by Otsu with Canny edge sampling and a validated floor; vectorisation of the land-water boundary; removal of inland water bodies and islands below size thresholds
- **Outputs:** annual shorelines, exported to `Master_raw/Satellite_Coastlines_GEE/Shorelines_2000_2024/`
- **Details:** [Methods: Shoreline Extraction](Methods-Shoreline-Extraction)

## 01b_GEE_Export_Scene_Metadata.js

- **Platform:** Google Earth Engine
- **Purpose:** exports the ID, date, time, sensor, cloud cover and geometric accuracy of every scene used
- **Outputs:** `Master_raw/Satellite_Coastlines_GEE/Sensor log/scene_metadata_full_2000_2024.csv`

## 02_Landsat_Scene_Metadata.ipynb

- **Inputs:** scene metadata CSV, compiled sensor log
- **Outputs:** `Outputs/Landsat_sensor_summary/` (scenes per year, sensor composition by year, geometric RMSE by year)
- **Feeds:** Figure S2, Tables S1 and S2, positional uncertainty in step 05

## 03_EOT20_Tidal_Uncertainty.ipynb

- **Inputs:** EOT20 constituents, scene acquisition times, Mombasa tide gauge
- **Main steps:** predict tide height at each scene time with pyTMD; validate EOT20 against the gauge (harmonic analysis with UTide); summarise annual tidal stage spread
- **Outputs:** `Outputs/EOT20_PMSL_tide/`, Table A1
- **Details:** [Methods: Uncertainty](Methods-Uncertainty)

## 04_SRTM_Coastal_DEM_and_Slope.ipynb

- **Inputs:** SRTM 30 m DEM
- **Outputs:** coastal DEM and slope rasters in WGS 84 and UTM 37S, overview figures in `Outputs/Elevation_slope/`
- **Feeds:** conversion of vertical tidal error to horizontal shoreline error

## 05_DSAS_Shoreline_Uncertainty.ipynb

- **Inputs:** annual shorelines, geometric RMSE (02), tidal stage (03), slope (04)
- **Main steps:** profile adequacy diagnostic at 90 m; annual error matrix combining georeferencing, pixel and tidal terms; uncertainty field attached to each shoreline for DSAS
- **Outputs:** `Outputs/DSAS_Uncertainty/`, Table A2

## DSAS run (external)

- **Software:** USGS DSAS within ArcGIS
- **Inputs:** `ke_shorelines_2000_2024_DSAS_READY` and `ke_transects_30mtr.gpkg`
- **Outputs:** transect rates with uncertainty (`Master_raw/Transect_rates/ke_30mtr_transects_dsas_uncy.gpkg`)
- **Details:** [Methods: Shoreline Change (DSAS)](Methods-Shoreline-Change-DSAS)

## 06_GLORYS12V1_Predictors_and_Attribution.ipynb

- **Inputs:** GLORYS12V1 `zos` monthly 1995-2025, DSAS transects
- **Main steps:** extract coastal ocean pixels; compute sea level predictors (for example mean level, trend and variability); assign each transect to a GLORYS cell through reference points, with QC of midpoint exceptions
- **Outputs:** `Outputs/GLORYS_attribution/`, Tables B1 and B2, Figure S4

## 07a_Geostatistics_Data_Preparation_QC.ipynb

- **Purpose:** checks transect completeness, audits placeholder values in original DSAS regression outputs, applies outlier screening, and writes the verified analysis table
- **Outputs:** `Outputs/Geostatistics/Transect_Level/`

## 07b_Spatial_Structure_and_Predictors.ipynb

- **Purpose:** Global Moran's I with neighbour sensitivity, LISA clusters, correlations, OLS with residual Moran's I, spatial lag model and GWR
- **Outputs:** `Outputs/Erosion_Geostats_summary/`, `Outputs/Tables/Text_statistics/`, Figures 6 to 8

## 07c_GLORYS_Cell_Sensitivity.ipynb

- **Purpose:** repeats the analysis at the level of the 47 GLORYS cells to test robustness (stages 14 to 22: weights, sparse cells, leave-one-cell-out, local Moran FDR, correlation stability, OLS diagnostics, HC3 errors, VIF, null assumptions, component decomposition)
- **Outputs:** `Outputs/Geostatistics/GLORYS_Cell_Level/`
- **Details:** [Methods: Spatial Statistics](Methods-Spatial-Statistics) and [Methods: Sea Level Attribution and Regression](Methods-Sea-Level-Attribution-and-Regression)

## 08_Site_Validation.ipynb

- **Inputs:** field survey sites, DSAS transects
- **Outputs:** `Outputs/Site_validation/` (report, confusion matrix, recall and precision, bootstrap confidence intervals, sensitivity), Tables S3 to S5
- **Details:** [Methods: Site Validation](Methods-Site-Validation)

## 09_Shoreline_Maps_Figures_4_5.ipynb

- **Outputs:** Figure 4 (shorelines, baseline and transects) and Figure 5 (net shoreline movement map and profile)
