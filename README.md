# INFO 324: 30-Day Mortality Prediction

This project uses MIMIC-III to explore 30-day mortality prediction for adult ICU patients. The notebook cleans the data, creates patient-level training/validation/test splits, trains a small XGBoost model, and reports validation metrics.

## Before running

1. Use MIMIC-III only with the required authorization.
2. Download these five CSV tables from the authorized MIMIC-III distribution and place them directly in this project folder:
   - `PATIENTS.csv`
   - `ADMISSIONS.csv`
   - `ICUSTAYS.csv`
   - `LABEVENTS.csv`
   - `CHARTEVENTS.csv`
   
   The notebook does not require the diagnosis or item-dictionary tables.
3. Open this folder as the working directory in Jupyter or VS Code, then run `mortality_project.ipynb` from top to bottom. Preprocessing includes chunked scans of the large `CHARTEVENTS` and `LABEVENTS` tables and may take some time.
4. Install the packages listed in `requirements.txt` in a compatible Python environment.

The notebook writes only the cleaned training, validation, and test CSV files to `clean_data/`. These are restricted derived data and must not be uploaded or shared publicly. The test split has already been used in earlier project analyses, so it is not an untouched final evaluation set.

## Submission and data handling

Submit only the project materials required by your course (for example, this README, `requirements.txt`, and `mortality_project.ipynb`). Do **not** submit the MIMIC-III tables, files in `clean_data/`, or serialized model files. `.gitignore` helps prevent accidental tracking, but it does not remove files from a manually created archive; check the contents of any upload yourself.

## Model summary

The selected model uses age, mean respiratory rate, mean heart rate, maximum creatinine, and maximum BUN from the first 24 ICU hours. Missing BUN values are retained and handled natively by XGBoost. The fixed 0.50 threshold is a demonstration setting, not a clinically appropriate operating threshold. This educational retrospective analysis is not a clinical decision tool.
