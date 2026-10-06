# Key Findings and Messages

All values are from the revised manuscript (October 2026) and may change during peer review.

## 1. National picture: averages hide the story

| Metric | n (transects) | Mean | Median | SD |
|---|---|---|---|---|
| EPR (m/yr) | 12,455 | 0.33 | 0.04 | 4.80 |
| WLR (m/yr) | 12,455 | 0.18 | 0.02 | 4.95 |
| NSM (m) | 12,455 | 9.45 | 1.00 | 95.92 |

The national mean suggests slight net accretion (+9.45 m over 24 years), but this masks strong contrasts between zones.

## 2. Zonal contrasts (Table 2)

| Zone | n | Mean WLR (m/yr) | Mean NSM (m) | Eroding (%) | Accreting (%) | Not distinguishable from stability (%) |
|---|---|---|---|---|---|---|
| Kilifi | 5,442 | +0.57 | +11.82 | 8.36 | 34.09 | 57.55 |
| Kwale-Mombasa | 3,910 | +0.51 | +20.22 | 11.36 | 15.81 | 72.84 |
| Tana-Manda | 3,100 | -0.92 | -8.11 | 36.23 | 5.97 | 57.81 |

Classes use the WLR 90% confidence interval: eroding or accreting only where the whole interval lies below or above zero.

## 3. Shoreline change is strongly clustered

- Global Moran's I = 0.866 (permutation p = 0.001, n = 12,452, k = 4 nearest neighbours).
- Robust to neighbourhood size: I = 0.911 (k = 2), 0.866 (k = 4), 0.834 (k = 6), 0.797 (k = 8), all significant.
- LISA: 12.01% of transects (n = 1,496) form significant local clusters: High-High accretion 6.23% (776), Low-Low erosion 5.57% (694), Low-High 0.12% (15), High-Low 0.09% (11). The remaining 87.99% are not significant.

## 4. Regional sea level does not explain the pattern

Tested at the native GLORYS12V1 support (47 coastal cells, one aggregated WLR value per cell):

| Model | Predictor | Result |
|---|---|---|
| OLS, mean WLR | Sea level trend | R² = 0.0014, p = 0.805 |
| OLS, mean WLR | Sea level variability | R² = 0.0283, p = 0.259 |
| OLS, median WLR | Sea level trend | R² = 0.0085, p = 0.537 |
| OLS, median WLR | Sea level variability | R² = 0.0000, p = 0.977 |
| Spatial Lag Model | Trend | ρ = -0.023 (p = 0.912); β p = 0.803; pseudo-R² = 0.002 |
| Spatial Lag Model | Variability | ρ = -0.127 (p = 0.563); β p = 0.178; pseudo-R² = 0.039 |
| GWR (bandwidth 46 of 47) | Trend | R² = 0.053, adjusted R² = -0.026 |
| GWR (bandwidth 46 of 47) | Variability | R² = 0.045, adjusted R² = -0.027 |

OLS residuals showed no remaining spatial autocorrelation (trend I = -0.009, p = 0.404; variability I = -0.062, p = 0.306). The result is a cross-sectional spatial association; it does not rule out sea level effects at finer scales or over longer periods.

## 5. Field validation (July 2025, 82 sites)

- 36 erosion hotspots, 27 stable, 15 accretion hotspots, 2 other, 2 unclassified.
- 76 of 78 classified sites matched a transect within 150 m (median 15 m).
- Categorical agreement 37% (95% CI 18 to 54%), Cohen's kappa 0.06, weighted kappa 0.18.
- Recall: accretion 69%, stable 59%, erosion 8%. Where both records showed change, direction agreed at 12 of 13 sites (92%).
- Rates were clearly ordered by field class: median WLR -0.06 (erosion), 0.20 (stable), 3.17 m/yr (accretion); Jonckheere-Terpstra p = 0.0002.
- Interpretation: field erosion hotspots mostly record recent or localised features (fresh scarps, exposed roots) that do not reach statistical significance against 40 to 68 m positional uncertainty, whereas accretion is large and persistent enough to show in both records.
- Seawalls or revetments at 38 of 82 sites; not significantly associated with field class (χ² = 2.86, p = 0.24). Beach width did not differ between classes (Kruskal-Wallis H = 1.37, p = 0.50).

## Key messages

1. **National averages mislead.** A slight national net accretion conceals a Tana-Manda zone where more than a third of transects are significantly eroding.
2. **Change is clustered, not random.** Coherent erosion and accretion cells sit within a largely non-significant background, so point-based monitoring (single beach profiles, tide gauges) can miss local extremes.
3. **Regional sea level is not the main control at these scales.** Uniform retreat projections based on regional sea level trends may misrepresent local risk; local geomorphic and human factors are the more plausible drivers.
4. **Uncertainty matters.** Weighting each shoreline by a tide and registration based uncertainty (40 to 68 m) places many transects in the "not distinguishable from stability" class and tempers erosion estimates that rely on unweighted rates.
5. **Accretion is also a management issue.** Emergent land at Malindi has already led to legal disputes over ownership and has made the Shella jetty unusable.

## Plausible drivers discussed (not statistically tested)

- Upstream damming (for example the Mkurumudzi River) and sediment starvation downstream at Vanga.
- About 10,000 ha of mangrove clearance for salt production at Mambrui and Ngomeni, with dykes and seawalls.
- Seawalls displacing erosion alongshore (for example Billionaire Club, Bofa, Hemingways Watamu).
- Protective role of fringing reefs and vegetation (Kwale-Mombasa reef-backed sections, planting at Mkoko and Hemingways).
- Greater wave exposure and river influence in the Tana-Manda sector.

## Management recommendations

1. Adopt location-specific coastal management, recognising that erosion and accretion differ strongly between zones.
2. Manage shorelines at the sediment cell scale to account for clustering and avoid shifting impacts to adjacent coasts.
3. Prioritise the Tana-Manda zone for vulnerability assessment, protection and adaptation.
4. Promote ecosystem-based approaches: conserve and restore mangroves, coastal forests, dunes and reefs.
5. Establish a long-term monitoring programme combining remote sensing, GIS and regular field surveys.
6. Integrate shoreline change into setbacks, permitting and infrastructure planning, including County Integrated Development Plans (CIDPs) under Kenya's devolved governance and the ICZM framework.
7. Require downstream sediment budget modelling in environmental impact assessments for upstream dams.
8. Establish clear procedures for surveying, allocating and managing newly formed (accreted) coastal land.
