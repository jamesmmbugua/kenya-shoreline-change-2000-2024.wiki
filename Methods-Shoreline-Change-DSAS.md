# Methods: Shoreline Change (DSAS)

Manuscript Section 3.1; Tables 1 and 2; Figures 4 and 5.

## Software

USGS **Digital Shoreline Analysis System (DSAS) v6.2.86** (Himmelstoss et al. 2024).

## Inputs

| Input | File |
|---|---|
| Shorelines with uncertainty | `Outputs/DSAS_Uncertainty/ke_shorelines_2000_2024_DSAS_READY.shp` |
| Baseline | `Master_raw/Satellite_Coastlines_GEE/Shorelines_2000_2024/baseline_coastal_v2.shp` |
| Transects | `Master_raw/DSAS_inputs/ke_transects_30mtr.gpkg` |

## Settings

| Setting | Value |
|---|---|
| Projection | WGS 84 / UTM zone 37S (EPSG:32737) |
| Baseline | Offshore, digitised about 500 m seaward of the shorelines |
| Transect spacing | 30 m |
| Number of transects | 12,455 |
| Transect extent | Landward and seaward to intersect the most landward and seaward shorelines |
| Shorelines | 25 annual epochs (2000-2024) attributed with year and uncertainty |
| Weighting | w = 1 / DSAS_uncy² |
| Confidence interval | 90% |
| Detection threshold | About ±1.25 m/yr given 30 m Landsat resolution |

## Change metrics

| Metric | Definition | Role |
|---|---|---|
| NSM | D_last - D_first (m) | Net displacement 2000 to 2024 (Figure 5) |
| EPR | (D_last - D_first) / T, T = 24 years (m/yr) | Endpoint rate |
| WLR | Slope of shoreline position against time using all 25 positions, weighted by inverse squared uncertainty (m/yr), with 90% CI, standard error and R² | **Primary metric** |

Positive values indicate seaward advance (accretion); negative values indicate landward retreat (erosion).

## Quality control

- 3 of 12,455 records held sentinel (placeholder) values in the regression fields and were excluded, leaving **12,452 valid WLR values** (`original_DSAS_regression_placeholder_audit.csv`).
- A 1.5 × IQR screen (Tukey 1977) flagged 2,896 valid records. Flagged records were **retained** in all analyses and the flag is reported descriptively only.

## Classification

Each transect is classed **eroding** if its whole WLR 90% CI lies below zero, **accreting** if it lies wholly above zero, and **not distinguishable from stability** otherwise.

## Results

**Table 1. National summary**

| Metric | n | Mean | Median | SD |
|---|---|---|---|---|
| EPR (m/yr) | 12,455 | 0.33 | 0.04 | 4.80 |
| WLR (m/yr) | 12,455 | 0.18 | 0.02 | 4.95 |
| NSM (m) | 12,455 | 9.45 | 1.00 | 95.92 |

**Table 2. Zonal summary**

| Zone | n | Mean EPR | Median EPR | SD EPR | Mean WLR | Median WLR | SD WLR | Mean NSM | Median NSM | SD NSM | Eroding (%) | Accreting (%) | Not distinguishable (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kilifi | 5,442 | 0.53 | 0.09 | 3.61 | 0.57 | 0.14 | 3.57 | 11.82 | 2.04 | 82.00 | 8.36 | 34.09 | 57.55 |
| Kwale-Mombasa | 3,910 | 0.84 | 0.06 | 5.47 | 0.51 | 0.01 | 6.09 | 20.22 | 1.41 | 131.45 | 11.36 | 15.81 | 72.84 |
| Tana-Manda | 3,100 | -0.67 | -0.14 | 5.51 | -0.92 | -0.25 | 5.28 | -8.11 | -3.34 | 53.88 | 36.23 | 5.97 | 57.81 |

## Output files

- `Outputs/Erosion_Geostats_summary/A_Shoreline/transect_primary_analysis.csv`
- `.../shoreline_summary_by_zone_with_WLR_90CI.csv`
- `.../WLR_90CI_classification_by_transect.csv`, `_by_zone.csv`, `_coastwide.csv`
- `Outputs/Tables/Table_1_National_shoreline_change_summary.csv`
- `Outputs/Tables/Table_2_Zonal_shoreline_change_and_WLR_90CI_classes.csv`
