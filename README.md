# 🛍 Retail Store Customer Segmentation & Customer Profiling

A machine learning project focused on **customer segmentation, loyalty program design, and revenue growth prediction** using clustering techniques and business analytics.

---

## 🌟 Project Overview

This project uses **unsupervised machine learning (K-Means clustering)** to segment retail customers based on purchasing behavior and demographics.

The analysis helped design a targeted loyalty program called **“Prosperous”**, which has the potential to:

✅ Increase total store revenue by **9%**
✅ Generate an estimated **$125,228.55 additional revenue**
✅ Improve customer retention and targeted marketing strategies

The project follows a complete **real-world Data Science workflow**, from data exploration to financial impact estimation.

---

## 🎯 Business Problem

The retail store wanted to:

* Understand customer behavior and preferences
* Group customers into meaningful segments
* Build a loyalty program to improve retention
* Increase overall revenue through personalized marketing

---

## 🚀 Project Objectives

* Identify and profile customer segments
* Design a loyalty program for high-value customers
* Estimate financial impact from segmentation strategy
* Provide actionable insights for marketing and sales teams

---

## 🛠 Technologies & Tools

* Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
* Machine Learning (Clustering Algorithms)
* RFM Customer Analysis
* PCA (Dimensionality Reduction)
* Git & GitHub (Version Control)
* Jupyter Notebook
* Anaconda & VS Code

---

## 📂 Project Structure

### 📦 Artifacts

Stores trained model components:

* Raw & processed data
* Preprocessing pipeline
* Final clustering model

### 📓 Notebooks

* `eda.ipynb` → Exploratory Data Analysis
* `modelling.ipynb` → Clustering & model development
* `data/` → Raw dataset

### 📊 Reports

Contains visual storytelling charts and cluster visualizations.

### ⚙ Scripts

Utility modules for:

* Data processing
* Modeling support
* Exception handling
* Artifact management

---

## 🔄 Solution Pipeline (CRISP-DM Based)

1. Business understanding
2. Data understanding
3. Feature engineering using **RFM Model**
4. Data cleaning & preprocessing
5. Clustering model training
6. Customer profiling & persona creation
7. Loyalty program development
8. Financial impact estimation

---

## 📊 RFM Model Used

<img src="reports/rfm.png">

RFM segmentation evaluates customers based on:

* **Recency** → How recently customers purchased
* **Frequency** → How often they purchase
* **Monetary Value** → How much they spend

This helps businesses identify:

* High-value loyal customers
* At-risk customers
* Low engagement customers

---

## 🤖 Clustering Approach

### Data Processing

* Ordinal Encoding for categorical features
* KNN Imputation for missing income values
* StandardScaler for feature normalization

### Model Optimization

* PCA applied to reduce noise
* Compared clustering algorithms:

  * K-Means
  * Gaussian Mixture Model
  * Hierarchical Clustering

👉 **K-Means (k=5)** delivered the best performance based on silhouette score.

---

## 📉 Cluster Visualization

### Silhouette Analysis

<img src="reports/sihouette_plot_kmeans.png">

### 3D Cluster Distribution

<img src="reports/clusters_plot.png">

---

## 👥 Customer Segments Identified

### ⭐ Prosperous Shoppers

* High income and high spending
* Strong campaign acceptance
* Generate **51% of total revenue**

### 🌐 Web-Shrewd Shoppers

* Frequent buyers
* Moderate spending
* Balanced online & store purchases

### 💸 Discount-Seeking Web Shoppers

* Price-sensitive
* Prefer discount-based online purchases

### 📱 Web Enthusiasts (Frugal)

* High browsing activity
* Low purchase conversion

### 🧑 Young Budget Shoppers

* Younger demographic
* Low spending and purchase frequency

---

## 💎 Loyalty Program – "Prosperous"

### Target Customers

* Prosperous segment (21.4% of customer base)

### Strategy Includes

* Exclusive offers
* Personalized campaigns
* Premium product access
* Discount incentives

---

## 💰 Financial Impact

| Metric                 | Value           |
| ---------------------- | --------------- |
| Revenue Before Program | $1,348,072      |
| Revenue After Program  | $1,473,300      |
| Revenue Growth         | **9%**          |
| Additional Revenue     | **$125,228.55** |

---

## 📊 Additional Visual Insights

Cluster comparison charts:

<img src="reports/income_monetary_frequency_cluster.png">
<img src="reports/children_cmp_webvis_cluster.png">
<img src="reports/scatterplot_clusters.png">

---

## ▶️ Run Project Locally

### 1️⃣ Clone Repository

```bash
git clone https://github.com/raywaleeanalytics/Customer-Segmentation-Retail.git
cd Customer-Segmentation-Retail
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

### 3️⃣ Activate Environment

```bash
source venv/bin/activate
# Windows:
venv\Scripts\activate
```

### 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Run Notebook

```bash
jupyter notebook
```

---

## 📊 Dataset Source

Kaggle Dataset:
[https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

---
