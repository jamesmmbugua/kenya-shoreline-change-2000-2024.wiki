# Kenya Shoreline Change 2000-2024

**Spatiotemporal Shoreline and Sea Level Dynamics along the Kenyan Coast (2000-2024): Patterns of Erosion, Accretion, and Spatial Autocorrelation**

This repository is the analytical backbone of my MSc thesis at Jomo Kenyatta University of Agriculture and Technology (JKUAT) and of the associated journal manuscript submitted to *Frontiers in Marine Science*. It holds the code, processed data, tables and figures needed to reproduce the shoreline change, uncertainty, spatial autocorrelation and sea level attribution analyses for the Kenyan coast.

| | |
|---|---|
| **Author** | James Mbugua |
| **Registration number** | `[REGISTRATION NUMBER]` |
| **Degree programme** | `[MSc PROGRAMME NAME]` |
| **Department** | Geomatic Engineering and Geospatial Information Systems (GEGIS) |
| **Institution** | Jomo Kenyatta University of Agriculture and Technology (JKUAT), Kenya |
| **Supervisors** | `[SUPERVISOR 1]`, `[SUPERVISOR 2]` |
| **Funding and support** | CORDIO East Africa, under the GMES project |
| **Study period** | 2000-2024 (shorelines); 1995-2025 (sea level record) |
| **Repository status** | Active; manuscript under revision |

## What this project does

The study maps 25 years of shoreline change along the Kenyan coast from the Landsat archive and asks whether sea level variability helps explain where the coast is eroding or accreting. In outline:

1. **Extract annual shorelines (2000-2024)** from multi-sensor Landsat imagery in Google Earth Engine using the Automated Water Extraction Index (AWEI) and adaptive thresholding.
2. **Quantify uncertainty** in every shoreline from georeferencing error, pixel resolution and tidal stage (EOT20 tide model validated against the Mombasa tide gauge, combined with SRTM-derived beach slope).
3. **Measure shoreline change** along shore-normal transects spaced every 30 m using the Digital Shoreline Analysis System (DSAS), reporting Net Shoreline Movement (NSM) and Weighted Linear Regression (WLR) rates with 90% confidence intervals.
4. **Test spatial structure** in erosion and accretion with Global Moran's I and Local Indicators of Spatial Association (LISA).
5. **Attribute sea level** from the GLORYS12V1 ocean reanalysis to every transect and test it as a predictor of shoreline change using OLS, spatial lag and geographically weighted regression, with extensive sensitivity checks.
6. **Validate** remote sensing results against field observations at coastal erosion survey sites.

## Headline finding (under peer review)

Sea level variability shows a weak spatial association with shoreline change at the coastwide (global) scale, but it emerges as a significant driver at site-specific (local) scales. These results are subject to change during peer review.

## Wiki contents

| Page | What you will find |
|---|---|
| [Thesis and Project Information](Thesis-and-Project-Information) | Student details, supervision, funding, objectives and research questions |
| [Study Area](Study-Area) | The Kenyan coast, study zones and coordinate reference system |
| [Repository Structure](Repository-Structure) | Folder by folder guide to the repository |
| [Data Sources](Data-Sources) | Every input dataset, its provider and how to obtain it |
| [Workflow and Code](Workflow-and-Code) | Run order and a guide to each script and notebook |
| [Methods: Shoreline Extraction](Methods-Shoreline-Extraction) | Google Earth Engine processing |
| [Methods: Uncertainty](Methods-Uncertainty) | Tidal, positional and DSAS uncertainty |
| [Methods: Shoreline Change (DSAS)](Methods-Shoreline-Change-DSAS) | Baseline, transects and change statistics |
| [Methods: Spatial Statistics](Methods-Spatial-Statistics) | Moran's I, LISA, spatial weights and sensitivity |
| [Methods: Sea Level Attribution and Regression](Methods-Sea-Level-Attribution-and-Regression) | GLORYS12V1, OLS, spatial lag and GWR |
| [Methods: Site Validation](Methods-Site-Validation) | Field data and agreement assessment |
| [Outputs, Tables and Figures](Outputs-Tables-and-Figures) | Where every manuscript table and figure comes from |
| [Reproducing the Analysis](Reproducing-the-Analysis) | Software, environment and step by step reproduction |
| [Data Not in This Repository](Data-Not-in-This-Repository) | Files excluded by `.gitignore` and how to restore them |
| [Publications and Citation](Publications-and-Citation) | Manuscript, thesis and how to cite |
| [Glossary](Glossary) | Acronyms and technical terms |
| [Project Log](Project-Log) | Milestones and revision history |

## Contact

James Mbugua, `[EMAIL ADDRESS]`
GitHub: `https://github.com/[GITHUB USERNAME]/kenya-shoreline-change-2000-2024`
