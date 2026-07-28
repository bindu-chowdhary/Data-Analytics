# 📊 Sales Data Cleaning and Feature Engineering

## 📌 Project Overview
This project is part of my Data Analytics Internship. The objective was to clean a raw sales dataset, perform basic data preprocessing, create new features, and save the cleaned dataset for further analysis.

---

## 🎯 Objectives
- Load the raw sales dataset.
- Check and handle missing values.
- Check and remove duplicate records.
- Convert data types where necessary.
- Perform feature engineering.
- Save the cleaned dataset.
- Document the complete workflow using Jupyter Notebook.

---

## 🛠️ Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- OpenPyXL

---

## 📂 Project Files

| File | Description |
|------|-------------|
| `ApexPlanet_DataAnalytics_Dataset(1).xlsx` | Original sales dataset |
| `Cleaned_Sales_Dataset.xlsx` | Cleaned dataset after preprocessing |
| `data_profiling_py.ipynb` | Jupyter Notebook containing all cleaning steps |
| `Data Dictionary.xlsx` | Dataset column descriptions |
| `README.md` | Project documentation |

---

## 🔄 Data Cleaning Process

### 1. Loaded Dataset
Imported the Excel dataset into a Pandas DataFrame.

### 2. Missing Values Check
- Checked for missing values using:
```python
df.isnull().sum()
```
- Verified whether any missing values were present.

### 3. Duplicate Records Check
- Checked duplicate rows using:
```python
df.duplicated().sum()
```
- Removed duplicates if found.

### 4. Data Type Conversion
Converted columns into appropriate data types wherever required for better analysis.

### 5. Feature Engineering
Created new columns such as:

### Month
Extracted month information from the Order Date.

### Sales_Category
Classified sales based on Total Sales:

- High (>100000)
- Low (≤100000)

Example:

```python
df["Sales_Category"] = np.where(
    df["Total_Sales"] > 100000,
    "High",
    "Low"
)
```

### 6. Save Cleaned Dataset

Saved the cleaned dataset using:

```python
df.to_excel("Cleaned_Sales_Dataset.xlsx", index=False)
```

---

## 📈 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Data Validation
- Python Programming
- Pandas
- NumPy
- Jupyter Notebook

---

## 🚀 Outcome

Successfully transformed the raw sales dataset into a clean and analysis-ready dataset by performing:
- Missing value checks
- Duplicate removal
- Data type conversion
- Feature engineering
- Exporting the cleaned dataset

---

