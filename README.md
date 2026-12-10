# Global Public Health Determinants of Life Expectancy: An End to End Statistical Audit and Predictive Modeling Case Study

## 1. Business Context and Analytical Problem Statement
Public health agencies, ministries of finance, and international aid organizations invest billions of dollars annually into immunization programs, hospital infrastructure, and primary education. However, global longevity outcomes remain sharply divided across nations. When policymakers allocate funds without empirical root cause validation, budgets risk flowing toward reactive emergency care rather than high leverage preventive drivers.

This case study investigates **2,938 longitudinal country year observations** from the World Health Organization Global Health Observatory to answer a core operational question: **Which modifiable socioeconomic, clinical, and behavioral factors truly drive human life expectancy, and what is the most parsimonious predictive model required to forecast population longevity accurately?**

### Why Standard Analyses Fail on This Dataset
A naive regression run directly on raw World Health Organization records produces misleading policy conclusions due to four structural defects uncovered during our initial data audit:
1. **Schema Pollution:** Hidden leading and trailing whitespace characters inside raw column headers (`'Life expectancy '`, `' BMI '`, `' HIV/AIDS'`) silently break automated feature pipelines.
2. **Extreme Right Skewness:** Economic and epidemiological variables such as Population (skewness 14.08) and infant deaths (8.41) span several orders of magnitude, violating linear regression assumptions.
3. **Severe Multicollinearity:** Duplicate mortality and economic indicators (`infant deaths` vs `under five deaths` at `r = 0.9959`) destabilize regression weights.
4. **Confounding Variables:** Pooled correlations distort reality—for example, alcohol consumption appears positively correlated with longevity (`r = 0.5256`) solely because wealthier developed nations record higher per capita alcohol intake alongside stronger healthcare systems.

---

## 2. End to End Analytical Architecture and Data Funnel

Every transformation in this repository follows a strict, reproducible quality gate that progressively refines **2,938 raw records** into **1,003 high integrity observations** and narrows **26 candidate variables** down to **9 essential predictors**:

---

## 3. Step by Step Root Cause Diagnosis and Data Engineering Evidence

### Stage 1 and 2: Schema Audit and Feature Engineering
Inspecting the exact column strings exposed trailing and leading whitespace on multiple clinical fields. After sanitizing all 22 headers, four composite features were engineered to capture macro scale and behavioral interactions:
* **Population Size Tiers:** Segmented nations into `Large` (1,874 raw rows), `Small` (205 rows), `Medium` (176 rows), and `Unknown` (683 rows with missing or sub 1,000 counts).
* **Laplace Smoothed Death Ratio:** Because several country year records contained zero recorded infant deaths, direct division (`Adult Mortality / infant deaths`) caused infinity errors. Adding a `+1` smoothing constant to the denominator preserved mathematical continuity across every observation.

### Stage 3: Missing Data Audit and Logarithmic Linearization
Before modeling, a granular missingness audit quantified exact data gaps across the 2,938 records:
* **Top Missing Fields:** `Economy` (674 missing), `Population` (652 missing), `Hepatitis B` (553 missing), `GDP` (448 missing), `Total expenditure` (226 missing), and `Alcohol` (194 missing).
* **Cleaning Outcome:** Filtering fragmented records and `Unknown` population rows retained **1,624 complete observations** (`1,337 Large`, `160 Small`, and `127 Medium`).
* **Skewness Diagnosis:** Raw scatter plots against Life Expectancy revealed severe L shaped curvature driven by extreme right skewness in `Population` (14.08), `infant deaths` (8.41), `under five deaths` (8.28), `Measles` (7.90), `Economy` (7.04), `percentage expenditure` (4.95), `HIV/AIDS` (4.93), and `GDP` (4.50). Applying `np.log1p` to all 17 variables exceeding `|skewness| > 1.0` compressed extreme tails into linear gradients.

![Raw Predictors vs Life Expectancy](images/task2_raw_scatter_plots.png)

### Stage 4: Multicollinearity Diagnosis (Correlation Heatmap)
To prevent variance inflation and unstable regression coefficients, pairwise Pearson correlations were evaluated across all transformed predictors at a strict **0.75 threshold**:

| Predictor A | Predictor B | Pearson Correlation (r) | Action Taken |
| :--- | :--- | :---: | :--- |
| `log_infant deaths` | `log_under five deaths` | **0.9959** | Dropped `log_under five deaths` |
| `log_thinness 5 to 9 years` | `log_thinness 1 to 19 years` | **0.9340** | Dropped `log_thinness 1 to 19 years` |
| `log_percentage expenditure` | `log_GDP` | **0.9303** | Dropped `log_GDP` |
| `log_Population` | `log_Economy` | **0.8220** | Dropped `log_Economy` |
| `Alcohol` | `log_Lifestyle` | **0.7990** | Dropped `log_Lifestyle` |
| `log_infant deaths` | `log_Death Ratio` | **0.7934** | Dropped `log_Death Ratio` |

Removing these six collinear variables reduced dimensionality from **26 to 20 columns** while preserving independent explanatory power.

![Correlation Heatmap](images/task3_correlation_heatmap.png)

### Stage 5: Outlier Elimination via Box Whisker Interquartile Range Fences
Box whisker distributions revealed heavy statistical outliers driven by acute HIV/AIDS surges (`239` outliers), immunization coverage drops in Hepatitis B (`205`), Polio (`151`), and Diphtheria (`134`), and Adult Mortality spikes (`113`). Filtering records outside `[Q1 minus 1.5 * IQR, Q3 plus 1.5 * IQR]` removed **621 extreme outlier rows**, yielding **1,003 clean, statistically consistent observations**.

