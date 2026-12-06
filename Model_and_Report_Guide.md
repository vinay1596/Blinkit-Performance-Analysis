# Model & Report Guide

## Recommended semantic model

Use a simple star-style model with these relationships (single-direction filtering from dimensions to facts):

| One side | Many side | Join fields |
|---|---|---|
| Customers[customer_id] | Orders[customer_id] | customer_id |
| Orders[order_id] | OrderItems[order_id] | order_id |
| Products[product_id] | OrderItems[product_id] | product_id |
| Date[Date] | Orders[order_date_date] | date-only order date |
| Date[Date] | Marketing[date] | campaign date |
| Date[Date] | Inventory[date] | inventory date |

The OrderItems-to-Orders relationship is currently 1:1 in the file (5,000 distinct order IDs and 5,000 item rows). Model it as 1:* for safe future refreshes. Products filter OrderItems. Customers filter Orders. Marketing is a separate fact table and should not be joined to Orders. Inventory is separate and is currently for data-quality monitoring only.

## Report Page 1 — Executive Overview

- KPI cards: Total Sales, Total Orders, Average Order Value, On-Time Rate, Marketing Spend, Weighted ROAS.
- Combo chart: monthly order revenue and order count by Date[YearMonth].
- Donut: orders by delivery status.
- Bar chart: order count by payment method.
- Add a small narrative callout for the April–October year-over-year comparison. Exclude the partial March 2023 and November 2024 months from comparable-period calculations.

## Report Page 2 — Customers & Products

- Donut: customer profiles by customer_segment (customer master, not active purchasers only).
- Bar: customer profiles by area (Top N 10).
- Bar: recorded item value by Products[category].
- Bar: top 10 products by recorded item value.
- Add a visible note: product/item value is not reconciled to order revenue, because the order-item extract has one item row per order and its value is only 45.2% of order revenue.

## Report Page 3 — Marketing & Data Health

- Line chart: monthly Marketing Spend and Campaign-Attributed Revenue.
- Bar: Weighted ROAS by channel and by campaign.
- KPI cards: Impressions, Clicks, Conversions, CTR, Click-to-Conversion Rate.
- Add a visible note that campaign revenue is not tied to order IDs and is separate from order revenue.
- Inventory data-quality cards: Inventory Rows and Inventory Damaged-Greater-Than-Received Rows. Do not display an inventory damage-rate or stock-on-hand KPI until the field definitions are verified.

## Useful slicers

- Date[Year], Date[YearMonth]
- Customers[customer_segment]
- Customers[area]
- Orders[payment_method], Orders[delivery_status]
- Marketing[channel], Marketing[campaign_name], Marketing[target_audience]
- Products[category], Products[brand]

Avoid using the same date slicer across Orders/Marketing/Inventory unless all relationships to Date are active (as laid out above). Keep marketing metrics visually separated from order metrics to avoid implying attribution reconciliation.
