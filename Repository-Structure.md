# Repository Structure

The repository has four top-level folders. Raw inputs live in `Master_raw`, all derived results in `Outputs`, processing logic in `codes`, and the manuscript files in `Manuscript`.

```
kenya-shoreline-change-2000-2024/
|-- codes/                  Scripts and notebooks (run in numbered order)
|-- Manuscript/             Manuscript and reviewer response files (not on GitHub, see below)
|-- Master_raw/             Raw and lightly prepared input data
`-- Outputs/                Every derived dataset, table and figure
```

Files with the extensions `.docx`, `.pdf`, `.nc`, `.tif` and `.tiff` are excluded from GitHub through `.gitignore`. Folders that would otherwise be empty contain a `.gitkeep` placeholder so the structure is preserved. See [Data Not in This Repository](Data-Not-in-This-Repository).

## `codes/`

| File | Platform | Purpose |
|---|---|---|
| `01_GEE_Shoreline_Extraction_2000_2024.js` | Google Earth Engine | Annual Landsat composites, AWEI water index, thresholding, shoreline vectorisation |
| `01b_GEE_Export_Scene_Metadata.js` | Google Earth Engine | Exports metadata for every Landsat scene used |
| `02_Landsat_Scene_Metadata.ipynb` | Python | Summarises scenes per year, sensor composition and geometric RMSE |
| `03_EOT20_Tidal_Uncertainty.ipynb` | Python | Tide height at image acquisition times, validation against Mombasa gauge |
| `04_SRTM_Coastal_DEM_and_Slope.ipynb` | Python | Coastal elevation and slope from SRTM 30 m |
| `05_DSAS_Shoreline_Uncertainty.ipynb` | Python | Annual uncertainty matrix and DSAS-ready shorelines |
| `06_GLORYS12V1_Predictors_and_Attribution.ipynb` | Python | Sea level predictors and transect attribution |
| `07a_Geostatistics_Data_Preparation_QC.ipynb` | Python | Quality control of transect results before statistics |
| `07b_Spatial_Structure_and_Predictors.ipynb` | Python | Moran's I, LISA, correlation and regression models |
| `07c_GLORYS_Cell_Sensitivity.ipynb` | Python | Cell-level sensitivity analysis (stages 14 to 22) |
| `08_Site_Validation.ipynb` | Python | Agreement between field and DSAS classes |
| `09_Shoreline_Maps_Figures_4_5.ipynb` | Python | Map figures 4 and 5 |
| `README.md` | | Short guide to the code folder |

Details: [Workflow and Code](Workflow-and-Code).

## `Manuscript/`

| Subfolder | Contents |
|---|---|
| `Author_inputs/` | Co-author edits and comments on the reviewed manuscript and the response to reviewers |
| `Frontiers_submission/` | Final revised manuscript (tracked and clean), PDF, Supplementary Material and Response to Reviewers |

These are Word and PDF files and are therefore kept locally only.

## `Master_raw/`

| Subfolder | Contents |
|---|---|
| `DSAS_inputs/` | Shorelines 2000-2024 in UTM 37S and 30 m transects (`ke_transects_30mtr.gpkg`) |
| `EOT20_tides/` | EOT20 ocean and load tide constituents (`.nc`, not on GitHub), README and pyTMD model folder |
| `Figures/` | Copies of manuscript figures |
| `Ground_surveys/` | Coastal erosion field survey points (`coastal_erosion_82sites.shp`) |
| `Satellite_Coastlines_GEE/Sensor log/` | Scene metadata, compiled sensor log and AWEI QC histograms |
| `Satellite_Coastlines_GEE/Shorelines_2000_2024/` | Baseline and merged annual shorelines exported from GEE |
| `Sea_Surface_height/` | GLORYS12V1 sea surface height for Kenya 1995-2025 (`.nc`, not on GitHub) and QC reports |
| `Sensor_log/` | Compiled sensor log workbook |
| `Study_zones/` | GADM 4.1 boundaries and the study zone layer |
| `Tide_Gauge_PSMSL/` | Mombasa hourly sea level data |
| `Transect_rates/` | DSAS transect results with uncertainty and GLORYS attribution, plus site-based survey table |

## `Outputs/`

| Subfolder | Contents |
|---|---|
| `DSAS_Uncertainty/` | Profile adequacy diagnostics, annual error matrix, DSAS-ready shorelines |
| `Elevation_slope/` | SRTM DEM and slope rasters (`.tif`, not on GitHub) and overview PNGs |
| `EOT20_PMSL_tide/` | EOT20 validation summary, scene times, UTide input |
| `Erosion_Geostats_summary/A_Shoreline/` | Transect and zone summaries, WLR 90% CI classes |
| `Erosion_Geostats_summary/A_Shoreline/Geostatistics/` | Global Moran's I, LISA results, cluster maps |
| `Erosion_Geostats_summary/B_GLORYS_Cell/` | Cell-level geostatistical input |
| `Figures/` | Final manuscript figures (older versions in `zold/`) |
| `Geostatistics/GLORYS_Cell_Level/` | Stage 14 to 22 sensitivity outputs for the 47 GLORYS cells |
| `Geostatistics/Transect_Level/` | Transect QC and WLR QC by zone |
| `GLORYS_attribution/` | Monthly coastal pixel series and attributed transects |
| `Landsat_sensor_summary/` | Scene counts, sensor composition, geometric RMSE |
| `Site_validation/` | Validation report, figures and step tables |
| `Tables/` | Final manuscript and supplementary tables (CSV) |
| `Tables/Text_statistics/` | Statistics quoted in Results sections 4.2.1 to 4.2.6 |
