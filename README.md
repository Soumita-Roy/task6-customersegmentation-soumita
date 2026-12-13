# synent-soumita task6-customer segmentation

**Internship:** Synent Technologies – Data Science Internship  
**Task:** Task 6 (Intermediate Level)  
**Author:** Soumita Roy  

## 📌 Problem Statement
Businesses often struggle to market effectively to a diverse customer base without understanding their purchasing behavior. The goal of this project is to segment mall customers into distinct groups based on their **Annual Income** and **Spending Score** using unsupervised machine learning.

## 📂 Dataset
* **File:** `Mall_Customers.csv` (200 records, 5 features)
* **Key Features Used:** `Annual Income (k$)` and `Spending Score (1-100)`

## ⚙️ Approach & Methodology
1. **Data Preprocessing:** Loaded the dataset in Google Colab and standardized the numerical features using `StandardScaler` so both variables carry equal weight during distance calculations.
2. **Finding Optimal Clusters:** Applied the **Elbow Method** across $k = 1$ to $10$ clusters by plotting Within-Cluster Sum of Squares (WCSS), which identified **$k = 5$** as the optimal number of clusters.
3. **Model Training:** Trained a **K-Means Clustering** model (`k-means++` initialization) with 5 clusters.
4. **Data Visualization:** Generated the Elbow Method line plot and a color-coded scatter plot using `Matplotlib` and `Seaborn` to visualize the customer segments.

## 📊 Key Insights
The model successfully divided the customers into **5 distinct behavioral groups**:
* **Cluster 0 (Careful High Earners):** High annual income, low spending score (ideal for targeted luxury or value-driven promotions).
* **Cluster 1 (Standard Customers):** Average annual income, average spending score (core steady customer base).
* **Cluster 2 (Target VIPs):** High annual income, high spending score (primary target for loyalty programs and new launches).
* **Cluster 3 (Impulsive Spenders):** Low annual income, high spending score (responsive to discounts and seasonal sales).
* **Cluster 4 (Budget-Conscious):** Low annual income, low spending score (price-sensitive shoppers).

## 🛠️ Tools & Libraries Used
* **Environment:** Google Colab
* **Language:** Python
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
