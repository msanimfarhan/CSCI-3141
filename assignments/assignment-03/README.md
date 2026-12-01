# CSCI 3141 — Assignment 03

- Name: MD SANIM FARHAN
- Banner ID: B00906667
- Dalhousie Email: md254274@dal.ca
- GitHub Username: msanimfarhan
- Course: CSCI 3141
- Assignment: assignment-03

SUBMISSION_SHA= c9cb68f327085a726eea05dfe18f6530644c4741
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/c9cb68f327085a726eea05dfe18f6530644c4741

## Analytical question

Can we group the wholesaler’s customers by what they spend each year?
If so, what do customers in each group spend more or less on?

## Dataset

- Dataset: Wholesale Customers
- Contributor: Margarida Cardoso (2013)
- Publisher: UCI Machine Learning Repository
- Official record: https://archive.ics.uci.edu/dataset/292
- Direct CSV: https://archive.ics.uci.edu/static/public/292/data.csv
- DOI: https://doi.org/10.24432/C5030X
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Access date: 12/01/2026
- SHA-256: `c3d018c643565b85cee733c4a2ac76dd76e080e857cb23f0ccfcc2e15a6c17ef`

## Retrieval and preparation

Download the CSV from UCI and save it as
`data/Wholesale customers data.csv`. Keep the CSV out of Git.

The file has 440 rows and eight columns with no missing values. Each row
represents one customer. I took the natural log of the six annual spending
columns and standardized them before comparing Euclidean and Manhattan
distance. I chose Euclidean distance and compared two-group k-means with
Ward clustering. I used `Channel` and `Region` only to check the k-means
groups after fitting. The main analysis kept all 440 customers.

The main random seed was `3141`. The 50 bootstrap samples used seed `3141`,
and each bootstrap k-means fit used `random_state=0`. The separate check of
starting centres used seeds `1` through `25`.

## How to run

From `assignments/assignment-03/`, run these commands in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path results | Out-Null
jupyter nbconvert --execute --to notebook --stdout --ExecutePreprocessor.timeout=-1 assignment-03.ipynb > $null
```

The notebook regenerates the tables and figures in `results/`.
The concise report is submitted separately as `report.pdf`.

## Environment

- Python 3.13.9
- pandas 2.2.3
- NumPy 2.1.3
- Matplotlib 3.10.0
- SciPy 1.15.3
- scikit-learn 1.6.1

Running the notebook also requires Jupyter nbconvert and a Python kernel
with these packages.

## Submission

Commit the completed report, notebook, README, and generated evidence.
Record that commit’s full SHA and immutable URL above. Commit the README
update separately, then push both commits to the default branch.

Give the instructor access. Keep the work private until the deadline
has passed and the instructor opens sharing. Make corrections in new commits.