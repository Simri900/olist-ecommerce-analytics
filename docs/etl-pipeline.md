
# ETL Pipeline Documentation

## 1. Overview

The Olist E-Commerce Analytics project uses Microsoft Fabric to ingest, transform and prepare Brazilian e-commerce data for business intelligence reporting.

The ETL workflow consists of:
1. Extracting CSV files into a Fabric Lakehouse.
2. Transforming data using Dataflow Gen2.
3. Loading curated tables into the Lakehouse.
4. Orchestrating the transformation process using a Fabric Data Pipeline.

## 2. Data Ingestion

**Source:** Brazilian Olist E-Commerce public dataset.

Eight CSV files were uploaded to the `Olist_Lakehouse` Lakehouse under its Files section.

The source files cover:
- Customers
- Orders
- Order items
- Order payments
- Order reviews
- Products
- Sellers
- Product category translations

The large geolocation dataset was excluded from this implementation.

## 3. Data Transformation — Dataflow Gen2

**Dataflow:** `DF_Olist_Transform`

The following transformations were performed:

### Data preparation
- Promoted the first row to column headers.
- Assigned appropriate data types to columns.
- Kept identifier fields as text.
- Converted dates and timestamps to Date/Time.
- Converted monetary fields to Decimal Number.
- Converted count and quantity fields to Whole Number.

### Product category enrichment

Merged the products query with the category translation query using a Left Outer join on `product_category_name`.

Expanded the English category name into a new column named `product_category_english`, while retaining the original Portuguese category.

### Order item calculation

Created a custom column:

`item_total_including_freight = price + freight_value`

### Delivery duration calculation

Created a custom column named `delivery_duration_days` using the difference between the delivery date and purchase timestamp.

Undelivered orders retain null values for delivery duration.

### Data quality checks

Enabled Column Quality, Column Distribution and Column Profile in Power Query to inspect the data and identify potential quality issues.

## 4. Lakehouse Destination

The transformed data was loaded into the `dbo` schema of `Olist_Lakehouse`.

Eight curated tables were created:

- `customers`
- `orders`
- `order_items`
- `order_payments`
- `order_reviews`
- `products`
- `sellers`
- `category_translation`

## 5. Pipeline Orchestration

**Pipeline:** `PL_Olist_ETL`

A Dataflow activity named `Run_Olist_Dataflow` was configured to execute `DF_Olist_Transform`.

The pipeline was saved and executed successfully.

## 6. ETL Workflow

CSV Source Files → Fabric Lakehouse Files → Dataflow Gen2 Transformations → Curated Lakehouse Tables → Pipeline Orchestration → Power BI Semantic Model

## 7. Future Improvements

- Implement automated data quality monitoring.
- Add incremental data refresh where appropriate.
- Introduce logging and failure notifications.
- Incorporate additional validation rules.
- Extend the transformation workflow as new analytical requirements arise.
