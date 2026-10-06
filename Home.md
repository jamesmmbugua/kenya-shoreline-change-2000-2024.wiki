# Kenya Shoreline Change 2000-2024

**Spatiotemporal Shoreline and Sea Level Dynamics along the Kenyan Coast (2000-2024): Patterns of Erosion, Accretion, and Spatial Autocorrelation**

This repository contains the data, code, tables, and figures developed as part of MSc research at Jomo Kenyatta University of Agriculture and Technology (JKUAT) and the associated manuscript submitted to Frontiers in Marine Science (Manuscript ID: 1952449).

The repository includes the materials used for shoreline extraction, positional uncertainty assessment, shoreline change analysis, spatial autocorrelation analysis, sea-level association studies, and field validation along approximately 400 km of the Kenyan coastline between 2000 and 2024.

| | |
|---|---|
| **Student** | James Mbugua |
| **Registration number** | ENC324-9762/2022 |
| **Degree** | Master of Science, Department of Geomatic Engineering and Geospatial Information Systems (GEGIS) |
| **Institution** | Jomo Kenyatta University of Agriculture and Technology (JKUAT), Kenya |
| **Supervisors** | Dr. Harison K. Kipkulei (JKUAT; Centre for Climate Resilience, University of Augsburg) and George Watene (JKUAT) |
| **Funding** | Global Monitoring for Environment and Security (GMES) and Africa project, funded by the European Union through the African Union, implemented with CORDIO East Africa |
| **Study period** | Shorelines 2000-2024 (25 annual epochs); sea level 1995-2025 |
| **Study extent** | About 400 km (about 75% of Kenya's coastline), Manda Island (Lamu) to Vanga (Kwale) |
| **Status** | Manuscript revised (October 2026) and in resubmission |

## Key findings at a glance

| Finding | Value |
|---|---|
| Transects analysed | 12,455 at 30 m spacing (12,452 valid WLR values) |
| National mean Net Shoreline Movement | +9.45 m (median 1.00 m) |
| National mean WLR | +0.18 m/yr (median 0.02 m/yr) |
| Shoreline positional uncertainty per epoch | about 40 to 68 m, mostly tidal |
| Kilifi zone | Net accretion, mean WLR +0.57 m/yr; 8.36% of transects significantly eroding |
| Kwale-Mombasa zone | Net accretion, mean WLR +0.51 m/yr; 11.36% significantly eroding |
| Tana-Manda zone | Net erosion, mean WLR -0.92 m/yr; 36.23% significantly eroding |
| Spatial autocorrelation | Global Moran's I = 0.866, p = 0.001 (k = 4) |
| Significant local clusters (LISA) | 12.01% of transects: 6.23% High-High (accretion), 5.57% Low-Low (erosion) |
| Sea level association | None detected: OLS R² ≤ 0.028, p ≥ 0.26; SLM not significant; GWR adjusted R² < 0 |
| Field validation (76 matched sites) | 37% categorical agreement, kappa 0.06; WLR clearly ordered by field class (Jonckheere-Terpstra p < 0.001) |

**Key message:** national averages hide strong regional contrasts. Shoreline change along the Kenyan coast is strongly clustered, the Tana-Manda zone is eroding while Kilifi and Kwale-Mombasa are accreting overall, and regional sea level (GLORYS12V1) does not explain the spatial pattern at the scales resolved. Local geomorphic and human factors are the more plausible drivers. Full details: [Key Findings and Messages](Key-Findings-and-Messages).

## Wiki contents

| Page | What you will find |
|---|---|
| [Thesis and Project Information](Thesis-and-Project-Information) | Student, supervisors, affiliations, funding, objectives |
| [Key Findings and Messages](Key-Findings-and-Messages) | Results, key messages and management recommendations |
| [Study Area](Study-Area) | Extent, zones, climate, tides and coordinate system |
| [Repository Structure](Repository-Structure) | Folder by folder guide |
| [Data Sources](Data-Sources) | Every dataset, provider and how to obtain it |
| [Workflow and Code](Workflow-and-Code) | Run order and guide to each script and notebook |
| [Methods: Shoreline Extraction](Methods-Shoreline-Extraction) | Landsat processing in Google Earth Engine |
| [Methods: Uncertainty](Methods-Uncertainty) | EOT20 tides, SRTM slopes and positional uncertainty |
| [Methods: Shoreline Change (DSAS)](Methods-Shoreline-Change-DSAS) | Baseline, transects, EPR, NSM and WLR |
| [Methods: Spatial Statistics](Methods-Spatial-Statistics) | Moran's I, LISA and weights sensitivity |
| [Methods: Sea Level Attribution and Regression](Methods-Sea-Level-Attribution-and-Regression) | GLORYS12V1 predictors, OLS, SLM and GWR |
| [Methods: Site Validation](Methods-Site-Validation) | July 2025 field survey and agreement tests |
| [Outputs, Tables and Figures](Outputs-Tables-and-Figures) | Source file for every table and figure |
| [Reproducing the Analysis](Reproducing-the-Analysis) | Software, environment and run order |
| [Data Not in This Repository](Data-Not-in-This-Repository) | Excluded files and how to restore them |
| [Limitations and Future Work](Limitations-and-Future-Work) | Known constraints and next steps |
| [Publications and Citation](Publications-and-Citation) | Manuscript, thesis, citation and acknowledgements |
| [Glossary](Glossary) | Acronyms and technical terms |
| [Project Log](Project-Log) | Milestones and revision history |

## Contact

James Mbugua, jamesmmbugua@gmail.com
