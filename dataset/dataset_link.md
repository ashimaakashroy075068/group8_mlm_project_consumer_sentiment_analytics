
# Dataset Accessibility

## Dataset Information

- Dataset: Michigan Consumer Surveys Microdata
- Period: 1978–2025
- Domain: Consumer Sentiment and Economic Expectations
- Original Source: Kaggle
- Hosting Platform: Google Drive

## Original Source

https://www.kaggle.com/datasets/jamesbailey0/michigan-consumer-surveys-microdata-1978-2025

## Google Drive Dataset Folder

https://drive.google.com/drive/folders/1Xu_w_Fyr_qoiJ6GeFF1JfPlFJITY2a3x?usp=sharing

## Primary Dataset

- File: Michigan Consumer Surveys Microdata Raw.csv
- Format: CSV
- Expected Size: 124,564,828 bytes
- Purpose: Primary dataset for both MLM projects

### Google Drive Link

https://drive.google.com/file/d/1UsgYfo5TFyK6kZTifefG6BHb6KJ_YbNt/view?usp=drive_link

### Google Drive File ID

1UsgYfo5TFyK6kZTifefG6BHb6KJ_YbNt

## Reference Dataset

- File: MichiganMicrodata.dta
- Format: Stata
- Expected Size: 88,400,133 bytes
- Purpose: Variable metadata and data dictionary preparation

### Google Drive Link

https://drive.google.com/file/d/1mpwkCIEAfcUWejccBZuDCheiIlJ73Z3R/view?usp=drive_link

### Google Drive File ID

1mpwkCIEAfcUWejccBZuDCheiIlJ73Z3R


## Accessibility

- Intended Access Level: Anyone with the link
- Intended Permission: Viewer
- Download Method: Python gdown library
- Accessibility Validation: Passed
- Validation Date: 17 December 2026
- Validation Environment: Google Colab

## Dataset Validation Results

| Validation Criterion | Primary CSV | Reference DTA |
|---|---|---|
| Download Successful | Yes | Yes |
| Expected Size (Bytes) | 124564828 | 88400133 |
| Actual Size (Bytes) | 124564828 | 88400133 |
| Number of Variables | 112 | 112 |
| File Size Verified | True | True |
| Python Compatibility | Passed | Passed |

Both datasets were successfully downloaded and
read using Python in Google Colab.

All dataset accessibility tests passed.

The original dataset files will be retained without
modification throughout the project lifecycle.

File-size validation confirms matching file sizes.
Detailed schema and metadata validation will be
performed during Phase 2.

## Usage

Both Machine Learning projects will access the same
original dataset to ensure consistency, reproducibility
and standardized sampling.

The original dataset files are hosted externally and
are not committed directly to GitHub.

The CSV file will serve as the primary analytical
dataset, while the Stata file will support metadata
inspection and data dictionary preparation.
