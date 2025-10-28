#  Workshop 3 – Canada CPI K-Means Clustering  

---

##  Project Overview  
This notebook applies **K-Means Clustering** to the **World Bank Consumer Price Index (CPI)** dataset, focusing on **Canada (1960–2024)**.  
The analysis identifies **inflation regimes** by grouping years with similar CPI behavior and demonstrates how unsupervised learning can reveal hidden patterns in economic data.  

It builds upon earlier **Problem Analysis Workshops** and **Group Presentations**, strengthening understanding of **EDA**, **feature scaling**, and **clustering evaluation**.

---

##  Research Question  
> *Can we detect distinct inflation phases in Canada by clustering annual CPI values over time?*

---

##  Learning Objectives  
- Apply **K-Means** clustering on time-series CPI data.  
- Use the **Elbow Method**, **Inertia**, and **Silhouette Score** to determine the best number of clusters.  
- Conduct **Exploratory Data Analysis (EDA)** and feature engineering for CPI data.  
- Interpret discovered clusters as **economic inflation regimes**  

---

##  Dataset  
- **Name:** `API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_23195.csv`  
- **Source:** [World Bank Open Data – Consumer Price Index]
- **Scope:** 1960 – 2024 | Canada only | Annual CPI growth rate (%)  
- **Key DataFrame:** `can_t` → columns: `Year`, `Food_CPI`, and `Change`.    

---

##  Environment Setup  

```bash
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
jupyter notebook Workshop3_FoodInflation_Clustering.ipynb
```

Dataset must be located at:  
```
../data/API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_23195.csv
```

---

##  Key Steps in Notebook  

| **Step**                              | **Description**                                                          |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **1. Load Data**                      | Import Canada CPI data and reshape it for time-series clustering.        |
| **2. Data Cleaning & EDA**            | Handle missing values, convert columns to numeric, and visualize trends. |
| **3. Feature Engineering**            | Create the `Change` variable (Year-over-Year CPI difference).            |
| **4. Standardization**                | Apply `StandardScaler()` for fair feature weighting.                     |
| **5. Model Selection**                | Use **Elbow Method** and **Silhouette Score** to choose *K = 3*.         |
| **6. K-Means Clustering**             | Assign each year to a cluster representing an inflation regime.          |
| **7. Visualization & Interpretation** | Display time-series clusters and summarize inflation patterns.           |

---

##  Concepts Overview  

| **Concept** | **Full Form / Description** | **Purpose in This Notebook** |
|--------------|------------------------------|-------------------------------|
| **K-Means Clustering** | An *unsupervised learning* algorithm that groups similar data points into *K* clusters based on distance to centroids. | To group years with similar inflation behavior without predefined labels. |
| **Elbow Method** | Determines the optimal *K* by observing where Inertia reduction levels off (“elbow” point). | To choose the best number of inflation regimes (K = 3). |
| **Inertia** | Total within-cluster variation (sum of squared distances to cluster centers). | Should be as low as possible without over-clustering; basis for Elbow Method. |
| **CPI** | *Consumer Price Index* — measures yearly percentage price change for a basket of goods and services. | Used as the key indicator for Canada’s inflation analysis. |
| **`can_t`** | Transposed Canada CPI DataFrame (`Year`, `Food_CPI`, `Change`). | Main data structure for analysis and clustering. |
| **EDA** | *Exploratory Data Analysis* — examines and cleans data before modeling. | Ensures data quality and guides model selection. |

**Workflow Summary:**  
**EDA → Elbow + Inertia → K-Means → Interpretation**  
A complete unsupervised pipeline for exploring Canada’s inflation patterns over time.

---

## 📈 Sample Outputs  

- **Elbow Plot:** Shows K = 3 as the optimal balance between cluster tightness and simplicity.  
- **Cluster Visualization:** Canada’s years colored by inflation regime (low / moderate / high).  

---

##  Interpretation Summary  

| **Cluster** | **Economic Regime** | **Description**                                                                      |
| ----------- | ------------------- | ------------------------------------------------------------------------------------ |
| **0**       | Low Inflation       | Stable years (<3%) reflecting consistent growth.                                     |
| **1**       | Moderate Volatility | Transitional or recovery phases with moderate CPI changes.                           |
| **2**       | High Inflation      | Years with rapid price growth due to external shocks (e.g., energy or supply-chain). |

---

## Concept Integration Highlights

- Data Standardization: Used StandardScaler to ensure equal weighting across CPI features.
- Best K = 3: Chosen via the Elbow and Silhouette combination.
- Algorithm Stop Condition: K-Means halts when centroids stabilize or max iterations reached.
- Dimensionality Context: Analysis was performed in 2D (Food_CPI, Change); higher dimensions require metric-based validation.
- Analytical Depth: Notebook progresses from Descriptive → Interpretive → Exploratory analysis.