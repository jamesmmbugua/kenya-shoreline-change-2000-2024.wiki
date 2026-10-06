# Methods: Site Validation

Script: `codes/08_Site_Validation.ipynb` (named `4.2.6_Site_validation.ipynb` in the Supplementary Material). Manuscript Sections 3.4 and 4.2.6; Supplementary Method S2; Tables S3 to S5; Figures 9 and 10.

## Field survey

| Item | Details |
|---|---|
| Dates | 16 to 19 July 2025 |
| Sites | 82: 44 in Kilifi, 38 in Kwale-Mombasa (Tana-Manda not surveyed) |
| Teams | Two field teams with local Beach Management Unit (BMU) and Kenya Wildlife Service representatives |
| Tool | Survey123 for ArcGIS |
| Devices | Samsung Galaxy A35 5G and Apple iPhone 11 Pro Max (about 4.9 m typical accuracy) |
| Tide stage | Low tide at 69 sites, high tide at 13 |
| Recorded | Date, team, zone, site, tide, position, beach width (high-water line to vegetation line), cliff condition, erosion indicators (scarping, exposed roots, collapsed structures), accretion indicators (deposited sand, vegetation colonising the beach), interventions (seawalls, revetments, groynes), three photographs, site class |

Site selection followed accessible beaches and local knowledge of eroding and accreting shores. Observer names and personal fields were removed from the deposited Survey123 export.

## Field classes

| Class | Sites |
|---|---|
| Erosion hotspot | 36 (18 in each zone) |
| Stable | 27 |
| Accretion hotspot | 15 |
| Other | 2 (sites 011, 032) |
| Unclassified | 2 (sites 025, 042) |

The 78 sites in the three main classes were used for agreement analysis.

## Matching and classification

- Each site matched to the nearest rate-bearing DSAS transect within 150 m (EPSG:32737).
- 76 of 78 matched (median distance 15 m). Unmatched: GZ-06 (236 m) and GZ-07 (255 m) at Gazi.
- Transect class from the WLR 90% CI (eroding, stable, accreting), as in Table 2.

## Statistics

| Test | Purpose |
|---|---|
| Confusion matrix, recall, precision, overall agreement | Categorical agreement |
| Cohen's kappa (unweighted and linearly weighted, eroding < stable < accreting) | Chance-corrected agreement |
| Bootstrap, 2,000 replicates resampling 16 localities (sites within 1 km) | Confidence intervals allowing for clustering |
| One-sided Jonckheere-Terpstra, 9,999 permutations | Whether WLR increases from erosion to stable to accretion sites |
| Kruskal-Wallis | Beach width between classes |
| Chi-square and Fisher exact | Interventions versus field class |

## Results

**Table S3. Field class against DSAS class (76 matched sites)**

| Field class | DSAS eroding | DSAS stable | DSAS accreting | Total | Recall (%) |
|---|---|---|---|---|---|
| Erosion hotspot | 3 | 33 | 0 | 36 | 8 |
| Stable | 4 | 16 | 7 | 27 | 59 |
| Accretion hotspot | 1 | 3 | 9 | 13 | 69 |
| Total | 8 | 52 | 16 | 76 | |
| Precision (%) | 38 | 31 | 56 | | |

- Overall agreement 37% (28 of 76; 95% CI 18 to 54%).
- Cohen's kappa 0.06 (95% CI -0.23 to 0.29); weighted kappa 0.18 (95% CI -0.18 to 0.43): slight agreement.
- Where both records showed change, direction agreed at 12 of 13 sites (92%).
- Median WLR at matched transects: -0.06 (erosion), 0.20 (stable), 3.17 m/yr (accretion); Jonckheere-Terpstra p = 0.0002.

**Table S4. Sensitivity and by zone**

| Setting | Sites | Agreement (%) | Kappa | Weighted kappa |
|---|---|---|---|---|
| Primary: nearest within 150 m | 76 | 36.8 | 0.06 | 0.18 |
| Within 30 m | 54 | 37.0 | -0.02 | 0.10 |
| Within 60 m | 68 | 39.7 | 0.09 | 0.21 |
| Within 100 m | 73 | 37.0 | 0.05 | 0.17 |
| Within 250 m | 77 | 36.4 | 0.05 | 0.18 |
| Modal class within 100 m | 73 | 35.6 | 0.04 | 0.17 |
| Seawall or revetment sites excluded | 43 | 39.5 | 0.13 | 0.26 |
| Seawall or revetment sites only | 33 | 33.3 | -0.09 | 0.02 |
| Low-tide sites only | 63 | 36.5 | 0.09 | 0.24 |
| Kilifi zone | 40 | 47.5 | 0.25 | 0.40 |
| Kwale-Mombasa zone | 36 | 25.0 | -0.23 | -0.19 |

**Other results**

- Interventions at 38 of 82 sites (35 seawalls, one damaged; 2 boulder revetments; 1 planted vegetation). Not associated with field class (χ² = 2.86, df = 2, p = 0.24); present at 18 of 36 erosion hotspots but only 4 of 15 accretion hotspots.
- Beach width (77 sites) ranged from 0 m (seawall-fronted site, Watamu) to 300 m, median 39.3 m. Medians: erosion 39.8 m, stable 41.3 m, accretion 36.6 m; Kruskal-Wallis H = 1.37, p = 0.50 (low-tide only p = 0.99).

## Interpretation

The survey records shoreline condition in July 2025, so agreement shows **consistency** between present-day field indicators and the 2000-2024 trend, not a validation of the trend itself. Most field erosion hotspots record recent or localised features that do not reach significance against 40 to 68 m positional uncertainty, while accretion is large and persistent enough to appear in both records.

## Output files

`Outputs/Site_validation/site_validation_report.txt`; `tables/step1` to `step10` CSVs; `figures/fig9_*`, `fig10_*`, `fig_confusion_matrix.*`; `Outputs/Tables/Table_S3_*`, `Table_S4_*`, `Table_S5_*`; `Text_statistics/Section_4.2.6_Site_validation_statistics.csv`.
