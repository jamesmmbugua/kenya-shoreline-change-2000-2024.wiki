# Methods: Shoreline Extraction

Script: `codes/01_GEE_Shoreline_Extraction_2000_2024.js` (Google Earth Engine). Manuscript Section 2.2.1; Supplementary Tables S1 and S2, Figures S1 and S2.

## 1. Imagery and sensors

Landsat Collection 2 Level-2 surface reflectance, 2000-2024, using all sensors available in each year:

| Sensor | Instrument | Years contributing | Green | NIR | SWIR1 | SWIR2 | Scenes |
|---|---|---|---|---|---|---|---|
| Landsat 5 | TM | 2003, 2008-2011 | SR_B2 | SR_B4 | SR_B5 | SR_B7 | 121 |
| Landsat 7 | ETM+ | 2000-2024 | SR_B2 | SR_B4 | SR_B5 | SR_B7 | 2,775 |
| Landsat 8 | OLI | 2013-2024 | SR_B3 | SR_B5 | SR_B6 | SR_B7 | 1,928 |
| Landsat 9 | OLI-2 | 2021-2024 | SR_B3 | SR_B5 | SR_B6 | SR_B7 | 507 |
| **Total** | | | | | | | **5,331** |

Bands were renamed to a common schema before merging. Landsat 7 supplied nearly all scenes through 2007; Landsat 5 contributed substantially in 2008-2011; 2012 was Landsat 7 only; Landsat 8 from 2013; Landsat 9 from 2021.

## 2. Masking and scaling

Clouds, cloud shadows and low-quality pixels were masked with `QA_PIXEL`; saturated pixels with `QA_RADSAT`. Surface reflectance:

```
ρ = M × Qcal + A      (Collection 2: ρ = 0.0000275 × DN - 0.2)
```

## 3. Annual median compositing

A fixed January to December window was used every year, and all valid observations were combined into an annual median composite. This gives **25 annual shoreline epochs** spanning a 24-year interval. No seasonal or tidal acquisition window was imposed; tidal variability among contributing scenes is instead carried into the positional uncertainty (see [Methods: Uncertainty](Methods-Uncertainty)).

## 4. Landsat 7 SLC-off gap filling

From 2003 onward, where Landsat 7 made up at least 50% of a year's scenes, residual SLC-off gaps were filled after compositing with a local focal mean. This applied in **2003-2012, 2015, 2017 and 2020**.

## 5. Water index

Automated Water Extraction Index, no-shadow form (Feyisa et al. 2014):

```
AWEI_nsh = 4 × (GREEN - SWIR1) - (0.25 × NIR + 2.75 × SWIR2)
```

## 6. Threshold

Edge-based Otsu thresholding adapted from Donchyts et al. (2016): Canny edge detection identifies strong spectral transitions, and the Otsu threshold is estimated from AWEI values around those edges. A lower bound is applied:

```
T_oper = max(T_raw, -0.2)
```

Raw Otsu thresholds ranged from about -1.56 to -1.16 and were below -0.2 in all 25 years, so the operational threshold was **-0.2 throughout**. Using the raw thresholds caused spurious inland water classification (Figure S1, 2015 example).

## 7. Cleaning and vectorisation

- Inland water bodies of 66 pixels or fewer (about 0.06 km²) reclassified as land.
- Islands of 33 pixels or fewer (about 0.03 km²) reclassified as water.
- Land-water boundaries converted with `reduceToVectors()` and extracted as shoreline polylines.

## Annual sensor composition (Table S1)

| Year | L5 | L7 | L8 | L9 | Total | L7 share (%) | Gap fill | Raw Otsu T |
|---|---|---|---|---|---|---|---|---|
| 2000 | 0 | 81 | 0 | 0 | 81 | 100.0 | No | -1.281 |
| 2001 | 0 | 88 | 0 | 0 | 88 | 100.0 | No | -1.437 |
| 2002 | 0 | 79 | 0 | 0 | 79 | 100.0 | No | -1.313 |
| 2003 | 1 | 76 | 0 | 0 | 77 | 98.7 | Yes | -1.312 |
| 2004 | 0 | 84 | 0 | 0 | 84 | 100.0 | Yes | -1.437 |
| 2005 | 0 | 91 | 0 | 0 | 91 | 100.0 | Yes | -1.437 |
| 2006 | 0 | 67 | 0 | 0 | 67 | 100.0 | Yes | -1.437 |
| 2007 | 0 | 97 | 0 | 0 | 97 | 100.0 | Yes | -1.311 |
| 2008 | 16 | 79 | 0 | 0 | 95 | 83.2 | Yes | -1.437 |
| 2009 | 32 | 118 | 0 | 0 | 150 | 78.7 | Yes | -1.437 |
| 2010 | 36 | 79 | 0 | 0 | 115 | 68.7 | Yes | -1.344 |
| 2011 | 36 | 84 | 0 | 0 | 120 | 70.0 | Yes | -1.437 |
| 2012 | 0 | 126 | 0 | 0 | 126 | 100.0 | Yes | -1.562 |
| 2013 | 0 | 118 | 123 | 0 | 241 | 49.0 | No | -1.469 |
| 2014 | 0 | 144 | 163 | 0 | 307 | 46.9 | No | -1.406 |
| 2015 | 0 | 167 | 155 | 0 | 322 | 51.9 | Yes | -1.344 |
| 2016 | 0 | 162 | 170 | 0 | 332 | 48.8 | No | -1.531 |
| 2017 | 0 | 178 | 170 | 0 | 348 | 51.1 | Yes | -1.531 |
| 2018 | 0 | 155 | 169 | 0 | 324 | 47.8 | No | -1.219 |
| 2019 | 0 | 156 | 166 | 0 | 322 | 48.4 | No | -1.344 |
| 2020 | 0 | 164 | 159 | 0 | 323 | 50.8 | Yes | -1.156 |
| 2021 | 0 | 152 | 163 | 14 | 329 | 46.2 | No | -1.531 |
| 2022 | 0 | 104 | 166 | 159 | 429 | 24.2 | No | -1.531 |
| 2023 | 0 | 119 | 170 | 166 | 455 | 26.2 | No | -1.406 |
| 2024 | 0 | 7 | 154 | 168 | 329 | 2.1 | No | -1.344 |

## Outputs

| File | Description |
|---|---|
| `Shorelines_2000_2024/merged_coastlines_2000_2024_v2.shp` | All 25 annual shorelines (final) |
| `Shorelines_2000_2024/baseline_coastal_v2.shp` | Offshore baseline |
| `DSAS_inputs/ke_shorelines_2000_2024_UTM37S.shp` | Shorelines in UTM 37S for DSAS |
| `Sensor log/compiled_sensor_log_2000_2024_withmetadata.xlsx` | Annual sensor log (Table S1) |
| `Sensor log/QC_2015_AWEI_*.csv` | Threshold QC for Figure S1 |
