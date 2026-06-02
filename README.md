# 📊 Customer Segmentation Using K-Means Clustering for Marketing Strategy

## 📌 Project Overview

This project focuses on customer segmentation using the K-Means Clustering algorithm to identify customer groups based on their activity ratio and revenue contribution.

The analysis was conducted using Telkomsel event data to support data-driven marketing strategies and customer relationship management (CRM).

## 🎯 Business Problem

Telkomsel faces challenges in understanding customer behavior across different regions. Customers exhibit varying levels of activity, engagement, and revenue contribution.

Therefore, customer segmentation is needed to:

* Identify high-value customers.
* Detect inactive customers.
* Improve customer retention.
* Support targeted marketing campaigns.
* Optimize promotional strategies.

---

## 📂 Dataset

The dataset consists of **1,071 observations** and **24 variables** after preprocessing.

Main variables used:

| Variable     | Description           |
| ------------ | --------------------- |
| AREA         | Operational area      |
| REGIONAL     | Regional area         |
| BRANCH       | Branch office         |
| CLUSTER      | Area cluster          |
| CITY         | City                  |
| OMSET TOTAL  | Total revenue         |
| DS ACTIVE    | Active Digital Sales  |
| DS TOTAL     | Total Digital Sales   |
| ACTIVE RATIO | Active customer ratio |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* SciPy

---

## 🔍 Methodology

### 1. Data Preprocessing

* Remove unnecessary columns
* Handle missing values
* Remove duplicate records
* Convert data types
* Create Active Ratio variable

### 2. Outlier Detection

Outliers were identified using the Interquartile Range (IQR) method and handled using Winsorization.

### 3. Exploratory Data Analysis

* Descriptive statistics
* Regional customer distribution
* Branch distribution
* Cluster distribution

### 4. Data Standardization

Features were standardized using StandardScaler to ensure equal contribution during clustering.

### 5. K-Means Clustering

Selected features:

* OMSET TOTAL
* ACTIVE RATIO

### 6. Optimal Cluster Selection

The Elbow Method was applied to determine the optimal number of clusters.

Result:

**Optimal Cluster = 3**

### 7. Cluster Evaluation

Evaluation metrics:

* Silhouette Score
* Pseudo F-Statistic

---

## 📈 Workflow

```text
Data Collection
      ↓
Data Cleaning
      ↓
Outlier Detection
      ↓
Exploratory Data Analysis
      ↓
Feature Selection
      ↓
Data Standardization
      ↓
Elbow Method
      ↓
K-Means Clustering
      ↓
Cluster Evaluation
      ↓
Marketing Strategy Recommendation
```

---

## 📊 Results

### Cluster Distribution

| Cluster   | Customers         |
| --------- | ----------------- |
| Cluster 0 | 654               |
| Cluster 1 | Premium Customers |
| Cluster 2 | Active Customers  |

### Silhouette Score

```text
0.5079
```

Interpretation:

The clustering model shows good separation between clusters.

---

## 🎯 Customer Segments

### Cluster 0 – Low Value Customers

Characteristics:

* Low revenue contribution
* Very low activity ratio
* Low engagement

Strategy:

* Reactivation campaigns
* Discount promotions
* Awareness programs

---

### Cluster 1 – Premium Customers

Characteristics:

* High revenue contribution
* Stable activity ratio
* High business value

Strategy:

* VIP treatment
* Premium services
* Loyalty programs

---

### Cluster 2 – Active Customers

Characteristics:

* High activity level
* Medium-to-high revenue potential

Strategy:

* Upselling
* Cross-selling
* Personalized promotions

---

## 🌍 Regional Insights

Key findings:

* Highest customer concentration found in Kupang Branch.
* Largest cluster concentration found in Lombok Cluster.
* Premium customers are primarily located in Denpasar and Flores.
* Active customers are concentrated in Flores and Kupang.

---

## 📸 Visualizations

### Customer Distribution by Branch

<img width="1361" height="812" alt="image" src="https://github.com/user-attachments/assets/652c52f8-afc7-4c15-b003-8d27972e2524" />


### Customer Distribution by Cluster

<img width="1358" height="810" alt="image" src="https://github.com/user-attachments/assets/8d793e7b-f0bc-4789-97ad-0bb4069ab752" />

### Elbow Method

<img width="1183" height="747" alt="image" src="https://github.com/user-attachments/assets/928361be-6712-4a97-bafc-77aac6e50cc8" />


### Customer Segmentation

<img width="1172" height="754" alt="image" src="https://github.com/user-attachments/assets/ab57ada0-adbe-416b-9962-fe69162cf2f9" />

---

## 💡 Business Recommendations

Based on customer segmentation:

* Focus retention efforts on Premium Customers.
* Increase engagement for Active Customers through loyalty programs.
* Implement reactivation campaigns for Low Value Customers.
* Prioritize marketing investments in high-performing regions such as Denpasar, Flores, and Kupang.

---


