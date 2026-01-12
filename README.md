# Mall Customer Segmentation & Predictive Persona Mapping

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange.svg)
![Machine Learning](https://img.shields.io/badge/Type-Supervised%20%26%20Unsupervised-green.svg)

## 📌 Project Overview
This project performs an end-to-end data science analysis to segment mall customers based on their annual income and spending behavior. By combining **Unsupervised Learning** (to discover personas) and **Supervised Learning** (to classify new customers), we provide a framework for targeted marketing strategies.



## 🛠️ Tech Stack
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (K-Means, AgglomerativeClustering, DBSCAN, KNN)
* **Statistics:** Scipy (Dendrograms)

## 🚀 The Pipeline

### 1. Data Preprocessing
* Standardization of features using `StandardScaler` to ensure the Euclidean distance calculations are balanced.
* Exploratory Data Analysis (EDA) to detect underlying distributions.

### 2. Unsupervised Learning (Clustering)
We used three distinct algorithms to ensure robust segmentation:
* **K-Means++:** Optimization using the Elbow Method.
* **Agglomerative Hierarchical Clustering:** Used Ward’s linkage and Dendrogram analysis to identify 4 stable "Personas."
* **DBSCAN:** Used for density-based validation and noise detection (removing outliers).

### 3. Customer Personas Identified
| Persona | Characteristics | Strategy |
| :--- | :--- | :--- |
| **VIP Spenders** | High Income, High Spending | Retention & Luxury Offers |
| **Target Growth** | Low Income, High Spending | Trend-driven Marketing |
| **Silent Giants** | High Income, Low Spending | Conversion Incentives |
| **Conservative Core** | Moderate Income, Low Spending | Loyalty Programs |

### 4. Predictive Modeling (KNN)
We trained a **K-Nearest Neighbors (KNN)** classifier to assign new incoming data points to these 4 personas.
* **Optimal K:** Through Cross-Validation and Elbow analysis, we identified a **"Perfect Stability Zone"** between $K=1$ and $K=10$.
* **Accuracy:** The model achieved near **100% accuracy** due to high cluster purity.



## 📊 Key Results
* **DBSCAN** successfully identified 16 outlier points that could have skewed marketing efforts.
* The **Dendrogram** confirmed that customers naturally split into 4 branches at a Euclidean distance of ~15.
* The classification model is highly robust, maintaining performance even with increased neighbor counts.

## 📁 Project Structure
```text
├── data/
│   └── Mall_Customers.csv
├── notebooks/
│   └── customer_segmentation.ipynb
├── README.md
└── requirements.txt