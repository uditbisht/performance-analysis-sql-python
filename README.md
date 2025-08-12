# 📊 Vendor Performance Analysis – Retail & Wholesale

_Analyzing vendor efficiency, inventory turnover, and cost optimization to support strategic purchasing and pricing decisions._

---

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Key Findings](#research-questions--key-findings)
- [Analysis Visualizations](#analysis-visualizations)
- [Final Recommendations](#final-recommendations)
- [Author & Contact](#author--contact)

---

## Overview

This project evaluates **vendor performance** in a retail/wholesale setting, focusing on inventory turnover, pricing efficiency, and vendor dependency. Using **Python, SQL, and visualization tools**, we identify underperforming brands, assess the impact of bulk purchasing, and validate profitability differences between vendor groups.

---

## Business Problem

Effective inventory and sales management are critical for optimizing profitability.  
This project aims to:  
- Identify underperforming brands needing promotional or pricing adjustments  
- Determine top vendors contributing to sales and profit  
- Analyze bulk purchasing impact on unit cost  
- Assess inventory turnover to reduce holding costs  
- Investigate profitability differences between high and low-performing vendors  

---

## Dataset

- Historical **sales, purchase, vendor, and inventory** data (CSV format)  
- Data cleaning steps:  
  - Removed transactions with **Gross Profit ≤ 0**  
  - Removed **Profit Margin ≤ 0**  
  - Removed items with **zero sales quantity**  
- Final dataset used for EDA and hypothesis testing  

---

## Tools & Technologies

- **Python** (Pandas, NumPy, Matplotlib, Seaborn, SciPy)  
- **SQL** (Joins, Filtering, Aggregations)  
- **Jupyter Notebook**  
- **Microsoft Excel / Power BI** (optional for dashboard)  

---

## Exploratory Data Analysis (EDA)

**Negative & Zero Values**  
- Gross Profit min: **-52,002.78** → loss-making sales  
- Profit Margin min: **-∞** → zero or negative revenue scenarios  
- Zero sales quantities → slow-moving or obsolete inventory  

![Negative & Zero Values](images/vendor_plot_1.png)  

**Outliers**  
- Purchase Price max: 5,681.81 (mean: 24.39)  
- Actual Price max: 7,499.99 (mean: 35.64)  
- Freight Costs vary from 0.09 to 257,032.07  
- Stock turnover: 0 to 274.5  

![Outliers](images/vendor_plot_2.png)  

**Correlation Analysis**  
- Purchase Price vs. Sales & Profit → Weak (-0.012, -0.016)  
- Purchase Qty vs. Sales Qty → Strong (0.999)  
- Profit Margin vs. Sales Price → Negative (-0.179)  
- Stock Turnover vs. Profit & Margin → Weak negative (-0.038, -0.055)  

![Correlation Analysis](images/vendor_plot_3.png)  

---

## Research Questions & Key Findings

1. **Brands for Promotional/Pricing Adjustments**  
   - 198 brands have low sales but high margins → marketing & pricing opportunities  

2. **Top Vendors by Sales/Purchase Contribution**  
   - Top 10 vendors = 65.69% of purchases → supply chain risk  

3. **Bulk Purchasing Impact**  
   - Large orders reduce unit cost by **72%** ($10.78 per unit)  

4. **Low Inventory Turnover Vendors**  
   - $2.71M unsold inventory → storage cost & cash flow issues  

5. **Profit Margin Comparison**  
   - Top Vendors Mean Margin: **31.17%**  
   - Low Vendors Mean Margin: **41.55%**  

6. **Statistical Validation**  
   - Profit margin difference is **statistically significant** (reject H₀)  

---

## 📈 Analysis Visualizations

<p align="center">
  <img src="images/vendor_plot_4.png" width="45%">  
  <img src="images/vendor_plot_5.png" width="45%">  
  <img src="images/vendor_plot_6.png" width="45%">  
  <img src="images/vendor_plot_7.png" width="45%">  
  <img src="images/vendor_plot_8.png" width="45%">  
  <img src="images/vendor_plot_9.png" width="45%">  
  <img src="images/vendor_plot_10.png" width="45%">  
</p>  

---

## Final Recommendations

- Re-evaluate pricing for low-sales, high-margin brands  
- Diversify vendor base to reduce dependency  
- Leverage bulk purchasing for cost efficiency  
- Optimize slow-moving inventory via clearance, adjusted ordering, or storage strategies  
- Improve marketing & distribution for low-performing vendors  

---

## Author & Contact

**Udit Bisht**  
📧 Email: your.email@example.com  
🔗 [LinkedIn](https://www.linkedin.com/in/udit-bisht-139891225/)  
🔗 [Website](https://uditbisht.github.io/Resume-Final/)
