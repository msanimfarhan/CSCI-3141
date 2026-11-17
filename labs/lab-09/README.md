Name: MD SANIM FARHAN
Banner ID: B00906667
Dalhousie Email: md254274@dal.ca
GitHub Username: msanimfarhan
Course: CSCI 3141
Lab Number: lab-09

SUBMISSION_SHA= ce1b990d124416b78556731b7a30624de60a931d
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/ce1b990d124416b78556731b7a30624de60a931d

## Dataset

Dataset: ENFOR Canada Biomass Data
Publisher: Natural Resources Canada
Official URL: https://open.canada.ca/data/en/dataset/fbad665e-8ac9-4635-9f84-e4fd53a6253c
Licence: Open Government Licence – Canada
Access date: November 17, 2026

## Retrieval and preparation

Download the English CSV and metadata DOC from the official record.
Keep their original filenames in data/:

- EnforCanadaBiomassFinalData_v2007-ENG.csv
- EnforCanadaBiomassMetadata_v2010-ENG.doc

Merge the two spelling variations and keep species with at least
500 trees before cleaning. This keeps 5,338 trees in six species.
Remove 477 rows with missing measurements, leaving 4,861 trees.

Classification uses trunk diameter, height, and wood, bark, and
crown shares. Regression predicts total dry mass from diameter
and height. IDs and geographic columns are not predictors.

Keep a stratified 25% test set. Choose pruning using five-fold
cross-validation on training rows and the 1-SE rule.
Regression uses five ordinary shuffled folds.
All random seeds are 3141.

All trees require at least five rows per leaf. Classification
uses Gini, except the entropy comparison. Regression uses squared
error. Save generated evidence in results/.

## How to run

From labs/lab-09/, run:

```bash
jupyter nbconvert --execute --to notebook --inplace --ExecutePreprocessor.timeout=-1 lab-09.ipynb
```

This runs the notebook and regenerates the results.
The concise report is saved separately as report.pdf.

Requires the packages below, IPython, Jupyter nbconvert,
and a Python kernel. Create results/ if it does not exist.

## Environment

Python: 3.13.9
pandas: 2.2.3
NumPy: 2.1.3
scikit-learn: 1.6.1
Matplotlib: 3.10.0

## Submission

Commit the completed report, notebook, checklist, and evidence.
Record that commit’s full SHA and URL above, then commit the
README update separately.


Give the instructor access. Keep the work private until the
deadline passes and the instructor opens sharing.
Keep assessment history unchanged; make corrections in new commits.