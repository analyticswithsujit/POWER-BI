# Sales Performance & Profitability Analytics (Power BI)

An end-to-end **Microsoft Power BI** analytics project built on a **Star Schema** data model (`Fact_Sales` + `Dim_Customers` + `Dim_Products`) to evaluate revenue, gross profit, margin efficiency, category mix, and top-customer concentration across **2,500 transactions** (Jan 2025 – Oct 2025).

> **Dataset Note:** Built on a structured sample/portfolio dataset (`Fact_Sales.csv`, `Dim_Customers.csv`, `Dim_Products.csv`) for analytical demonstration.

---

## Star Schema Data Model

| Table | Role | Rows | Key Columns |
| :--- | :--- | :--- | :--- |
| **`Fact_Sales.csv`** | Fact | 2,500 | `SaleID`, `Date`, `ProductID` (FK), `CustomerID` (FK), `Quantity`, `Unit Price`, `unit Cost` |
| **`Dim_Customers.csv`** | Dimension | 55 | `CustomerID` (PK), `CustomerName`, `City` |
| **`Dim_Products.csv`** | Dimension | 12 | `ProductID` (PK), `ProductName`, `Category`, `Cost` |

* **Tables Included:** `Fact_Sales.csv` (2,500 rows), `Dim_Customers.csv` (55 rows), and `Dim_Products.csv` (12 rows), keyed by `CustomerID` and `ProductID`.
* **Interactive Slicers:** `Month`, `Year`, `Category`, and `City`.

---

## Dashboard Visuals (`Sujit_Kumar_PowerBI_Task.pbix`)

| Visual | Chart Type | Analytical Objective |
| :--- | :--- | :--- |
| **KPI Cards** | Card | Executive snapshot of **Total Sales (₹202M)**, **Total Profit (₹19M)**, and **Profit Margin (9.6%)**. |
| **Sales Trend Over Time** | Dual-Axis Line | Tracks monthly `Total Sales` vs. `Total Profit` trajectory across Jan–Oct 2025. |
| **Total Sales by Product** | Horizontal Bar | Ranks electronic products by revenue contribution. |
| **Category-wise Sales Distribution** | Donut Chart | Breaks down revenue share across `Accessories`, `Computers`, `Mobile`, and `Networking`. |
| **Top 5 Customers by Revenue** | Table + Data Bars | Highlights high-value customer concentration. |
| **Product-wise Profit Analysis** | Matrix | Compares `Total Profit`, `Total Sales`, and `Profit Margin %` across categories and products. |

---

## Key Verified Insights (Jan 2025 – Oct 2025)
* **Top-Line Performance:** **₹201.78M** (`₹202M`) Total Sales, **₹19.35M** (`₹19M`) Total Profit, **9.59%** (`9.6%`) overall Profit Margin.
* **Category Mix & Margin:** **Accessories** drove **51.65%** of total sales (**₹104.21M**, 9.77% margin) and **Computers** drove **32.44%** (**₹65.45M**, 9.17% margin), while **Mobile** achieved the highest category margin at **10.74%** (**₹17.01M** sales).
* **Top Revenue Products:** **Printer** led all products at **₹20.55M** (11.30% margin), followed by **Laptop** (**₹18.86M**, 8.02% margin) and **Webcam** (**₹18.29M**, 9.57% margin).
* **Top Customers:** `Customer_53` (**₹6.01M**), `Customer_29` (**₹5.60M**), and `Customer_23` (**₹5.23M**) led customer revenue.

---

## Repository Contents
* `Sujit_Kumar_PowerBI_Task.pbix` — Power BI Desktop workbook with Star Schema model and DAX measures
* `Sujit_Kumar_PowerBI_Task.pdf` — Exported dashboard snapshot
* `DAX_and_Model_Reference.md` — Documented DAX measures and modeling notes
* `Fact_Sales.csv`, `Dim_Customers.csv`, `Dim_Products.csv` — Star Schema source tables
* `PowerBI_Test_Data(Tasks).csv` — Visualization & requirement specification matrix
