# Limitations and Future Work

## Limitations

| Area | Limitation |
|---|---|
| Spatial resolution | 30 m Landsat pixels impose a detection threshold of about ±1.25 m/yr, limiting confidence in low-magnitude trends |
| Uncertainty budget | Covers astronomical tide and geometric error only; wave setup, run-up, surge and non-tidal water levels are excluded |
| Tidal range | Vertical tidal uncertainty derived at Mombasa and applied coastwide |
| Slopes | 30 m SRTM slopes are coarse relative to the intertidal zone |
| Compositing | Annual medians smooth within-year wave seasonality and discrete events, which may be absorbed into the trend |
| Field coverage | 82 sites in Kilifi and Kwale-Mombasa only; Tana-Manda, where erosion is strongest, was not surveyed |
| Field timing | July 2025 survey shows consistency with, not validation of, the 2000-2024 trend |
| Sea level scale | About 9 km GLORYS12V1 cells versus 30 m transects; sub-grid variability not represented |
| Sea level window | Predictors span 1995-2025, wider than the shoreline period |
| Gridded sea level accuracy | About 10 cm uncertainty near the coast; underestimates tide-gauge anomalies |
| Spatial weights | Euclidean KNN can link transects across bays or opposite shores |
| Drivers | Dams, mangrove loss, seawalls, reefs and development are discussed from field and literature evidence, not statistically tested |

## Future work

1. Extend field surveys to the Tana-Manda zone.
2. Couple the framework with a nearshore wave hindcast (for example ERA5 or WAVEWATCH III), storm tracks and climate indices (ENSO, Indian Ocean Dipole) to separate gradual from episodic retreat.
3. Use higher-resolution nearshore sea level products or tide-gauge observations.
4. Develop a coastline-distance-constrained spatial weights matrix.
5. Incorporate wave setup and run-up into the uncertainty budget, and use higher-resolution DEMs or satellite-derived beach slopes.
6. Test human and geomorphic drivers (sediment supply, mangrove cover, coastal structures, reef extent) statistically.
7. Build a zone- and hotspot-specific decision-support layer for county governments, and feed uncertainty-weighted rates into the national Coastal Vulnerability Index.
8. Publish the site validation dataset and the transect-level erosion dataset as standalone data papers.
