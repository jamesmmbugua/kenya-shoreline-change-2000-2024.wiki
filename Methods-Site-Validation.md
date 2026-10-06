# Methods: Site Validation

Script: `codes/08_Site_Validation.ipynb`
Report: `Outputs/Site_validation/site_validation_report.txt`

## Field data

Coastal erosion survey points (`Master_raw/Ground_surveys/coastal_erosion_82sites.shp`) and the site-based table (`Master_raw/Transect_rates/ken_shoreline_study_site based_surveys.csv`) record observed shoreline condition, beach width and coastal interventions at survey sites.

> Add survey details: who collected the data, when, and the field protocol.

## Steps

| Step | Description | Output table |
|---|---|---|
| 1 | Clean and standardise site records | `step1_sites_cleaned.csv` |
| 2 | Classify sites by zone | `step2_classification_by_zone.csv` |
| 3 | Beach width by field category | `step3_beach_width_by_category.csv` |
| 4 | Coastal interventions (for example seawalls) by class | `step4_interventions.csv`, `step4_intervention_by_class.csv` |
| 6 | Match each site to its nearest DSAS transect and build the confusion matrix | `step6_site_transect_raw.csv`, `step6_confusion_counts.csv` |
| 7 | Agreement by zone; recall and precision per class | `step7_agreement_by_zone.csv`, `step7_per_class_recall_precision.csv` |
| 8 | Bootstrap confidence intervals for agreement | `step8_bootstrap_ci.csv` |
| 9 | WLR distribution by field class | `step9_wlr_by_field_class.csv` |
| 10 | Sensitivity to matching distance and class rules | `step10_sensitivity.csv` |

## Manuscript outputs

- Tables S3 (confusion matrix), S4 (agreement sensitivity and by zone), S5 (field validation sites)
- Figures 9 (site categories by zone) and 10 (beach width by category)
- Summary statistics: `Outputs/Tables/Text_statistics/Section_4.2.6_Site_validation_statistics.csv`
