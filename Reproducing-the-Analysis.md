# Reproducing the Analysis

## 1. Software

| Tool | Purpose | Version |
|---|---|---|
| Google Earth Engine Code Editor | Shoreline extraction and scene metadata | Web |
| USGS DSAS | Transect casting and change statistics | v6.2.86 |
| ArcGIS Pro | Host for DSAS; mapping | `[VERSION]` |
| Survey123 for ArcGIS | Field data collection | 2025 |
| Python | Notebooks 02 to 09 | `[VERSION]` |
| pyTMD | EOT20 tide prediction | `[VERSION]` |
| mgwr | GWR with AICc bandwidth | `[VERSION]` |
| QGIS (optional) | Viewing outputs | Any recent |

## 2. Python environment

Main libraries:

```
numpy pandas geopandas shapely pyproj fiona
xarray netCDF4 rasterio rioxarray
pyTMD utide
libpysal esda spreg mgwr statsmodels scipy
matplotlib seaborn contextily
openpyxl jupyter
```

Suggested conda setup:

```bash
conda create -n kenya-shoreline python=3.11
conda activate kenya-shoreline
conda install -c conda-forge numpy pandas geopandas shapely pyproj fiona xarray netcdf4 rasterio rioxarray pytmd utide libpysal esda spreg mgwr statsmodels scipy matplotlib seaborn contextily openpyxl jupyterlab
```

Once the environment works, record exact versions with `conda env export > environment.yml` and commit the file.

## 3. Get the code

```bash
git clone https://github.com/[GITHUB USERNAME]/kenya-shoreline-change-2000-2024.git
cd kenya-shoreline-change-2000-2024
```

## 4. Restore excluded data

Download the NetCDF and GeoTIFF inputs listed in [Data Not in This Repository](Data-Not-in-This-Repository).

## 5. Run order

1. In GEE, run `01_GEE_Shoreline_Extraction_2000_2024.js` and `01b_GEE_Export_Scene_Metadata.js`; save exports to `Master_raw/Satellite_Coastlines_GEE/`.
2. Run `02`, `03`, `04`, then `05` to build the DSAS weighting field.
3. Run DSAS v6.2.86 with `ke_shorelines_2000_2024_DSAS_READY` and `ke_transects_30mtr.gpkg` (30 m spacing, offshore baseline, WLR at 90% CI); save to `Master_raw/Transect_rates/`.
4. Run `06`, `07a`, `07b`, `07c`.
5. Run `08` (site validation) and `09` (Figures 4 and 5).

## 6. Key analytical settings

| Setting | Value |
|---|---|
| Annual composite | Median, January to December |
| AWEI threshold | max(Otsu raw, -0.2); -0.2 in all years |
| Size filters | Inland water ≤ 66 px to land; islands ≤ 33 px to water |
| Tidal uncertainty | Half central 95% range of scene-time EOT20 tides |
| Slope profiles | 15 m sampling, ±90 m fit, R² ≥ 0.50 |
| Total uncertainty | √(RMSE_y² + U_tide²); no constant pixel term |
| DSAS weight | 1 / DSAS_uncy² |
| Spatial weights | KNN k = 4, row-standardised |
| Global Moran's I | 999 permutations (k sensitivity 199) |
| LISA | 999 permutations, p < 0.05 |
| GWR | Adaptive bisquare, AICc, spherical distances |
| Site matching | Nearest transect within 150 m |
| Bootstrap | 2,000 replicates over 16 localities |
| Jonckheere-Terpstra | 9,999 permutations |
| EOT20 validation CI | 48 h moving-block bootstrap, 2,000 replicates |

## 7. Paths and randomness

Notebooks use paths relative to the repository root; update the root variable at the top of each notebook if you move the repository. Record random seeds used for permutation and bootstrap steps here: `[SEED]`.
