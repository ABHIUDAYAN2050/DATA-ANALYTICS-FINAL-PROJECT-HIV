# 🌍 Global HIV Survey Data Analysis and Indicator Prediction

## 📌 Project Overview

This project analyzes a global HIV survey dataset collected from multiple countries to identify trends, patterns, and relationships among HIV-related indicators across regions, demographic groups, and income levels. The project focuses on data preprocessing, exploratory data analysis (EDA), and visualization to generate meaningful insights that can support public health decision-making.

**Dataset:** UNICEF & DHS Global HIV Survey Dataset

---

## 📊 Project Objectives

* Clean and preprocess the HIV survey dataset.
* Handle missing values and duplicate records.
* Perform exploratory data analysis (EDA).
* Visualize HIV indicators across countries, WHO regions, gender, and income groups.
* Analyze demographic and socioeconomic factors affecting HIV indicators.
* Generate meaningful insights from the dataset.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Google Colab

---

## 📂 Dataset Information

* **Dataset:** Global HIV Survey Dataset
* **Source:** UNICEF & DHS (Demographic and Health Surveys)
* **Records:** 151,596
* **Attributes:** 25
* **Data Type:** Numerical and Categorical

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

* Loaded the dataset into Google Colab.
* Checked dataset dimensions and structure.
* Identified missing values.
* Filled missing numerical values using the median.
* Filled missing categorical values using the mode.
* Checked for duplicate records.
* Removed duplicate rows.
* Converted columns to appropriate data types.
* Detected and handled outliers using the IQR capping method.
* Prepared the cleaned dataset for analysis.

---

## 📈 Exploratory Data Analysis

The project includes the following analyses and visualizations:

* Distribution of HIV indicator estimates
* Correlation heatmap
* WHO regional analysis
* HIV indicator trends over time
* Income group analysis
* Gender-based analysis
* Top indicators by population
* Univariate analysis
* Bivariate analysis
* Population vs. estimate relationship
* Grouping and aggregation analysis

---

## 📊 Visualizations

The project contains:

* Histogram
* Boxplots
* Bar Charts
* Line Charts
* Scatter Plot
* Correlation Heatmap
* Interactive Plotly Charts

---

## 🔍 Key Findings

* HIV indicator estimates are heavily right-skewed.
* A strong positive correlation exists between **estimate** and **setting_average**.
* African and Americas regions report higher average HIV indicator estimates.
* Eastern Mediterranean region reports comparatively lower estimates.
* HIV indicator estimates generally increase over time with some fluctuations.
* High-income countries have higher median HIV indicator estimates than low-income countries.
* Population size has little relationship with HIV indicator estimates.
* Low-income countries show greater variation in HIV indicator estimates.

---

## 📘 Conclusion

The project successfully analyzed a large global HIV survey dataset through data preprocessing, exploratory data analysis, and visualization. The findings highlight important regional, demographic, and economic differences in HIV-related indicators. These insights can help support public health planning and improve understanding of global HIV trends.

---

## 💡 Recommendations

* Increase HIV awareness programs in regions with lower indicator estimates.
* Improve data collection and reporting in low-income countries.
* Strengthen public health initiatives targeting vulnerable population groups.
* Continue monitoring HIV indicators across countries and regions.

---

## ⚠️ Limitations

* Some dataset columns contained missing values.
* Missing values were handled using statistical imputation.
* Several columns contained a large number of missing records.
* The analysis was limited to the available survey data.

---

## 📚 References

**Dataset**

UNICEF & DHS (Demographic and Health Surveys) Global HIV Survey Dataset
URL:https://datasafe-h5afbhf4gwctabaa.z01.azurefd.net/api/Download/TOP/rep_dhs_unicef_hiv/data

**Python Libraries**

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

