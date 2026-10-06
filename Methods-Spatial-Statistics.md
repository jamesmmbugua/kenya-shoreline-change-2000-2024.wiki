# Methods: Spatial Statistics

Scripts: `07b_Spatial_Structure_and_Predictors.ipynb`, `07c_GLORYS_Cell_Sensitivity.ipynb`

The question is whether erosion and accretion are randomly scattered or spatially clustered. Analyses run at two levels.

| Level | Units | Weights | Purpose |
|---|---|---|---|
| Transect level | Individual DSAS transects | k-nearest neighbours | Fine-scale clustering of WLR |
| GLORYS cell level | 47 GLORYS12V1 ocean cells, each summarising its transects | Queen and rook contiguity | Clustering at the scale of the sea level predictor |

## 1. Global Moran's I

Measures overall spatial autocorrelation of WLR. Positive values indicate that similar rates sit next to each other. Significance is assessed by permutation.

- Results: `Outputs/Tables/Text_statistics/Section_4.2.1_Global_Morans_I.csv`
- Neighbour sensitivity (different k): `Section_4.2.1_Global_Morans_I_k_sensitivity.csv`, `Moran_Weights_Sensitivity.csv`
- Figure 6: Moran scatter plot

## 2. Local Indicators of Spatial Association (LISA)

Local Moran's I identifies where clusters occur:

| Cluster | Meaning |
|---|---|
| High-High | Accretion hotspot (high rates near high rates) |
| Low-Low | Erosion hotspot (low rates near low rates) |
| High-Low / Low-High | Spatial outliers |
| Not significant | No local structure |

P-values are corrected for multiple testing with the False Discovery Rate (FDR).

- Results: `Transect_LISA_Results.csv`, `Transect_LISA_Summary.csv`, `LISA_Zone_Counts.csv`, `LISA_Zone_Percentages.csv`
- Map: `Transect_LISA_Cluster_Map`, `Transect_LISA_Clusters.gpkg`
- Figure 7: LISA clusters by zone

## 3. GLORYS cell-level sensitivity (stages 14 to 22)

| Stage | Test | Key output |
|---|---|---|
| 14 | Global Moran's I under queen vs rook, binary vs row-standardised weights | `stage14_global_moran_weights_sensitivity.csv` |
| 15 | Moran's I within connected components of the rook graph | `stage15_moran_component_sensitivity.csv`, `glorys_rook_component_bridge_audit.csv` |
| 16a-c | Cell WLR summaries, mean vs median, sparse-cell sensitivity | `stage16*` |
| 17a-b | Leave-one-cell-out influence and permutation of influential cells | `stage17*` |
| 18a-b | Local Moran with FDR, unconditional and conditional permutation | `stage18*` |
| 19 | Agreement between local Moran methods | `stage19*` |
| 20 | GIS export of local Moran results | `stage20_local_moran_GIS.gpkg` |

Neighbour audits: `glorys_queen_neighbour_audit.csv`, `glorys_queen_rook_comparison.csv`.

Regression stages 21 and 22 are covered in [Methods: Sea Level Attribution and Regression](Methods-Sea-Level-Attribution-and-Regression).
