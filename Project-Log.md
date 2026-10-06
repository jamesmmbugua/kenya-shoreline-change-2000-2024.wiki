# Project Log

| Date | Milestone |
|---|---|
| 2022 | Registered for MSc at JKUAT, Department of GEGIS (ENC324-9762/2022) |
| `[DATE]` | Research proposal approved |
| `[DATE]` | GEE shoreline extraction (25 epochs, 2000-2024) completed |
| `[DATE]` | DSAS analysis and uncertainty budget completed |
| 16-19 Jul 2025 | Field survey of 82 sites in Kilifi and Kwale-Mombasa |
| `[DATE]` | Spatial statistics and GLORYS12V1 analysis completed |
| 29 Jul 2026 | Manuscript submitted to *Frontiers in Marine Science* (ID 1952449) |
| Sep 2026 | Reviewer comments received; co-author inputs collected (29 Sep 2026) |
| 5 Oct 2026 | Revised manuscript (tracked and clean), Supplementary Material and Response to Reviewers prepared |
| Oct 2026 | Resubmission delayed by a system issue in the Authors and Contributors section; Frontiers support contacted |
| 6 Oct 2026 | Repository published on GitHub with `.gitignore` and wiki |
| `[DATE]` | Thesis submitted to the Board of Postgraduate Studies |

## Main changes made in the revision

Reviewer comments were also used to strengthen the corresponding thesis chapters.

| Area | Change |
|---|---|
| Shoreline extraction | Full GEE workflow documented (thesis Appendix A7.4); per-year sensor composition, gap filling and raw and operational thresholds reported (Table S1); threshold audit and Figure S1 added; size-filter thresholds stated |
| Uncertainty | Scene-time EOT20 tidal uncertainty with Mombasa validation (Table A1); SRTM slope profiles with QC; constant 15 m pixel term dropped; Table A2 added |
| DSAS | Version (v6.2.86), baseline and transect settings stated; sentinel records and IQR handling documented (flagged, not removed) |
| Sea level | Analysis moved to native GLORYS12V1 cells (47) with one aggregated WLR per cell to avoid pseudo-replication; no interpolation |
| Spatial statistics | KNN neighbourhood sensitivity; Queen and Rook contiguity checks; FDR-corrected local Moran |
| Interpretation | Measured relationships separated from proposed drivers; conclusion revised to no detectable sea level association |
| Validation | Agreement statistics, locality bootstrap, Jonckheere-Terpstra trend test and sensitivity analyses added (Tables S3 to S5) |
| Discussion | Comparisons with the Kenyan Coastal Vulnerability Index, Saadiyat Island (Abu Dhabi) and the Mersin coast (Türkiye); wave climate and extreme events section; expanded limitations |
| Terminology | Net Shoreline Movement, zone names and DSAS citation corrected |

## Outstanding items

- Funding (grant) number to be provided.
- Data Availability statement to point to this repository or a Zenodo DOI.
