# Methods: Spatial Statistics

Scripts: `07b_Spatial_Structure_and_Predictors.ipynb`, `07c_GLORYS_Cell_Sensitivity.ipynb`. Manuscript Sections 3.3, 4.2.1 and 4.2.2; Figures 6 and 7.

## Two spatial supports

| Support | Units | Weights | Question |
|---|---|---|---|
| Transect level | 12,452 valid WLR values at projected transect midpoints | k-nearest neighbours, k = 4, row-standardised | Is shoreline change itself clustered? |
| GLORYS cell level | 47 native GLORYS12V1 coastal cells (one aggregated WLR per cell) | k = 4 (primary); Queen and Rook contiguity (sensitivity) | Does sea level explain shoreline change? (see [Sea Level page](Methods-Sea-Level-Attribution-and-Regression)) |

## 1. Global Moran's I (transect level)

- k = 4 row-standardised weights, 999 permutations.
- **I = 0.866, p = 0.001, n = 12,452**: strong positive spatial autocorrelation.

| k | Moran's I | p (199 permutations) |
|---|---|---|
| 2 | 0.9109 | 0.005 |
| 4 | 0.8661 | 0.005 |
| 6 | 0.8339 | 0.005 |
| 8 | 0.7968 | 0.005 |

Positive autocorrelation is robust to neighbourhood size, while its magnitude depends on the weights. k = 4 is the primary specification.

Files: `Section_4.2.1_Global_Morans_I.csv`, `Section_4.2.1_Global_Morans_I_k_sensitivity.csv`, `Transect_Global_Moran_I.csv`, `Moran_Weights_Sensitivity.csv`; Figure 6.

## 2. LISA (transect level)

Local Moran's I with k = 4 weights, 999 local permutations, p < 0.05. Non-significant transects are reported as their own class rather than forced into a cluster category.

| Class | n | % | Meaning |
|---|---|---|---|
| High-High | 776 | 6.23 | Accretion cluster |
| Low-Low | 694 | 5.57 | Erosion cluster |
| Low-High | 15 | 0.12 | Spatial outlier |
| High-Low | 11 | 0.09 | Spatial outlier |
| Not significant | 10,956 | 87.99 | No local structure |
| **Significant total** | **1,496** | **12.01** | |

Files: `Transect_LISA_Results.csv`, `Transect_LISA_Summary.csv`, `LISA_Zone_Counts.csv`, `LISA_Zone_Percentages.csv`, `Transect_LISA_Clusters.gpkg`; Figure 7a (map) and 7b (by zone).

## 3. Cell-level weights and sensitivity

- **Queen contiguity** links all 47 cells in a single network (73 links).
- **Rook contiguity** splits them into three components (38, 5 and 4 cells) and was not used for the primary models.
- k = 4 was retained at both supports for consistency.
- Sensitivity: residual Moran's I of the median-WLR OLS models under Queen and Rook was positive but not significant (I = 0.13 to 0.20, p = 0.09 to 0.12).
- Local Moran's I identified **no cells significant after FDR correction** under either contiguity type.
- The SLM was not refitted under contiguity weights.

| Stage | Test | Key output |
|---|---|---|
| 14 | Global Moran's I under Queen vs Rook, binary vs row-standardised | `stage14_global_moran_weights_sensitivity.csv` |
| 15 | Moran's I within Rook components | `stage15_moran_component_sensitivity.csv`, `glorys_rook_component_bridge_audit.csv` |
| 16a-c | Cell WLR summaries, mean vs median, sparse cells | `stage16*` |
| 17a-b | Leave-one-cell-out influence and permutation | `stage17*` |
| 18a-b | Local Moran with FDR, unconditional and conditional | `stage18*` |
| 19 | Agreement between local Moran methods | `stage19*` |
| 20 | GIS export | `stage20_local_moran_GIS.gpkg` |

Neighbour audits: `glorys_queen_neighbour_audit.csv`, `glorys_queen_rook_comparison.csv`.

## Limitation

Euclidean k-nearest-neighbour weights can connect transects across bays or opposite shores rather than strictly along the coastline. A coastline-distance-constrained weights matrix is a priority for future work.
