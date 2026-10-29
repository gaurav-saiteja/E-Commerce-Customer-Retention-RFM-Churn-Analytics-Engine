# 🛒 E-Commerce Customer Retention, RFM & Churn Analytics Engine

**Timeline:** May 2026 – June 2026  
**Tech Stack:** SQL (SQLite/PostgreSQL), Python (Pandas, SciPy, NumPy), Power BI  

## 📌 Executive Summary
Customer acquisition costs (CAC) in e-commerce are rising, making retention and cross-selling the primary drivers of profitability. The objective of this project was to analyze historical transaction data to identify high-value customer segments, predict churn probability across product categories, and build a data-driven framework for targeted promotional budget allocation.

By engineering a custom analytics pipeline using **complex SQL Window Functions** and **Python (SciPy/Pandas)**, this engine successfully processed **620K+ multi-category transaction records** across **95K+ unique customers**. 

The final deliverable is an interactive Power BI dashboard designed for the marketing team to track Customer Lifetime Value (CLV) and allocate promos to the top 3 spending segments, directly addressing **INR 1.4Cr** in revenue exposure from at-risk cohorts.

---

## 🛠️ Methodology & Technical Approach

### 1. Data Aggregation & Feature Engineering (SQL)
Leveraged advanced SQL techniques to aggregate raw transaction data into analyzable customer profiles:
* Utilized **Window Functions** (`ROW_NUMBER() OVER`, `MIN() OVER`, `PARTITION BY`) to dynamically calculate Recency, Frequency, and Monetary (RFM) base values.
* Engineered a dynamic first-purchase month offset to establish the foundation for a **12-month Cohort Retention matrix**.
* Dynamically ranked customer purchase histories to extract the primary cross-sell affinity across **11 distinct product categories**.

### 2. Statistical Analysis & RFM Segmentation (Python)
Processed the SQL outputs using Python to build the segmentation model and test business hypotheses:
* **5-Tier RFM Model:** Applied Pandas quantile cuts (`pd.qcut`) to score customers from 1-5, segmenting them into *Champions, Loyal Customers, Potential Loyalists, High-Risk Churners, and Hibernating*.
* **Retention Matrix:** Pivoted cohort data to map month-over-month retention percentages.
* **Hypothesis Testing (Mann-Whitney U Test):** Conducted non-parametric testing on Average Order Value (AOV) distributions. Statistically validated (p < 0.05) that repeat buyers have a significantly higher AOV than single-purchase users.
* **Hypothesis Testing (Chi-Square Test):** Tested the dependency between the 11 product categories and churn probability to identify which categories act as "retention hooks."

---

## 📊 Key Business Insights & Statistical Findings

1. **AOV Multiplier:** Statistical testing confirmed that repeat buyers generated a **3.1x higher Average Order Value** compared to single-time buyers, proving the ROI of investing in post-purchase retention over top-of-funnel acquisition.
2. **Revenue Exposure:** Isolated a specific "High-Risk Churn" cohort (high historical spenders with low recent activity) representing **INR 1.4Cr in annual revenue exposure**. 
3. **Category-Driven Churn:** The Chi-Square test proved that churn probability is heavily dependent on the entry product category (e.g., Electronics buyers exhibited different retention curves than Fashion buyers).

---

## 📈 Power BI Business Intelligence Dashboard
The final analytical layer is a 2-page interactive Power BI report designed for marketing stakeholders. 

* **Page 1: CLV & Promo Engine:** Tracks total CLV, AOV multipliers, and maps customer distribution across the 5 RFM tiers. Features a targeted slicer to isolate the **top 3 spending segments** (*Champions, Loyal, Potential Loyalists*) for optimized promotional campaign allocation.
* **Page 2: Churn & Affinity Analytics:** Visualizes category cross-sell affinity, isolates the INR 1.4Cr revenue at risk by product category, and visualizes the churn probability across all 11 product categories.

*(See the `Dashboard_Screenshots` folder for visual exports of the report).*

---

## 📁 Repository Structure
* `sql_engine.py` - Connects to the database and executes the CTEs and Window Functions.
* `python_analytics.py` - Houses the Pandas RFM logic, Cohort matrix generation, and SciPy statistical hypothesis testing.
* `powerbi_rfm_segments.csv` - The final aggregated flat-file ingested by Power BI.
* `/Dashboard_Exports/` - PDF and image exports of the final 2-page Power BI dashboard.
