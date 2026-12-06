# Blinkit Management Dashboard — Power BI Build Kit

## Included files
- `Blinkit_Management_Dashboard.html` — management-ready interactive preview (browser; requires internet to load Chart.js from its CDN).
- `Blinkit_DAX_Measures.dax` — measures and Date table definition.
- `PowerQuery/` — six independent Power Query M scripts. Replace the Excel file path in each query before using.
- `Blinkit_Executive_Theme.json` — Power BI report theme.
- `Model_and_Report_Guide.md` — relationships, report page design, and data caveats.

## Source workbook
Use the uploaded `blinkit_dataset_cleaned(1).xlsx`. Keep it in a stable folder. The M scripts currently point to:
`C:\Data\blinkit_dataset_cleaned(1).xlsx`
Replace that path in each `.m` file with the actual local path to the workbook.

## Build in Power BI Desktop
1. Open Power BI Desktop and create a blank report.
2. For each `.m` script in `PowerQuery`, create a **Blank Query** (Home → Transform data → New Source → Blank Query → Advanced Editor), paste the script, and name the query exactly as its file name without `.m`.
3. Replace the placeholder workbook path in each query before selecting Done.
4. Load the six queries: `Customers`, `Orders`, `OrderItems`, `Products`, `Marketing`, `Inventory`. Do **not** load `blinkit_inventoryNew` into the reporting model until its conflicting product/date records are resolved.
5. Create relationships as shown in `Model_and_Report_Guide.md`.
6. Add the Date table and measures from `Blinkit_DAX_Measures.dax`. Create the Date table first; create its calculated columns separately.
7. Mark `Date[Date]` as the Date table. Sort `Date[Year-Month]` by `Date[Year-Month Sort]`.
8. Import `Blinkit_Executive_Theme.json` using View → Themes → Browse for themes.
9. Build the three report pages using the layout guide. Use the HTML preview as the visual reference.

## Key values from the supplied workbook
- Order revenue: ₹11,009,308.50 (1.10 Cr)
- Orders: 5,000
- Average order value: ₹2,201.86
- On-time delivery status: 69.4%
- Weighted campaign ROAS: 1.97x
- Marketing spend: ₹16,319,838.24; campaign-attributed revenue: ₹32,193,407.37
- April–October 2024 vs April–October 2023: order revenue -4.5%; order count -2.1%

## Important data caveats
- The first and last months are partial: March 2023 starts on 16 Mar; the dataset ends on 4–5 Nov 2024. Do not compare these endpoint months as full months.
- Marketing `revenue_generated` is not joined to order IDs and does not reconcile to Orders `order_total`. Keep it separate and label it campaign-attributed revenue.
- `OrderItems` has one row per order in this extract. `quantity × unit_price` totals ₹4,972,415.43, only 45.2% of order revenue. Keep category/product value labeled as recorded item value, not total sales.
- Customer profile `total_orders` sums to 26,229, versus 5,000 rows in the supplied Orders table. Treat it as a customer-master profile field, not a count for this date-filtered order extract.
- All 5,000 order customer IDs match the customer master; all 5,000 order-item product IDs match the product catalog.
- The primary `blinkit_inventory` table has 29,255 rows where `damaged_stock > stock_received` (of 75,172). It has no verified stock-on-hand measure. Inventory KPIs are intentionally excluded pending definition checks.
- The alternate `blinkit_inventoryNew` table has 4,040 product/date groups with multiple rows across 10,746 rows and only 21 distinct dates. Exclude it until conflicts are reconciled.
- The customer query deliberately removes names, emails, phone numbers, street addresses and pincodes. It keeps only customer ID, area, segment and non-PII profile fields needed for management analysis.

## Metric definitions
- **Order revenue:** sum of `Orders[order_total]`.
- **Average order value:** order revenue / distinct order IDs.
- **On-time rate:** count of records with `delivery_status = "On Time"` / distinct orders.
- **Average delivery delta:** average (actual timestamp − promised timestamp), converted to minutes. Positive values mean later than promised.
- **Weighted ROAS:** sum of campaign `revenue_generated` / sum of campaign `spend`.
- **CTR:** total clicks / total impressions.
- **Click-to-conversion:** total conversions / total clicks.
- **Recorded item value:** sum of quantity × unit price in the order-item extract; not reconciled to order revenue.
