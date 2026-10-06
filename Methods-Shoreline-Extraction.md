# Methods: Shoreline Extraction

Script: `codes/01_GEE_Shoreline_Extraction_2000_2024.js` (Google Earth Engine)

## 1. Image collection

Landsat Collection 2 Level-2 surface reflectance scenes covering the Kenyan coast were gathered for each year from 2000 to 2024, combining all Landsat sensors available in that year (Landsat 7 ETM+, Landsat 8 OLI and, from 2021, Landsat 9 OLI-2, alongside any earlier sensors listed in Table S2). Bands were harmonised to common names across sensors. The scenes used are listed in `scene_metadata_full_2000_2024.csv`.

## 2. Cloud and quality masking

Clouds, cloud shadows and saturated pixels were removed using the Collection 2 QA_PIXEL and QA_RADSAT bands before compositing.

## 3. Annual compositing and Landsat 7 SLC-off gap filling

A single annual composite was produced per year. After the Landsat 7 Scan Line Corrector failure on 31 May 2003, Landsat 7 images contain data gaps. Where Landsat 7 supplied 50% or more of a year's scenes after that date, a post-composite focal mean was applied to fill the remaining stripes. The `gap_filled` field in the sensor log records which years received this treatment.

## 4. Automated Water Extraction Index (AWEI)

Water was separated from land using AWEI, which suppresses shadow and dark built-up surfaces that often confuse simpler indices along coasts.

## 5. Threshold selection

For each year an AWEI threshold was computed using Otsu's method applied to pixels sampled near Canny-detected edges, so that the threshold reflects the land-water transition rather than the whole scene. A validated floor of -0.2 was retained to prevent unrealistic thresholds in years with unbalanced histograms. Annual thresholds are reported in Table S1 (`otsu_threshold`), and QC histograms for 2015 are in `Sensor log/QC_2015_AWEI_*.csv`.

## 6. Vectorisation and cleaning

The land-water boundary was converted to lines. Inland water bodies and small islands below the area thresholds stated in the manuscript were removed, leaving the open-coast shoreline for each year.

## 7. Outputs

| File | Description |
|---|---|
| `merged_coastlines_2000_2024_v2.shp` | All annual shorelines in one layer (final version) |
| `baseline_coastal_v2.shp` | Baseline used for transect casting |
| `Shorelines_2000_2024.zip` | Archive of annual shorelines |
| `DSAS_inputs/ke_shorelines_2000_2024_UTM37S.shp` | Shorelines projected to UTM 37S for DSAS |

## Sensor log data dictionary (key fields)

| Field | Meaning |
|---|---|
| `scene_count` | Total scenes contributing to the year's composite |
| `l7_count`, `l8_count`, `l9_count` | Scenes per sensor |
| `l7_share_of_scenes` | Landsat 7 share of scenes, used for the gap-fill rule |
| `gap_filled` | Whether the SLC-off focal mean was applied |
| `otsu_threshold` | AWEI threshold used that year |
