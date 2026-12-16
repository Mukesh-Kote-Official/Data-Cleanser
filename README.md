# 🧹 Data Cleanser – Patient Health Records

**Data Preprocessing | Missing Value Imputation | Outlier Treatment | Feature Engineering**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML_Pipeline-orange)
![ROC AUC](https://img.shields.io/badge/ROC_AUC-0.859-brightgreen)
![Project](https://img.shields.io/badge/Project-Completed-success)

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-project-objectives)
- [Workflow](#-project-workflow)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset-information)
- [Missing Values](#-missing-value-handling)
- [Outliers](#-outlier-treatment)
- [Final Dataset](#-final-cleaned-dataset)
- [Model Evaluation](#-model-evaluation)
- [How to Run](#-how-to-run-this-project)

## 🎯 Project Overview

A healthcare company has patient records with missing values and outliers caused by inconsistent reporting and measurement errors. This project cleans the data so it can be used to predict **heart disease risk**.

**Machine Learning Problem:** Supervised Learning – Binary Classification.

- `disease_risk = 1` → High risk
- `disease_risk = 0` → Low risk

> ⚠️ The data is **synthetic** and made for learning. It is not real clinical information or a diagnostic tool.

## 🎯 Project Objectives

- Profile the data and report missing values per column.
- Compare mean, median, most frequent, random sample, KNN and MICE imputation.
- Detect outliers with Z-score and IQR.
- Treat outliers with percentile capping and Winsorization.
- Compare the dataset before and after treatment.
- Build a clean dataset and evaluate it with a leakage-safe pipeline.

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[Raw CSV] --> B[Data Profiling]
    B --> C[Missing Value Analysis]
    C --> D[Imputation Comparison]
    D --> E[Outlier Detection]
    E --> F[Winsorization]
    F --> G[MICE + Mode Imputation]
    G --> H[Clean CSV]
    B --> I[Leakage-safe Pipeline on Raw Data]
    I --> J[5-fold ROC AUC]
```

## 📂 Project Structure

```text
Data_Cleanser_Project/
│
├── README.md
├── Data_Cleanser_PR.ipynb
├── cleaned_patient_health_records.csv
│
├── Data/
│   └── patient_health_records.csv
│
├── images/
│   ├── 01_missing_values.png
│   ├── 02_mean_median_bmi.png
│   ├── 03_imputation_rmse.png
│   ├── 04_outliers_before.png
│   ├── 05_outliers_after.png
│   ├── 06_cleaned_distributions.png
│   └── 07_correlation_heatmap.png
│
└── reports/
    └── Theory_Concepts.pdf
```

## 📊 Dataset Information

- **Records:** 5,000
- **Columns:** 9

| Column | Type | Description | Missing |
|---|---|---|---|
| patient_id | String | Unique patient identifier | 0% |
| age | Numeric | Age in years | 6% |
| gender | Categorical | Male / Female | 4% |
| region | Categorical | North / South / East / West | 5% |
| bmi | Float | Body Mass Index | 9% |
| blood_pressure | Float | Systolic blood pressure (mmHg) | 0% |
| cholesterol | Float | Cholesterol (mg/dL) | 11% |
| glucose | Float | Fasting glucose (mg/dL) | 8% |
| disease_risk | Binary | Target variable | 0% |

## 🧩 Missing Value Handling

![Missing values](images/01_missing_values.png)

| Technique | Used on | Purpose |
|---|---|---|
| Mean / Median | BMI | Simple baseline |
| Most Frequent | Gender, Region | Fills `Male` and `North` |
| Missing Indicator + Random Sample | All columns with gaps | Keeps track of missingness and distribution |
| KNN (k = 7, scaled) | Numeric columns | Uses similar patients |
| MICE | Numeric columns | Predicts each column from the others |

### Imputation Comparison

10% of known values were hidden, imputed and compared with the real values (RMSE, lower is better).

| Method | Age | BP | BMI | Cholesterol | Glucose |
|---|---|---|---|---|---|
| **MICE** | **15.69** | **21.33** | **5.21** | **28.67** | **40.42** |
| Mean | 19.49 | 23.90 | 5.45 | 32.94 | 41.12 |
| Median | 19.47 | 24.06 | 5.45 | 32.99 | 41.41 |
| KNN | 17.86 | 24.46 | 6.35 | 37.45 | 51.13 |
| Random Sample | 27.63 | 31.98 | 8.41 | 58.45 | 61.73 |

**MICE** had the lowest error in every numeric column in this experiment.

![Imputation RMSE](images/03_imputation_rmse.png)

## 📉 Outlier Treatment

| Method | Applied to | Result | Rows kept |
|---|---|---|---|
| Z-score (\|z\| > 3) | Cholesterol, Glucose | 131 rows flagged | 4,869 |
| IQR (1.5 × IQR) | BMI | 101 rows flagged | 4,899 |
| Percentile capping (1–99) | 4 medical columns | Values capped | 5,000 |
| Winsorization (2–98) | 4 medical columns | Values capped | 5,000 |

### Why Winsorization (2–98)?

| Column | 99th percentile | 98th percentile |
|---|---|---|
| BMI | 43.98 | 33.4 |
| Blood Pressure | 225.21 | 153.6 |
| Cholesterol | 283.57 | 255.1 |
| Glucose | 332.21 | 135.0 |

The 1–99 limits still leave very high blood pressure and glucose values. The 2–98 limits remove these and keep all patients.

| Before | After |
|---|---|
| ![Before](images/04_outliers_before.png) | ![After](images/05_outliers_after.png) |

## ✅ Final Cleaned Dataset

1. Winsorized the four medical columns (2nd–98th percentile).
2. Filled Gender and Region with the most frequent value.
3. Filled numeric columns using MICE.
4. Limited Age to 18–85 and rounded it.
5. Kept the target unchanged.

| Quality Check | Result |
|---|---|
| Shape | 5,000 × 9 |
| Missing values | 0 |
| Duplicate patient IDs | 0 |

![Correlation heatmap](images/07_correlation_heatmap.png)

## 🤖 Model Evaluation

Capping, imputation, scaling, encoding and Logistic Regression are placed in one scikit-learn pipeline, so each fold learns only from its training data.

| Metric (5-fold Stratified CV) | Score |
|---|---|
| Mean ROC AUC | **0.8589** |
| Standard deviation | 0.0085 |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas, NumPy | Data manipulation |
| Matplotlib, Seaborn | Visualization |
| scikit-learn | Imputation, pipeline and model |
| Jupyter Notebook | Development |
| GitHub | Project hosting |

## 🚀 How to Run This Project

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Data_Cleanser_Project
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open `Data_Cleanser_PR.ipynb` and run all cells.

**Note:** Set the CSV path in the notebook to `Data/patient_health_records.csv` before running it on another computer.


## ⚠️ Limitations

- Synthetic data cannot support medical conclusions.
- Some extreme values can be genuine in real patients, so domain review is needed before capping.
- The saved clean CSV is fitted on the full dataset. Model evaluation should use the pipeline.

## 🔮 Future Improvements

- Compare Random Forest and XGBoost with Logistic Regression.
- Add Precision, Recall and F1-score.
- Test missing indicators as model features.
- Build a Streamlit app.

## 👨‍💻 Author

**Mukesh Kote**

Data Science | Artificial Intelligence & Machine Learning


---

⭐ If you find this project useful, feel free to explore the repository.
