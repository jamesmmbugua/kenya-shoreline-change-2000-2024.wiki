# Reproducing the Analysis

## 1. Software

| Tool | Purpose | Version used |
|---|---|---|
| Google Earth Engine Code Editor | Shoreline extraction (scripts 01, 01b) | Web |
| Python | Notebooks 02 to 09 | `[VERSION]` |
| Jupyter Notebook / JupyterLab | Running notebooks | `[VERSION]` |
| ArcGIS with USGS DSAS | Transect casting and change statistics | `[ARCGIS VERSION]`, DSAS `[VERSION]` |
| QGIS (optional) | Viewing GeoPackages and shapefiles | Any recent |

## 2. Python environment

The notebooks rely on these main libraries:

```
numpy pandas geopandas shapely pyproj fiona
xarray netCDF4 rasterio rioxarray
pyTMD utide
libpysal esda spreg mgwr statsmodels scipy
matplotlib seaborn contextily
openpyxl jupyter
```

Suggested setup with conda:

```bash
conda create -n kenya-shoreline python=3.11
conda activate kenya-shoreline
conda install -c conda-forge numpy pandas geopandas shapely pyproj fiona xarray netcdf4 rasterio rioxarray pytmd utide libpysal esda spreg mgwr statsmodels scipy matplotlib seaborn contextily openpyxl jupyterlab
```

> After confirming the environment works, export it with `conda env export > environment.yml` and commit the file so the exact versions are recorded.

## 3. Get the code

```bash
git clone https://github.com/[GITHUB USERNAME]/kenya-shoreline-change-2000-2024.git
cd kenya-shoreline-change-2000-2024
```

## 4. Restore excluded data

Download the NetCDF and GeoTIFF inputs listed in [Data Not in This Repository](Data-Not-in-This-Repository) and place them in the folders shown there.

## 5. Run order

1. Run `01_GEE_Shoreline_Extraction_2000_2024.js` and `01b_GEE_Export_Scene_Metadata.js` in GEE; download exports into `Master_raw/Satellite_Coastlines_GEE/`.
2. Run notebooks `02`, `03`, `04`, then `05`.
3. Run DSAS in ArcGIS with the DSAS-ready shorelines and 30 m transects; save rates to `Master_raw/Transect_rates/`.
4. Run notebooks `06`, `07a`, `07b`, `07c`.
5. Run `08` for site validation and `09` for map figures.

## 6. Paths

Notebooks use paths relative to the repository root. If you move the repository, update the root path variable at the top of each notebook.

## 7. Randomness

Permutation tests (Moran's I, LISA) and bootstrap confidence intervals use random numbers. Record the random seed used in each notebook here so results are exactly repeatable: `[SEED]`.
