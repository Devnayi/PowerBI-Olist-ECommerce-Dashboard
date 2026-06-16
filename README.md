# 📊 Sales & Customer Intelligence Dashboard using Olist Dataset

## 📌 Project Overview

This project is developed in **Power BI Desktop** using the **Brazilian E-Commerce Public Dataset by Olist**. The dashboard provides insights into sales performance, customer behavior, product categories, seller analysis, payments, and regional trends.

The project demonstrates **Data Modelling, Star Schema Design, DAX Measures, Time Intelligence, Interactive Visualizations, and Dashboard Development**.

---

## 🎯 Objectives

* Build a robust **Star Schema** data model.
* Create interactive and insightful dashboards.
* Perform sales and customer analysis.
* Apply **DAX measures** and **Time Intelligence** functions.
* Implement drill-down, slicers, and hierarchies.
* Understand real-world e-commerce analytics.

---

## 📂 Dataset Information

| Field        | Details                                      |
| ------------ | -------------------------------------------- |
| Dataset Name | Brazilian E-Commerce Public Dataset by Olist |
| Source       | Kaggle                                       |
| Total Files  | 9 CSV Files                                  |
| Orders       | 99,441                                       |
| Order Items  | 112,650                                      |
| Products     | 32,951                                       |
| Customers    | 99,441                                       |
| Sellers      | 3,095                                        |

---

## 📁 Dataset Files

* olist_orders_dataset.csv
* olist_order_items_dataset.csv
* olist_customers_dataset.csv
* olist_products_dataset.csv
* olist_sellers_dataset.csv
* olist_order_payments_dataset.csv
* olist_order_reviews_dataset.csv
* olist_geolocation_dataset.csv
* product_category_name_translation.csv

---

## 🏗 Data Model

### Fact Tables

* FactOrderItems
* FactPayments
* FactReviews

### Dimension Tables

* DimOrders
* DimCustomers
* DimProducts
* DimSellers
* DimDate
* DimGeolocation

### Star Schema

```text
                DimCustomers
                      |
                  DimOrders
                /     |     \
               /      |      \
    FactPayments      |    FactReviews
                      |
               FactOrderItems
                /          \
               /            \
        DimProducts      DimSellers
               |
            DimDate
```

---

## 📈 Dashboard Pages

### Page 1: Executive Dashboard

* Total Orders KPI
* Total Revenue KPI
* Average Order Value KPI
* Average Customer Rating KPI
* Top Product Categories by Revenue
* Monthly Order Trend
* Payment Distribution
* Orders by State

### Page 2: Customer Analysis

* Customer State Analysis
* Review Score Distribution
* Top Customers
* Product Analysis

### Page 3: Seller Analysis

* Seller Revenue Analysis
* Freight Cost Analysis
* Payment Trends
* Seller Performance

---

## 🧮 DAX Measures

### Total Revenue

```DAX
Total Revenue = SUM(FactOrderItems[price])
```

### Total Orders

```DAX
Total Orders = DISTINCTCOUNT(DimOrders[order_id])
```

### Average Rating

```DAX
Average Rating = AVERAGE(FactReviews[review_score])
```

### Average Order Value

```DAX
Avg Order Value =
DIVIDE([Total Revenue], [Total Orders])
```

---

## ⏰ Time Intelligence

* Year-to-Date (YTD)
* Year-over-Year (YoY)
* Monthly Trends
* Quarterly Analysis

---

## 🎛 Interactive Features

* Year Slicer
* Order Status Slicer
* Product Category Slicer
* Drill Down Hierarchies
* Dynamic Filtering

---

## 🛠 Tools & Technologies

* Power BI Desktop
* Power Query
* DAX
* Microsoft Excel/CSV
* GitHub

---

## 📸 Screenshots

### Dashboard Preview

*Add screenshots here*

### Data Model

*Add Star Schema screenshot here*

### Power Query

*Add Power Query screenshot here*

---

## 🚀 Key Learnings

Through this project, I learned:

* Data cleaning and transformation
* Star Schema modelling
* Building relationships in Power BI
* Creating DAX measures
* Designing interactive dashboards
* Time intelligence analysis

---

## 👨‍💻 Author

**Dev Nayi**

