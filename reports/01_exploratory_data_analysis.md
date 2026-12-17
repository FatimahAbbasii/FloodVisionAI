# FloodVisionAI
## Exploratory Data Analysis Report

| Project information | Details |
|---|---|
| Author | Fatimah Abbasi |
| Project | FloodVisionAI |
| Research domain | Earth Observation, Remote Sensing and Geospatial AI |
| Dataset | SEN12FLOOD |
| Phase | 03 — Exploratory Data Analysis |
| Status | Completed |

---

## 1. Executive Summary

FloodVisionAI investigates the effectiveness of machine learning for flood detection using Sentinel-1 Synthetic Aperture Radar (SAR) and Sentinel-2 multispectral satellite imagery.

The exploratory data analysis phase examined the complete locally acquired SEN12FLOOD dataset, including its metadata structure, geographic distribution, temporal coverage, raster characteristics, data quality and suitability for multi-sensor machine learning.

The analysis established a candidate experimental cohort of 1,490 temporally matched, label-consistent satellite observation pairs distributed across 321 geographic locations.

Significant challenges were identified, including class imbalance, label-associated missing imagery, constant-value rasters, geographic sampling bias and temporal differences between satellite acquisitions.

These findings inform the preprocessing methodology and controlled experimental design.

## 2. Research Question

How effectively can machine learning models detect flooding using Sentinel-1 SAR and Sentinel-2 multispectral imagery, and how does combining these sensors compare with using either sensor independently?

### 2.1 Research Objectives

- Investigate the effectiveness of SAR-based flood classification.
- Investigate the effectiveness of multispectral flood classification.
- Evaluate the potential benefits of multi-sensor fusion.
- Establish a reproducible geospatial machine learning pipeline.
- Evaluate model generalization across geographically separated observations.
- Develop an interactive Earth Observation visualization dashboard.

## 3. Dataset Overview

SEN12FLOOD provides radar and multispectral satellite observations associated with geographic locations and flood classification labels.

### 3.1 Dataset Inventory

| Metric | Result |
|---|---:|
| Total dataset size | 18.57 GB |
| Total files | 36,124 |
| TIFF raster files | 36,053 |
| Geographic locations | 335 |
| Sentinel-1 observations | 3,957 |
| Sentinel-2 observations | 3,131 |
| Total metadata observations | 7,088 |

The number of raster files does not represent the number of independent observations because radar polarizations and multispectral bands are stored separately.

### 3.2 Dataset Provenance

- Dataset: SEN12FLOOD
- Original dataset resource: https://mlhub.earth/data/sen12floods
- Dataset DOI: https://doi.org/10.21227/w6xz-s898
- Local distribution: Kaggle

Dataset redistribution and radiometric processing documentation require further verification. The repository's software license does not automatically apply to the source dataset.

## 4. Metadata Analysis

The original hierarchical JSON metadata was transformed into structured tabular representations.

Extracted attributes included:

- Geographic location identifiers
- Observation identifiers
- Satellite sensor
- Acquisition date
- Flood classification label
- Acquisition filename
- Radar orbit direction
- Optical data coverage indicator

### 4.1 Identifier Consistency

Both satellite sensors contain 335 geographic location identifiers corresponding to physical dataset directories.

However, 49 potential identifier collisions were identified when converting identifiers into integers.

Identifiers such as `0061` and `61` can represent geographically distinct locations.

**Methodological decision:** Original location identifiers are preserved as strings throughout the processing pipeline.

### 4.2 Original Class Distribution

| Sensor | Flood | Non-flood | Total |
|---|---:|---:|---:|
| Sentinel-1 | 1,374 | 2,583 | 3,957 |
| Sentinel-2 | 1,199 | 1,932 | 3,131 |
| Combined | 2,573 | 4,515 | 7,088 |

The original metadata contains no missing or unexpected flood classification labels.

## 5. Missing Data Investigation

A total of 894 Sentinel-2 observations lack acquisition filenames.

The expected filename recovery procedure identified no corresponding spectral band files for these records under the investigated naming convention.

### 5.1 Label-Associated Missingness

| Classification | Missing filenames | Total observations | Missing rate |
|---|---:|---:|---:|
| Flood | 670 | 1,199 | 55.88% |
| Non-flood | 224 | 1,932 | 11.59% |

