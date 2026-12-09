# SalesInsight: E-commerce Sales Analytics

End-to-end sales analytics project: a reproducible synthetic dataset, 12 business questions answered in SQL, a pandas + SQLite pipeline that exports report tables, and an interactive Streamlit dashboard.

<!-- Add a screenshot or GIF of the dashboard here:
![Dashboard](docs/dashboard.png)
-->
<!-- Once deployed: **[Live dashboard →](https://your-app.streamlit.app)** -->

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-red)

## Highlights

- **5,000 orders, 29 products, 6 categories, 5 regions** for calendar year 2024, fully reproducible (fixed seed)
- **12 SQL queries** covering aggregations, window functions (`LAG()` for month-over-month growth), and cohort-style repeat-customer analysis
- **Interactive dashboard** with KPI cards and region / category / date filters
- **Exported report tables** in `outputs/` for use in Excel or BI tools

## Key Findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | **Electronics drives the business** | ₹10.42M of ₹24.25M total revenue (43%); highest AOV of any category (₹8,254). Smart Watch alone is ₹3.59M (~15%). |
| 2 | **Strong Q4 seasonality** | October is the peak month at ₹2.80M (+53.8% MoM). July is the trough at ₹1.59M. Q4 contributes ₹7.92M, about 33% of annual revenue. |
| 3 | **Retention matters more than acquisition** | 932 of 1,118 active customers (83%) ordered more than once and generated 96.5% of revenue. |
| 4 | **Regional split** | North leads on revenue share (26.5%); South has the highest AOV (₹5,043). Central is the smallest region (8.9%). |

> **Note:** The data is synthetic. Seasonality, regional price differences, and the repeat-buyer pool are built into `generate_data.py`, so these findings reflect the generator's assumptions. The project demonstrates the analytical workflow, not real market behavior.

### Recommendations (what a business would do with this)

- **Protect the Electronics line:** it is concentrated in a few products, so stock and promo planning for the top SKUs matters most.
- **Plan inventory and campaigns ahead of October** to capture the festive spike.
- **Invest in retention** (loyalty, re-engagement) since repeat buyers account for nearly all revenue.
- **Investigate Central:** it trails every other region and is a candidate for targeted growth.

## Business Questions Answered

| # | Question | Technique |
|---|----------|-----------|
| 1 | Headline KPIs: revenue, orders, AOV | `SUM`, `COUNT`, `AVG` |
| 2 | Monthly revenue trend | `GROUP BY strftime()` |
| 3 | Month-over-month growth | `LAG()` window function |
| 4 | Revenue and share by region | `GROUP BY`, share of total |
| 5 | Revenue and AOV by category | `GROUP BY` |
| 6 | Top 10 products by revenue | `ORDER BY`, `LIMIT` |
| 7 | Top 10 products by units sold | Revenue leaders vs volume leaders |
| 8 | Repeat vs one-time customers | Subquery / CTE |
| 9 | Top 10 customers by lifetime spend | `GROUP BY`, `ORDER BY` |
| 10 | Average order value by region | `AVG` |
| 11 | Category performance within each region | Pivot-style aggregation |
| 12 | Best sales day and quarterly summary | Date functions |

## Tech Stack

| Layer | Tools |
|-------|-------|
| Data generation | Python, pandas |
| Analysis | SQL (SQLite), pandas, `sqlite3` |
| Dashboard | Streamlit |
| Output | CSV report tables |

## Getting Started

```bash
git clone https://github.com/Murrel03/SalesInsight-Data-Analytics.git
cd SalesInsight-Data-Analytics
pip install -r requirements.txt

python generate_data.py     # 1. generate sales_data.csv
python analysis.py          # 2. run the analysis, write tables to outputs/
streamlit run app.py        # 3. launch the dashboard
```

`analysis.sql` can also be run against any SQLite database with the CSV loaded as a table named `sales`:

```bash
sqlite3 sales.db ".mode csv" ".import --skip 1 sales_data.csv sales"
sqlite3 sales.db < analysis.sql
```

## Dataset

`sales_data.csv` has one row per order:

| Column | Description |
|--------|-------------|
| `order_id` | Unique order ID (`ORD00001`…) |
| `date` | Order date, 2024-01-01 to 2024-12-31 |
| `region` | North, South, East, West, Central |
| `category` | Electronics, Fashion, Home & Kitchen, Beauty, Sports, Books |
| `product` | One of 29 products with per-category price ranges |
| `quantity` | Units in the order |
| `unit_price` | Price per unit (₹) |
| `revenue` | `quantity × unit_price` |
| `customer_id` | Drawn from a pool of 1,200 customers (1,118 placed at least one order) |

**Built-in patterns:** festive-season (Oct–Dec) demand spike, mid-year dip, regional price differences, and a repeat-customer pool.

**Data quality checks:** no null values, dates fall within the expected range, and `revenue` equals `quantity × unit_price`.

## Project Structure

```
SalesInsight-Data-Analytics/
├── generate_data.py    # seeded synthetic dataset generator
├── sales_data.csv      # generated data (5,000 orders, 2024)
├── analysis.sql        # 12 business queries (SQLite-compatible)
├── analysis.py         # pandas + sqlite3 pipeline, exports outputs/
├── app.py              # Streamlit dashboard
├── requirements.txt
└── outputs/            # exported report tables
    ├── monthly_revenue.csv
    ├── mom_growth.csv
    ├── revenue_by_region.csv
    ├── revenue_by_category.csv
    ├── aov_by_region.csv
    ├── top_products.csv
    ├── top_customers.csv
    └── repeat_customers.csv
```

## Possible Extensions

- Customer segmentation (RFM) and cohort retention curves
- Forecasting monthly revenue (e.g. Prophet or ARIMA)
- Swap the CSV for PostgreSQL or a cloud warehouse
- Automated tests for the analysis pipeline

## Author

**Murrel** · [GitHub](https://github.com/Murrel03)
