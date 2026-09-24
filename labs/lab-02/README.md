Name: MD SANIM FARHAN

Banner ID: B00906667

Dalhousie Email: md254274@dal.ca

GitHub Username: msanimfarhan

Course: CSCI 3141

Lab Number: lab-02

Repository URL: https://github.com/msanimfarhan/CSCI-3141

SUBMISSION_SHA= 7994052ab6e05cabe5aa7fcdf4ae9b4df8f45a3e

SUBMISSION_URL= https://github.com/msanimfarhan/CSCI-3141/commit/7994052ab6e05cabe5aa7fcdf4ae9b4df8f45a3e


## Dataset

Dataset: NS Government Surface Water Quality Monitoring Data

Publisher: Government of Nova Scotia

Official URL: https://data.novascotia.ca/d/wncu-ppda

Licence: Nova Scotia Open Government Licence

Access date: September 23, 2026


## Retrieval

I opened the official dataset page, selected Export, downloaded the CSV file, and saved the unchanged download as `data/original-data.csv`.

The notebook filters the data to the Salmon River monitoring location (`NS01DH0002`) and selects aluminium, barium, iron, manganese, strontium, and uranium. The cleaned analytical data and generated results are saved in the `results` folder.


## How to run

1. Open JupyterLab in the `labs/lab-02/` folder.
2. Open `lab-02.ipynb`.
3. Select **Kernel → Restart Kernel and Run All Cells**.


## Environment

- Python 3
- JupyterLab
- pandas
- matplotlib


## Notes

1. `SUBMISSION_SHA` and `SUBMISSION_URL` must identify the commit being submitted. Update them after pushing the final work to GitHub.
2. Make sure Professor Gabriel Spadon (`gabriel@spadon.com.br`) and the TA (`dilmilsoach@gmail.com`) are collaborators on the private course repository.