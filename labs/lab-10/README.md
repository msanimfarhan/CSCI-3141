# CSCI 3141 — Lab 10

- Name: MD SANIM FARHAN
- Banner ID: B00906667
- Dalhousie Email: md254274@dal.ca
- GitHub Username: msanimfarhan
- Course: CSCI 3141
- Lab Number: lab-10

SUBMISSION_SHA= fe05308a6468d4b0a9744bb87a20a43cb05a2076
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/fe05308a6468d4b0a9744bb87a20a43cb05a2076

## Dataset

- Dataset: Nova Scotia Lake Chemistry Data
- Publisher: Nova Scotia Environment and Climate Change
- Official URL: https://data.novascotia.ca/d/vn55-yjyi
- Licence: Nova Scotia Open Government Licence
- Access date: November 25, 2026

## Retrieval and preparation

Download the CSV from the official record and save it as
`data/Nova_Scotia_Lake_Chemistry_Data_20261125.csv`.

Keep samples taken at a depth of 0 m. Remove rows missing pH, colour,
calcium, conductivity, sulphate, or the sample date. This leaves 803
samples. The models predict pH from colour, calcium, conductivity, and
sulphate.

Use seed 3141 to split the data into 602 training and 201 test samples.
Choose the tree size with five-fold cross-validation and the 1-SE rule.
The tree went from 96 to 9 leaves at a pruning alpha of 0.010261855.
Use 30 repeats for each permutation check.

## How to run

From `labs/lab-10/`, run these commands in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path results
jupyter nbconvert --execute --to notebook --stdout --ExecutePreprocessor.timeout=-1 lab-10.ipynb > $null
```

The notebook regenerates the tables and plots in `results/`.
The concise report is saved separately as `report.pdf`.

## Environment

- Python 3.13.9
- pandas 2.2.3
- NumPy 2.1.3
- scikit-learn 1.6.1
- Matplotlib 3.10.0

Running the notebook also requires Jupyter nbconvert and a Python kernel.

## Submission

Commit the completed report, notebook, checklist, and evidence. Record
that commit’s full SHA and URL above, then commit the README update
separately.

Give the instructor access. Keep the work private until the deadline
passes and the instructor opens sharing. Make corrections in new commits.