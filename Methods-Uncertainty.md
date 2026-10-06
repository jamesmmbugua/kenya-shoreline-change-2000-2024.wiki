# Methods: Uncertainty

Scripts: `03_EOT20_Tidal_Uncertainty.ipynb`, `04_SRTM_Coastal_DEM_and_Slope.ipynb`, `05_DSAS_Shoreline_Uncertainty.ipynb`

Each annual shoreline carries an uncertainty value that DSAS uses to weight the regression and compute confidence intervals. Three sources are combined.

## 1. Georeferencing (positional) error

Landsat scenes report a geometric accuracy (RMSE). For each year, the RMSE of the majority sensor is taken from `Outputs/Landsat_sensor_summary/year_geometric_rmse_majority_sensor.csv`.

## 2. Pixel (digitisation) error

The 30 m Landsat pixel limits how precisely the land-water boundary can be located. This term is held constant across years.

## 3. Tidal error

Images are taken at different tidal stages, which shifts the waterline horizontally.

1. **Tide at acquisition:** tide height at each scene's acquisition time was predicted with the EOT20 model using pyTMD (ocean and load tides, 17 constituents).
2. **Validation:** EOT20 predictions were compared with the Mombasa tide gauge; harmonic analysis of the gauge record used UTide. Results are in `Outputs/EOT20_PMSL_tide/Mombasa_EOT20_validation_summary.csv` and Table A1.
3. **Vertical to horizontal conversion:** the vertical tidal spread for each year was converted to horizontal displacement using the coastal slope from SRTM (horizontal error = vertical error / tan(slope)).

## 4. Profile adequacy diagnostic

Before using SRTM slopes, cross-shore profiles of 90 m were checked for adequacy (enough valid elevation samples, realistic gradients). Raw and quality-controlled diagnostics are in `Outputs/DSAS_Uncertainty/01_...RAW.csv` and `02_...QC.csv`.

## 5. Combined uncertainty

The three terms were combined in quadrature (root sum of squares) for each year:

```
U_total = sqrt( U_georef^2 + U_pixel^2 + U_tide^2 )
```

The full annual matrix is in `Outputs/DSAS_Uncertainty/04_Annual_DSAS_Uncertainty_Error_Matrix.csv` and Table A2. The value is written to the `uncertainty` field of `ke_shorelines_2000_2024_DSAS_READY`.

> Confirm the pixel error value and any additional terms against Section 3 of the manuscript.
