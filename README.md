# SQL Data Analysis Portfolio

A curated portfolio of **beginner-to-intermediate SQL case studies** demonstrating relational schema design, data quality checks, aggregations, CTEs, window functions, RFM segmentation, MRR waterfalls, and cohort retention analysis.

Every project is **100% reproducible** with a ready-to-query SQLite database, raw CSVs, commented `.sql` files, exported query outputs, and SVG visuals.

---

## Case Studies

| # | Project | Level | Key Business Questions | Core SQL Skills |
|---|---|---|---|---|
| 1 | **[coffee-shop-sales-sql](https://github.com/EyeSomething/coffee-shop-sales-sql)** | Beginner | Store profitability after rent, peak staffing hours, product margins, loyalty AOV lift | `JOIN`, `GROUP BY`, `HAVING`, `CASE WHEN`, `STRFTIME`, subqueries |
| 2 | **[music-streaming-engagement-sql](https://github.com/EyeSomething/music-streaming-engagement-sql)** | Beginner–Intermediate | Free-to-paid conversion by channel, dormant signups, MAU, churned vs. active listening | CTEs (`WITH`), `LEFT JOIN` anti-joins, correlated subqueries, `JULIANDAY` |
| 3 | **[ecommerce-rfm-retention-sql](https://github.com/EyeSomething/ecommerce-rfm-retention-sql)** | Intermediate | Monthly net revenue & MoM growth, return rate diagnostics, repeat purchase timing, RFM segments | `LAG()`, `RANK()`, `ROW_NUMBER()`, `NTILE(4)`, running totals `SUM() OVER` |
| 4 | **[saas-mrr-cohorts-sql](https://github.com/EyeSomething/saas-mrr-cohorts-sql)** | Intermediate | MRR movement waterfall (New/Expansion/Churn), Month 0–6 cohort retention, support ticket churn impact | `LAG()`/`LEAD()` waterfall, cohort pivots, `DENSE_RANK()`, multi-CTE pipelines |

---

## Highlights Across the Portfolio

- **Coffee Shop Sales (`coffee-shop-sales-sql`)**: Analyzed **49,453 orders** (\$392.8k revenue) and discovered that while Downtown led top-line sales, South Congress delivered **3.2x higher profit after rent** (\$18.9k vs. \$6.0k).
- **Music Streaming (`music-streaming-engagement-sql`)**: Analyzed **2,500 users** and **40,463 streams**, showing **Referral converts at 50.0%** (2.5x Paid Social) and Active Paid listeners average **96.3 min** vs. **41.1 min** for Churned Paid users.
- **E-Commerce RFM (`ecommerce-rfm-retention-sql`)**: Built an `NTILE(4)` RFM model showing **Champions (30.7% of buyers)** drive **55.6% of net revenue**, while **Apparel's 19.3% return rate** (36.4% "Wrong Size") erodes category net revenue.
- **SaaS MRR & Cohorts (`saas-mrr-cohorts-sql`)**: Built a penny-exact **MRR movement waterfall** and H1 cohort retention table, uncovering that accounts with **3+ high-priority support tickets** churn at **97.4%** vs. **7.5%** for zero-escalation accounts.

---

## Tech Stack

- **SQL:** SQLite (ANSI SQL compatible — runs directly in DBeaver, DB Browser for SQLite, VS Code, or CLI)
- **Automation & Visuals:** Python 3 standard library (`sqlite3`, `csv`, SVG chart generation)
