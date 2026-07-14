# Customer Segmentation Analysis using RFM & K-Means Clustering

## Project Overview

Customer segmentation is a powerful business strategy that helps companies understand their customers based on purchasing behavior. In this project, RFM (Recency, Frequency, Monetary) analysis and K-Means clustering are used to segment customers into meaningful groups, enabling businesses to create targeted marketing campaigns and improve customer retention.

This project performs data cleaning, feature engineering, customer segmentation, visualization, and business insight generation using the Online Retail dataset.

---

## Objective

- Perform customer segmentation using purchasing behavior.
- Build RFM (Recency, Frequency, Monetary) features.
- Apply K-Means clustering to identify customer groups.
- Visualize customer clusters.
- Generate actionable business recommendations for each customer segment.

---

## Dataset

**Dataset:** Online Retail Dataset

- Source: Kaggle
- Format: CSV

### Dataset Features

| Column | Description |
|---------|-------------|
| InvoiceNo | Invoice number |
| StockCode | Product code |
| Description | Product description |
| Quantity | Quantity purchased |
| InvoiceDate | Date and time of purchase |
| UnitPrice | Price per item |
| CustomerID | Unique customer ID |
| Country | Customer country |

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Loading

- Load Online Retail CSV dataset
- Inspect dataset structure
- Check missing values
- Examine data types

### 2. Data Cleaning

- Remove missing Customer IDs
- Remove cancelled invoices
- Remove invalid quantities
- Remove zero-priced products
- Convert data types

### 3. Feature Engineering

Create:

- Total Purchase Amount
- Recency
- Frequency
- Monetary Value (RFM)

### 4. Exploratory Data Analysis

- Dataset summary
- Descriptive statistics
- Purchase frequency analysis
- Customer lifetime value approximation

### 5. Data Preprocessing

- Select RFM features
- Standardize features using StandardScaler

### 6. Customer Segmentation

- Determine optimal number of clusters using Elbow Method
- Train K-Means clustering model
- Assign cluster labels to customers

### 7. Visualization

- Elbow Method plot
- Recency vs Monetary scatter plot
- Frequency vs Monetary scatter plot
- Cluster profile heatmap
- Customer count per cluster

### 8. Business Insights

Analyze each customer segment and recommend marketing strategies.

---

## RFM Analysis

The project uses three important customer behavior metrics.

### Recency (R)

How recently a customer made a purchase.

Lower Recency = Better

### Frequency (F)

How often a customer purchases.

Higher Frequency = Better

### Monetary (M)

Total money spent by the customer.

Higher Monetary = Better

---

## K-Means Clustering

The project uses the K-Means clustering algorithm to divide customers into similar groups based on their RFM values.

The optimal number of clusters is selected using the Elbow Method.

---

## Visualizations

The project includes:

- Elbow Method
- Recency vs Monetary Cluster Plot
- Frequency vs Monetary Cluster Plot
- Cluster Heatmap
- Customer Distribution per Cluster

---

## Business Insights

Example customer segments include:

### Loyal Customers

- High spending
- Frequent purchases
- Recent activity

**Recommendation**

- Loyalty rewards
- VIP membership
- Exclusive discounts

---

### Premium Customers

- Highest monetary value
- Frequent buyers

**Recommendation**

- Personalized offers
- Premium services
- Early product access

---

### Regular Customers

- Moderate spending
- Moderate purchase frequency

**Recommendation**

- Cross-selling
- Product recommendations
- Bundle offers

---

### At-Risk Customers

- Long time since last purchase
- Low purchase frequency

**Recommendation**

- Win-back campaigns
- Email promotions
- Special coupons


---

## Results

- Successfully segmented customers using RFM analysis.
- Identified distinct customer groups based on purchasing behavior.
- Visualized customer clusters for easy interpretation.
- Generated marketing recommendations for each customer segment.

---

## Future Improvements

- Use Silhouette Score to evaluate clustering performance.
- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Build an interactive Streamlit dashboard.
- Deploy the project as a web application.
- Automate customer segmentation for real-time datasets.

---

## Learning Outcomes

Through this project, I learned:

- Data cleaning and preprocessing
- Feature engineering using RFM analysis
- Customer segmentation techniques
- K-Means clustering
- Feature standardization
- Data visualization
- Business insight generation
- Marketing analytics

---

## Author

**Divyashree B M**

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learnings