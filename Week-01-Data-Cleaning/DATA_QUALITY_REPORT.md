# Data Quality Report – Ames Housing Dataset  
**Internship:** NeuroFive Solutions – Machine Learning (Week 1)  
**Task:** Data Cleaning & Data Quality Audit (Regression Track)  
**Student:** Mubeen Salman  
**Date:** December 2026  

---

## 1. Dataset Overview

| Item                    | Value                          |
|-------------------------|--------------------------------|
| Source                  | Kaggle – House Prices: Advanced Regression Techniques |
| File used               | `train.csv`                    |
| Original shape          | 1,460 rows × 81 columns        |
| Target variable         | `SalePrice` (not used in cleaning decisions) |
| Problem type            | Regression                     |

**Important note on leakage:**  
All cleaning decisions in this task were made on the full dataset as required.  
Once train/test splitting begins in Week 2, any statistic used for imputation (e.g. median LotFrontage) **must** be calculated only on the training fold to avoid data leakage.

---

## 2. Full Missing-Value Report

| Column         | Missing Count | Missing % | Strategy Applied                          | Justification |
|----------------|---------------|-----------|-------------------------------------------|---------------|
| PoolQC         | 1,453         | 99.52%    | Fill with `"None"`                        | Missing means **no pool**. This is a meaningful category, not true missing data. |
| MiscFeature    | 1,406         | 96.30%    | Fill with `"None"`                        | Missing means **no miscellaneous feature**. |
| Alley          | 1,369         | 93.77%    | Fill with `"None"`                        | Missing means **no alley access**. |
| Fence          | 1,179         | 80.75%    | Fill with `"None"`                        | Missing means **no fence**. |
| MasVnrType     | 872           | 59.73%    | Fill with `"None"`                        | Missing means **no masonry veneer**. |
| FireplaceQu    | 690           | 47.26%    | Fill with `"None"`                        | Missing means **no fireplace**. |
| LotFrontage    | 259           | 17.74%    | Median by Neighborhood                    | Continuous numeric. Neighborhood is a strong predictor of lot frontage. Global median would ignore location structure. |
| GarageType     | 81            | 5.55%     | Fill with `"None"`                        | Missing means **no garage**. |
| GarageFinish   | 81            | 5.55%     | Fill with `"None"`                        | Same as above. |
| GarageQual     | 81            | 5.55%     | Fill with `"None"`                        | Same as above. |
| GarageCond     | 81            | 5.55%     | Fill with `"None"`                        | Same as above. |
| GarageYrBlt    | 81            | 5.55%     | Fill with `0`                             | No garage → year built does not exist. Using 0 clearly signals absence (alternative would be a separate indicator). |
| BsmtQual       | 37            | 2.53%     | Fill with `"None"`                        | Missing means **no basement**. |
| BsmtCond       | 37            | 2.53%     | Fill with `"None"`                        | Same as above. |
| BsmtExposure   | 38            | 2.60%     | Fill with `"None"`                        | Same as above. |
| BsmtFinType1   | 37            | 2.53%     | Fill with `"None"`                        | Same as above. |
| BsmtFinType2   | 38            | 2.60%     | Fill with `"None"`                        | Same as above. |
| MasVnrArea     | 8             | 0.55%     | Fill with `0`                             | Consistent with MasVnrType = "None". |
| Electrical     | 1             | 0.07%     | Mode                                      | Only one missing value. Mode is safe and does not introduce bias. |

**Total missing values after cleaning:** 0

### Key Concept Applied
Many “missing” values in this dataset are **Missing Not At Random (MNAR)** in a special way: they are actually informative.  
They indicate the **absence of a feature** (no pool, no garage, no basement, etc.).  
Treating them as true missing data and imputing with mean/mode would destroy valuable information and bias models.

---

## 3. Duplicate Detection

| Check                        | Result |
|------------------------------|--------|
| Exact duplicate rows         | 0      |
| Duplicate `Id` values        | 0      |
| Near-duplicates (same MSSubClass + MSZoning + LotArea + Neighborhood + YearBuilt + GrLivArea + SalePrice) | 2 rows (investigated – appear legitimate different houses) |

**Decision:** No rows were removed for duplication.

---

## 4. Data Type Corrections

| Column       | Original Type | New Type   | Reason |
|--------------|---------------|------------|--------|
| MSSubClass   | int64         | object (str) | It is a **categorical code** (building class), not a continuous numeric quantity. Keeping it as integer would incorrectly imply ordinal/continuous relationships. |

All other columns already had appropriate types (numeric or object).

---

## 5. Outlier Analysis (at least 3 numerical columns)

Method used: **IQR rule** (1.5 × IQR)

### 5.1 GrLivArea (Above-grade living area)

- Lower bound: ~159  
- Upper bound: ~2,748  
- Number of outliers: 31  
- Most extreme values: 5,642 (Id 1299) and 4,676 (Id 524)

**Decision & Justification:**  
These two houses have very large living areas but relatively low sale prices for their size and high overall quality.  
In the literature and Kaggle discussions they are widely regarded as **partial sales / special cases** (possibly not arm’s-length transactions).  

→ **Flagged** with a new column `Outlier_GrLivArea = 1`.  
→ **Not removed** in this cleaning stage (removal can be decided later during modeling if needed).  
They are genuine extreme values, not data entry errors.

### 5.2 LotArea

- Number of outliers: 69  
- Maximum: 215,245 sq ft (very large rural-style lots)

**Decision:**  
Large lots exist in the Ames area (especially on the outskirts). These are **real extreme values**, not errors.  
→ Flagged only (`Outlier_LotArea`). Kept in the dataset.

### 5.3 TotalBsmtSF

- Number of outliers: 61  
- Maximum: 6,110

**Decision:**  
Large basements are possible. No clear data-entry error pattern.  
→ Flagged only (`Outlier_TotalBsmtSF`). Kept.

---

## 6. Summary of Cleaning Actions

1. Converted `MSSubClass` to categorical.
2. Filled all “feature absent” missing values with the meaningful category `"None"` (or 0 for related numeric columns).
3. Imputed `LotFrontage` using **neighborhood-wise median**.
4. Imputed the single missing `Electrical` value with the mode.
5. Created three outlier indicator columns for transparency.
6. Confirmed zero remaining missing values.
7. Did **not** drop any rows or columns (preserving information and avoiding bias).

---

## 7. Files Delivered

| File                              | Description |
|-----------------------------------|-------------|
| `clean_data.ipynb`                | Full reproducible cleaning notebook |
| `cleaned_ames_housing.csv`        | Cleaned dataset **with** outlier flags |
| `cleaned_ames_housing_core.csv`   | Cleaned dataset **without** outlier flags (ready for modeling) |
| `DATA_QUALITY_REPORT.md`          | This document |

---

## 8. Recommendations for Week 2+

- When splitting data, recompute any imputation statistics (LotFrontage median, etc.) **only on the training set**.
- Consider treating the two extreme GrLivArea houses carefully (remove or give lower weight) if they harm model performance.
- The `"None"` categories created here are highly informative and should be preserved during encoding.

---

**End of Report**
