# Study Area

## The Kenyan coast

The study covers the mainland coastline of Kenya on the Western Indian Ocean, from the Tanzanian border in the south to the Somali border in the north. The coast includes fringing coral reefs, sandy beaches, mangrove-fringed creeks, river deltas (notably the Tana) and heavily developed urban shorelines such as Mombasa.

Figure 1 of the manuscript (`Outputs/Figures/figure 1 study area.jpg`) shows the study area and zones.

## Study zones

Transects are grouped into analysis zones defined in:

```
Master_raw/Study_zones/Study_zones_kwale_mom_Tana.shp
```

Zone boundaries were derived with reference to county boundaries from GADM version 4.1 (`gadm41_KEN_1` for counties and `gadm41_KEN_2` for sub-counties). Zone names used in all tables and figures should match the attribute values in this shapefile. Zonal summaries are in `Outputs/Erosion_Geostats_summary/A_Shoreline/shoreline_summary_by_zone.csv` and `Outputs/Tables/Table_2_Zonal_shoreline_change_and_WLR_90CI_classes.csv`.

> Add a short description of each zone here (extent, dominant shoreline type, key settlements).

| Zone | Extent | Dominant shoreline type | Notes |
|---|---|---|---|
| `[ZONE 1]` | | | |
| `[ZONE 2]` | | | |
| `[ZONE 3]` | | | |

## Coordinate reference systems

| Use | CRS | EPSG |
|---|---|---|
| All distance and change measurements (shorelines, transects, DSAS) | WGS 84 / UTM zone 37S | 32737 |
| Raw downloads (GEE exports, GLORYS12V1, EOT20, SRTM WGS84 version) | WGS 84 geographic | 4326 |

All shoreline and transect layers used for measurement (for example `ke_shorelines_2000_2024_UTM37S.shp`) are in UTM zone 37S so that distances are in metres.

## Tide gauge reference

The Mombasa tide gauge (PSMSL / University of Hawaii Sea Level Center high-frequency record) is the in-situ reference used to validate the EOT20 tide model. See [Methods: Uncertainty](Methods-Uncertainty).
