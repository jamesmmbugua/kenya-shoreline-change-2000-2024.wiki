# Repository Structure

```
kenya-shoreline-change-2000-2024/
|-- codes/          Scripts and notebooks (run in numbered order)
|-- Manuscript/     Manuscript and reviewer response files (kept locally, not on GitHub)
|-- Master_raw/     Raw and lightly prepared input data
`-- Outputs/        Derived datasets, tables and figures
```

Files with the extensions `.docx`, `.doc`, `.pdf`, `.nc`, `.tif` and `.tiff` are excluded through `.gitignore`. Folders that would otherwise be empty hold a `.gitkeep` placeholder. See [Data Not in This Repository](Data-Not-in-This-Repository).

## `codes/`

| File | Platform | Purpose |
|---|---|---|
| `01_GEE_Shoreline_Extraction_2000_2024.js` | Google Earth Engine | Annual composites, AWEI, edge-based Otsu threshold, size filtering, shoreline vectors |
| `01b_GEE_Export_Scene_Metadata.js` | Google Earth Engine | Per-scene metadata (product ID, time, cloud cover, geometric RMSE) |
| `02_Landsat_Scene_Metadata.ipynb` | Python | Scenes per year, sensor composition, annual geometric RMSE |
| `03_EOT20_Tidal_Uncertainty.ipynb` | Python | Gauge QC, EOT20 validation, annual vertical tidal uncertainty |
| `04_SRTM_Coastal_DEM_and_Slope.ipynb` | Python | SRTM clipping, reprojection and slope surfaces |
| `05_DSAS_Shoreline_Uncertainty.ipynb` | Python | Slope profiles, horizontal tidal uncertainty, DSAS weighting field |
| `06_GLORYS12V1_Predictors_and_Attribution.ipynb` | Python | Sea level predictors and native-cell transect attribution |
| `07a_Geostatistics_Data_Preparation_QC.ipynb` | Python | WLR quality control and cell aggregation |
| `07b_Spatial_Structure_and_Predictors.ipynb` | Python | Moran's I, LISA, correlation, OLS, SLM, GWR |
| `07c_GLORYS_Cell_Sensitivity.ipynb` | Python | Cell-level weights and robustness checks (stages 14 to 22) |
| `08_Site_Validation.ipynb` | Python | Field to DSAS matching, agreement and sensitivity |
| `09_Shoreline_Maps_Figures_4_5.ipynb` | Python | Figures 4 and 5 |
| `README.md` | | Guide to the code folder |

The Supplementary Material refers to some notebooks by earlier names; see the mapping in [Workflow and Code](Workflow-and-Code).

## `Manuscript/` (local only)

| Subfolder | Contents |
|---|---|
| `Author_inputs/` | Co-author edits (KOE, OO) on the reviewed manuscript and the response to reviewers |
| `Frontiers_submission/` | Revised manuscript (tracked and clean, 5 Oct 2026), PDF, Supplementary Material, Response to Reviewers |

## `Master_raw/`

| Subfolder | Contents |
|---|---|
| `DSAS_inputs/` | Shorelines 2000-2024 in UTM 37S; 30 m transects (`ke_transects_30mtr.gpkg`) |
| `EOT20_tides/` | 17 EOT20 ocean and load tide constituents (`.nc`, local only) and pyTMD layout |
| `Figures/` | Copies of manuscript figures |
| `Ground_surveys/` | Field survey points (`coastal_erosion_82sites.shp`) |
| `Satellite_Coastlines_GEE/Sensor log/` | Scene metadata, compiled sensor log, 2015 AWEI QC histograms |
| `Satellite_Coastlines_GEE/Shorelines_2000_2024/` | Baseline and merged annual shorelines (final: `merged_coastlines_2000_2024_v2`) |
| `Sea_Surface_height/` | GLORYS12V1 `zos` 1995-2025 (`.nc`, local only), predictor notebook, attribution QC reports |
| `Sensor_log/` | Compiled sensor log workbook |
| `Study_zones/` | GADM 4.1 boundaries and the three study zones |
| `Tide_Gauge_PSMSL/` | Mombasa hourly sea level (CSV) and raw GESLA-format data |
| `Transect_rates/` | DSAS rates with uncertainty, GLORYS attribution, Survey123 export |

## `Outputs/`

| Subfolder | Contents |
|---|---|
| `DSAS_Uncertainty/` | Profile adequacy diagnostics (90 m), annual error matrix, DSAS-ready shorelines |
| `Elevation_slope/` | SRTM DEM and slope rasters (`.tif`, local only) and overview PNGs |
| `EOT20_PMSL_tide/` | EOT20 validation summary, scene times, vertical tide input |
| `Erosion_Geostats_summary/A_Shoreline/` | Transect and zone summaries, WLR 90% CI classes |
| `Erosion_Geostats_summary/A_Shoreline/Geostatistics/` | Global Moran's I, LISA results and maps |
| `Erosion_Geostats_summary/B_GLORYS_Cell/` | Cell-level geostatistical input |
| `Figures/` | Final figures (earlier versions in `zold/`) |
| `Geostatistics/GLORYS_Cell_Level/` | Weights, audits and stage 14 to 22 outputs for the 47 cells |
| `Geostatistics/Transect_Level/` | Transect QC and placeholder audit |
| `GLORYS_attribution/` | Monthly coastal pixel series and attributed transects |
| `Landsat_sensor_summary/` | Scene counts, sensor composition, geometric RMSE |
| `Site_validation/` | Validation report, figures and step tables |
| `Tables/` | Manuscript and supplementary tables (CSV) |
| `Tables/Text_statistics/` | Statistics quoted in Results Sections 4.2.1 to 4.2.6 |
