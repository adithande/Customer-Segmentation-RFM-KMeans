# Customer Segmentation using RFM Analysis and K-Means Clustering

## Project Overview

This project analyzes customer purchasing behavior using the Online Retail dataset.

The objective is to identify high-value customers, loyal customers, at-risk customers, and lost customers using:

- RFM Analysis (Recency, Frequency, Monetary)
- K-Means Clustering

The insights generated can help businesses improve customer retention, loyalty programs, and marketing campaigns.

---
## Input source ##

https://archive.ics.uci.edu/dataset/352/online+retail

## Business Problem

Retail companies need to answer questions such as:

- Who are the most valuable customers?
- Which customers are likely to churn?
- Which customers should receive loyalty rewards?
- How much revenue comes from top customers?

This project provides data-driven answers using customer segmentation.

---

## Dataset

Online Retail Dataset

Transactions:
- 397,884 cleaned transactions
- 4,338 unique customers

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## RFM Analysis

Metrics created:

- Recency
- Frequency
- Monetary Value

Customer Segments:

- Champion
- Loyal Customer
- Potential Loyalist
- At Risk
- Lost Customer

### Segment Counts

| Segment | Customers |
|----------|-----------|
| Lost Customer | 1374 |
| Potential Loyalist | 872 |
| Loyal Customer | 803 |
| At Risk | 656 |
| Champion | 633 |

---

## Key Findings

- Champions generated approximately £4.34M revenue.
- Only 14.6% of customers generated nearly 49% of total revenue.
- At-Risk customers still contribute significant revenue and should be targeted for retention campaigns.

---

## K-Means Clustering

Optimal clusters selected using Elbow Method.

Clusters identified:

- VIP Customers
- Champions
- Regular Customers
- Dormant Customers

### Business Insight

Only 217 customers generated nearly 48% of total revenue.

---

## Future Improvements

- Customer Lifetime Value Prediction
- Churn Prediction
- Personalized Recommendation System
