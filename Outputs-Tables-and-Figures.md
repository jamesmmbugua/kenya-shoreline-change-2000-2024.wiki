# Outputs, Tables and Figures

## Main figures

| Figure | Caption (short) | File | Produced by |
|---|---|---|---|
| 1 | Study area: zones, lithology, shelf and reefs | `Outputs/Figures/figure 1 study area.jpg` | GIS layout |
| 2 | Schematic of the methodological framework | `[ADD FILE]` | Diagram |
| 3 | Annual positional uncertainty components 2000-2024 | `Outputs/Figures/zold/Figure_3_Shoreline_positional_uncertainty_2000_2024.png` | `05` |
| 4 | Shorelines, baseline and transects | `Figure 4_Transects.jpg` | `09` |
| 5 | NSM map and transect-ordered profile | `Figure_5_DSAS_NSM.jpg` | `09` |
| 6 | Global Moran's I scatter for WLR (k = 4) | `Figure_6_Global_Morans_I_WLR_scatter.jpg` | `07b` |
| 7a | LISA cluster map | `Erosion_Geostats_summary/.../Transect_LISA_Cluster_Map.*` | `07b` |
| 7b | LISA clusters by zone (%) | `Figure_7_LISA_clusters_by_zone.jpg` | `07b` |
| 8 | Mean WLR vs GLORYS sea level trend and variability (47 cells) | `Figure_8_OLS_mean_WLR_vs_GLORYS_sea_level.jpg` | `07b` |
| 9 | Site categories by zone | `Site_validation/figures/fig9_site_categories_by_zone.png` | `08` |
| 10 | Beach width by category | `Site_validation/figures/fig10_beach_width_by_category.png` | `08` |

## Supplementary figures

| Figure | Caption (short) | File | Produced by |
|---|---|---|---|
| S1 | Effect of the threshold lower bound, 2015 | `[ADD FILE]`; data in `Sensor log/QC_2015_AWEI_*.csv` | `01` |
| S2 | Sensor composition of annual composites | `Figure_S2_Landsat_sensor_composition.jpg` | `02` |
| S3 | SRTM 30 m elevation and slope | `Outputs/Figures/zold/Figure_S3_SRTM_elevation_and_slope.png` | `04` |
| S4 | GLORYS12V1 grid and transect reference points | `Figure_S4_GLORYS_grid_and_transect_reference_points.jpg` | `06` |

## Tables

| Table | Title | File |
|---|---|---|
| 1 | National shoreline change summary | `Outputs/Tables/Table_1_National_shoreline_change_summary.csv` |
| 2 | Zonal statistics and WLR 90% CI classes | `Table_2_Zonal_shoreline_change_and_WLR_90CI_classes.csv` |
| A1 | EOT20 validation against Mombasa gauge | `Table_A1_EOT20_validation_Mombasa.csv` |
| A2 | Annual tidal and total positional uncertainty | `Table_A2_Annual_tidal_and_total_shoreline_uncertainty.csv` |
| B1 | GLORYS12V1 product and subset | `Table_B1_GLORYS12V1_product_and_subset.csv` |
| B2 | Transect attribution to native cells | `Table_B2_GLORYS12V1_transect_attribution.csv` |
| S1 | Annual sensor composition, gap fill, thresholds | `Table_S1_Annual_Landsat_sensor_composition_and_thresholds.csv` |
| S2 | Sensors, bands and scene counts | `Table_S2_Landsat_sensors_bands_and_scene_counts.csv` |
| S3 | Field vs DSAS confusion matrix | `Table_S3_Field_vs_DSAS_class_confusion_matrix.csv` |
| S4 | Agreement sensitivity and by zone | `Table_S4_Agreement_sensitivity_and_by_zone.csv` |
| S5 | Field validation sites (n = 82) | `Table_S5_Field_validation_sites.csv` |

## Statistics quoted in the Results

| Section | Content | File |
|---|---|---|
| 4.2.1 | Global Moran's I and k sensitivity | `Text_statistics/Section_4.2.1_*.csv` |
| 4.2.2 | LISA summary | `Section_4.2.2_LISA_cluster_summary.csv` |
| 4.2.3 | Correlations, OLS, residual Moran's I | `Section_4.2.3_*.csv` |
| 4.2.4 | Spatial Lag Model | `Section_4.2.4_Spatial_lag_model.csv` |
| 4.2.5 | GWR | `Section_4.2.5_GWR.csv` |
| 4.2.6 | Site validation | `Section_4.2.6_Site_validation_statistics.csv` |

Every number in the manuscript and thesis should be traceable to one of these files.

## Key spatial datasets

| Dataset | File |
|---|---|
| Transects with DSAS rates and uncertainty | `Master_raw/Transect_rates/ke_30mtr_transects_dsas_uncy.gpkg` |
| Transects with GLORYS attribution and zones (main analysis layer) | `Outputs/GLORYS_attribution/ke_transects_GLORYS_complete_attribution_zoned.gpkg` |
| LISA clusters | `.../Geostatistics/Transect_LISA_Clusters.gpkg` |
| 47 GLORYS cells (QC verified) | `Outputs/Geostatistics/GLORYS_Cell_Level/glorys_47_cells_QC_verified.gpkg` |
| Cell-level local Moran | `stage20_local_moran_GIS.gpkg` |
| Field sites | `Master_raw/Ground_surveys/coastal_erosion_82sites.shp` |
