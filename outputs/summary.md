# Data quality summary

**Batch:** weekly batch, seed 202648, run 2026-11-23

600 farmer registrations and 600 farm boundaries checked against 9 checks. Registration dates are checked against the export date, 2026-06-30.
**89.3% of records are clean**; 76 issues were found on 64 records. Every issue is listed in `issues.csv`.

## Overview

|  | Records | Share |
|:---|---:|---:|
| Clean (no issues) | 536 | 89.3% |
| At least one error | 64 | 10.7% |
| Warnings only | 0 | 0.0% |
| Total | 600 | 100.0% |

## Issues by check and severity

| Check | Errors | Warnings | Records flagged |
|:---|---:|---:|---:|
| required_fields_missing | 8 | 0 | 8 |
| duplicate_registration | 12 | 0 | 12 |
| future_registration_date | 5 | 0 | 5 |
| gps_invalid | 8 | 0 | 8 |
| gps_outside_county | 8 | 0 | 8 |
| polygon_invalid | 7 | 0 | 7 |
| farm_area_implausible | 8 | 0 | 8 |
| farm_point_outside_polygon | 0 | 0 | 0 |
| farm_overlap | 20 | 0 | 20 |

## Issues by county

| County | Records | Flagged records | Share flagged | Issues | Errors | Most common issue |
|:---|---:|---:|---:|---:|---:|:---|
| Bungoma | 103 | 13 | 12.6% | 19 | 19 | farm_overlap (8) |
| Kakamega | 132 | 15 | 11.4% | 17 | 17 | polygon_invalid (4) |
| Nakuru | 116 | 13 | 11.2% | 17 | 17 | farm_overlap (6) |
| Meru | 127 | 13 | 10.2% | 13 | 13 | required_fields_missing (5) |
| Uasin Gishu | 121 | 9 | 7.4% | 9 | 9 | farm_area_implausible (3) |
| (blank) | 1 | 1 | 100.0% | 1 | 1 | required_fields_missing (1) |

## Issues by enumerator (top 10 by share flagged)

| Enumerator | Records | Flagged records | Share flagged | Issues | Errors | Most common issue |
|:---|---:|---:|---:|---:|---:|:---|
| ENUM-BGM-02 | 33 | 6 | 18.2% | 8 | 8 | farm_overlap (4) |
| ENUM-MRU-03 | 38 | 6 | 15.8% | 6 | 6 | required_fields_missing (2) |
| ENUM-BGM-01 | 39 | 6 | 15.4% | 9 | 9 | duplicate_registration (3) |
| ENUM-NKR-03 | 41 | 6 | 14.6% | 7 | 7 | farm_overlap (3) |
| ENUM-NKR-01 | 47 | 6 | 12.8% | 9 | 9 | duplicate_registration (3) |
| ENUM-KKG-03 | 57 | 7 | 12.3% | 7 | 7 | polygon_invalid (3) |
| ENUM-KKG-02 | 44 | 5 | 11.4% | 6 | 6 | future_registration_date (2) |
| ENUM-MRU-01 | 46 | 4 | 8.7% | 4 | 4 | required_fields_missing (3) |
| ENUM-UGS-03 | 35 | 3 | 8.6% | 3 | 3 | required_fields_missing (2) |
| ENUM-UGS-01 | 47 | 4 | 8.5% | 4 | 4 | gps_invalid (1) |

## Evaluation against planted errors

The input is simulated, so we know which errors were planted (`planted_errors.csv`). **Recall** is the share of planted errors that the check designed for them caught. **Explained** flags are on records that are part of a planted error, including expected side effects (a duplicate registration re-walks the same farm, so it also trips `farm_overlap`). Any other flag is a **possible false alarm** to review.

| Check | Planted | Recall | Records flagged | Explained by planted errors | Possible false alarms |
|:---|---:|---:|---:|---:|---:|
| required_fields_missing | 8 | 8/8 (100%) | 8 | 8 | 0 |
| duplicate_registration | 6 | 6/6 (100%) | 12 | 12 | 0 |
| future_registration_date | 5 | 5/5 (100%) | 5 | 5 | 0 |
| gps_invalid | 8 | 8/8 (100%) | 8 | 8 | 0 |
| gps_outside_county | 8 | 8/8 (100%) | 8 | 8 | 0 |
| polygon_invalid | 7 | 7/7 (100%) | 7 | 7 | 0 |
| farm_area_implausible | 8 | 8/8 (100%) | 8 | 8 | 0 |
| farm_point_outside_polygon | 0 | n/a | 0 | 0 | 0 |
| farm_overlap | 8 | 8/8 (100%) | 20 | 20 | 0 |

Overall: 58 of 58 planted errors caught (100.0%); 0 possible false alarm(s).
