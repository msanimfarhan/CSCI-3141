Name: MD SANIM FARHAN
Banner ID: B00906667
Dalhousie Email: md254274@dal.ca
GitHub Username: msanimfarhan
Course: CSCI 3141
Lab Number: lab-08


SUBMISSION_SHA= c973ed7498c735e2c51d15aef8a67f6f0ecfd907
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/c973ed7498c735e2c51d15aef8a67f6f0ecfd907


## Dataset

Dataset: FunRoots Tree-Seedling Traits
Publisher: Natural Resources Canada
Official URL: https://open.canada.ca/data/en/dataset/d9c4d93f-2388-4158-b3cf-49a9ecea6b2c
Licence: Open Government Licence – Canada
Access date: November 2, 2026


## Retrieval and preparation

Download the seedlings CSV, data dictionary, and protocol from the
official record. Keep the original filenames in data/.

The notebook uses six size and root predictors to classify species.
One missing-height row is removed, leaving 337 seedlings.
Species with fewer than 10 complete rows are excluded; none qualify.
Identifiers, clade, and petiole/needle-specific traits are not predictors.

All models share five stratified outer folds. Outer and inner folds
use seed 3141. Scaling and tuning use training rows only.
Generated evidence is saved in results/.


## How to run

From labs/lab-08/, run:

```bash
jupyter nbconvert --execute --to pdf --no-input --ExecutePreprocessor.timeout=-1 --output report lab-08.ipynb
```

Requires the packages below, IPython, Jupyter nbconvert, a Python kernel,
Pandoc, and XeLaTeX. The command regenerates results and report.pdf.


## Environment

Python: 3.13.9
pandas: 2.2.3
NumPy: 2.1.3
scikit-learn: 1.6.1


## Submission

Commit the completed report, notebook, checklist, and supporting evidence.
Record that commit's full SHA and URL above, then commit the README
update separately. Push both commits to the default branch.

Give the instructor access. Keep the repository private until the
deadline has passed and the instructor opens sharing.
Preserve assessment history; make corrections in new commits.