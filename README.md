# Data Cleanser — Patient Health Records

A beginner-friendly data preprocessing project demonstrating missing-value imputation, outlier treatment, data quality checks, and leakage-safe model evaluation.

## Project objective
Prepare synthetic patient records for an educational heart-disease-risk classification exercise by exploring missing data and extreme values.

> **Important:** The data is synthetic. This project is for learning only and is not a medical dataset, diagnostic system, or clinical recommendation.

## Dataset
- 5,000 rows and 9 columns.
- Demographics: `age`, `gender`, `region`.
- Measurements: `bmi`, `blood_pressure`, `cholesterol`, `glucose`.
- Identifier: `patient_id`.
- Target: `disease_risk` (0 = Low Risk, 1 = High Risk).

## Project files
| File | Purpose |
|---|---|
| `Data_Cleanser_Improved.ipynb` | Main notebook with code, outputs and explanations |
| `patient_health_records.csv` | Original synthetic dataset with missing values and injected extreme values |
| `cleaned_patient_health_records.csv` | Final cleaned dataset |
| `generate_data.py` | Recreates the synthetic source dataset |
| `Project_Report.docx` | Written project report |
| `Theory_Concepts.pdf` | Theory definitions and formulas |
| `README.md` | Project overview and instructions |
| `requirements.txt` | Python dependencies |
| `images/` | Notebook charts |

## Methods covered
### Missing values
- Missing-value count and percentage report
- Mean and median imputation
- Most-frequent (mode) imputation
- Missing indicators with random-sample imputation
- KNN imputation (with scaling)
- MICE / Iterative Imputation
- RMSE comparison using artificially masked observed values

### Outliers
- Z-score method (`|z| > 3`)
- IQR method (`1.5 × IQR`)
- 1st–99th percentile capping
- Winsorization at 2nd–98th percentiles
- Before/after summary and boxplots

### Validation
The notebook evaluates a Logistic Regression model with stratified 5-fold ROC AUC. Imputation, percentile capping, scaling and classification are placed inside one scikit-learn pipeline, so preprocessing is fitted within each training fold and does not learn from that fold's validation rows.

## Run the project
1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:

   ```bash
   jupyter notebook
   ```
5. Open `Data_Cleanser_Improved.ipynb` and run all cells from top to bottom.

Keep `patient_health_records.csv` in the same folder as the notebook. The notebook creates the `images/` folder and writes the cleaned CSV.

To regenerate the raw dataset:

```bash
python generate_data.py
```

## Main output
`cleaned_patient_health_records.csv` should contain 5,000 rows, 9 columns and no missing values. The `disease_risk` target is retained unchanged.

## Limitations
- All records are synthetic and do not represent actual patients.
- Imputation and capping can distort genuine relationships or rare but valid observations.
- The selected percentile limits are an educational choice, not clinical thresholds.
- Model scores on synthetic data do not establish real-world predictive performance.
- For real projects, select preprocessing rules with domain experts and validate on an external, representative dataset.

## Author
**Mukesh Kote**  
Data Preprocessing and Feature Engineering Project
