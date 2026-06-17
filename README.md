# 📊 Sales Data Analysis Dashboard | Power BI

A comprehensive sales analytics dashboard built in Power BI Desktop using the Superstore dataset. This project demonstrates end-to-end data analysis — from raw CSV data to an interactive business intelligence dashboard.

---

## 🖼️ Dashboard Preview

> *Screenshot of the dashboard goes here — export from Power BI and add it as an image*

---

## 📌 Project Overview

| Detail | Info |
|--------|------|
| **Tool** | Power BI Desktop |
| **Dataset** | Superstore Sales Dataset (train.csv) |
| **Records** | 9,800 rows |
| **Domain** | Retail / E-Commerce Sales Analysis |
| **Focus** | Sales trends, regional performance, product insights |

---

## 📁 Files

```
📦 sales-data-analysis-dashboard
 ┣ 📄 train.csv                          # Raw dataset
 ┣ 📊 Sales_Analysis_Dashboard_Superstore.pbix  # Power BI report file
 ┗ 📄 README.md                          # Project documentation
```

---

## 📊 Dashboard Features

- **KPI Cards** — Total Sales, Total Orders, Total Customers
- **Monthly Sales Trend** — Line chart showing sales pattern across months
- **Sales by Region** — Donut chart breaking down West, East, South, Central
- **Sales by Sub-Category** — Horizontal bar chart ranking product sub-categories
- **Interactive Slicers** — Filter by Region, Category, and Year

---

## 🗂️ Dataset Details

The Superstore dataset contains retail transaction data with the following key columns:

| Column | Description |
|--------|-------------|
| Order ID | Unique order identifier |
| Order Date | Date the order was placed |
| Customer ID | Unique customer identifier |
| Segment | Customer segment (Consumer, Corporate, Home Office) |
| Region | Geographic region (West, East, South, Central) |
| Category | Product category (Technology, Furniture, Office Supplies) |
| Sub-Category | Product sub-category (Phones, Chairs, Binders, etc.) |
| Product Name | Name of the product |
| Sales | Revenue from the order |

---

## 🧮 DAX Measures

```dax
Total Sales = SUM('train'[Sales])

Total Orders = DISTINCTCOUNT('train'[Order ID])

Total Customers = DISTINCTCOUNT('train'[Customer ID])
```

---

## 🗓️ Date Table (Calculated)

```dax
DateTable = CALENDAR(MIN('train'[Order Date]), MAX('train'[Order Date]))

Year = YEAR(DateTable[Date])
Month = MONTH(DateTable[Date])
MonthName = FORMAT(DateTable[Date], "MMM")
Quarter = "Q" & QUARTER(DateTable[Date])
```

---

## 🔧 Tools & Technologies

- **Power BI Desktop** — Dashboard development
- **DAX** — Data Analysis Expressions for measures and calculated columns
- **Power Query** — Data transformation and type formatting
- **CSV / Excel** — Data source format

---

## 🚀 How to Use

1. Clone or download this repository
2. Open `Sales_Analysis_Dashboard_Superstore.pbix` in Power BI Desktop
3. If prompted, update the data source path to your local `train.csv` location:
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path
4. Click **Refresh** to reload the data
5. Use the slicers (Region, Category, Year) to explore the data interactively

---

## 💡 Key Insights from the Dashboard

- **Phones and Chairs** are the top-selling sub-categories
- **West region** leads in total sales across all years
- Sales show a clear **seasonal peak** in the last quarter (Oct–Dec)
- **Technology** category consistently outperforms Furniture and Office Supplies

---

## 👤 Author

**Sufiyan**
MCA Student | Measi Institute of Information Technology, Chennai
PySpiders Data Science Certified (Python, SQL, Power BI, AI/ML)

📧 Connect on [LinkedIn](#) | 📁 More projects on [GitHub](#)

---

## 📄 License

This project is for educational and portfolio purposes.
Dataset source: Superstore Sales Dataset (publicly available)
