
# Data Model Documentation

## 1. Overview

The `SM_Olist_Analytics` semantic model was created in Microsoft Fabric to support e-commerce sales, customer and operational analysis.

It contains six tables connected through active one-to-many relationships with single-direction filtering.

## 2. Tables in the Semantic Model

| Table | Purpose |
|---|---|
| customers | Customer information, including location and state |
| orders | Order-level information, status and timestamps |
| order_items | Products purchased, seller information, price and freight |
| order_payments | Payment methods, installments and payment values |
| products | Product attributes and translated product categories |
| sellers | Seller information and location |

The `order_reviews` table was not included in this version of the semantic model.

## 3. Relationships

The following relationships were configured:

| One side (1) | Many side (*) | Join column |
|---|---|---|
| customers | orders | customer_id |
| orders | order_items | order_id |
| products | order_items | product_id |
| sellers | order_items | seller_id |
| orders | order_payments | order_id |

All five relationships are active and use single-direction filtering.

## 4. Model Structure

The model connects customer and order information to transaction-level details.

- Customers connect to orders through `customer_id`.
- Orders connect to order items through `order_id`.
- Products connect to order items through `product_id`.
- Sellers connect to order items through `seller_id`.
- Orders connect to payment records through `order_id`.

This structure supports analysis across sales, products, customers, sellers and payment methods.

## 5. Key Analytical Measures

The report includes the following business metrics:

| Measure | Analytical purpose |
|---|---|
| Total Revenue | Total merchandise value based on item prices |
| Total Orders | Distinct count of orders |
| Total Customers | Distinct count of customers |
| Average Order Value | Revenue divided by total orders |
| Delivered Orders | Count of delivered orders |
| Average Delivery Duration | Average delivery duration in days |

Revenue is based on item prices. Freight is tracked separately, avoiding the assumption that merchandise revenue and freight are the same metric.

## 6. Analytical Considerations

- The `order_items` table contains item-level records, so an order can have multiple rows.
- Order-level and item-level metrics should be aggregated according to their respective grains.
- Payment values are stored separately in `order_payments`.
- Payment values should not be summed alongside item-level values without accounting for differences in table granularity.
- Delivery duration is calculated only when a delivery date is available.

## 7. Future Enhancements

- Incorporate the order reviews table.
- Extend customer segmentation analysis.
- Add customer satisfaction metrics.
- Develop additional product and seller performance measures.
- Review and optimise model relationships as analytical requirements expand.
