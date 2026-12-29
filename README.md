# 🧹 Data Cleanser – Patient Health Records Project

**Data Preprocessing | Missing Value Imputation | Outlier Detection | Feature Engineering**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-purple)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![Project](https://img.shields.io/badge/Project-Completed-success)

## 🎥 Project Video

[![Watch the project video](https://img.youtube.com/vi/66LxSCSoPVQ/hqdefault.jpg)](https://youtu.be/66LxSCSoPVQ)

▶️ **[Watch the video on YouTube](https://youtu.be/66LxSCSoPVQ)**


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
- Detect outliers using the IQR method.
- Cap extreme values at the IQR limits.
- Create a new feature from BMI.
- Visualize missing values, outliers, disease risk and correlations.
- Generate an automatic data profiling report.
- Export a clean dataset ready for Machine Learning.

## 📂 Project Structure

```text
Data_Cleanser_Project/
│
├── README.md
├── Data_Cleanser_PR.ipynb
├── patient_health_records.csv
├── Patient_Health_Report.html
├── Project_Report.docx
├── Theory_Concepts.pdf
│
└── images/
    ├── 01_missing_values.png
    ├── 02_outlier_detection.png
    ├── 03_disease_risk_count.png
    └── 04_correlation_heatmap.png
```

`patient_health_records_cleaned.csv` is created in the same folder when the notebook is run.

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
4. Applied median imputation to `age`, `bmi`, `cholesterol` and `glucose`.
5. Applied mode imputation to `region` and `gender`.
6. Removed duplicate rows (none were found).
7. Plotted missing values to confirm that no gaps remain.
8. Detected outliers using the IQR method.
9. Capped outliers at the IQR lower and upper limits.
10. Created the new feature `bmi_category`.
11. Created the disease risk countplot and the correlation heatmap.
12. Exported the final cleaned dataset as CSV.
13. Generated an automatic data profiling report with `ydata-profiling`.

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

## 🧩 Missing Value Imputation

### Simple Imputation

- **Median Imputation:** `age`, `bmi`, `cholesterol` and `glucose` (median is less affected by extreme values).
- **Mode Imputation:** `region` and `gender` (most frequent category).

After imputation, all 9 columns have 0 missing values.

### Missing Values After Imputation

![Missing values after imputation](images/01_missing_values.png)

The plot is drawn after imputation, so every column shows 0 missing values.

## 🚨 Outlier Detection and Treatment

Outliers were checked on `bmi`, `blood_pressure`, `cholesterol` and `glucose` using the IQR method, after median imputation.

| Column | Outliers Found | % of Data |
|---|---|---|
| bmi | 138 | 2.76% |
| blood_pressure | 81 | 1.62% |
| cholesterol | 144 | 2.88% |
| glucose | 128 | 2.56% |

**Treatment:** Values outside the IQR limits (Q1 − 1.5×IQR or Q3 + 1.5×IQR) were replaced with the lower and upper limits, so no patient record was removed.

### IQR Fences

| Column | Lower Fence | Upper Fence |
|---|---|---|
| bmi | 15.35 | 34.15 |
| blood_pressure | 75.80 | 161.40 |
| cholesterol | 105.64 | 256.94 |
| glucose | 49.95 | 131.15 |

### Boxplots Before Outlier Treatment

![Boxplots before outlier treatment](images/02_outlier_detection.png)

### Dataset Shape Before vs After Treatment

| Method | Rows | Columns |
|---|---|---|
| Original (median-filled) | 5,000 | 9 |
| **IQR capping** | **5,000** | **9** |

IQR capping keeps all patient records because extreme values are capped, not removed.

## ✅ Final Clean Dataset

The final dataset was prepared using:

1. Median imputation for `age`, `bmi`, `cholesterol` and `glucose`.
2. Mode imputation for `gender` and `region`.
3. IQR capping for `bmi`, `blood_pressure`, `cholesterol` and `glucose`.
4. `patient_id` and `disease_risk` kept unchanged.

### Spread Before vs After Cleaning (Standard Deviation)

| Column | Raw Std | Final Std |
|---|---|---|
| bmi | 5.44 | 3.75 |
| blood_pressure | 20.88 | 15.46 |
| cholesterol | 42.92 | 30.99 |
| glucose | 38.59 | 16.03 |

### Automatic Data Profiling Report

An automatic report of the final dataset was created with `ydata-profiling` and saved as `Patient_Health_Report.html`. Open it in a browser to see the overview, variable statistics, correlations and alerts.

## 🛠️ Feature Engineering

Created a new feature `bmi_category` using `pd.cut()` (for demonstration only, not a medical assessment):

| Category | BMI Range |
|---|---|
| Underweight | 18.5 or less |
| Normal | Above 18.5 up to 25 |
| Overweight | Above 25 up to 30 |
| Obese | Above 30 |

## 📈 Final Visualizations

### 1. Disease Risk Distribution

Shows the number of Low Risk (0) and High Risk (1) patients.

![Disease risk distribution](images/03_disease_risk_count.png)

### 2. Correlation Heatmap

Shows the relationship between the numerical features of the final dataset.

![Correlation heatmap](images/04_correlation_heatmap.png)

## 💡 Key Insights

1. Cholesterol has the most missing data (11%), followed by BMI (9%) and glucose (8%).
2. Cholesterol has the most IQR outliers (144), followed by BMI (138), glucose (128) and blood pressure (81).
3. IQR capping keeps all 5,000 patients while limiting extreme values.
4. Raw maximum values were very high: cholesterol 548.1, glucose 446.8 and BMI 74.5.
5. Cholesterol standard deviation dropped from 42.92 to 30.99 and glucose from 38.59 to 16.03 after cleaning.
6. About 39.4% of patients are High Risk and 60.6% are Low Risk, so the target is moderately imbalanced.

## ⚠️ Limitations

- The dataset is for learning and may be synthetic or contain unusual values.
- Median and mode imputation fill every gap with one fixed value, which ignores relationships between columns.
- IQR capping treats all extreme readings as outliers, but some very high health values may be real and important.
- No Machine Learning model is trained in this project.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| ydata-profiling | Automatic Data Profiling Report |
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
pip install numpy pandas matplotlib seaborn ydata-profiling jupyter
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Data_Cleanser_PR.ipynb` and run the cells sequentially.

**Note:** Keep the original CSV in the same folder as the notebook and update the notebook's CSV path to `patient_health_records.csv` before running it on another computer.

**Note:** The charts are shown inside the notebook. The `images/` folder contains the same charts saved as PNG files.

## 🔮 Future Improvements

- Try advanced imputation methods such as KNN and MICE (for example, Scikit-learn imputers).
- Compare IQR capping with Z-score, Percentile and Winsorization methods.
- Add domain-based validity rules for health measurements.
- Apply Machine Learning classification algorithms.
- Compare Logistic Regression, Random Forest and XGBoost.
- Evaluate models using Accuracy, Precision, Recall, F1-Score and ROC-AUC.

## 👨‍💻 Author

**Mukesh Kote**

Data Science | Artificial Intelligence & Machine Learning

**Project:** Data Cleanser – Patient Health Records



---

⭐ If you find this project useful, feel free to explore the repository.

**Thank You!**
