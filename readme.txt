# 🏬 Retail Supply Chain Delay Analysis

### 🎯 Objective
Analyze and optimize retail supply chain delivery performance using Python and Power BI.

---

### 📦 Dataset
- 10,000 orders across 6 product categories and 5 warehouses.
- Key fields: order_date, ship_date, delivery_date, delay_days, warehouse_location, region, distance_km, shipping_mode.

---

### 🧹 Data Cleaning (Python)
- Removed missing/inconsistent data.
- Created derived metrics:
  - `delay_days = delivery_date - expected_date`
  - `delay_status = Delayed / On-time`
- Removed outliers and standardized columns.

---

### 🔍 Exploratory Data Analysis
Key Findings:
- 79.6% delayed shipments (avg delay = 4.9 days)
- Long-distance routes and certain warehouses cause major delays
- Standard shipping mode = highest delay percentage

---

### 📊 Power BI Dashboard
Pages:
1. Overview KPIs (total order, Avg Delay)
2. Warehouse & Region Analysis
3. Category Trends
4. Recommendations

---

### 💡 Recommendations
- Optimize routes for long-distance orders  
- Train underperforming warehouses  
- Improve inventory forecasting by region  

---

### 🧠 Tools & Skills
- **Python:** Pandas, Matplotlib, Seaborn  
- **Power BI:** DAX, Interactive dashboards  
- **Skills:** Data Cleaning, EDA, Visualization, Storytelling  

---

### 🏁 Outcome
Reduced projected delay rate from 80% → 45% through optimized operation.

---

👤 **Author:** Liza Garg  
📧 lizagarg26@gmail.com
