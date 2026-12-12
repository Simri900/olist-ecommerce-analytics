# Olist E-Commerce Analytics

An end-to-end e-commerce analytics project built using **Microsoft Fabric and Power BI**, using the Brazilian Olist E-Commerce dataset.

## Project Overview

This project analyses e-commerce sales, customer behaviour, product performance, payment methods and delivery operations. It demonstrates a data engineering and business intelligence workflow, from raw data ingestion to interactive reporting.

## Technology Stack

- Microsoft Fabric
- Fabric Lakehouse
- Dataflow Gen2
- Fabric Data Pipeline
- Power BI Semantic Model
- DAX
- Power Query

## Data Sources

The project uses eight CSV files from the Brazilian Olist E-Commerce dataset:

- Customers
- Orders
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Product Category Translation

The geolocation file was excluded from this implementation.

## Data Engineering Workflow

1. Created a Microsoft Fabric workspace and Lakehouse.
2. Uploaded the raw CSV files into the Lakehouse Files section.
3. Used Dataflow Gen2 to transform the data.
4. Promoted headers and configured column data types.
5. Translated product category names from Portuguese to English.
6. Created calculated columns for item totals including freight and delivery duration.
7. Loaded the transformed data into Lakehouse tables.
8. Created and executed a Fabric Data Pipeline to run the Dataflow.

## Data Model

Created a Power BI semantic model with six tables:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Order Payments

Configured five active one-to-many relationships with single-direction filtering.

## Key Business Metrics

The semantic model includes the following DAX measures:

- Total Revenue
- Total Freight
- Total Orders
- Total Customers
- Average Order Value
- Delivered Orders
- Average Delivery Duration

Revenue represents merchandise item prices and excludes freight charges.

## Power BI Reports

### Executive Overview

- Revenue, orders and customer KPIs
- Monthly revenue trend
- Order status distribution
- Top 10 product categories by revenue
- Customer state filter
- Order purchase date filter

### Customer & Operations Analysis

- Delivered orders
- Average delivery duration
- Orders by customer state
- Average delivery time by customer state
- Order distribution by payment method

## Row-Level Security

Implemented a sample RLS role named `State_SP_Only`, using the filter:

`customers[customer_state] = "SP"`

This role is intended to restrict customer-related data to São Paulo.

Runtime testing has not yet been completed because of an SSO limitation in the Fabric testing environment. Reviewers with appropriate access can independently test the role.

## Project Status

The Fabric data pipeline, semantic model, report pages and published Power BI app have been created.

## Future Improvements

- Complete independent RLS validation.
- Incorporate customer reviews into the analytical model.
- Add further customer segmentation and retention analysis.
- Improve automated data quality monitoring.
- Expand operational and delivery performance analysis.

## Disclaimer

This is a portfolio project developed for educational and analytical purposes using the publicly available Olist Brazilian E-Commerce dataset.

## Dashboard Screenshots

### Executive Overview
![Executive Overview](executive-overview.png)

### Customer & Operations Analysis
![Customer & Operations Analysis](customer-operations-analysis.png)


## Live Power BI App

Explore the interactive dashboard through the published Microsoft Fabric app:

[Open Olist E-Commerce Analytics](https://app.fabric.microsoft.com/Redirect?action=OpenApp&appId=0b11173f-ffd5-42b4-ae85-38dcec8a2184&ctid=12b4fbf9-dea8-4490-bede-9cc40309ad61&experience=fabric-developer)

*Note: Access may require signing in with an authorised Microsoft account.*



## Technical Documentation

Detailed project documentation is available in the `docs/` directory:

- [Data Architecture](docs/data-architecture.md)
- [Data Model](docs/data-model.md)
- [ETL Pipeline](docs/etl-pipeline.md)

## Dashboard Screenshots

The repository includes screenshots of both Power BI report pages:

- Executive Overview
- Customer & Operations Analysis

## Live Power BI App

Explore the interactive report through the published Microsoft Fabric app:

[Open Olist E-Commerce Analytics](https://app.fabric.microsoft.com/Redirect?action=OpenApp&appId=0b11173f-ffd5-42b4-ae85-38dcec8a2184&ctid=12b4fbf9-dea8-4490-bede-9cc40309ad61&experience=fabric-developer)

*Access may require signing in with an authorised Microsoft account.*

## Testing and Reproducibility

This repository provides project documentation, dashboard screenshots and access to the published Power BI app. Visitors with appropriate Microsoft Fabric access can explore the interactive reports and independently validate the implementation.

## Limitations

- The geolocation dataset was excluded.
- Customer reviews are not currently incorporated into the semantic model.
- Independent runtime validation of the sample Row-Level Security role remains pending.
- The project uses the publicly available Olist dataset for educational and portfolio purposes.
