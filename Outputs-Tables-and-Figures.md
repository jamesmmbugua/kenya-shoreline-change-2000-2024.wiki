# Outputs, Tables and Figures

## Figures

| Figure | Title | File | Produced by |
|---|---|---|---|
| 1 | Study area | `Outputs/Figures/figure 1 study area.jpg` | GIS layout |
| 4 | Shorelines, baseline and transects | `Figure 4_Transects.jpg` | `09` |
| 5 | Net shoreline movement map and profile | `Figure_5_DSAS_NSM.jpg` | `09` |
| 6 | Global Moran's I scatter for WLR | `Figure_6_Global_Morans_I_WLR_scatter.jpg` | `07b` |
| 7 | LISA clusters by zone | `Figure_7_LISA_clusters_by_zone.jpg` | `07b` |
| 8 | OLS: mean WLR vs GLORYS sea level | `Figure_8_OLS_mean_WLR_vs_GLORYS_sea_level.jpg` | `07b` / `07c` |
| 9 | Site categories by zone | `Outputs/Site_validation/figures/fig9_*` | `08` |
| 10 | Beach width by category | `Outputs/Site_validation/figures/fig10_*` | `08` |
| S2 | Landsat sensor composition | `Figure_S2_Landsat_sensor_composition.jpg` | `02` |
| S3 | SRTM elevation and slope | `Outputs/Figures/zold/Figure_S3_*` | `04` |
| S4 | GLORYS grid and transect reference points | `Figure_S4_GLORYS_grid_and_transect_reference_points.jpg` | `06` |

Earlier figure versions are archived in `Outputs/Figures/zold/`. Figures 2 and 3 should be added here once finalised.

## Tables

| Table | Title | File |
|---|---|---|
| 1 | National shoreline change summary | `Outputs/Tables/Table_1_National_shoreline_change_summary.csv` |
| 2 | Zonal shoreline change and WLR 90% CI classes | `Table_2_Zonal_shoreline_change_and_WLR_90CI_classes.csv` |
| A1 | EOT20 validation at Mombasa | `Table_A1_EOT20_validation_Mombasa.csv` |
| A2 | Annual tidal and total shoreline uncertainty | `Table_A2_Annual_tidal_and_total_shoreline_uncertainty.csv` |
| B1 | GLORYS12V1 product and subset | `Table_B1_GLORYS12V1_product_and_subset.csv` |
| B2 | GLORYS12V1 transect attribution | `Table_B2_GLORYS12V1_transect_attribution.csv` |
| S1 | Annual Landsat sensor composition and thresholds | `Table_S1_Annual_Landsat_sensor_composition_and_thresholds.csv` |
| S2 | Landsat sensors, bands and scene counts | `Table_S2_Landsat_sensors_bands_and_scene_counts.csv` |
| S3 | Field vs DSAS class confusion matrix | `Table_S3_Field_vs_DSAS_class_confusion_matrix.csv` |
| S4 | Agreement sensitivity and by zone | `Table_S4_Agreement_sensitivity_and_by_zone.csv` |
| S5 | Field validation sites | `Table_S5_Field_validation_sites.csv` |

## Statistics quoted in the Results text

| Section | Content | File |
|---|---|---|
| 4.2.1 | Global Moran's I and k sensitivity | `Text_statistics/Section_4.2.1_*.csv` |
| 4.2.2 | LISA cluster summary | `Section_4.2.2_LISA_cluster_summary.csv` |
| 4.2.3 | Correlations, OLS and residual Moran's I | `Section_4.2.3_*.csv` |
| 4.2.4 | Spatial lag model | `Section_4.2.4_Spatial_lag_model.csv` |
| 4.2.5 | GWR | `Section_4.2.5_GWR.csv` |
| 4.2.6 | Site validation | `Section_4.2.6_Site_validation_statistics.csv` |

Every number in the manuscript and thesis Results should be traceable to one of these files.

## Key spatial datasets

| Dataset | File | Description |
|---|---|---|
| Transects with rates and uncertainty | `Master_raw/Transect_rates/ke_30mtr_transects_dsas_uncy.gpkg` | DSAS output |
| Transects with GLORYS attribution and zones | `Outputs/GLORYS_attribution/ke_transects_GLORYS_complete_attribution_zoned.gpkg` | Main analysis layer |
| LISA clusters | `Outputs/Erosion_Geostats_summary/A_Shoreline/Geostatistics/Transect_LISA_Clusters.gpkg` | Cluster class per transect |
| GLORYS cells (QC verified) | `Outputs/Geostatistics/GLORYS_Cell_Level/glorys_47_cells_QC_verified.gpkg` | 47 cell polygons |
| Cell-level local Moran | `stage20_local_moran_GIS.gpkg` | Cell clusters for mapping |
