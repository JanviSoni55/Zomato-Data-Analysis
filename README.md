<div align="center">

# 🍽️ Zomato Restaurant Data Analysis
### *An End-to-End Exploratory Data Analysis (EDA) Project by Janvi Soni*

[![Python](https://img.shields.io/badge/Language-Python-blue?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Library-Pandas-orange?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-green?style=flat-square)](https://seaborn.pydata.org/)

</div>

---

## 🎯 Project Overview
This repository contains a comprehensive data analysis pipeline built by **Janvi Soni** to explore consumer behavior, pricing trends, and restaurant distribution using a Zomato dataset. The primary objective is to transform raw, messy data into actionable visual insights using Python and modern data science libraries.

---

## 🛠️ Tech Stack & Environment
* **Core Language:** `Python`
* **Data Processing:** `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`
* **Development Workspace:** `Jupyter Notebook` (`zomato project.ipynb`)

---

## 🔍 Implementation Pipeline & Methodology

> ### 📥 Phase 1: Ingestion & Data Preparation
> * **Data Loading:** Imported the raw Zomato records into a Pandas DataFrame using `pd.read_csv()`.
> * **Data Inspection:** Evaluated structure, data types, and missing fields using `.info()` and `.head()`.

> ### 🧹 Phase 2: Data Cleaning & Transformation
> * **Rating Standardization:** Developed a custom `handleRate` function to parse unstructured rating strings (e.g., converting `"4.1/5"` into clean numerical floats via `.apply()`).

> ### 📊 Phase 3: Exploratory Data Analysis & Visualizations
> * **Categorical Breakdown:** Rendered count plots (`sns.countplot`) to study restaurant types (`listed_in(type)`).
> * **Aggregated Trends:** Aggregated total votes per restaurant category using Pandas `groupby()` and mapped trends with customized Matplotlib line charts.
> * **Distribution Metrics:** Plotted histograms (`plt.hist`) across 5 bins to analyze rating frequencies.
> * **Pricing Analysis:** Examined `approx_cost(for two people)` distributions to identify budget trends.
> * **Comparative Studies:** Built side-by-side box plots (`sns.boxplot`) to check how online ordering affects restaurant ratings.
> * **Multivariate Insights:** Generated an annotated Seaborn heatmap (`sns.heatmap`) utilizing pivot tables and `YlGnBu` color scaling to find cross-category correlations.

---

## 🚀 Getting Started & Execution

To run this analysis locally on your machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/JanviSoni55/Zomato-Data-Analysis.git](https://github.com/JanviSoni55/Zomato-Data-Analysis.git)
