# Data Not in This Repository

To keep the repository light and avoid publishing manuscript drafts before acceptance, `.gitignore` excludes:

| Extension | Typical content |
|---|---|
| `.docx`, `.doc` | Manuscript drafts, reviewer responses, Supplementary Material |
| `.pdf` | Manuscript PDF and PDF versions of figures |
| `.nc` | EOT20 tide constituents, GLORYS12V1 sea level |
| `.tif`, `.tiff` | SRTM elevation and slope rasters |

Folders containing only excluded files hold a `.gitkeep` placeholder so the structure stays visible.

## Excluded files and how to restore them

| Folder | Excluded files | How to restore |
|---|---|---|
| `Manuscript/Author_inputs/` | Co-author reviewed versions and responses | From the author on request |
| `Manuscript/Frontiers_submission/` | Revised manuscript, PDF, Supplementary Material, Response to Reviewers | Published version via *Frontiers in Marine Science* once accepted |
| `Master_raw/EOT20_tides/` and subfolders | 17 ocean and 17 load tide constituents | EOT20 from SEANOE ([Data Sources](Data-Sources)) |
| `Master_raw/Sea_Surface_height/` | `GLORYS12V1_zos_Kenya_1995_2025_monthly.nc` | Copernicus Marine, DOI 10.48670/moi-00021 |
| `Outputs/Elevation_slope/` | SRTM DEM and slope GeoTIFFs | Rerun `codes/04_SRTM_Coastal_DEM_and_Slope.ipynb` |
| Figure folders | PDF versions of figures | PNG and JPG versions are kept |

## Large files

GitHub rejects files above 100 MB. Check these before pushing and use Git LFS or Zenodo if needed:

- `Master_raw/Satellite_Coastlines_GEE/Shorelines_2000_2024/Shorelines_2000_2024.zip`
- GeoPackages in `Master_raw/Transect_rates/` and `Outputs/GLORYS_attribution/`
- `Outputs/GLORYS_attribution/ke_GLORYS_coastal_pixels_monthly_1995_2025.csv`

## Data availability

The Supplementary Material states that scripts, notebooks and site coordinates are deposited in the data repository. For a citable, permanent record, archive a release of this repository on Zenodo and cite the DOI in the manuscript's Data Availability statement.
