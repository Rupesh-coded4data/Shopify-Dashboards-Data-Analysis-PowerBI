# Shopify Sales & Customer Analysis – Power BI

> A professional, interview-ready data analytics project demonstrating end-to-end analysis of Shopify sales and customers, including KPI design, DAX modeling, and interactive dashboards in Power BI.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Data & Terminology](#data--terminology)
- [Key KPIs](#key-kpis)
- [Solution Approach](#solution-approach)
- [Power BI Implementation](#power-bi-implementation)
  - [Data Model](#data-model)
  - [Core DAX Measures](#core-dax-measures)
  - [Report Pages & Visuals](#report-pages--visuals)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Sample Insights](#sample-insights)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

## Project Overview
This project analyzes **Shopify sales data** to uncover insights into **transaction performance, customer purchasing behavior, and long-term customer value**. Built in **Power BI**, the dashboard enables stakeholders to explore **regional trends, product performance, payment gateway usage, and retention metrics** in a self-serve way.

> Designed to highlight practical data-analytics skills: requirement gathering, modeling, DAX, visualization, and storytelling.

---

## Business Objectives
- Provide a comprehensive **sales performance overview** across regions, cities, and product categories.
- Identify **loyalty patterns** using repeat customers, **purchase frequency**, and **LTV**.
- Analyze **time-based trends** (daily/hourly) to optimize campaigns and operations.
- Deliver **drill-through** capability for validation at order and customer levels.

---

## Data & Terminology
Data comes from Shopify exports (Excel/CSV) and includes customers, orders, products, and payments.

**Key fields** (see `Shopify - Data Terminology.docx` for full dictionary):
- `Order Number`, `Invoice Date`, `Currency`, `Total Tax`
- `Customer ID`, `Billing Address Country/Province/City/ZIP`
- `Product ID`, `Variant ID`, `Product Type`, `Quantity`, `Subtotal Price`
- `Gateway` (payment method), `Total Price USD`
- `Admin GraphQL API ID` (system-level unique identifier)

> A small cleanup note: `CITY` may duplicate `Billing Address City`. Resolve during data cleaning.

---

## Key KPIs
1. **Transactions Performance**
   - **Net Sales** (pre-tax revenue)
   - **Total Quantity Sold**
   - **Net Average Order Value (AOV)**

2. **Customer Purchase Behavior**
   - **Total Customers** (unique buyers)
   - **Single-Order Customers**
   - **Repeat Customers** (>1 order)

3. **Retention & Value**
   - **Customer Lifetime Value (LTV)**
   - **Repeat Rate (%)**
   - **Purchase Frequency**

---

## Solution Approach
1. **Requirement Gathering** – Defined KPIs, dimensions, and drill-through needs.
2. **Data Walkthrough** – Reviewed fields and clarified terminology.
3. **Data Connection** – Loaded datasets into Power BI via Power Query.
4. **Data Cleaning** – Standardized columns, removed duplicates, handled missing values, resolved `CITY` duplication.
5. **Data Modeling** – Star-schema style: **Orders (fact)** with **Customers, Products, Date, Geography** (dimensions).
6. **DAX Calculations** – Built KPIs (Net Sales, AOV, LTV, Repeat Rate, etc.).
7. **Dashboard Development** – Interactive maps, trends, category splits, gateway analysis.
8. **Insights Generation** – Business-focused narrative and recommendations.

---

## Power BI Implementation

### Data Model
- **Fact Table**: Orders/Order Lines (dates, amounts, quantities, gateway, product, customer)
- **Dimensions**:
  - **Date** (calendar, day/hour for trend analysis)
  - **Customer** (Customer ID, demographics/region)
  - **Product** (Product ID, Variant ID, Product Type)
  - **Geography** (Country, Province/State, City, ZIP)
- Relationships: many-to-one from fact to each dimension; single direction filters.

### Core DAX Measures
> Replace table/column names as per your model.

```DAX
-- Sales & Quantity
Net Sales := SUM ( 'Orders'[Subtotal Price] )

Total Quantity := SUM ( 'Orders'[Quantity] )

Net AOV := DIVIDE ( [Net Sales], DISTINCTCOUNT ( 'Orders'[Order Number] ) )

-- Customers
Total Customers := DISTINCTCOUNT ( 'Orders'[Customer ID] )

Single-Order Customers :=
VAR OrdersPerCustomer =
    ADDCOLUMNS (
        SUMMARIZE ( 'Orders', 'Orders'[Customer ID] ),
        "OrderCount", DISTINCTCOUNT ( CALCULATETABLE ( 'Orders'[Order Number] ) )
    )
RETURN
COUNTROWS ( FILTER ( OrdersPerCustomer, [OrderCount] = 1 ) )

Repeat Customers :=
VAR OrdersPerCustomer =
    ADDCOLUMNS (
        SUMMARIZE ( 'Orders', 'Orders'[Customer ID] ),
        "OrderCount", DISTINCTCOUNT ( CALCULATETABLE ( 'Orders'[Order Number] ) )
    )
RETURN
COUNTROWS ( FILTER ( OrdersPerCustomer, [OrderCount] > 1 ) )

Repeat Rate % :=
DIVIDE ( [Repeat Customers], [Total Customers] )

-- Purchase Frequency (avg orders per customer)
Purchase Frequency :=
DIVIDE ( DISTINCTCOUNT ( 'Orders'[Order Number] ), [Total Customers] )

-- Simplified LTV (revenue per customer)
LTV :=
DIVIDE ( [Net Sales], [Total Customers] )

-- Time intelligence examples
Net Sales (Daily) := [Net Sales]
Net Sales (MTD) := TOTALMTD ( [Net Sales], 'Date'[Date] )
Net Sales (YTD) := TOTALYTD ( [Net Sales], 'Date'[Date] )
```

### Report Pages & Visuals
1. **Regional Overview**
   - **Filled map (Province/State)** with measure selector
   - **Bubble/Density map (City)** sized by chosen KPI
   - **City Bar Chart** for top/bottom performers with tooltips (Net Sales, Quantity, Customers, Repeat Customers)

2. **Sales Trend Over Time**
   - **Daily area chart** (Net Sales / Customers / Repeat Customers via selector)
   - **Hourly line/bar** to find **peak purchase times (0–23h)**

3. **Payment Gateway**
   - Distribution and performance by **Gateway** to detect preferences and friction

4. **Product Type Performance**
   - **Revenue & volume** contribution by **Product Type** / Variant

5. **Detail/Drill-Through**
   - Transaction-level table with **row-level tooltips** and **drill-through** from summary visuals

---

## How to Run
1. Open `Shopify DashBoards.pbix` in **Power BI Desktop**.
2. Go to **Home → Transform data** to review Power Query steps.
3. Confirm **data source paths** (Excel/CSV in `Book2.xlsx` or your data folder).
4. Click **Refresh** to load data.
5. Explore **pages, slicers, and tooltips**. Use the **measure selector** to switch KPIs.

> Tip: Add a **Date table** with continuous date range and **mark as Date table** for reliable time intelligence.

---

## Project Structure
```
.
├── Shopify DashBoards.pbix          # Power BI report
├── Book2.xlsx                       # Shopify raw/extracted data
├── Shopify - Data Terminology.docx  # Data dictionary
├── Shopify PPT.pptx                 # Project brief & requirements
└── README.md                        # This file
```

> Optional: add a folder `images/` with exported screenshots from the report and reference them below.

---

## Sample Insights
- A small set of **top cities** drive a large share of sales → focus on **city-specific campaigns**.
- **Repeat customers** generate **disproportionate LTV** → invest in loyalty programs & remarketing.
- **Evening hours** show **peak conversions** → schedule promotions and email pushes accordingly.
- Underutilized **payment gateways** hint at **customer preference gaps** or UX friction.
- Certain **product types** dominate → align **inventory** and **cross-sell** strategies.

> Use **Bookmarks** to capture stakeholder-ready views (Executive KPIs, Region drill-down, Product focus).

---

## Future Enhancements
- Cohort analysis by **first purchase month** to track retention.
- RFM segmentation (Recency, Frequency, Monetary) for targeted marketing.
- Profitability layer (COGS, discount impact) and **gross margin** metrics.
- Customer journey funnels (view → add-to-cart → checkout → purchase) if data available.
- Row-level security (RLS) by region for secure sharing.

---

## Author
**Rupesh Gavli**  
Aspiring Data Analyst | Power BI | DAX | Data Storytelling

- Email: rupeshgavli2003@gmail.com
- LinkedIn: www.linkedin.com/in/rupesh-gavli

---

## License
This project is for **educational and portfolio purposes**.

---

> **Made by Rupesh** – demonstrating end-to-end analytics: from requirements to insights.
