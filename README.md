# 🛍️ Customer Segmentation using K-Means Clustering

## 📌 Problem Statement
Businesses often struggle to understand customer behavior and target the right audience.  
This project aims to segment customers into meaningful groups based on their income and spending patterns, enabling data-driven marketing strategies.

---

## 🎯 Objective
- Identify distinct customer segments
- Analyze spending behavior
- Help businesses target the right customers
- Improve decision-making using data

---

## 🧠 Approach

### 1. Data Understanding
- Dataset: Mall Customers Dataset
- Features used:
  - Annual Income (k$)
  - Spending Score (1-100)

---

### 2. Why Clustering?
Since there is no target variable, this is an **unsupervised learning problem**.  
We use clustering to discover hidden patterns in customer data.

---

### 3. Algorithm Used: K-Means
K-Means groups similar data points into clusters by minimizing the distance between points and their cluster centers.

---

### 4. Choosing Optimal K (Elbow Method)
- Calculated WCSS (Within Cluster Sum of Squares) for different K values
- Plotted graph of K vs WCSS
- Identified the "elbow point" where improvement slows down

👉 Optimal number of clusters: **K = 5**

---

## ⚙️ Implementation Steps
1. Loaded dataset using Pandas
2. Selected relevant features (Income & Spending Score)
3. Applied Elbow Method to determine optimal K
4. Trained K-Means model with K = 5
5. Assigned cluster labels to each customer
6. Visualized clusters using scatter plot

---

## 📊 Results & Interpretation

| Cluster | Interpretation |
|--------|---------------|
| Cluster 1 | High Income + High Spending → Premium Customers |
| Cluster 2 | High Income + Low Spending → Potential Customers |
| Cluster 3 | Low Income + High Spending → Risky Segment |
| Cluster 4 | Low Income + Low Spending → Budget Customers |
| Cluster 5 | Medium Income + Medium Spending → Average Customers |

---

## 💡 Business Insights
- Premium customers can be targeted with luxury products
- Potential customers can be converted with offers/discounts
- Budget customers require low-cost product strategies
- Segmentation helps in personalized marketing and better ROI

---

## 📈 Visualizations

### Elbow Method
![Elbow Graph](elbow-output.png)

### Customer Segments
![Clusters](output.png)

---

## 🧪 Tools & Technologies
- Python
- Pandas
- Matplotlib
- Scikit-learn

---

## 📂 Project Structure
Customer-Segmentation/
│
├── customer_segmentation.py
├── Mall_Customers.csv
├── README.md
├── requirements.txt

---

## 🚀 How to Run
```bash
pip install -r requirements.txt
python customer_segmentation.ipynb
