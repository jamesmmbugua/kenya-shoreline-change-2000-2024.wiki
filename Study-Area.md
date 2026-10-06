# Study Area

## Extent

The study covers approximately **400 km (about 75%) of Kenya's coastline**, from **Manda Island in Lamu County** in the north to **Vanga in Kwale County** at the Kenya-Tanzania border in the south. Figure 1 (`Outputs/Figures/figure 1 study area.jpg`) shows the zones, coastal lithology, continental shelf and reef extent.

## Study zones

Zones are defined in `Master_raw/Study_zones/Study_zones_kwale_mom_Tana.shp`, with reference to GADM 4.1 county boundaries.

| Zone | Setting | Transects | Overall trend |
|---|---|---|---|
| Kwale-Mombasa | Fringing reef shoreline; dense urban and port development around Mombasa | 3,910 | Net accretion (mean WLR +0.51 m/yr) |
| Kilifi | Deltaic shoreline including the Sabaki River; salt-pan development at Mambrui and Ngomeni | 5,442 | Net accretion (mean WLR +0.57 m/yr) |
| Tana-Manda | Ancient delta of the Tana; sparsely developed, more exposed and river-influenced | 3,100 | Net erosion (mean WLR -0.92 m/yr) |

Transect counts are valid WLR records (12,452 in total). Method S1 B3 reports 5,445 for Kilifi when all 12,455 transects are counted.

## Physical setting

| Aspect | Description |
|---|---|
| Climate | Tropical, monsoon-influenced; bimodal rainfall with long rains (March to May) and short rains (October to December) |
| Monsoons | Northeast monsoon (Kaskazi, December to February) with lighter northerly winds; southeast monsoon (Kusi, June to August) with winds above 20 knots and waves above 2.4 m |
| Waves | Mean significant wave height about 1.1 to 1.5 m; reefs attenuate wave energy along Kwale-Mombasa and Kilifi |
| Tides | Semi-diurnal, mesotidal; mean tidal range about 3.4 to 3.8 m |
| Sediment supply | The Sabaki River delivers about 5.7 million tonnes of sediment to Malindi Bay each year |
| Continental shelf | Narrow and steep; about 5 km wide in the south to 60 km in the north (North Kenya Banks) |
| Ecosystems | Fringing coral reefs, seagrass beds, mangroves, estuaries (Tana, Sabaki) and coastal forests; coral reefs of the entire coast are red-listed as vulnerable to collapse |
| Cyclones | No direct landfalls in Kenya; influence arrives mainly as remotely generated swell |
| Sea level context | Regional rise of about 3.29 mm/yr (1993-2023), accelerating to 4.34 mm/yr in the latest decade; about 3.0 mm/yr from Lamu and Mombasa tide gauges (2000-2018) |

## Coordinate reference systems

| Use | CRS | EPSG |
|---|---|---|
| All distance-based processing (shorelines, baseline, transects, DSAS, site matching) | WGS 84 / UTM zone 37S | 32737 |
| GEE exports, GLORYS12V1, EOT20, SRTM (WGS 84 version) | WGS 84 geographic | 4326 |

## Reference tide gauge

Mombasa tide gauge (4.07°S, 39.66°E; GLOSS station 8; PSMSL station 2183, Mombasa II), used to validate the EOT20 tide model. See [Methods: Uncertainty](Methods-Uncertainty).
