# 👥 Customer Segmentation using RFM & K-Means

Segmenting e-commerce customers by purchasing behaviour to support targeted marketing.

## 🎯 Objective
Group customers using Recency, Frequency and Monetary (RFM) metrics.

## 📂 Dataset
- **Source:** UCI Online Retail Dataset
- **Original records:** 541,909
- **Cleaned records:** 392,692
- **Unique customers:** 4,338

## 🛠️ Tools
Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## ⚙️ Process
1. Removed duplicates, missing Customer IDs, cancelled orders and invalid quantity or price values
2. Calculated RFM metrics
3. Applied log transformation and StandardScaler
4. Chose 3 clusters using the Elbow Method
5. Applied K-Means and visualised the segments

## 📈 Visualisations

### Choosing K
![Elbow Method](elbow.png)

K = 3 was chosen: the curve flattens gradually after this, and three segments are easy to act on.

### Customer Segments
![Recency vs Frequency](clusters.png)

### Customers per Segment
![Customers per cluster](cluster_counts.png)

**Cluster 0:** High-Value Loyal · **Cluster 1:** At-Risk / Inactive · **Cluster 2:** Regular

## 📊 Results
| Segment | Customers | Behaviour | Recommended action |
|---|---|---|---|
| High-Value Loyal | 769 | Recent, frequent, highest spending | Loyalty rewards and VIP offers |
| Regular | 1,697 | Moderate frequency and spending | Bundles and repeat-purchase rewards |
| At-Risk / Inactive | 1,872 | Older, infrequent, lower spending | Re-engagement emails and comeback discounts |

## 📝 Note
Monetary value is past spending, not a prediction of future Customer Lifetime Value.

## 📁 Notebook
`Customer_Segmentation.ipynb`
