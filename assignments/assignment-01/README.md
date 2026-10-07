# CSCI 3141 — Assignment 01

Name: MD SANIM FARHAN
Banner ID: B00906667
Dalhousie Email: md254274@dal.ca
GitHub Username: msanimfarhan
Course: CSCI 3141
Assignment Number: assignment-01
Repository URL: https://github.com/msanimfarhan/CSCI-3141

SUBMISSION_SHA= 627602cd5dbdc116679a7e40a316640f715cb483
SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/627602cd5dbdc116679a7e40a316640f715cb483

## Dataset

Dataset: Air Occurrence Data From January 1995 to Present
Publisher: Transportation Safety Board of Canada
Source system: Aviation Safety Information System (ASIS)
Official URL: https://www.tsb.gc.ca/eng/stats/aviation/data-5.html
Licence: Open Government Licence - Canada
Access date and time: October 6, 2026, approximately 11:00 PM ADT (Halifax)

The original downloaded files are stored unchanged in data/raw/.
The analysis describes this downloaded snapshot.

## Retrieval

I downloaded the occurrence table, injuries table, and English
data dictionary using the official links below. I saved the files
in data/raw/ with their original filenames without editing them.

### English data dictionary

File: ASISdb-dd.csv
URL: https://www.tsb.gc.ca/sites/default/files/data/en/ASISdb-dd.csv
Size: 90726 bytes
SHA-256: CD9108B164AEA06FED413AF32DF3EF3130A6F5200AA6F28458E71C30D639CA46

### Injuries table

File: ASISdb_MDOTW_VW_INJURIES_PUBLIC.csv
URL: https://www.tsb.gc.ca/sites/default/files/stats/ASISdb_MDOTW_VW_INJURIES_PUBLIC.csv
Size: 4466406 bytes
SHA-256: C487681613598891E3B39A6FDADAB8261B4C24BB357BDC5A68A0F2558A57BDB2

### Occurrence table

File: ASISdb_MDOTW_VW_OCCURRENCE_PUBLIC.csv
URL: https://www.tsb.gc.ca/sites/default/files/stats/ASISdb_MDOTW_VW_OCCURRENCE_PUBLIC.csv
Size: 81871776 bytes
SHA-256: 3453ED12D8B360A93E936EA20FF7BF4F6C037C87D82D7A680E137EF5BDBFCDCE

File sizes and SHA-256 checksums were recorded using PowerShell.
Checksums identify the file contents; they do not establish the
download time.

## Descriptive Question

How did recorded Canadian aviation occurrence counts vary by region,
occurrence type, and year from 1995–2025, and how did fatal, serious,
and minor injury counts per occurrence differ between accidents
and incidents?

## Observational Unit and Filter

The final analytical table contains 29,477 rows and 16 columns.
Each row represents one occurrence, uniquely identified by OccID.

The filter retains CountryID_DisplayEng = CANADA and occurrence
years from 1995 through 2025. Partial-year 2026 records are excluded.

## Import and Column Reduction

The occurrence and injuries files are read as UTF-8, and the
dictionary is read as Windows-1252. Files use commas as delimiters
and double quotes around quoted fields.

Columns are initially imported as strings, preserving identifiers
and empty fields. The unexpected prefix on each data file's first
column name is checked and corrected to OccID.

Occurrence dates are converted using %Y-%m-%d %H:%M:%S.%f.
Count columns are converted to nullable integers. Non-empty values
that fail conversion raise an error.

Blank count fields are treated as missing, while recorded zeros
remain zero. Blank categorical fields are treated as missing.
The derived passenger status Unknown remains a category, separate
from an absent passenger record.

The occurrence reduction retains OccID, OccNo, OccDate, OccTime,
occurrence type, classification, region, province, country, and
the five total injury-status counts. Year is derived from OccDate.

English display labels are retained for interpretation. Redundant
category codes and French labels are excluded. Coordinates,
narrative text, detailed weather and event fields, and administrative
fields are excluded because they are not used in the comparisons.

Identical rows after column selection are removed. The resulting
occurrence table is checked for a unique OccID.

Column types, units, missingness, identifier status, and analytical
roles are saved in results/variable-audit.csv.

## Analysis and Join

Fatal, serious, and minor injury counts are summarized overall and
by occurrence type using counts, means, standard deviations,
minimums, quartiles, medians, and maximums.

Year, region, and province provide grouping variables with at least
three observed levels. Figures compare occurrence counts by year
and region.

The injuries table contains records for crew, passengers, and
ground categories. Completely identical rows are removed, and
occurrence-aircraft-category combinations are checked.

Passenger records are grouped by OccID to derive
PassengerFatalityStatus:
- Yes: at least one positive passenger fatality count.
- Unknown: no positive count and at least one missing count.
- No: all available passenger fatality counts are zero.

The aggregated feature is left joined to occurrences using OccID
with one-to-one validation. Both tables have unique, non-missing
join keys at this stage.

The join preserves 29,477 rows: 16,536 match passenger records
and 12,941 do not. Unmatched values remain missing.

Of the passenger occurrence IDs, 10,446 are outside the selected
subset but present in the full occurrence source. No passenger
or other injury occurrence IDs are absent from the full source.

Checks are saved in results/join-checks.csv.

## Files

- data/raw/: unchanged downloaded source files
- assignment-01.ipynb: complete Python analysis
- results/analytical-table.csv: final occurrence-level dataset
- results/variable-audit.csv: retained-column audit
- results/join-checks.csv: join integrity checks
- results/overall-injury-summary.csv: overall descriptive statistics
- results/injury-summary-by-type.csv: grouped descriptive statistics
- results/report-comparison-table.csv: report_table used in the report
- results/occurrences-by-year.pdf: annual occurrence figure
- results/occurrences-by-region.pdf: regional occurrence figure
- results/: supporting tables and software versions
- report.pdf: concise report
- README.md: provenance and execution instructions

## How to Run

Use the Python environment listed below. Ensure all three original
CSV files are present in data/raw/.

Open JupyterLab in assignments/assignment-01/, open
assignment-01.ipynb, and select Restart Kernel and Run All Cells.
Save the notebook after successful execution.

Alternatively, run from assignments/assignment-01/:

jupyter nbconvert --to notebook --execute --inplace assignment-01.ipynb

The notebook generates its tables, figures, and checks in results/.

## Environment

- Python 3.13.9
- pandas 2.2.3
- matplotlib 3.10.0
- JupyterLab 4.3.4
- nbconvert 7.16.6
- ipykernel 6.29.5

Exact versions are saved in results/software-versions.csv.
No random methods are used, so no random seed is required.

## References

Transportation Safety Board of Canada. Air Occurrence Data From
January 1995 to Present.
https://www.tsb.gc.ca/eng/stats/aviation/data-5.html

Transportation Safety Board of Canada. ASIS data dictionary.
https://www.tsb.gc.ca/sites/default/files/data/en/ASISdb-dd.csv

Accessed October 6, 2026.

## Submission

First commit the completed report, notebook, README, and supporting
evidence. Record that completed-work commit's full SHA and immutable
commit URL above in a second commit. Push both commits to the
default branch by the deadline.

Keep the repository private with instructor access until the
deadline has passed and the instructor opens sharing.

Retain the original downloaded snapshot privately and make it
available to the marker if requested. Do not include large raw
source extracts in the public portfolio.

Preserve submitted history. Make later corrections in new commits.