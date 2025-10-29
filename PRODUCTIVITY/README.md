# 🏭 Manufacturing Dataset Analysis

##  Project Overview
This project involves performing **Exploratory Data Analysis (EDA)** and data preprocessing on a **Manufacturing dataset (`mfg_info.xlsx`)**.  
The main goal is to clean, explore, and understand the dataset to uncover patterns, trends, and correlations that can later support regression or classification models.

---

##  Problem Statement
Manufacturing datasets often contain operational, production, and quality-related data.  
The goal of this analysis is to:
- Understand the structure and key metrics of the manufacturing data.  
- Handle missing, inconsistent, and categorical values.  
- Identify patterns and insights that could impact production efficiency or product quality.  
- Prepare the dataset for potential machine learning model training.

---

##  Steps Performed

### 1. **Data Understanding**
- Loaded and explored the dataset `mfg_info.xlsx`  
- Reviewed column data types, dataset shape, and summary statistics  
- Identified target and independent variables (if applicable)

### 2. **Exploratory Data Analysis (EDA)**
- Checked for missing values and outliers  
- Analyzed feature distributions using histograms and boxplots  
- Explored correlations between numerical variables  
- Created pairplots, heatmaps, and count plots for categorical variables  

### 3. **Data Preprocessing**
- Imputed missing values using **Mode / Mean / Median** based on column type  
- Applied **Label Encoding** and **One-Hot Encoding** for categorical columns  
- Scaled numerical columns using **StandardScaler / MinMaxScaler**  
- Removed irrelevant or redundant features  

### 4. **Feature Engineering**
- Created derived metrics and ratios to improve interpretability  
- Standardized column names for consistency  
- Verified data quality post-cleaning  

### 5. **Model Preparation (if done)**
- Split the processed dataset into train-test sets  
- Trained basic regression/classification models  
- Evaluated model using **R²**, **Accuracy**, or other relevant metrics  

---

##  Key Insights
- Several numeric features showed strong correlation with the target variable.  
- Categorical features required encoding for better model compatibility.  
- Missing values were imputed primarily with **mode** to preserve data integrity.  
- Data scaling helped in improving feature uniformity for model readiness.

---

##  Tools and Libraries
- **Python 3.x**
- **Google Colab**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**

---

##  How to Run
1. Open the Colab notebook link: [Insert your Colab notebook link here]  
2. Upload the `mfg_info.xlsx` dataset.  
3. Execute the cells in order to reproduce results and visualizations.

---

## 📁 File Description
| File Name | Description |
|------------|--------------|
| `mfg_info.xlsx` | Raw manufacturing dataset |
| `Manufacturing_Analysis.ipynb` | Colab notebook containing EDA and preprocessing |
| `README.md` | Documentation describing the project details |

---

