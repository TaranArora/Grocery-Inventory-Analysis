# Grocery Inventory Analysis & Dashboard

Excel-based inventory analytics project built on a Kaggle dataset to uncover actionable insights in retail stock management. The project delivers reorder recommendations, ABC classification, stock risk detection, supplier performance evaluation, and inventory valuation through a one-page interactive dashboard.

---

## 📊 Project Overview
This project explores grocery inventory data to answer key business questions:
- Which products need reordering and in what quantities?
- Where is cash tied up in slow-moving or dead stock?
- Which products drive the majority of sales revenue (ABC analysis)?
- Which suppliers are reliable vs. risky (backorders/discontinuations)?
- How is inventory value distributed across categories, suppliers, and warehouses?

The final deliverable is a **dashboard in Excel** that enables managers to quickly assess risks and make data-driven replenishment and supplier decisions.

---

## 📂 Dataset
- **Source:** [Kaggle – Grocery Inventory Dataset](https://www.kaggle.com/datasets/willianoliveiragibin/grocery-inventory)  
- **Files:** 3 CSVs (Products, Suppliers, Warehouses)  
- **Key Fields:**  
  - Product_Name, Category, Supplier_Name, Warehouse_Location, Status  
  - Product_ID, Supplier_ID  
  - Date_Received, Last_Order_Date, Expiration_Date  
  - Stock_Quantity, Reorder_Level, Reorder_Quantity  
  - Unit_Price, Sales_Volume, Inventory_Turnover_Rate, percentage  
- **Helper Columns Added:**  
  - `Sales Value = Sales_Volume × Unit_Price`  
  - `Inventory Value = Stock_Quantity × Unit_Price`  

---

## 🔎 Analysis Performed
1. **Reorder Recommendations**  
   - Flagged Product_ID × Warehouse combinations below reorder levels.  
   - Built pivot showing stock vs reorder quantity needs.  

2. **Stock Risk Analysis**  
   - Identified deadstock (high stock, low turnover ≤5).  
   - Measured stock-at-risk quantity and $ value.  

3. **ABC Analysis**  
   - Ranked products by sales value.  
   - Classified into A (80%), B (15%), C (5%) categories.  
   - Built Pareto curve and summary tables.  

4. **Inventory Valuation**  
   - Quantified cash tied up by Category, Supplier, and Warehouse.  
   - Highlighted total inventory value, deadstock value, and % of deadstock.  

5. **Supplier Performance**  
   - Evaluated suppliers by inventory/sales value, % backorders, and % discontinued.  
   - Built supplier reliability scorecards.  

6. **Inventory Variance** *(optional)*  
   - Framework to compare system vs physical counts.  
   - Simulated cycle counts for accuracy measurement.  

---

## 📈 Dashboard
**KPIs**
- Total Inventory Value  
- % Products to Reorder  
- % Deadstock  
- A-Class Revenue Share  
- Riskiest Supplier  

**Charts**
- Top 10 Riskiest Suppliers
- Deadstock Value by Category
- Revenue by Grade
- Inventory Value by Status
- ABC Pareto Curve 
- Inventory Value by Category

---

## 💡 Key Insights
- **A-class items (~20% of SKUs) generate ~80% of revenue** → focus replenishment & service on these.  
- **Deadstock clusters by category/supplier** → clearance or rationalization can free capital.  
- **Supplier reliability varies** → a handful of vendors drive most backorders/discontinuations.  
- **Inventory is concentrated** in certain categories and warehouses, raising risk exposure.  

---

## 🛠 Tools Used
- **Excel** → Data cleaning, helper columns, PivotTables, PivotCharts, conditional formatting  
- **Power Query** → Date parsing, combining CSV files  
- **Data Visualization** → KPI cards, Pareto charts, pie/bar/treemap visuals  
- **Dashboard Design** → One-page interactive layout with slicers (Category, Supplier, Warehouse, Status, ABC)  

---

## 🚀 How to Use
1. Clone/download this repo.  
2. Open the Excel workbook.  
3. Refresh Power Query connections (if CSVs are available).  
4. Explore dashboard using slicers and drill-down pivots.  

---

## 🔗 Links
- 📂 Dataset: [Kaggle – Grocery Inventory](https://www.kaggle.com/datasets/willianoliveiragibin/grocery-inventory)  
- 📊 Portfolio Page: [Portfolio](https://taranarora.github.io/TaranAroraDA.github.io/)




