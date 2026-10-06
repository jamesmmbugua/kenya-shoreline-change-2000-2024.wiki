# Data Sources

| Dataset | Provider | Resolution | Period | Role | Repository location |
|---|---|---|---|---|---|
| Landsat Collection 2 Level-2 surface reflectance (Landsat 5 TM, 7 ETM+, 8 OLI, 9 OLI-2) | USGS via Google Earth Engine | 30 m | 2000-2024 | Annual shorelines | Processed in GEE; outputs in `Master_raw/Satellite_Coastlines_GEE` |
| EOT20 global ocean tide model (17 constituents) | DGFI-TUM | 0.125° | Evaluated at 5,331 scene times | Vertical tidal uncertainty | `Master_raw/EOT20_tides` (`.nc`, local only) |
| Mombasa tide gauge, hourly (GLOSS 8, PSMSL 2183 Mombasa II) | UHSLC, via PSMSL / GESLA-2 | Hourly | 17 Jun 1986 to 31 Dec 1998 | EOT20 validation | `Master_raw/Tide_Gauge_PSMSL` |
| SRTM 1 arc-second DEM | NASA / USGS | 30 m | Static | Cross-shore slopes | `Outputs/Elevation_slope` (`.tif`, local only) |
| GLORYS12V1 reanalysis, `zos` (sea surface height above geoid) | Copernicus Marine Service (Mercator Ocean International) | 1/12° (about 9 km), monthly | Jan 1995 to Dec 2025 (372 months) | Sea level trend and variability predictors | `Master_raw/Sea_Surface_height` (`.nc`, local only) |
| GADM 4.1 boundaries | GADM | Levels 1 and 2 | Static | Zones and mapping | `Master_raw/Study_zones` |
| Field survey (Survey123 for ArcGIS) | This study, with Beach Management Units and Kenya Wildlife Service | 82 sites | 16 to 19 Jul 2025 | Consistency check of DSAS classes | `Master_raw/Ground_surveys`, `Master_raw/Transect_rates` |

## Product identifiers and DOIs

| Product | Identifier |
|---|---|
| Landsat 4-5 TM C2 L2 | GEE `LANDSAT/LT05/C02/T1_L2`, DOI 10.5066/P9IAXOVV |
| Landsat 7 ETM+ C2 L2 | GEE `LANDSAT/LE07/C02/T1_L2`, DOI 10.5066/P9C7I13B |
| Landsat 8-9 OLI C2 L2 | GEE `LANDSAT/LC08/C02/T1_L2` and `LANDSAT/LC09/C02/T1_L2`, DOI 10.5066/P9OGBGM6 |
| GLORYS12V1 | `GLOBAL_MULTIYEAR_PHY_001_030`, dataset `cmems_mod_glo_phy_my_0.083deg_P1M-m`, DOI 10.48670/moi-00021 |

## How to obtain the large inputs

### Landsat
Run `codes/01_GEE_Shoreline_Extraction_2000_2024.js` in the GEE Code Editor. No local download is needed.

### EOT20
Download the ocean and load tide NetCDF files (constituents 2N2, J1, K1, K2, M2, M4, MF, MM, N2, O1, P1, Q1, S1, S2, SA, SSA, T2) from SEANOE and place them in:

```
Master_raw/EOT20_tides/                                 *_ocean_eot20.nc
Master_raw/EOT20_tides/load_tides/                      *_load_eot20.nc
Master_raw/EOT20_tides/_pytmd_model/EOT20/ocean_tides/  *_ocean_eot20.nc (pyTMD layout)
```

### GLORYS12V1
Download monthly `zos` for January 1995 to December 2025 for the Kenya subset (27 × 32 grid positions, 474 valid ocean cells) from the Copernicus Marine Data Store and save as `Master_raw/Sea_Surface_height/GLORYS12V1_zos_Kenya_1995_2025_monthly.nc`.

### SRTM
Rerun `codes/04_SRTM_Coastal_DEM_and_Slope.ipynb`, or download SRTM 1 arc-second tiles from USGS EarthExplorer.

### Mombasa tide gauge
Included in the repository. Only observations with quality flag 1 were used. Datum: PSMSL Revised Local Reference, 9.772 m below benchmark BM-1.

## Data citations

- Hart-Davis, M. G., et al. (2021). EOT20: a global ocean tide model from multi-mission satellite altimetry. *Earth System Science Data* 13: 3869-3884.
- Lellouche, J.-M., et al. (2021). The Copernicus Global 1/12° Oceanic and Sea Ice GLORYS12 Reanalysis. *Frontiers in Earth Science* 9: 698876.
- Holgate, S. J., et al. (2013). New Data Systems and Products at the Permanent Service for Mean Sea Level. *Journal of Coastal Research* 29(3): 493-504.
- Woodworth, P. L., et al. (2016). Towards a global higher-frequency sea level dataset. *Geoscience Data Journal* 3(2): 50-59.
- Farr, T. G., et al. (2007). The Shuttle Radar Topography Mission. *Reviews of Geophysics* 45(2): RG2004.
- U.S. Geological Survey (2021). Landsat Collection 2. Fact Sheet.
- Gorelick, N., et al. (2017). Google Earth Engine. *Remote Sensing of Environment* 202: 18-27.
