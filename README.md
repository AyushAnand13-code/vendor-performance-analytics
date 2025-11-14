# 📊 Vendor Performance Analytics Report

A complete end-to-end data analytics project analyzing sales, purchases, vendor performance, and inventory efficiency for a retail/wholesale business. This project combines **EDA, statistical methods, cost analysis, inventory insights, and actionable business recommendations**.

---

## 🔍 Project Overview

Efficient vendor management is essential for reducing supply chain risks, optimizing purchases, improving margins, and minimizing inventory losses.  
This project analyzes vendor-level purchase, sales, and inventory data to:

- Identify **high-margin but low-sales products** requiring pricing/marketing actions  
- Highlight **top vendors** contributing most to purchases and profitability  
- Evaluate **bulk purchase cost advantages**  
- Detect **slow-moving & unsold inventory**  
- Compare vendor performance using **confidence intervals & hypothesis testing**  
- Provide **data-driven recommendations** for profitability and operational efficiency

---

## 🛠 Tech Stack

- **Python**: Pandas, NumPy, Matplotlib/Seaborn, SciPy  
- **Jupyter Notebook** for EDA & analysis workflows  
- **Power BI** for interactive dashboards  
- **Excel/CSV** for raw data ingestion  
- **Git + GitHub** for version control  
- **Statistical Analysis**: T-tests, correlations, CI estimation  

---


---

## 📊 Key Insights

### **1. Underperforming Brands**
- 198 brands showed **high margins but low sales**, indicating untapped revenue potential.
- These products are suitable for **discount-based strategies** or **targeted promotions**.

---

### **2. Vendor Concentration Risk**
- Top 10 vendors contributed **65.69% of all purchases**.  
- Heavy reliance increases **supply chain vulnerability**.  
- Vendor diversification recommended.

---

### **3. Bulk Purchase Advantages**
- Large-volume orders achieved **~72% lower unit cost** ($10.78 vs. much higher small-order costs).  
- Bulk purchases significantly improve **gross margins**.

---

### **4. Slow-Moving Inventory**
- The business holds **$2.71M worth of unsold inventory**.  
- High storage cost → cash flow block → increased holding risk.

---

### **5. Vendor Profitability Comparison**
- Top-selling vendors average margin: **31.17%**  
- Low-selling vendors average margin: **41.55%**  
- Hypothesis testing confirms **statistically significant margin difference** between the two groups.

---

## 📈 Methodology

### ✔ Data Cleaning
- Removed rows with zero sales, negative margins, or inconsistent values  
- Handled extreme outliers in freight, purchase prices, and discounting patterns  
- Standardized vendor & SKU identifiers

### ✔ Exploratory Data Analysis
- Summary stats  
- Outlier detection  
- Trend analysis  
- Correlation matrix  

### ✔ Vendor Segmentation
- High vs. low performing vendors  
- Bulk purchasing vs. small-batch purchasing  
- Inventory turnover classification  

### ✔ Statistical Evaluation
- 95% Confidence Intervals  
- Two-sample t-tests  
- Revenue/profit variance analysis  

---

## 📦 Data Availability

The raw datasets for this project are large (50MB+), so they are **not included in this repository** to keep it lightweight.

A **sample dataset** is included for reference (schema only).  
Full datasets can be made available upon request or downloaded from:

👉 *Add Google Drive link here once uploaded*

---

## 📊 Dashboard Preview

A Power BI dashboard (`vendor_performance.pbix`) is included, containing:

- Vendor contribution charts  
- Sales vs. purchase trends  
- Inventory risk reports  
- Profitability panels  

---

## 🧠 Actionable Business Recommendations

- **Reprice low-sales, high-margin products** to boost volume  
- **Diversify vendor partnerships** to reduce dependency  
- **Increase bulk purchasing** where high demand is predictable  
- **Reduce slow-moving inventory** through clearances and optimized procurement  
- **Improve distribution for low-performing vendors**  

---