Missing filenames are approximately 4.82 times more prevalent among flood-labelled observations.

This indicates label-associated missingness and introduces potential selection bias into the available optical dataset.

The underlying cause of missing imagery has not been established.

### 5.2 Experimental Implications

Primary sensor comparison experiments will use identical matched samples to reduce differences caused by unequal sample availability.

However, this does not eliminate selection bias relative to the original dataset or the wider population of flood events.

## 6. Geographic Analysis

All 335 geographic metadata footprints were successfully extracted and validated for both sensors.

| Geographic metric | Result |
|---|---:|
| Valid Sentinel-1 footprints | 335 |
| Valid Sentinel-2 footprints | 335 |
| Matching cross-sensor footprints | 335 |
| Mean footprint area | 26.215 km² |
| Positive-area overlapping footprint pairs | 0 |

Interactive geographic visualization revealed substantial spatial concentration across southern Africa, the Middle East, Australia and western Africa.

The dataset should not be considered a geographically representative sample of global flooding.

Although no positive-area metadata footprint overlaps were identified, nearby locations and shared flood events may introduce spatial and temporal dependencies.

Geographic grouping is therefore required before model training.

## 7. Temporal Analysis

| Sensor | Earliest acquisition | Latest acquisition |
|---|---|---|
| Sentinel-1 | 2018-12-15 | 2019-05-17 |
| Sentinel-2 | 2018-12-13 | 2019-05-20 |

The dataset exhibits uneven temporal coverage across the observation period.

Acquisition frequencies describe the dataset's sampling characteristics rather than global flood occurrence rates.

Temporal correspondence is particularly important because surface water conditions may change between satellite acquisitions.

## 8. Satellite Raster Exploration

### 8.1 Sentinel-1 SAR

The investigated Sentinel-1 observation contains VV and VH radar polarizations.

Example raster characteristics include:

- Floating-point pixel representation
- Geographic coordinate reference system EPSG:4326
- Positive stored radar values
- Single-band raster structure

The physical interpretation and calibration of stored radar values require verification before applying logarithmic transformations.

### 8.2 Sentinel-2 Multispectral Imagery

The investigated optical observation contains 12 spectral bands with multiple spatial resolutions.

| Spatial resolution | Spectral bands |
|---|---|
| 10 m | B02, B03, B04, B08 |
| 20 m | B05, B06, B07, B8A, B11, B12 |
| 60 m | B01, B09 |

The initial optical feature configuration uses B02, B03, B04, B08, B11 and B12.

These bands provide visible, near-infrared and shortwave-infrared information relevant to surface water detection.

### 8.3 Spectral Water Indices

Two spectral indices were investigated:

**Normalized Difference Water Index (NDWI)**

NDWI = (B03 − B08) / (B03 + B08)

**Modified Normalized Difference Water Index (MNDWI)**

MNDWI = (B03 − B11) / (B03 + B11)

Both indices provide candidate spectral features for surface water detection.

Neither index constitutes verified flood segmentation ground truth. Permanent water, cloud contamination, mixed pixels and other environmental conditions may influence index responses.

## 9. Full Dataset Raster Quality Assessment

All 36,053 TIFF files were subjected to automated raster quality screening.

The assessment examined readability, coordinate reference systems, raster dimensions, pixel validity, constant values and numerical characteristics.

| Quality metric | Result |
|---|---:|
| Total TIFF files inspected | 36,053 |
| Successfully read | 36,016 |
| Unreadable files | 37 |
| Entirely invalid readable rasters | 0 |
| Constant-value rasters | 2,756 |
| Unclassified TIFF files | 1 |

All identified constant-value rasters contained exclusively zero-valued pixels.

These may represent missing-data placeholders or processing anomalies, although their underlying cause has not been confirmed.

Successful raster decoding does not establish atmospheric quality, radiometric accuracy or scientific suitability.

## 10. Observation-Level Validation

Raster-level findings were aggregated into observation-level technical eligibility assessments.

| Sensor | Original observations | Retained observations | Retention |
|---|---:|---:|---:|
| Sentinel-1 | 3,957 | 3,701 | 93.53% |
| Sentinel-2 | 3,131 | 2,038 | 65.09% |
| Combined | 7,088 | 5,739 | 80.97% |

The retained observations constitute technically screened candidates rather than fully preprocessed machine learning inputs.

