# Parch & Posey retail sales analysis

The Northeast generated **$7.74 million** in sales across 2,357 orders. The West had the highest average order at **$3,626.15**. The difference comes down to order volume. The Northeast handled 723 more orders than the West.

[Download the three PDF files as a ZIP](https://github.com/000/retail-sql-analysis/releases/download/v1.0.0/Retail-SQL-Analysis.zip)

| Document | Contents |
| --- | --- |
| [Retail analysis and SQL](Retail-Analysis.pdf) | Answers to all 15 questions, commented PostgreSQL queries, result tables and two charts. Pages 9–12 contain the full seven-day moving average series. |
| [Data dictionary](Data-Dictionary.pdf) | Definitions, PostgreSQL types and logical keys for the 27 columns across five tables. |
| [Entity relationship diagram](ERD.pdf) | A Graphviz diagram with primary keys, foreign keys and the cardinality of each relationship. |

## Reading the results

- **Product performance.** Standard paper led sales at $9.67 million. The database has no product costs, so it cannot establish which paper earned the most profit.
- **Attribution.** Direct accounted for 58.39% of web events. To estimate sales by channel, Q09 assigns each order to the most recent event on the same account at or before the purchase. An account-only join would count sales repeatedly.
- **Order frequency.** Q15 counts all calendar days, including 66 with no orders. The highest seven-day average was 18.57 orders per day for the week ending December 23, 2016.

## Reproduce the analysis

The queries use the five tables in Udacity’s **Retail Analysis** PostgreSQL workspace. Run each numbered statement separately. This repository excludes the source CSV files.

<details>
<summary>View all 15 PostgreSQL queries</summary>


```sql
-- Q01
-- Count each table separately so joins cannot multiply rows.
SELECT 'accounts' AS relation, COUNT(*) AS rows FROM accounts
UNION ALL SELECT 'orders', COUNT(*) FROM orders
UNION ALL SELECT 'region', COUNT(*) FROM region
UNION ALL SELECT 'sales_reps', COUNT(*) FROM sales_reps
UNION ALL SELECT 'web_events', COUNT(*) FROM web_events
ORDER BY relation;

-- Q02
SELECT MIN(occurred_at) AS first_order,
       MAX(occurred_at) AS last_order
FROM orders;

-- Q03
SELECT SUM(standard_qty) AS standard, SUM(gloss_qty) AS gloss,
       SUM(poster_qty) AS poster, SUM(total) AS all_units
FROM orders;

-- Q04
SELECT SUM(standard_amt_usd) AS standard, SUM(gloss_amt_usd) AS gloss,
       SUM(poster_amt_usd) AS poster, SUM(total_amt_usd) AS all_usd
FROM orders;

-- Q05
-- Rank revenue and calculate realized price. Costs are unavailable.
SELECT p.paper, SUM(p.usd) AS revenue,
       ROUND(SUM(p.usd) / NULLIF(SUM(p.qty), 0), 2) AS usd_per_unit
FROM orders o
CROSS JOIN LATERAL (VALUES
  ('Standard', o.standard_qty, o.standard_amt_usd),
  ('Gloss',    o.gloss_qty,    o.gloss_amt_usd),
  ('Poster',   o.poster_qty,   o.poster_amt_usd)
) AS p(paper, qty, usd)
GROUP BY p.paper
ORDER BY revenue DESC;

-- Q06
-- Rank by the unrounded average and use ID to break ties.
SELECT a.name, COUNT(*) AS orders_placed,
       ROUND(AVG(o.total_amt_usd), 2) AS avg_usd
FROM accounts a JOIN orders o ON o.account_id = a.id
GROUP BY a.id, a.name
ORDER BY AVG(o.total_amt_usd) DESC, a.id
LIMIT 5;

-- Q07
-- Web events measure traffic. The order table has no channel.
SELECT channel, COUNT(*) AS events,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS pct
FROM web_events
GROUP BY channel
ORDER BY events DESC, channel;

-- Q08
SELECT region_id, COUNT(*) AS reps
FROM sales_reps
GROUP BY region_id
ORDER BY reps DESC, region_id;

-- Q09
-- Match at most one prior event per order. Keep any unmatched orders.
WITH matched AS (
  SELECT o.id, o.total, COALESCE(e.channel::text, 'Unmatched') AS channel
  FROM orders o
  LEFT JOIN LATERAL (
    SELECT w.channel FROM web_events w
    WHERE w.account_id = o.account_id AND w.occurred_at <= o.occurred_at
    ORDER BY w.occurred_at DESC, w.id DESC
    LIMIT 1
  ) e ON TRUE
)
SELECT channel, COUNT(*) AS orders_placed, SUM(total) AS units
FROM matched
GROUP BY channel
ORDER BY units DESC, channel;

-- Q10
SELECT r.name AS region, COUNT(*) AS orders_placed,
       SUM(o.total_amt_usd) AS sales_usd
FROM orders o JOIN accounts a ON a.id = o.account_id
JOIN sales_reps s ON s.id = a.sales_rep_id
JOIN region r ON r.id = s.region_id
GROUP BY r.id, r.name ORDER BY sales_usd DESC, r.id;

-- Q11
-- Each order has equal weight in the company benchmark.
WITH company AS (SELECT AVG(total_amt_usd) AS mean_usd FROM orders),
regional AS (
  SELECT r.name AS region, AVG(o.total_amt_usd) AS mean_usd
  FROM orders o JOIN accounts a ON a.id = o.account_id
  JOIN sales_reps s ON s.id = a.sales_rep_id
  JOIN region r ON r.id = s.region_id
  GROUP BY r.id, r.name
)
SELECT r.region, ROUND(r.mean_usd, 2) AS region_avg, ROUND(c.mean_usd, 2) AS company_avg,
       CASE WHEN r.mean_usd > c.mean_usd THEN 'Above Average'
            WHEN r.mean_usd < c.mean_usd THEN 'Below Average' ELSE 'Equal' END AS comparison
FROM regional r CROSS JOIN company c
ORDER BY r.mean_usd DESC, r.region;

-- Q12
-- Use Q10's revenue ranking to choose the region.
WITH by_region AS (
  SELECT r.id, r.name, SUM(o.total_amt_usd) AS sales_usd,
         SUM(o.standard_qty) AS standard, SUM(o.gloss_qty) AS gloss,
         SUM(o.poster_qty) AS poster, SUM(o.total) AS units
  FROM orders o JOIN accounts a ON a.id = o.account_id
  JOIN sales_reps s ON s.id = a.sales_rep_id
  JOIN region r ON r.id = s.region_id
  GROUP BY r.id, r.name
)
SELECT name, standard, gloss, poster, units FROM by_region
ORDER BY sales_usd DESC, id LIMIT 1;

-- Q13
-- Compute means across orders, then keep one row per account.
WITH means AS (
  SELECT r.name AS region, s.name AS rep, a.name AS account, a.id,
         AVG(o.total_amt_usd) OVER (PARTITION BY r.id) AS region_avg,
         AVG(o.total_amt_usd) OVER (PARTITION BY r.id, s.id) AS rep_avg,
         AVG(o.total_amt_usd) OVER (PARTITION BY a.id) AS account_avg
  FROM orders o JOIN accounts a ON a.id = o.account_id
  JOIN sales_reps s ON s.id = a.sales_rep_id
  JOIN region r ON r.id = s.region_id
)
SELECT region, rep, account, ROUND(region_avg, 2) AS region_usd,
       ROUND(rep_avg, 2) AS rep_usd, ROUND(account_avg, 2) AS account_usd
FROM (SELECT DISTINCT * FROM means) m
ORDER BY account_avg DESC, id
LIMIT 20;

-- Q14
-- Collapse orders to months before accumulating revenue.
WITH monthly AS (
  SELECT DATE_TRUNC('month', occurred_at)::date AS month_start,
         SUM(total_amt_usd) AS sales_usd
  FROM orders
  GROUP BY 1
)
SELECT TO_CHAR(month_start, 'YYYY-MM') AS month, sales_usd,
       SUM(sales_usd) OVER (ORDER BY month_start
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_usd
FROM monthly
ORDER BY month_start
LIMIT 20;

-- Q15
-- Insert missing calendar dates and keep only complete weeks.
WITH daily AS (
  SELECT occurred_at::date AS day, COUNT(*) AS n
  FROM orders GROUP BY 1
), calendar AS (
  SELECT GENERATE_SERIES(MIN(day)::timestamp, MAX(day)::timestamp,
                         INTERVAL '1 day')::date AS day
  FROM daily
), rolling AS (
  SELECT day, COALESCE(n, 0) AS orders_today,
         AVG(COALESCE(n, 0)) OVER w AS avg_orders, COUNT(*) OVER w AS days
  FROM calendar LEFT JOIN daily USING (day)
  WINDOW w AS (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
)
SELECT TO_CHAR(day, 'YYYY-MM-DD') AS day_ending, orders_today,
       ROUND(avg_orders, 2) AS orders_per_day
FROM rolling WHERE days = 7
ORDER BY day;
```

</details>
