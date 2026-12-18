# 🧹 Data Cleanser – Patient Health Records Project

**Data Preprocessing | Missing Value Imputation | Outlier Detection | Feature Engineering**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-purple)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![Project](https://img.shields.io/badge/Project-Completed-success)

## 🎯 Project Overview

The **Data Cleanser – Patient Health Records Project** focuses on data cleaning, missing value imputation, outlier detection and treatment, and feature engineering.

The main objective is to identify problems in a raw patient health dataset and prepare a clean dataset for a Machine Learning model that predicts disease risk.

**Business Problem:** Raw health records contain missing values and extreme readings that reduce data quality. The data must be cleaned without losing useful patient records.

**Machine Learning Problem:** Supervised Learning – Binary Classification.

- `disease_risk = 1` → High Risk.
- `disease_risk = 0` → Low Risk.

> ⚠️ **Learning-purpose dataset only:** This project is not a medical diagnostic tool and must not be used for healthcare decisions.

## 🎯 Project Objectives

- Load patient data using Pandas.
- Check dataset shape, data types, duplicates and statistical summary.
- Identify missing values with count and percentage.
- Apply median and mode imputation.
- Create missing indicators and apply random sample imputation.
- Implement KNN imputation manually using NumPy and Pandas.
- Implement MICE-style iterative imputation using NumPy.
- Detect outliers using Z-score, IQR and Percentile methods.
- Apply Winsorization to cap extreme values.
- Create a new feature from BMI.
- Export a clean dataset ready for Machine Learning.

## 📂 Project Structure

```text
Data_Cleanser_Project/
│
├── README.md
├── Data_Cleanser_PR.ipynb
│
├── Data/
│   ├── patient_health_records.csv
│   └── patient_health_records_cleaned.csv
│
└── images/
    ├── 01_missing_values_percentage.png
    ├── 02_boxplots_before_outliers.png
    ├── 03_winsorization_before_after.png
    ├── 04_disease_risk_distribution.png
    └── 05_correlation_heatmap.png
```

## 📊 Dataset Information

The project uses a patient health records dataset containing:

- **Original Records:** 5,000
- **Original Columns:** 9
- **Duplicate Records:** 0
- **Records After Cleaning:** 5,000 (no patient removed)
- **Columns With Missing Values:** 6

### Important Dataset Features

| Column | Description |
|---|---|
| patient_id | Unique patient identifier |
| age | Patient age in years |
| gender | Gender category |
| region | Region of residence |
| bmi | Body Mass Index |
| blood_pressure | Blood pressure measurement (mmHg) |
| cholesterol | Cholesterol measurement (mg/dL) |
| glucose | Fasting glucose measurement (mg/dL) |
| disease_risk | Target label (0 = Low Risk, 1 = High Risk) |

### Raw Numerical Summary

| Column | Mean | Std | Min | Median | Max |
|---|---|---|---|---|---|
| age | 51.41 | 19.67 | 18.0 | 51.00 | 85.0 |
| bmi | 24.99 | 5.44 | 8.1 | 24.70 | 74.5 |
| blood_pressure | 119.99 | 20.88 | 74.9 | 118.20 | 278.6 |
| cholesterol | 183.10 | 42.92 | 50.8 | 181.70 | 548.1 |
| glucose | 94.52 | 38.59 | 32.2 | 90.05 | 446.8 |

## 🧹 Data Cleaning and Preprocessing

The following operations were performed:

1. Loaded the CSV and checked shape, column names and data types.
2. Confirmed there are 0 duplicate rows.
3. Created a missing value report (count and percentage).
4. Applied median imputation to `bmi`.
5. Applied mode imputation to `region` and `gender`.
6. Created missing indicator columns for all columns with gaps.
7. Applied random sample imputation.
8. Applied manual KNN imputation (k = 5).
9. Applied MICE-style iterative imputation (5 rounds).
10. Detected outliers using Z-score, IQR and Percentile methods.
11. Applied Winsorization at the 1st and 99th percentiles.
12. Created the new feature `bmi_category`.
13. Exported the final cleaned dataset as CSV.

**Final Cleaning Result:**
- 5,000 patient records.
- Zero missing values.
- Zero duplicate rows.

## 🔍 Missing Value Analysis

Six of the nine columns contain missing values. The columns `patient_id`, `blood_pressure` and `disease_risk` are complete, and the target is never imputed.

| Column | Missing Count | Missing % |
|---|---|---|
| cholesterol | 550 | 11.0% |
| bmi | 450 | 9.0% |
| glucose | 400 | 8.0% |
| age | 300 | 6.0% |
| region | 250 | 5.0% |
| gender | 200 | 4.0% |

![Missing values percentage](images/01_missing_values_percentage.png)

## 🧩 Missing Value Imputation

### 1. Simple Imputation

- **Median Imputation:** `bmi` (median is less affected by extreme values).
- **Mode Imputation:** `region` and `gender` (most frequent category).

### 2. Missing Indicator + Random Sample Imputation

- Created a 0/1 indicator column for every column with missing values.
- `1` = value was missing, `0` = value was present.
- Missing values were filled by randomly sampling observed values from the same column.

Indicator columns created:

- `age_was_missing`
- `gender_was_missing`
- `region_was_missing`
- `bmi_was_missing`
- `cholesterol_was_missing`
- `glucose_was_missing`

### 3. Manual KNN Imputation

Implemented using only NumPy and Pandas:

1. Standardize numeric columns.
2. Find the 5 nearest patients using the columns available in both rows.
3. Fill the missing value with the median of the neighbours.

### 4. MICE-Style Iterative Imputation

Implemented using NumPy least squares:

1. Initialize missing numeric values with medians.
2. Predict each column from the other numeric columns.
3. Repeat for 5 iterations.

### Imputation Comparison – Missing Values Remaining

| Column | Simple | Random Sample | Manual KNN | MICE-style |
|---|---|---|---|---|
| age | 300 | 0 | 0 | 0 |
| gender | 0 | 0 | 0 | 0 |
| region | 0 | 0 | 0 | 0 |
| bmi | 0 | 0 | 0 | 0 |
| cholesterol | 550 | 0 | 0 | 0 |
| glucose | 400 | 0 | 0 | 0 |

> The Simple method only covers `bmi`, `region` and `gender`, which is why `age`, `cholesterol` and `glucose` still show gaps in that column.

**Final choice:** MICE-style imputation is used for the final dataset because it uses the relationships between numeric columns.

## 🚨 Outlier Detection and Treatment

Outliers were checked on `bmi`, `blood_pressure`, `cholesterol` and `glucose`.

| Method | Rule | Rows Flagged | % of Data |
|---|---|---|---|
| Z-score | Absolute Z-score greater than 3 | 265 | 5.30% |
| IQR | Outside Q1 − 1.5×IQR or Q3 + 1.5×IQR | 473 | 9.46% |
| Percentile | Below 1st or above 99th percentile | 389 | 7.78% |
| Winsorization | Cap at 1st / 99th percentile | 0 removed | 0% |

### IQR Fences

| Column | Lower Fence | Upper Fence |
|---|---|---|
| bmi | 15.35 | 34.15 |
| blood_pressure | 75.80 | 161.40 |
| cholesterol | 105.64 | 256.94 |
| glucose | 49.95 | 131.15 |

### Boxplots Before Outlier Treatment

![Boxplots before outlier treatment](images/02_boxplots_before_outliers.png)

### Before vs After Winsorization

![Before vs after winsorization](images/03_winsorization_before_after.png)

### Dataset Shape Before vs After Treatment

| Method | Rows | Columns |
|---|---|---|
| Original (median-filled) | 5,000 | 9 |
| Z-score removal | 4,735 | 9 |
| IQR removal | 4,527 | 9 |
| Percentile removal | 4,611 | 9 |
| **Winsorization** | **5,000** | **9** |

Winsorization is the only method that keeps all patient records.

## ✅ Final Clean Dataset

The final dataset was prepared using:

1. MICE-style imputation for numeric columns.
2. Mode imputation for `gender` and `region`.
3. Winsorization at the 1st and 99th percentiles for `bmi`, `blood_pressure`, `cholesterol` and `glucose`.
4. `patient_id` and `disease_risk` kept unchanged.

### Spread Before vs After Cleaning (Standard Deviation)

| Column | Raw Std | Final Std |
|---|---|---|
| bmi | 5.44 | 3.88 |
| blood_pressure | 20.88 | 19.15 |
| cholesterol | 42.92 | 32.38 |
| glucose | 38.59 | 31.86 |

## 🛠️ Feature Engineering

Created a new feature `bmi_category` using `pd.cut()` (for demonstration only, not a medical assessment):

| Category | BMI Range |
|---|---|
| Below 18.5 | Less than 18.5 |
| 18.5-24.9 | 18.5 to 25 |
| 25-29.9 | 25 to 30 |
| 30+ | 30 and above |

## 📈 Final Visualizations

### 1. Disease Risk Distribution

Shows the number of Low Risk (0) and High Risk (1) patients.

![Disease risk distribution](images/04_disease_risk_distribution.png)

### 2. Correlation Heatmap

Shows the relationship between the numerical features of the final dataset.

![Correlation heatmap](images/05_correlation_heatmap.png)

## 💡 Key Insights

1. Cholesterol has the most missing data (11%), followed by BMI (9%) and glucose (8%).
2. IQR removes the most rows (473), followed by Percentile (389) and Z-score (265).
3. Winsorization keeps all 5,000 patients while limiting extreme values.
4. Raw maximum values were very high: cholesterol 548.1, glucose 446.8 and BMI 74.5.
5. Cholesterol standard deviation dropped from 42.92 to 32.38 after cleaning.
6. About 39.4% of patients are High Risk and 60.6% are Low Risk, so the target is moderately imbalanced.

## ⚠️ Limitations

- The dataset is for learning and may be synthetic or contain unusual values.
- KNN and MICE-style code are simplified educational versions.
- After MICE imputation, the maximum `age` becomes about 112 (raw maximum is 85) because least-squares predictions are not bounded. Clipping `age` to 18–85 is recommended.
- No Machine Learning model is trained in this project.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations, Random Sampling, Least Squares |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Development Environment |
| GitHub | Project Hosting |

## 🚀 How to Run This Project

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

```bash
cd Data_Cleanser_Project
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Data_Cleanser_PR.ipynb` and run the cells sequentially.

**Note:** Place the original CSV inside the `Data` folder and update the notebook's CSV path to `Data/patient_health_records.csv` before running it on another computer.

## 🔮 Future Improvements

- Clip imputed `age` values to the observed range.
- Compare manual KNN and MICE with Scikit-learn imputers.
- Add domain-based validity rules for health measurements.
- Apply Machine Learning classification algorithms.
- Compare Logistic Regression, Random Forest and XGBoost.
- Evaluate models using Accuracy, Precision, Recall, F1-Score and ROC-AUC.

## 👨‍💻 Author

**Mukesh Kote**

Data Science | Artificial Intelligence & Machine Learning

**Project:** Data Cleanser – Patient Health Records

**Institute:** Red & White Skill Education

---

⭐ If you find this project useful, feel free to explore the repository.

**Thank You!**
