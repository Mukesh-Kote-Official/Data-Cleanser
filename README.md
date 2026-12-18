# Data Cleanser – Patient Health Records

**Data Preprocessing | Missing Value Imputation | Outlier Detection & Treatment | Feature Engineering**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NumPy](https://img.shields.io/badge/NumPy-Used-013243)
![Pandas](https://img.shields.io/badge/Pandas-Used-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Used-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Used-4c72b0)

## Project Overview
This project practices data preprocessing on a patient health records dataset. It identifies missing values, compares imputation approaches, detects unusual numeric values, applies outlier treatment, and exports a cleaned dataset for further learning.

**Target column:** `disease_risk` (0 = Low Risk, 1 = High Risk).

> **Learning-purpose dataset only:** This project is not a medical diagnostic tool and must not be used to make healthcare decisions.

## Objectives
- Inspect dataset shape, data types, duplicates and missing values.
- Report missing-value counts and percentages.
- Practice numerical and categorical imputation.
- Demonstrate missing indicators and random-sample imputation.
- Implement basic KNN-style and simplified MICE-style imputation using NumPy and Pandas.
- Detect outliers using Z-score, IQR and percentile limits.
- Demonstrate Winsorization and compare dataset shapes.
- Export a final cleaned CSV and visualizations.

## Libraries Used
Only these four libraries are used in the notebook:

| Library | Purpose |
|---|---|
| NumPy | Numerical calculations and random sampling |
| Pandas | Reading, cleaning and transforming data |
| Matplotlib | Plotting charts |
| Seaborn | Statistical visualizations |

No Scikit-learn or SciPy is required.

## Dataset Information
- **Rows:** 5,000
- **Columns:** 9

| Column | Description |
|---|---|
| `patient_id` | Unique patient identifier |\n| `age` | Patient age in years |\n| `gender` | Gender category |\n| `region` | Region of residence |\n| `bmi` | Body Mass Index |\n| `blood_pressure` | Blood pressure measurement (mmHg) |\n| `cholesterol` | Cholesterol measurement (mg/dL) |\n| `glucose` | Fasting glucose measurement (mg/dL) |\n| `disease_risk` | Target label: 0 = Low Risk, 1 = High Risk |\n
## Project Workflow
1. Load the CSV and inspect the dataset.
2. Report missing-value counts and percentages.
3. Apply median/mode imputation.
4. Apply missing indicator + random sample imputation.
5. Demonstrate manual KNN imputation.
6. Demonstrate simplified iterative (MICE-style) imputation.
7. Detect outliers with Z-score, IQR and percentile methods.
8. Apply Winsorization to cap extreme values.
9. Compare dataset shapes and visualizations.
10. Export the final cleaned dataset.

## Missing Value Analysis
![Missing values](images/01_missing_values.png)

![Missing pattern](images/03_missing_pattern.png)

The notebook compares median imputation, most-frequent imputation, random-sample imputation with indicators, a manual KNN-style approach, and a simplified MICE-style iterative approach.

**Note:** The KNN and MICE-style sections are educational implementations using NumPy and Pandas, not replacements for validated production imputation packages.

## Outlier Detection and Treatment
- **Z-score:** flags observations with absolute Z-score greater than 3.
- **IQR:** uses fences based on 1.5 × IQR.
- **Percentile:** flags values outside the 1st and 99th percentiles.
- **Winsorization:** caps selected numeric values at the 1st and 99th percentiles instead of deleting rows.

![Before outlier treatment](images/04_outliers_before.png)

![After outlier treatment](images/05_outliers_after.png)

## Other Visualizations
![BMI distribution](images/02_bmi_distribution.png)

![Numeric distributions](images/06_numeric_distributions.png)

![Correlation heatmap](images/07_correlation_heatmap.png)

## Final Output
The notebook creates a `bmi_category` feature and exports `patient_health_records_cleaned.csv` when run from top to bottom. The identifier `patient_id` and target `disease_risk` are retained.

## Project Structure
```text
Data_Cleanser_Project/
├── README.md
├── Data_Cleanser_Simple_Project.ipynb
├── Data/
│   └── patient_health_records.csv
└── images/
    ├── 01_missing_values.png
    ├── 02_bmi_distribution.png
    ├── 03_missing_pattern.png
    ├── 04_outliers_before.png
    ├── 05_outliers_after.png
    ├── 06_numeric_distributions.png
    └── 07_correlation_heatmap.png
```

## How to Run
1. Install the four libraries:
```bash
pip install numpy pandas matplotlib seaborn
```
2. Open Jupyter:
```bash
jupyter notebook
```
3. Open `Data_Cleanser_Simple_Project.ipynb`.
4. Keep the CSV beside the notebook and run all cells from top to bottom.

The notebook currently reads `patient_health_records(2).csv`. If using the packaged `Data/` folder, update `file_path` to:
```python
file_path = "Data/patient_health_records.csv"
```

## Limitations
- The dataset is for learning and may contain synthetic or intentionally unusual values.
- Extreme values may be genuine; real-world data requires subject-matter review before removal or capping.
- KNN and MICE-style implementations are simplified educational examples.
- This project focuses on cleaning and visualization; it does not train or validate a medical prediction model.

## Author
**Mukesh Kote**  
Data Science | Artificial Intelligence & Machine Learning
