# SQL Data Analysis Portfolio

A curated portfolio of **10 beginner-to-intermediate SQL case studies** demonstrating relational schema design, data quality checks, aggregations, `JOIN`s, `CASE WHEN`, CTEs, window functions, RFM segmentation, MRR waterfalls, and cohort retention analysis.

Every project is **100% reproducible** with a ready-to-query SQLite database, raw CSVs, commented `.sql` files, exported query outputs, and SVG visuals.

---

## Beginner SQL Case Studies

| # | Project | Industry | Key Business Questions | Core SQL Skills |
|---|---|---|---|---|
| 1 | **[coffee-shop-sales-sql](https://github.com/EyeSomething/coffee-shop-sales-sql)** | Retail / F&B | Store profitability after rent, peak staffing hours, product margins, loyalty AOV lift | `JOIN`, `GROUP BY`, `HAVING`, `CASE WHEN`, `STRFTIME`, subqueries |
| 2 | **[bookstore-inventory-sales-sql](https://github.com/EyeSomething/bookstore-inventory-sales-sql)** | E-Commerce / Retail | Best-selling genres & authors, low-stock restock alerts, zero-sales catalog audit | `INNER/LEFT JOIN`, `IS NULL` anti-join, `WHERE`, `HAVING`, `LIMIT` |
| 3 | **[gym-membership-attendance-sql](https://github.com/EyeSomething/gym-membership-attendance-sql)** | Fitness / Subscriptions | Class popularity, attendance rates by tier, inactive member churn risk | Multi-table `JOIN`, `LEFT JOIN` filtering, `COUNT`, `AVG` |
| 4 | **[clinic-appointments-noshow-sql](https://github.com/EyeSomething/clinic-appointments-noshow-sql)** | Healthcare Ops | No-show rates & lost revenue by department, Monday/Friday peaks, wait times | Conditional aggregation (`SUM(CASE WHEN ...)`), `STRFTIME`, `ROUND` |
| 5 | **[cinema-boxoffice-sql](https://github.com/EyeSomething/cinema-boxoffice-sql)** | Entertainment | Top movies, IMAX vs. Standard revenue lift, seat occupancy, concession spend | Arithmetic ratios, `CASE WHEN`, weekend/weekday splits, `GROUP BY` |
| 6 | **[food-delivery-ops-sql](https://github.com/EyeSomething/food-delivery-ops-sql)** | Logistics / Delivery | Late-delivery bottlenecks (>45m), vehicle efficiency, dinner rush, tip impact | `BETWEEN`, `CASE WHEN`, SLA rate calculations, `AVG`/`SUM` |

---

## Beginner–Intermediate & Intermediate SQL Case Studies

| # | Project | Level | Key Business Questions | Core SQL Skills |
|---|---|---|---|---|
| 7 | **[music-streaming-engagement-sql](https://github.com/EyeSomething/music-streaming-engagement-sql)** | Beginner–Intermediate | Free-to-paid conversion by channel, dormant signups, MAU, churned vs. active listening | CTEs (`WITH`), `LEFT JOIN` anti-joins, correlated subqueries, `JULIANDAY` |
| 8 | **[ecommerce-rfm-retention-sql](https://github.com/EyeSomething/ecommerce-rfm-retention-sql)** | Intermediate | Monthly net revenue & MoM growth, return rate diagnostics, repeat purchase timing, RFM segments | `LAG()`, `RANK()`, `ROW_NUMBER()`, `NTILE(4)`, running totals `SUM() OVER` |
| 9 | **[saas-mrr-cohorts-sql](https://github.com/EyeSomething/saas-mrr-cohorts-sql)** | Intermediate | MRR movement waterfall (New/Expansion/Churn), Month 0–6 cohort retention, support ticket churn impact | `LAG()`/`LEAD()` waterfall, cohort pivots, `DENSE_RANK()`, multi-CTE pipelines |
| 10 | **[hotel-bookings-revenue-sql](https://github.com/EyeSomething/hotel-bookings-revenue-sql)** | Intermediate | Hotel ADR & RevPAR, OTA commission impact, booking lead-time cancellations, top room types | `LAG()`, `DENSE_RANK()`, `SUM() OVER`, `JULIANDAY()`, net revenue modeling |

---

## Tech Stack

- **SQL:** SQLite (ANSI SQL compatible — runs directly in DBeaver, DB Browser for SQLite, VS Code, or CLI)
- **Automation & Visuals:** Python 3 standard library (`sqlite3`, `csv`, SVG chart generation)
