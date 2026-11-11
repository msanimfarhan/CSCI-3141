# CSCI 3141 Assignment 02 — Which Aviation Accidents Turn Fatal?

This analysis compares six models for predicting whether a reported Canadian
single-aircraft accident from 2000 onward was fatal. An accident is labelled
fatal when `TotalFatalCount` is greater than zero.

## Dataset

- Dataset: Air occurrence data from January 1995 to present
- Publisher: Transportation Safety Board of Canada (TSB)
- Source system: Aviation Safety Information System (ASIS)
- Licence: Open Government Licence – Canada
- Access date: November 11, 2026
- [Official TSB dataset page](https://www.tsb.gc.ca/eng/stats/aviation/data-5.html)
- [Aircraft CSV](https://www.tsb.gc.ca/sites/default/files/stats/ASISdb_MDOTW_VW_AIRCRAFT_PUBLIC.csv)
- [Occurrence CSV](https://www.tsb.gc.ca/sites/default/files/stats/ASISdb_MDOTW_VW_OCCURRENCE_PUBLIC.csv)
- [English data dictionary on the TSB download page](https://www.tsb.gc.ca/eng/stats/aviation/data-5.html)

## Retrieval

I downloaded the aircraft table, a fresh occurrence table, and the English
data dictionary in a web browser on the same day. I kept the original files
in the local `data/` directory and used PowerShell to record their byte sizes
and SHA-256 checksums. The raw CSVs are kept outside version control.

| Local filename | Size (bytes) | SHA-256 |
|---|---:|---|
| `ASISdb_MDOTW_VW_AIRCRAFT_PUBLIC.csv` | 52404257 | `981CF56DE4FC03747AC0E83B4007EBB104E3E475F45ADC7FA28404DDCEE83E29` |
| `ASISdb_MDOTW_VW_OCCURRENCE_PUBLIC.csv` | 82085682 | `019DA1EEAFA6074C9A664AB0A48714E7D91A5BB1BB742D3504EECCE38401E97D` |
| `MDOTW-ASIS-Master-dataset-inventory-and-dictionary-ENG.csv` | 94338 | `FB2C5F3F3D2762B365BBC2137D07ACF01098928A6BBE36A3283701BDCC1793F3` |

## How to Run

Place the three CSVs in `data/` using the filenames above. From
`assignments/assignment-02/`, run this command in PowerShell:

```powershell
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 assignment-02.ipynb
```

The notebook recreates the shared stratified folds using seed `3141` and
writes the analysis tables to `results/`.

To export `report.pdf` from the saved notebook outputs with the code hidden:

```powershell
jupyter nbconvert --to pdf --no-input --output report assignment-02.ipynb
```

## Runtime Environment

The notebook ran on Windows using Python 3.13.9, pandas 2.2.3,
scikit-learn 1.6.1, SciPy 1.15.3, ipykernel 6.29.5, and nbconvert 7.16.6.
The notebook also records these versions in `results/software-versions.csv`.

## Submission

SUBMISSION_SHA= 8dde52e96d0108029043eaab14d67522a65ac419
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/8dde52e96d0108029043eaab14d67522a65ac419