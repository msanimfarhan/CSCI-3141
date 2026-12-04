# CSCI 3141 — Lab 11

- Name: MD SANIM FARHAN
- Banner ID: B00906667
- Dalhousie Email: md254274@dal.ca
- GitHub Username: msanimfarhan
- Course: CSCI 3141
- Lab Number: lab-11

SUBMISSION_SHA= d31fcf666705e71a2f07a0f5ff74696835fafa65
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/d31fcf666705e71a2f07a0f5ff74696835fafa65

## Dataset

- Dataset: National Tree Seed Centre Tree Seed Traits
- Publisher: Natural Resources Canada
- Official URL: https://open.canada.ca/data/en/dataset/c3d02090-959d-4762-a5ff-77339c7414b6
- Licence: Open Government Licence – Canada
- Access date: December 3, 2026

## Retrieval and preparation

From the official record, download **Traits data** and **Data dictionary**.
Save them as `data/ntcs-trait-data_cnsf-donnees-trait2.csv` and
`data/ntcs-cnsf_dictionary-dictionnaire.csv`.

Start with 7,194 records. Remove the 6,521 records missing at least one
of the four traits. Keep the earliest complete germination test when
a seedlot has more than one complete record. This leaves 672 seedlots.

Use thousand-seed weight, moisture, normal germination, and viability
for clustering. Apply the natural log to weight and moisture with no
offset, then scale all four traits to unit standard deviation. Keep
species aside for comparison after fitting.

Use seed 3141 and 25 starts for each k-means fit from 2 to 8 groups.
Select four groups using the WCSS curve and mean silhouette. Check
25 single-start fits using seeds 3141 through 3165. Use seed 3141 for
50 independent column shuffles and seed 3142 for 50 bootstrap samples.
Compare the groups with species and Ward clustering, then check DBSCAN
noise at the chosen radius, half that radius, and double it.

## How to run

From `labs/lab-11/`, run these commands in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path results
$env:LOKY_MAX_CPU_COUNT = "3"
$env:OMP_NUM_THREADS = "3"
jupyter nbconvert --execute --to notebook --stdout --ExecutePreprocessor.timeout=-1 lab-11.ipynb > $null
```

The notebook regenerates the tables and plots in `results/`.
The concise report is saved separately as `report.pdf`.

## Environment

Python: 3.13.9
numpy: 2.1.3
pandas: 2.2.3
matplotlib: 3.10.0
scipy: 1.15.3
scikit-learn: 1.6.1

Running the notebook also requires Jupyter nbconvert and a Python kernel.

## Submission

Commit the completed report, notebook, checklist, and supporting tables
and figures. Record that commit’s full SHA and URL above, then commit
the README update separately. Push both commits to the default branch.

Give the instructor access. Keep the work private until the deadline
passes and the instructor opens sharing. Make corrections in new commits.