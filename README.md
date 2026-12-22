# Cleaning student assessment data with pandas

An absent student and a student whose mark has not been entered can both end up with a missing numeric score. [Section D of the notebook](Mukesh_Pandas.ipynb) shows how to keep those cases separate before summarizing the data.

[Open the notebook](Mukesh_Pandas.ipynb) · [Inspect the input CSV](student_assessment.csv)

## Run locally

From the repository root, create a virtual environment and launch JupyterLab:

```bash
git clone https://github.com/AnneMukeshBalaji/pandas-Assignment.git
cd pandas-Assignment
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install jupyterlab pandas numpy
python -m jupyterlab Mukesh_Pandas.ipynb
```

Run the cells from top to bottom. Keep `student_assessment.csv` beside the notebook. The `students.csv` reference in Section B is part of a written debugging question, not a second input file.

## Notebook guide

| Section | What to look for |
| --- | --- |
| A | Predict the output of filters, grouped summaries and correlations. |
| B | Diagnose mistakes in CSV loading, sorting and missing-value handling. |
| C | Compare the mean and median when one salary is unusually large; parse quoted CSV fields and dates. |
| D | Audit the assessment records and separate missing marks from absences. |

## Check the cleaning results

Section D reads fields as strings, standardizes department labels, removes exact duplicate rows and sets `Absent_Flag` **before** converting marks to numbers. It displays the cleaned table in memory rather than rewriting the input file.

The saved notebook output reports **15 input rows, 1 duplicate removed and 14 remaining rows**. It flags 1 absence, 3 unentered marks and 1 parsed mark outside the 0–100 range. Compare those counts with the final summary after rerunning the notebook.

**Limitation:** the mark parser extracts an unsigned number from text. A negative sign can be lost before the range check. For a new dataset, inspect the original strings as well as the numeric results.
