# 🧹 Data Cleanser – Patient Health Records

**Data Preprocessing | Missing Value Imputation | Outlier Detection & Treatment | Feature Engineering | Data Visualization**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-013243)
![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4c72b0)
![Project](https://img.shields.io/badge/Project-Completed-success)

## 🎯 Project Overview

The **Data Cleanser Project** takes a messy patient health records dataset and turns it into a clean, analysis-ready table. It finds missing values, compares four different imputation strategies, detects extreme values with three statistical rules, treats them with Winsorization, and exports a final cleaned CSV.

**Business Problem:** Raw health records contain gaps and extreme readings that break analysis and Machine Learning models. The data must be cleaned without throwing away useful patients.

**Machine Learning Context:** The cleaned data is prepared for a future supervised **binary classification** task.

- `disease_risk = 1` → High Risk
- `disease_risk = 0` → Low Risk

> ⚠️ **Learning-purpose dataset only:** This project is not a medical diagnostic tool and must not be used for healthcare decisions.

## 🎯 Project Objectives

- Inspect dataset shape, data types, duplicates and statistical summary.
- Report missing-value count and percentage for every column.
- Apply numerical (median) and categorical (mode) imputation.
- Create missing indicators and apply random-sample imputation.
- Implement **KNN imputation** manually using NumPy and Pandas.
- Implement a simplified **MICE-style iterative imputation** with NumPy least squares.
- Detect outliers using **Z-score**, **IQR** and **Percentile** methods.
- Apply **Winsorization** to cap extreme values without deleting rows.
- Compare dataset shapes before and after outlier treatment.
- Engineer a `bmi_category` feature.
- Export the final cleaned dataset and visualizations.

## 📂 Project Structure

```text
Data_Cleanser_Project/
│
├── README.md
├── Data_Cleanser_PR.ipynb
├── advanced_graphs.py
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
    ├── 05_correlation_heatmap.png
    ├── 06_missing_pattern_heatmap.png
    ├── 07_imputation_distribution_comparison.png
    ├── 08_imputed_values_violin.png
    ├── 09_outlier_methods_row_loss.png
    ├── 10_outlier_method_agreement_scatter.png
    ├── 11_outlier_thresholds_histograms.png
    ├── 12_winsorization_ecdf.png
    ├── 13_correlation_lower_triangle_and_change.png
    ├── 14_final_pairplot_by_risk.png
    ├── 15_disease_risk_by_group.png
    └── 16_raw_vs_final_summary.png
```

## 📊 Dataset Information

- **Rows:** 5,000
- **Columns:** 9
- **Duplicate Rows:** 0
- **Target Column:** `disease_risk` (39.38% High Risk, 60.62% Low Risk)

| Column | Type | Description |
|---|---|---|
| `patient_id` | Text | Unique patient identifier (kept unchanged) |
| `age` | Numeric | Patient age in years |
| `gender` | Categorical | Gender category |
| `region` | Categorical | Region of residence |
| `bmi` | Numeric | Body Mass Index |
| `blood_pressure` | Numeric | Blood pressure measurement (mmHg) |
| `cholesterol` | Numeric | Cholesterol measurement (mg/dL) |
| `glucose` | Numeric | Fasting glucose measurement (mg/dL) |
| `disease_risk` | Target | 0 = Low Risk, 1 = High Risk |

### Raw Numerical Summary

| Column | Mean | Std | Min | Median | Max |
|---|---|---|---|---|---|
| age | 51.41 | 19.67 | 18.0 | 51.00 | 85.0 |
| bmi | 24.99 | 5.44 | 8.1 | 24.70 | 74.5 |
| blood_pressure | 119.99 | 20.88 | 74.9 | 118.20 | 278.6 |
| cholesterol | 183.10 | 42.92 | 50.8 | 181.70 | 548.1 |
| glucose | 94.52 | 38.59 | 32.2 | 90.05 | 446.8 |

## 🔍 Missing Value Analysis

Six of the nine columns contain missing values. `patient_id`, `blood_pressure` and `disease_risk` are complete, and the target is never imputed.

| Column | Missing Count | Missing % |
|---|---|---|
| cholesterol | 550 | 11.0% |
| bmi | 450 | 9.0% |
| glucose | 400 | 8.0% |
| age | 300 | 6.0% |
| region | 250 | 5.0% |
| gender | 200 | 4.0% |

![Missing values percentage](images/01_missing_values_percentage.png)

## 🧩 Imputation Techniques

| # | Technique | How It Works | Used For |
|---|---|---|---|
| 1 | **Median Imputation** | Replace missing values with the column median (robust to extremes) | `bmi` |
| 2 | **Mode Imputation** | Replace missing values with the most frequent category | `region`, `gender` |
| 3 | **Missing Indicator + Random Sample** | Add a 0/1 `_was_missing` flag, then fill gaps by sampling observed values | All columns with gaps |
| 4 | **Manual KNN** | Standardize, find the 5 nearest rows on shared columns, use their median | Numeric columns |
| 5 | **MICE-style Iterative** | Start from medians, then repeatedly predict each column from the others with least squares (5 rounds) | Numeric columns |

### Imputation Comparison – Missing Values Remaining

| Column | Simple | Random Sample | Manual KNN | MICE-style |
|---|---|---|---|---|
| age | 300 | 0 | 0 | 0 |
| gender | 0 | 0 | 0 | 0 |
| region | 0 | 0 | 0 | 0 |
| bmi | 0 | 0 | 0 | 0 |
| cholesterol | 550 | 0 | 0 | 0 |
| glucose | 400 | 0 | 0 | 0 |

> **Why does Simple Imputation still show gaps?** The notebook questions only ask for `bmi` (median), `region` and `gender` (mode) in that step. `age`, `cholesterol` and `glucose` are handled by the other three strategies.

**Final choice:** MICE-style imputation is used for the final dataset because it uses relationships between numeric columns instead of a single constant.

## 🚨 Outlier Detection and Treatment

Outliers are checked on `bmi`, `blood_pressure`, `cholesterol` and `glucose` (after median filling, so every method sees the same 5,000 rows).

| Method | Rule | Rows Flagged | % of Data |
|---|---|---|---|
| **Z-score** | Absolute Z-score greater than 3 | 265 | 5.30% |
| **IQR** | Outside Q1 − 1.5×IQR or Q3 + 1.5×IQR | 473 | 9.46% |
| **Percentile** | Below 1st or above 99th percentile | 389 | 7.78% |
| **Winsorization** | Cap at 1st / 99th percentile | 0 removed | 0% |

### IQR Fences

| Column | Lower Fence | Upper Fence |
|---|---|---|
| bmi | 15.35 | 34.15 |
| blood_pressure | 75.80 | 161.40 |
| cholesterol | 105.64 | 256.94 |
| glucose | 49.95 | 131.15 |

![Boxplots before outlier treatment](images/02_boxplots_before_outliers.png)

![Before vs after winsorization](images/03_winsorization_before_after.png)

### Dataset Shape Before vs After Treatment

| Method | Rows | Columns |
|---|---|---|
| Original (median-filled) | 5,000 | 9 |
| Z-score removal | 4,735 | 9 |
| IQR removal | 4,527 | 9 |
| Percentile removal | 4,611 | 9 |
| **Winsorization** | **5,000** | **9** |

Winsorization is the only method that keeps every patient, which is why it is used for the final dataset.

## ✅ Final Clean Dataset

1. MICE-style imputation for numeric columns.
2. Mode imputation for `gender` and `region`.
3. Winsorization at the 1st and 99th percentile for `bmi`, `blood_pressure`, `cholesterol`, `glucose`.
4. `patient_id` and `disease_risk` kept unchanged.

**Final Result:**
- 5,000 rows, 0 missing values, 0 duplicate rows.
- New feature `bmi_category` added (10 columns in the exported CSV).

### Spread Before vs After Cleaning (Standard Deviation)

| Column | Raw Std | Final Std |
|---|---|---|
| bmi | 5.44 | 3.88 |
| blood_pressure | 20.88 | 19.15 |
| cholesterol | 42.92 | 32.38 |
| glucose | 38.59 | 31.86 |

## 🛠️ Feature Engineering

`bmi_category` is created with `pd.cut()` for demonstration only (not a medical assessment):

| Category | BMI Range |
|---|---|
| Below 18.5 | Less than 18.5 |
| 18.5-24.9 | 18.5 to 25 |
| 25-29.9 | 25 to 30 |
| 30+ | 30 and above |

## 📈 Core Visualizations (from the notebook)

### Target Distribution

![Disease risk distribution](images/04_disease_risk_distribution.png)

### Correlation Heatmap

![Correlation heatmap](images/05_correlation_heatmap.png)

## 🚀 Advanced Visualizations

These graphs are produced by `advanced_graphs.py`, which repeats the notebook pipeline and saves 11 extra images in the `images/` folder (see *How to Run*).

### 1. Missing-Value Pattern and Missingness by Risk Class

Left: a patient-by-column map of where values are missing. Right: whether missingness differs between High and Low risk patients (a quick check that data is not missing in a biased way).

![Missing pattern](images/06_missing_pattern_heatmap.png)

### 2. Distribution Check – Observed Data vs Imputation Methods

KDE curves for every numeric column. A good imputation keeps the shape of the observed (black) curve instead of creating spikes at the centre.

![Imputation distribution comparison](images/07_imputation_distribution_comparison.png)

### 3. What Did Each Method Actually Fill In?

Violin plots of the imputed values only, for Random Sample, Manual KNN and MICE-style, against the observed median.

![Imputed values violin](images/08_imputed_values_violin.png)

### 4. Outlier Methods – Rows Removed and Data Retained

![Outlier methods row loss](images/09_outlier_methods_row_loss.png)

### 5. Outlier Method Agreement (Cholesterol vs Glucose)

Shows which patients are flagged by one method, two methods or all three, so you can see how strict each rule is.

![Outlier agreement scatter](images/10_outlier_method_agreement_scatter.png)

### 6. Where Each Rule Draws the Line

Histograms with IQR fences, 1st / 99th percentile cut-offs and Mean ± 3 SD lines.

![Outlier thresholds](images/11_outlier_thresholds_histograms.png)

### 7. ECDF Before vs After Winsorization

Only the tails move; the middle of the distribution stays identical.

![Winsorization ECDF](images/12_winsorization_ecdf.png)

### 8. Correlation Structure and Change After Cleaning

Left: lower-triangle correlation of the final data. Right: final minus raw correlation, showing how cleaning changed relationships.

![Correlation lower triangle and change](images/13_correlation_lower_triangle_and_change.png)

### 9. Pair Plot by Disease Risk

![Final pair plot](images/14_final_pairplot_by_risk.png)

### 10. High-Risk Rate Across Patient Groups

High-risk percentage by BMI category, gender, region and cholesterol decile (descriptive only).

![Disease risk by group](images/15_disease_risk_by_group.png)

### 11. Raw vs Final Summary

Mean and standard deviation before and after cleaning.

![Raw vs final summary](images/16_raw_vs_final_summary.png)

## 💡 Key Insights

1. **Cholesterol** has the most missing data (11%), followed by BMI (9%) and glucose (8%).
2. **Row-deleting methods are costly:** IQR removes 473 patients (9.46%), Percentile 389 and Z-score 265, while Winsorization keeps all 5,000.
3. **Extreme readings were large:** raw maximums reached 548.1 for cholesterol, 446.8 for glucose and 74.5 for BMI.
4. **Capping reduced spread:** cholesterol standard deviation dropped from 42.92 to 32.38 after cleaning.
5. **The target is moderately imbalanced:** about 39.4% High Risk vs 60.6% Low Risk, which matters for future model evaluation.
6. **Imputation choice matters:** MICE-style uses relationships between columns, KNN uses similar patients, and random sampling keeps the original distribution shape.

## ⚠️ Limitations and Observations

- The dataset is for learning and may be synthetic or contain intentionally unusual values.
- Extreme values can be genuine; real data needs expert review before removal or capping.
- KNN and MICE-style code are simplified educational versions, not a replacement for validated packages.
- **Age after MICE:** least-squares predictions are not bounded, so the final `age` maximum becomes about 112 while the raw maximum is 85. `age` is also not winsorized. Clipping `age` to the observed range (18–85) is a recommended fix.
- No Machine Learning model is trained or validated in this project.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| NumPy | Numerical calculations, random sampling, least squares |
| Pandas | Reading, cleaning and transforming data |
| Matplotlib | Plotting charts |
| Seaborn | Statistical visualizations |
| Jupyter Notebook | Development environment |
| GitHub | Project hosting |

No Scikit-learn or SciPy is required.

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

### Step 4: Run the Notebook

```bash
jupyter notebook
```

Open `Data_Cleanser_PR.ipynb` and run all cells from top to bottom.

**Note:** Place the CSV inside the `Data` folder and update the notebook path before running on another computer:

```python
df = pd.read_csv("Data/patient_health_records.csv")
```

### Step 5: Generate the Advanced Graphs

```bash
python advanced_graphs.py
```

Or pass a custom CSV path:

```bash
python advanced_graphs.py Data/patient_health_records.csv
```

This creates images `06` to `16` inside the `images/` folder (takes around 10 seconds).

## 🔮 Future Improvements

- Clip imputed `age` values to the observed range after MICE.
- Add a train/test comparison to measure imputation accuracy on artificially hidden values.
- Compare Scikit-learn `KNNImputer` and `IterativeImputer` against the manual versions.
- Add domain-based validity rules (for example, physiologically impossible BMI or glucose).
- Train Logistic Regression, Random Forest and XGBoost on the cleaned data.
- Evaluate models using Accuracy, Precision, Recall, F1-Score and ROC-AUC.

## 👨‍💻 Author

**Mukesh Kote**

Data Science | Artificial Intelligence & Machine Learning

**Project:** Data Cleanser – Patient Health Records

**Institute:** Red & White Skill Education

---

⭐ If you find this project useful, feel free to explore the repository.

**Thank You!**
