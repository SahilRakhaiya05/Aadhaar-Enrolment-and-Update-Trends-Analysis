# Aadhaar Enrolment and Update Trends Analysis

UIDAI Data Hackathon 2026 submission scaffold. This repository contains a reproducible notebook that analyzes Aadhaar enrolment, demographic updates, and biometric updates using only pandas and matplotlib.

## Project Structure
- `data/` – place official UIDAI CSVs (enrolment, demographic updates, biometric updates) in the provided subfolders.
- `notebooks/uidai_analysis.ipynb` – main analysis notebook.
- `outputs/charts/` – saved charts ready for PDF screenshots.
- `outputs/tables/` – saved tables for reference/screenshots.

## Expected Data Files
Place the CSVs exactly as downloaded from UIDAI inside these folders:
- `data/enrolment/*.csv`
- `data/demographic/*.csv`
- `data/biometric/*.csv`

## Quick Start
1) Install dependencies (Python 3.9+ recommended):
```
pip install pandas matplotlib
```
2) Launch Jupyter from the `uidai_hackathon/notebooks` directory:
```
jupyter notebook
```
3) Open `uidai_analysis.ipynb` and run all cells. Outputs will be written to `outputs/charts/` and `outputs/tables/`.

## Notes
- No dummy data is generated; the notebook reads only the provided UIDAI CSVs.
- Charts and tables are formatted for easy inclusion in the final PDF submission.
