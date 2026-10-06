# Data Not in This Repository

To keep the repository light and avoid sharing manuscript drafts publicly, the `.gitignore` file excludes:

| Extension | Typical content |
|---|---|
| `.docx`, `.doc` | Manuscript drafts, reviewer responses, supplementary material |
| `.pdf` | Manuscript PDF and figure PDFs |
| `.nc` | EOT20 tide constituents, GLORYS12V1 sea level |
| `.tif`, `.tiff` | SRTM elevation and slope rasters |

Folders that contain only excluded files hold a `.gitkeep` placeholder so the folder structure is still visible on GitHub.

## Excluded files and how to restore them

| Folder | Excluded files | How to restore |
|---|---|---|
| `Manuscript/Author_inputs/` | Co-author reviewed manuscripts and responses | Available from the author on request |
| `Manuscript/Frontiers_submission/` | Revised manuscript, PDF, supplementary material, response to reviewers | Published version via the journal once accepted |
| `Master_raw/EOT20_tides/` and subfolders | 17 ocean and 17 load tide constituent files | Download EOT20 from SEANOE (see [Data Sources](Data-Sources)) |
| `Master_raw/Sea_Surface_height/` | `GLORYS12V1_zos_Kenya_1995_2025_monthly.nc` | Copernicus Marine Data Store, product `GLOBAL_MULTIYEAR_PHY_001_030` |
| `Outputs/Elevation_slope/` | SRTM DEM and slope GeoTIFFs | Rerun `codes/04_SRTM_Coastal_DEM_and_Slope.ipynb` |
| `Outputs/Figures/zold/`, `Outputs/Site_validation/figures/`, `Geostatistics/` | PDF versions of figures | PNG and JPG versions are kept in the repository |

## Large files

GitHub rejects individual files above 100 MB. Check these before pushing and, if needed, track them with Git LFS or archive them on Zenodo:

- `Master_raw/Satellite_Coastlines_GEE/Shorelines_2000_2024/Shorelines_2000_2024.zip`
- GeoPackages in `Master_raw/Transect_rates/` and `Outputs/GLORYS_attribution/`
- `Outputs/GLORYS_attribution/ke_GLORYS_coastal_pixels_monthly_1995_2025.csv`

## Long-term archiving

For the thesis and journal data availability statement, consider depositing a full snapshot (including excluded data where licences allow) on Zenodo, which issues a DOI that can be cited.
