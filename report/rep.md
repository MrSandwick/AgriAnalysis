## Table of Contents
1. [Introduction](#introduction)  
2. [Data](#data)  
   - [2.1 Dataset Source and Structure](#21-dataset-source-and-structure)  
   - [2.2 Data Cleaning Steps](#22-data-cleaning-steps)  
   - [2.3 Exploratory Insights from Distributions](#23-exploratory-insights-from-distributions)  
3. [Methods](#methods)  
   - [3.1 Exploratory Data Analysis (EDA)](#31-exploratory-data-analysis-eda)  
   - [3.2 Regression Modeling](#32-regression-modeling)  
4. [Analysis](#analysis)  
   - [4.1 Boxplot Analysis](#41-boxplot-analysis)  
     - [4.1.1 Humidity vs. Crop](#411-humidity-vs-crop)  
     - [4.1.2 pH vs. Crop](#412-ph-vs-crop)  
     - [4.1.3 Temperature vs. Crop](#413-temperature-vs-crop)  
   - [4.2 Heatmap and Correlation Results](#42-heatmap-and-correlation-results)  
   - [4.3 Regression Model Results](#43-regression-model-results)  
   - [4.4 Scatterplot Analysis](#44-scatterplot-analysis)  
5. [Conclusion](#conclusion)  

---

## Introduction
Agriculture is among the oldest and most useful branches of civilization as it provides food, raw materials, and economic stability. With the development of big data and machine learning, there are new opportunities to analyze the environment and make better decisions regarding crop production. These innovations are critical for food security in nations such as India, where agriculture supports millions of livelihoods.

This project focuses on an agricultural dataset containing both environmental variables and crop labels. The dataset was chosen due to its potential real-world impact: studying soil and climate factors can optimize agricultural activity, increase yields, and guide policy.

**Project Aims:**
- Conduct exploratory data analysis (EDA) to identify patterns, distributions, and groupings.  
- Construct a regression model to analyze whether rainfall can be predicted from temperature, humidity, and soil pH.  

While EDA showed strong relationships between crops and environmental factors, the regression model revealed limitations in predicting rainfall. This suggests the need for more sophisticated approaches such as non-linear models.

---

## Data

### 2.1 Dataset Source and Structure
- Source: Indian government repositories, cleaned by Kunsh Bhatia.  
- Purpose: To support predictive modeling and agricultural research.  
- Files:  
  - `Crop_recommendation.csv` – raw data  
  - `Crop Data.xlsx.csv` – processed and cleaned data  

**Dataset dimensions:** 2201 records × 6 features  

| Field       | Description                 | Data Type | Variable Type |
|-------------|-----------------------------|-----------|---------------|
| Temperature | Avg. temperature (°C)       | Float     | Continuous    |
| Humidity    | Avg. humidity (%)           | Float     | Continuous    |
| pH          | Soil pH value               | Float     | Continuous    |
| Rainfall    | Avg. rainfall (mm)          | Float     | Continuous    |
| Label       | Crop name (e.g., rice)      | String    | Categorical   |
| Label_Num   | Encoded crop label          | Integer   | Categorical   |

Supports both **classification** (crop recommendation) and **regression** (rainfall prediction).

---

### 2.2 Data Cleaning Steps
- Duplicate Check: none (confirmed and removed precautionary duplicates).  
- Missing Values: none.  
- Data Type Validation: floats stored correctly.  
- Label Normalization: names in lowercase, no spaces.  
- Label Validation: matched against 22 known crop types (e.g., rice, maize, banana).  

**Sample of cleaned data:**

| temperature | humidity  | ph   | rainfall   | label | Label_Num |
|-------------|-----------|------|------------|-------|-----------|
| 20.88       | 82.00     | 6.50 | 202.94     | rice  | 0         |
| 21.77       | 80.32     | 7.04 | 226.66     | rice  | 0         |

---

### 2.3 Exploratory Insights from Distributions
- **Temperature**: Mean ~25–28°C; outliers at ~10°C and ~40°C.  
- **Humidity**: Multi-modal peaks at ~20–30%, 40–60%, 80–100%.  
- **pH**: Mostly between 5.5–7 (neutral–slightly acidic); few crops tolerate extremes <4.5 or >9.  
- **Rainfall**: Right-skewed; most values 50–150 mm; some crops extend to 200–300 mm.  

---

## Methods

### 3.1 Exploratory Data Analysis (EDA)
- Boxplots: compared crop suitability with humidity, temperature, and pH.  
- Histograms: frequency distributions.  
- Heatmaps & pairplots: correlations and multicollinearity check.  

### 3.2 Regression Modeling
- Linear regression: rainfall = f(temperature, humidity, pH).  
- **Metrics:**  
  - R² – explained variance  
  - RMSE – accuracy of prediction  
- Scatterplots used to evaluate predicted vs. actual rainfall.  

---

## Analysis

### 4.1 Boxplot Analysis

#### 4.1.1 Humidity vs. Crop
- Rice: thrives at 80–90%  
- Chickpea & Lentil: 20–40%  
- Coconut/Maize: stable humidity range  

#### 4.1.2 pH vs. Crop
- Most crops: 5–7 pH  
- Chickpea: wide adaptability  
- Coffee/Jute: limited pH range  

#### 4.1.3 Temperature vs. Crop
- Rice, maize, sugarcane: 28–35°C (warm season)  
- Wheat, barley, potato: 15–22°C (cool season)  
- Cotton: wide range  

---

### 4.2 Heatmap and Correlation Results
- Temp vs. Humidity: 0.21 (weak positive)  
- Rainfall vs. pH: -0.11 (weak negative)  
- Rainfall vs. Temp: -0.03 (no correlation)  
- Temp vs. pH: -0.018 (no correlation)  

**Interpretation:** No strong predictors for rainfall → independent variables still useful for classification.

---

### 4.3 Regression Model Results
- **Intercept**: 159.74  
- **Slopes**: Temp (-0.52), Humidity (+0.21), pH (-9.11)  
- **R²**: 0.009 (less than 1% variance explained)  
- **RMSE**: ~55 mm (high error)  

---

### 4.4 Scatterplot Analysis
- Predictions clustered ~100–120 mm regardless of actual rainfall.  
- Overestimated low rainfall (<100 mm).  
- Underestimated high rainfall (>150 mm).  

**Interpretation:** Linear regression not suitable for rainfall prediction.

---

## Conclusion
**Findings:**
- Clear patterns in crop suitability:  
  - Rice/sugarcane need high humidity/temperature.  
  - Wheat/barley thrive in cooler climates.  
- Strong environmental dependencies observed.  

**Limitations:**
- Regression ineffective (R² = 0.009, RMSE = 55 mm).  
- Rainfall variability unexplained by given variables.  

**Future Prospects:**
- Use non-linear models (e.g., decision trees, random forests).  
- Include additional features (soil type, geography, seasonal trends).  

**Final Note:**  
While regression modeling failed, the project successfully highlighted environmental influences on crops and pointed to promising future directions in agricultural analytics and machine learning.
