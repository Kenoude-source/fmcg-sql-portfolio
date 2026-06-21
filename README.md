FMCG Distributor Sales Analytics (MySQL)
SQL-based sales analytics on a simulated East African FMCG (fast-moving consumer goods) distributor — covering revenue trends, product performance, customer segmentation, sales rep leaderboards, regional breakdowns, and accounts receivable aging.
Built with MySQL 8.0+, using CTEs, window functions, and a normalized 7-table schema. All data is synthetically generated and includes no real business information.
---
Why this project
Distributors selling FMCG products (cooking oil, staples, beverages, home & personal care) across East African markets run on thin margins and rely heavily on credit terms with retail outlets. This project simulates that environment — two years of order-level transactions across 8 regions in Kenya, Uganda, Tanzania, and Rwanda — and answers the questions a commercial/operations team actually asks:
Is revenue growing, and where is it seasonal?
Which products and categories drive the business, and which are dead weight?
Which customers are most valuable, and which are slipping away?
How is each sales rep performing against the team?
How much cash is tied up in unpaid invoices, and how at-risk is it?
Dataset overview
Metric	Value
Time range	Jan 2024 – Dec 2025 (24 months)
Orders	11,784
Order line items	32,257
Delivered revenue	KES 61.9M
Customers (outlets)	140 (kiosks, mini-supermarkets, supermarket chains, wholesalers, hotels/restaurants)
Products (SKUs)	30 across 9 categories
Regions	8 (Nairobi, Mombasa, Kisumu, Nakuru, Eldoret, Kampala, Dar es Salaam, Kigali)
Sales reps	12
The data was generated with realistic business dynamics baked in, not pure randomness:
Seasonality — a December/January spike (festive season, back-to-school) and an April/May dip (long rains)
Growth trend — ~35% revenue growth from year 1 to year 2
Weekday patterns — slower Sundays, busier Fridays/Saturdays
Credit risk — 25% of orders are on 30-day credit terms, with a realistic spread of on-time, late, and unpaid invoices
Bulk discounting — wholesalers and supermarket chains receive volume discounts on large orders
Repository structure
```
fmcg-sql-portfolio/
├── README.md
├── data/                          # Source CSVs (load these into MySQL)
│   ├── regions.csv
│   ├── products.csv
│   ├── sales_reps.csv
│   ├── customers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   └── payments.csv
├── sql/
│   ├── 01_schema.sql                       # DDL: tables, keys, indexes
│   ├── 02_load_data.sql                    # LOAD DATA INFILE scripts
│   ├── 03_revenue_growth_analysis.sql      # Trends, MoM/YoY growth, rolling avg
│   ├── 04_product_performance.sql          # Top products, margin, ABC analysis
│   ├── 05_customer_segmentation.sql        # RFM scoring, CLV, new vs returning
│   ├── 06_rep_and_regional_performance.sql # Leaderboards, regional cross-tabs
│   └── 07_receivables_aging.sql            # AR aging, DSO, payment mix
├── charts/                        # PNG exports of key query results
├── docs/
│   ├── ERD.md                     # Entity-relationship diagram (Mermaid)
│   └── data_dictionary.md         # Column-level definitions for every table
└── generate_data.py               # Reproducible script that generated /data
```
Entity-relationship diagram
See `docs/ERD.md` for the full diagram. Summary: `regions` and `products` are reference tables; `customers` and `sales_reps` both belong to a region; `orders` link a customer and a rep; `order_items` hold the product-level detail per order; `payments` track collections against credit-term orders.
How to run this
Create the database and tables
```bash
   mysql -u root -p < sql/01_schema.sql
   ```
Load the data (run from the repo root so relative paths resolve, and make sure `local_infile` is enabled on both client and server)
```bash
   mysql --local-infile=1 -u root -p < sql/02_load_data.sql
   ```
If your server has `secure_file_priv` restrictions, see the note at the top of `02_load_data.sql`.
Run any analysis file
```bash
   mysql -u root -p fmcg_distributor < sql/03_revenue_growth_analysis.sql
   ```
Sample insights
Revenue grew steadily across the two-year window, with a clear December seasonal spike both years.
![Monthly revenue trend](charts/01_monthly_revenue_trend.png)
Beverages and Cooking Oil are the two largest categories by revenue — together over half of total sales.
![Category revenue share](charts/02_category_revenue_share.png)
RFM segmentation splits the customer base into actionable groups — 13% are Champions worth protecting, while 14% have gone dormant and are worth a win-back campaign.
![Customer segments](charts/03_customer_segments_rfm.png)
Kigali, Nakuru, and Mombasa are the top three regions by delivered revenue.
![Regional revenue](charts/04_regional_revenue.png)
Most credit-term receivables are current, but a meaningful tail sits past 60 days — a candidate for tightened collection follow-up.
![AR aging](charts/05_ar_aging.png)
Sales rep performance varies nearly 3x between the top and bottom performer, raising questions about territory size vs. individual productivity.
![Sales rep leaderboard](charts/06_sales_rep_leaderboard.png)
SQL techniques demonstrated
Window functions: `RANK()`, `NTILE()`, `LAG()`, running totals and rolling averages with `OVER (... ROWS BETWEEN ...)`
CTEs (multi-step, chained): used throughout for readable, layered logic (e.g. RFM scoring, ABC analysis)
Conditional aggregation: `CASE WHEN` inside `SUM()` for pivot-style YoY and new-vs-returning breakdowns
Cohort-style analysis: first-order detection, customer lifetime value, rank-shift between periods
Business-relevant metrics: Days Sales Outstanding (DSO), AR aging buckets, ABC inventory classification, RFM segmentation
Schema design: normalized 3NF schema with foreign keys, check constraints, and indexes aligned to query patterns
Notes on the data
All company names, transaction values, and individuals in this dataset are synthetically generated for demonstration purposes (see `generate_data.py` for the generation logic) and do not represent any real business.
License
MIT — feel free to fork, adapt, or use as a template for your own SQL portfolio project.
