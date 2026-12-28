# Week 1 – Data Cleaning & Data Quality Audit

**Track:** Machine Learning (Regression Track)  
**Dataset:** Ames Housing (House Prices - Advanced Regression Techniques)  
**Internship:** NeuroFive Solutions

---

## Task Objective

Take the raw Ames Housing dataset and produce a **documented, cleaned version**, with every data-quality decision clearly justified.

---

## Deliverables

| File                              | Description |
|-----------------------------------|-----------|
| `clean_data.ipynb`                | Complete data cleaning notebook with explanations |
| `cleaned_ames_housing.csv`        | Cleaned dataset **with** outlier flags |
| `cleaned_ames_housing_core.csv`   | Cleaned dataset **without** outlier flags (ready for modeling) |
| `DATA_QUALITY_REPORT.md`          | Detailed report justifying every decision |

---

## Work Completed

### 1. Missing Value Handling
- Identified all columns with missing values
- Treated “feature absent” cases (PoolQC, Garage*, Bsmt*, Alley, Fence, etc.) as meaningful categories (`"None"`)
- Imputed `LotFrontage` using **Neighborhood-wise median**
- Filled the single missing `Electrical` value with mode

### 2. Duplicate Detection
- Checked for exact duplicates → None found
- Checked for near-duplicates on key features → Investigated and retained

### 3. Data Type Correction
- Converted `MSSubClass` from integer to categorical (it is a building class code)

### 4. Outlier Analysis
- Used IQR method on `GrLivArea`, `LotArea`, and `TotalBsmtSF`
- Flagged extreme values instead of blindly removing them
- Documented reasoning for each decision

---

## How to Run

1. Open `clean_data.ipynb` in Google Colab or Jupyter
2. Make sure `train.csv` is in the same directory
3. Run all cells sequentially

---

## Notes

- No rows were dropped during cleaning to avoid introducing bias
- All decisions are fully documented in `DATA_QUALITY_REPORT.md`
- Cleaning was performed on the full dataset as required for Week 1 (train/test splitting begins in Week 2)
