
# Data Architecture

## 1. Project Architecture

The Olist E-Commerce Analytics project uses Microsoft Fabric and Power BI to build an end-to-end data engineering and business intelligence workflow.

The workflow consists of:

1. Raw data ingestion into a Fabric Lakehouse.
2. Data transformation using Dataflow Gen2.
3. Orchestration through a Fabric Data Pipeline.
4. Analytical modelling using a Power BI semantic model.
5. Interactive reporting and distribution through a Power BI app.

## 2. Data Sources

The project uses the publicly available Brazilian Olist E-Commerce dataset.

Eight CSV files were ingested:

- Customers
- Orders
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Product Category Translation

The large geolocation dataset was excluded from this implementation.

## 3. Data Ingestion and Storage

**Platform:** Microsoft Fabric Lakehouse

**Lakehouse:** `Olist_Lakehouse`

The original CSV files were uploaded to the Lakehouse Files section.

Transformed data was stored as tables in the `dbo` schema.

## 4. Data Transformation

**Tool:** Fabric Dataflow Gen2

**Dataflow:** `DF_Olist_Transform`

Transformations included:

- Promoting the first row to column headers.
- Assigning appropriate data types.
- Translating Portuguese product categories into English using a left outer join.
- Creating `item_total_including_freight` in the order items data.
- Calculating `delivery_duration_days` for delivered orders.
- Preserving null values for orders without a delivery date.
- Reviewing column quality, distribution and profiling information.

The transformed output was loaded into eight Lakehouse tables.

## 5. Pipeline Orchestration

**Pipeline:** `PL_Olist_ETL`

A Dataflow Gen2 activity named `Run_Olist_Dataflow` was configured to execute `DF_Olist_Transform`.

The pipeline was successfully executed.

## 6. Semantic Model

**Semantic Model:** `SM_Olist_Analytics`

Six tables were included in the analytical model:

- customers
- orders
- order_items
- order_payments
- products
- sellers

Active one-to-many relationships with single-direction filtering were configured between the dimension and fact tables.

The order reviews table was not included in the initial semantic model.

## 7. Reporting and Visualisation

The Power BI report contains two pages:

### Executive Overview

Provides an overview of:

- Total revenue
- Total orders
- Total customers
- Average order value
- Monthly revenue trends
- Order status distribution
- Top product categories by revenue

### Customer & Operations Analysis

Focuses on:

- Delivered orders
- Average delivery duration
- Orders by customer state
- Average delivery time by state
- Order distribution by payment method

Interactive filters allow users to explore the report.

## 8. Row-Level Security

A sample role named `State_SP_Only` was created using the filter:

`customers[customer_state] = "SP"`

This role is intended to restrict customer-related data to São Paulo.

Runtime testing was not completed because of a Single Sign-On limitation in the Fabric testing environment.

## 9. Implementation Status

The following components have been created:

- Fabric Lakehouse
- Dataflow Gen2 transformations
- Fabric Data Pipeline
- Power BI semantic model
- Two-page Power BI report
- Published Power BI app
- Sample Row-Level Security role

## 10. Future Improvements

- Complete independent RLS validation.
- Incorporate customer reviews into the analytical model.
- Add further customer segmentation and retention analysis.
- Improve automated data quality monitoring.
- Expand operational and delivery performance analysis.