Additional spatial alignment, radiometric and optical quality checks remain necessary.

## 11. Multi-Sensor Temporal Matching

Optimal one-to-one temporal matching was performed using acquisition dates and original geographic location identifiers.

Flood labels were not used to determine the initial matching assignments.

### 11.1 Temporal Sensitivity Analysis

| Maximum date difference | Matched pairs | Locations | Label agreement |
|---|---:|---:|---:|
| 0 days | 390 | 213 | 100.00% |
| 1 day | 940 | 284 | 100.00% |
| 2 days | 1,350 | 321 | 100.00% |
| 3 days | 1,493 | 321 | 99.80% |
| 5 days | 1,727 | 335 | 99.83% |
| 7 days | 1,821 | 335 | 98.35% |

A maximum three-day acquisition difference was selected for the primary experimental configuration.

This represents a methodological compromise between sample availability and temporal correspondence rather than a universally optimal threshold.

Alternative temporal tolerances are retained for sensitivity analysis.

### 11.2 Label Consistency

The three-day configuration produced 1,493 matched pairs with a mean acquisition difference of 1.22 days.

Three pairs contained conflicting flood labels and were separated from the primary candidate cohort.

The conflicting observations may reflect changing flood conditions or annotation inconsistencies. Their underlying cause remains unresolved.

## 12. Candidate Experimental Cohort

| Metric | Result |
|---|---:|
| Matched candidate samples | 1,490 |
| Geographic locations | 321 |
| Flood samples | 296 |
| Non-flood samples | 1,194 |
| Flood prevalence | 19.87% |
| Non-flood prevalence | 80.13% |
| Non-flood to flood ratio | 4.03:1 |

A majority-class classifier could achieve 80.13% accuracy without identifying any flood samples.

Consequently, accuracy alone is insufficient for evaluating flood detection performance.

The primary evaluation will prioritize flood-class F1-score, precision, recall, balanced accuracy and precision-recall AUC.

## 13. Controlled Experimental Design

| Experiment | Input configuration |
|---|---|
| A — SAR-only | Sentinel-1 VV and VH |
| B — Optical-only | Sentinel-2 multispectral bands |
| C — Sensor fusion | Combined SAR and optical inputs |

All primary experiments will use identical eligible samples and geographic partitions.

This design supports a controlled comparison of sensor configurations while reducing confounding effects associated with different sample populations.

## 14. Scientific Limitations

The following limitations must be considered when interpreting future model performance:

- Geographic sampling imbalance
- Temporal sampling imbalance
- Label-associated optical missingness
- Substantial class imbalance
- Observation-level rather than pixel-level flood labels
- Potential spatial and event-level dependencies
- Temporal differences between sensor acquisitions
- Selection effects introduced by technical screening and label agreement requirements
- Unverified radiometric processing assumptions
- Potential optical cloud contamination

Cross-sensor label agreement does not independently establish annotation accuracy.

Model performance on this dataset cannot automatically be generalized to all geographic regions, flood types or operational monitoring conditions.

## 15. Reproducibility

The exploratory analysis is implemented in:

`notebooks/01_dataset_exploration.ipynb`

The software environment is described in:

`environment.yml`

The candidate experimental inventory is generated locally at:

`data/processed/matching/experimental_candidates.csv`

Raw satellite imagery and generated data inventories are excluded from version control.

The original dataset is preserved separately from processed outputs.

## 16. Next Phase: Data Preprocessing

The preprocessing phase will address:

1. Geographic and event-aware dataset partitioning.
2. Coordinate reference system harmonization.
3. Spatial alignment and resolution standardization.
4. Sensor-specific radiometric representation.
5. Missing-data and optical quality assessment.
6. Multi-channel tensor construction.
7. Training-only normalization statistics.
8. Automated preprocessing quality assurance.
9. Reusable Python processing modules.

## 17. Conclusion

The exploratory data analysis phase established a structured and reproducible foundation for the FloodVisionAI research project.

The complete dataset was inventoried, technical quality issues were identified, geographic and temporal characteristics were investigated, and a candidate multi-sensor experimental cohort was constructed.

The resulting inventory provides the foundation for controlled SAR-only, optical-only and sensor-fusion flood classification experiments.

**Phase 03 — Exploratory Data Analysis: Completed.**

**Next phase — Data Preprocessing.**