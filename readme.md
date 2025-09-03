# Agricultural Crop Data Analysis

This project explores the relationship between environmental variables (temperature, humidity, pH, rainfall) and crop suitability using **Exploratory Data Analysis (EDA)** and **Regression Modeling**.  

The analysis highlights crop–environment dependencies and evaluates the feasibility of predicting rainfall based on selected features.

---

## Project Structure
```bash
AGRIA/
│── data/
│ └── Crop_Data.xlsx.csv # Cleaned dataset
│
│── report/
│ ├── rep.md # Project report in Markdown
│ ├── rep.pdf # Project report in PDF
│
│── main.ipynb # Jupyter Notebook with code & analysis
│── readme.md # Project documentation (this file)
│── requirements.txt # Python dependencies
```

---

## 📊 Dataset

- **Source:** Indian Government agricultural repositories (pre-cleaned by Kunsh Bhatia).  
- **Records:** 2201  
- **Features:** 6  

| Feature      | Description                | Type        |
|--------------|----------------------------|-------------|
| Temperature  | Average temperature (°C)   | Continuous  |
| Humidity     | Average humidity (%)       | Continuous  |
| pH           | Soil pH value              | Continuous  |
| Rainfall     | Average rainfall (mm)      | Continuous  |
| Label        | Crop name (e.g., rice)     | Categorical |
| Label_Num    | Encoded crop label         | Categorical |

---

## Methods Used

1. **Exploratory Data Analysis (EDA):**
   - Boxplots, histograms, and heatmaps  
   - Distribution analysis for environmental variables  

2. **Regression Modeling:**
   - Linear regression on rainfall using temperature, humidity, and pH  
   - Evaluated with **R²** and **RMSE**

---

## Key Findings

- **Crop Suitability Patterns:**  
  - Rice/sugarcane → warm, humid climates  
  - Wheat/barley → cooler, damp climates  
  - Cotton → adaptable across a wide range  

- **Regression Results:**  
  - R² ≈ 0.009 → very weak predictive power  
  - RMSE ≈ 55 mm → large prediction errors  
  - Conclusion: **Rainfall cannot be reliably predicted using linear regression**  

---

## Future Work

- Explore **non-linear models** (e.g., Decision Trees, Random Forests).  
- Add more features: soil type, geographic region, seasonal variations.  
- Expand dataset for improved generalization.  

---

## Installation & Usage

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd AGRIA
```
### 2. Install dependencies
```bash
pip install -r requirements.txt
```
### 3. Run the Jupyter Notebook
```bash
jupyter notebook main.ipynb
```

---

## 📜 License
This project is for educational purposes under National Louis University coursework.
Feel free to adapt and extend.