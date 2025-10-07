# Lab 4 — Tidying, Cleaning, Imputation & Outlier Detection

This repository contains materials for a data cleaning and tidying lab (Week 5). The main artifact is a Jupyter notebook with exercises and examples that use small CSV datasets stored in the `data/` folder.

Files of interest
- `week5Lab_Students.ipynb` — the Jupyter notebook with the lab exercises and worked examples.
- `requirements.txt` — Python dependencies used by the notebook.
- `data/` — directory containing sample CSV files:
  - `billboard.csv` — (music chart data; used for reshaping/tidying exercises)
  - `cars.csv` — (vehicle dataset; used for cleaning and imputation examples)
  - `pew-raw.csv` — (survey/raw data; used for missingness and outlier detection exercises)

Quick setup (Windows PowerShell)

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Start Jupyter and open the notebook:

```powershell
jupyter notebook week5Lab_Students.ipynb
```

Notes
- Run the notebook cells top-to-bottom. The notebook is written as an interactive lab — some cells expect previous results to be present.
- All sample data files are in the `data/` folder; the notebook reads them directly from that path.
- If you add new packages, update `requirements.txt` with `pip freeze > requirements.txt` from the activated environment.