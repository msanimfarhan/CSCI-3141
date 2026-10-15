Name: MD SANIM FARHAN

Banner ID: B00906667

Dalhousie Email: md254274@dal.ca

GitHub Username: msanimfarhan

Course: CSCI 3141

Lab Number: lab-04

Repository URL: https://github.com/msanimfarhan/CSCI-3141

SUBMISSION_SHA= 83fea2d4c6e8c4bbdc0bd9ba55e5886585cb65e4

SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/83fea2d4c6e8c4bbdc0bd9ba55e5886585cb65e4


## Dataset

Dataset: Low Carbon Communities Grant Recipients
Publisher: Nova Scotia Department of Energy
Official URL: https://data.novascotia.ca/d/p9y5-d99g
Licence: Nova Scotia Open Government Licence
Access date: October 15, 2026

Each row represents one funded project. The downloaded dataset
contains 113 rows and seven columns.


## Retrieval and preparation

Open the official dataset page, select Export, and download the CSV.
Save it unchanged as data/low-carbon-grants.csv.

The notebook preserves the original data and converts funding amounts
to numbers by removing dollar signs and commas. No records were removed.

Category labels differ between rounds, so the analysis compares total
funding and median project awards across published funding rounds.
Fiscal-year labels are retained unchanged, including overlapping ranges.

Generated tables and figures are saved in results/.
Funding awards do not establish environmental benefits.


## How to run

Run from labs/lab-04/ using an environment with pandas, Matplotlib,
IPython, nbconvert, and a working Python notebook kernel.

Pandoc and XeLaTeX must also be available on PATH.

jupyter nbconvert --execute --to pdf --no-input --output report "lab-04.ipnyb.ipynb"

This executes the notebook in a fresh kernel, regenerates the supporting
results, and creates report.pdf with code hidden.


## Environment

Windows with Anaconda
Python: 3.11.15
pandas: 3.0.3
Matplotlib: 3.11.0
Pandoc: 2.12
MiKTeX: 25.12, providing XeLaTeX

The analysis uses no random sampling.


## Submission

First commit the completed report, notebook, README, and supporting results.
Record that commit's full SHA and commit URL above.
Then commit the README update separately and push both commits.

Keep assessment work private until the instructor opens sharing.
Give the instructor access to the private work repository.