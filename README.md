# 🎯 Marketing Customer Segmentation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/ML-K_Means_Clustering-orange)
![PCA](https://img.shields.io/badge/Technique-PCA-purple)

## 📌 Project Overview
This project applies **Unsupervised Machine Learning** to segment credit card customers based on their purchasing habits. Using **K-Means Clustering** and **Principal Component Analysis (PCA)**, I identified distinct customer groups to help the marketing department tailor specific campaigns for each segment.

**The Business Value:**
Instead of a "one-size-fits-all" marketing approach, this segmentation allows the company to:
* **Target High-Spenders** with premium offers.
* **Incentivize Inactive Users** with discounts.
* **Reduce Churn** by understanding credit usage patterns.

## 📊 Dataset Features
The dataset (`Marketing_data.csv`) contains behavior data for 9,000+ credit card holders, including:
* **Balance & Cash Advance:** How much credit they use vs. cash withdrawn.
* **Purchases:** Frequency and amount of one-off vs. installment purchases.
* **Credit Limit & Payments:** Financial health indicators.
* **Tenure:** How long they have been a customer.

## 🛠️ Methodology
1.  **Data Preprocessing:**
    * Handled missing values (imputed average credit limits).
    * **Feature Scaling:** Applied `StandardScaler` (Crucial for K-Means as it is distance-based).
2.  **Dimensionality Reduction (PCA):**
    * Reduced the dataset to 2 Principal Components to visualize the clusters in a 2D space.
3.  **Clustering (K-Means):**
    * Used the **Elbow Method** to determine the optimal number of clusters (K).
    * Segmented customers into distinct groups (e.g., "Big Spenders," "Cash Advance Users," "Frugal").
4.  **Analysis:**
    * Interpreted each cluster to define marketing personas.

## 📷 Visualizations
*(Plots from the analysis)*
![Clusters Visualization](images/screenshots/scatter.png)
![Correlation Heatmap](images/screenshots/heatmap.png)

## 🚀 How to Run Locally

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/KSAahil/marketing-customer-segmentation.git](https://github.com/KSAahil/marketing-customer-segmentation.git)
    cd marketing-customer-segmentation
    ```

2.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter Notebook**
    ```bash
    jupyter notebook notebooks/segmentation_analysis.ipynb
    ```

## 📂 Directory Structure
```text
├── data/               # Dataset (Marketing_data.csv)
├── notebooks/          # Analysis Notebook
├── images/             # Visualizations
├── requirements.txt    # Dependencies
└── README.md           # Documentation