![Box Plots Before Outlier Removal](images/task4_boxplots_before.png)
![Box Plots After Outlier Removal](images/task4_boxplots_after.png)

---

## 4. Public Health Policy Findings and Subgroup Root Cause Analysis

Four core public health hypotheses were tested against the cleaned 1,003 observation cohort:

### Finding 1: Healthcare Expenditure Alone Does Not Guarantee Higher Longevity Below Age 65
* **Evidence:** Across the `129` country year observations where Life Expectancy falls below 65 years, average government health expenditure is **5.51%** compared to **6.03%** in nations at or above 65. However, within the below 65 group, Total expenditure correlates negatively with Life Expectancy (`r = negative 0.4445`) and percentage expenditure shows near zero correlation (`r = 0.0025`).
* **Policy Diagnosis:** Low lifespan nations often increase emergency spending reactively during acute infectious disease outbreaks rather than investing proactively in sanitation, maternal care, and education. Budget increases must target preventive infrastructure to move longevity outcomes.

### Finding 2: Education Is the Strongest Positive Socioeconomic Lever
* **Evidence:** Formal `Schooling` demonstrates a strong positive linear correlation with Life Expectancy (`r = 0.7485`). Ordinary least squares slope estimation proves that **each additional year of schooling yields an average gain of +1.87 years of life expectancy**.
* **Policy Diagnosis:** Expanding access to secondary education improves health literacy, household nutrition, hygiene practices, and lifetime earning capacity.

### Finding 3: Uncovering Simpson's Paradox in Alcohol Consumption
* **Evidence:** Pooled across all nations, `Alcohol` displays a misleading positive correlation with Life Expectancy (`r = 0.5256`). Disaggregating by national development status uncovers the true confounding variable:
  * **Developed Nations:** Average **10.35 liters** per capita alcohol consumption and **78.41 years** life expectancy.
  * **Developing Nations:** Average **3.54 liters** per capita alcohol consumption and **70.38 years** life expectancy.
* **Policy Diagnosis:** National economic development and advanced medical systems simultaneously drive higher longevity and higher recorded alcohol consumption. Alcohol is a proxy for national wealth rather than a biological cause of longer life.

### Finding 4: Population Scale Does Not Depress Life Expectancy
* **Evidence:** Log transformed population exhibits virtually zero correlation with Life Expectancy (`r = negative 0.0376`). Mean longevity remains consistent across `Small` (**72.30 years**), `Medium` (**72.59 years**), and `Large` (**71.75 years**) population categories.

![Public Health Questions Visual Analysis](images/task5_public_health_questions.png)

---

## 5. Predictive Model Performance and Feature Parsimony

### Ordinary Least Squares Regression Evaluation (75% Train / 25% Test Split)
Encoding categorical indicators (`Status` and `Population Size`) generated **18 predictor features**. Evaluated across training (`752` rows), unseen test (`251` rows), and full (`1,003` rows) cohorts, the model achieved strong predictive accuracy with zero overfitting:

| Evaluation Cohort | Observations | R2 Score | RMSE (Years) | MAPE (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Training Set (75%)** | 752 | 0.7924 | 2.9398 | 3.1978% |
| **Unseen Test Set (25%)** | 251 | 0.7888 | 2.7558 | 2.9982% |
| **Entire Clean Dataset (100%)** | 1,003 | 0.7920 | 2.8949 | 3.1479% |

* **Residual Diagnostics:** Actual versus Predicted values cluster tightly along the 45 degree identity diagonal, while prediction residuals follow a symmetric, zero centered Gaussian distribution.

![Regression Diagnostics](images/task6_regression_diagnostics.png)

### Greedy Forward Feature Selection: Minimal Sufficient Feature Set
Using the full 18 feature model's maximum absolute error bound (**10.9230 years**) as the tolerance threshold, forward feature selection evaluated subsets from 1 to 18 variables. A **minimum of 9 features** binds **100.0% of all 1,003 observations** within the full model's error envelope (`R2 = 0.7885`, `RMSE = 2.9189 years`, `Max Absolute Error = 10.9171 years`):

1. `log_Income composition of resources` (Human capital and living standard index)
2. `log_thinness 5 to 9 years` (Childhood nutritional status)
3. `log_Adult Mortality` (Working age survival baseline)
4. `Schooling` (Educational attainment)
5. `Total expenditure` (Public health budget share)
6. `log_HIV/AIDS` (Infectious disease burden)
7. `Alcohol` (Socioeconomic behavioral proxy)
8. `Status_Developing` (Structural infrastructure tier)
9. `log_percentage expenditure` (Per capita health investment intensity)

![Forward Feature Selection](images/task7_feature_selection.png)

---

## 6. Repository Architecture and Local Reproduction

```text
WHO_Life_Expectancy_Analysis/
├── Life_Expectancy_Data.csv             # Raw WHO Global Health Observatory dataset (2,938 x 22)
├── life_expectancy_analysis.ipynb       # Complete, documented end to end Jupyter Notebook
├── README.md                            # Executive case study and architectural documentation
└── images/                              # High resolution diagnostic and visual evidence
    ├── task2_raw_scatter_plots.png
    ├── task3_correlation_heatmap.png
    ├── task4_boxplots_before.png
    ├── task4_boxplots_after.png
    ├── task5_public_health_questions.png
    ├── task6_regression_diagnostics.png
    └── task7_feature_selection.png