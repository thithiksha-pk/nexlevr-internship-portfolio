# SQL business questions: sample store database (10 queries + 1 bonus)

SQLite dialect. Data is a synthetic store (400 customers, tea and teaware, Jan 2025 - Nov 2026), so results are for practice. Run `store_queries.sql` in any SQLite client (e.g. DB Browser for SQLite) to reproduce them.

## Schema

- `customers(customer_id, name, country, signup_date)`
- `products(product_id, name, category, price, cost)`
- `orders(order_id, customer_id, order_date, status)`: status is completed, cancelled or refunded
- `order_items(order_id, product_id, quantity, unit_price)`

## 1. Revenue by month

**Business question:** How much money do we make each month? Only completed orders count; cancelled and refunded orders are excluded. Revenue = quantity x unit price, summed per month.

```sql
SELECT strftime('%Y-%m', o.order_date) AS month,
       COUNT(DISTINCT o.order_id)         AS orders,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status = 'completed'
GROUP BY month
ORDER BY month;
```

**Result (first 12 rows):**

| month | orders | revenue |
|---|---|---|
| 2025-01 | 17 | 2,344.07 |
| 2025-02 | 39 | 6,950.89 |
| 2025-03 | 27 | 5,218.03 |
| 2025-04 | 41 | 7,656.74 |
| 2025-05 | 60 | 11,629.17 |
| 2025-06 | 68 | 12,704.03 |
| 2025-07 | 74 | 13,790.91 |
| 2025-08 | 73 | 13,538.15 |
| 2025-09 | 74 | 12,469.93 |
| 2025-10 | 96 | 14,486.69 |
| 2025-11 | 105 | 17,202.36 |
| 2025-12 | 95 | 16,411.57 |

## 2. Month-over-month revenue growth

**Business question:** Is revenue growing or shrinking? A CTE computes monthly revenue, then the LAG window function pulls the previous month so we can calculate the % change.

```sql
WITH monthly AS (
  SELECT strftime('%Y-%m', o.order_date) AS month,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status = 'completed'
  GROUP BY month
)
SELECT month,
       ROUND(revenue, 2) AS revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month), 1) AS mom_growth_pct
FROM monthly
ORDER BY month;
```

**Result (first 12 rows):**

| month | revenue | mom_growth_pct |
|---|---|---|
| 2025-01 | 2,344.07 | None |
| 2025-02 | 6,950.89 | 196.50 |
| 2025-03 | 5,218.03 | -24.90 |
| 2025-04 | 7,656.74 | 46.70 |
| 2025-05 | 11,629.17 | 51.90 |
| 2025-06 | 12,704.03 | 9.20 |
| 2025-07 | 13,790.91 | 8.60 |
| 2025-08 | 13,538.15 | -1.80 |
| 2025-09 | 12,469.93 | -7.90 |
| 2025-10 | 14,486.69 | 16.20 |
| 2025-11 | 17,202.36 | 18.70 |
| 2025-12 | 16,411.57 | -4.60 |

## 3. Top 10 customers by lifetime revenue

**Business question:** Who are our best customers? Joins four-way from customers to items, sums completed spend, and keeps the 10 highest. These are the people to reward or call.

```sql
SELECT c.customer_id, c.name, c.country,
       COUNT(DISTINCT o.order_id) AS orders,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS lifetime_revenue
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status = 'completed'
GROUP BY c.customer_id
ORDER BY lifetime_revenue DESC
LIMIT 10;
```

**Result:**

| customer_id | name | country | orders | lifetime_revenue |
|---|---|---|---|---|
| 207 | Customer 207 | India | 21 | 4,034.66 |
| 234 | Customer 234 | USA | 14 | 3,494.06 |
| 12 | Customer 012 | India | 19 | 3,291.28 |
| 179 | Customer 179 | USA | 19 | 3,193.52 |
| 236 | Customer 236 | India | 11 | 2,963.14 |
| 350 | Customer 350 | India | 16 | 2,707.13 |
| 72 | Customer 072 | UK | 18 | 2,706.83 |
| 47 | Customer 047 | India | 13 | 2,677.42 |
| 39 | Customer 039 | UK | 12 | 2,637.46 |
| 229 | Customer 229 | USA | 14 | 2,609.91 |

## 4. Best-selling products with profit margin

**Business question:** Which products should we push? Ranks products by revenue and shows units sold and gross margin % (price minus cost, relative to price).

```sql
SELECT p.name, p.category,
       SUM(oi.quantity) AS units_sold,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue,
       ROUND(100.0 * SUM(oi.quantity * (oi.unit_price - p.cost))
             / SUM(oi.quantity * oi.unit_price), 1) AS margin_pct
FROM order_items oi
JOIN orders o   ON o.order_id = oi.order_id
JOIN products p ON p.product_id = oi.product_id
WHERE o.status = 'completed'
GROUP BY p.product_id
ORDER BY revenue DESC;
```

**Result:**

| name | category | units_sold | revenue | margin_pct |
|---|---|---|---|---|
| Oolong | Tea | 1144 | 65,265.20 | 43.80 |
| Teapot | Teaware | 1029 | 56,440.65 | 57.20 |
| Earl Grey | Tea | 995 | 49,103.25 | 36.40 |
| Chai | Tea | 977 | 45,401.19 | 36.90 |
| Matcha | Tea | 1023 | 41,318.97 | 41.40 |
| Gaiwan | Teaware | 1027 | 37,259.56 | 45.60 |
| Infuser | Teaware | 1010 | 32,713.90 | 53.80 |
| Gift set | Gifts | 1025 | 23,093.25 | 37.10 |
| Sencha | Tea | 1009 | 9,595.59 | 48.40 |
| Sampler box | Gifts | 1010 | 8,766.80 | 54.60 |

## 5. Revenue and profit by category

**Business question:** Which product category earns the most, and which is most profitable? Profit = revenue minus cost of goods sold.

```sql
SELECT p.category,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue,
       ROUND(SUM(oi.quantity * (oi.unit_price - p.cost)), 2) AS profit,
       ROUND(100.0 * SUM(oi.quantity * (oi.unit_price - p.cost))
             / SUM(oi.quantity * oi.unit_price), 1) AS margin_pct
FROM order_items oi
JOIN orders o   ON o.order_id = oi.order_id
JOIN products p ON p.product_id = oi.product_id
WHERE o.status = 'completed'
GROUP BY p.category
ORDER BY profit DESC;
```

**Result:**

| category | revenue | profit | margin_pct |
|---|---|---|---|
| Tea | 210,684.20 | 84,997.29 | 40.30 |
| Teaware | 126,414.11 | 66,890.96 | 52.90 |
| Gifts | 31,860.05 | 13,356.40 | 41.90 |

## 6. Average order value by country

**Business question:** Where do customers spend more per order? A subquery totals each order first, so the average is per order rather than per line item.

```sql
SELECT c.country,
       COUNT(*) AS orders,
       ROUND(AVG(order_total), 2) AS avg_order_value
FROM (
  SELECT o.order_id, o.customer_id,
         SUM(oi.quantity * oi.unit_price) AS order_total
  FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status = 'completed'
  GROUP BY o.order_id
) t
JOIN customers c ON c.customer_id = t.customer_id
GROUP BY c.country
ORDER BY avg_order_value DESC;
```

**Result:**

| country | orders | avg_order_value |
|---|---|---|
| Germany | 308 | 181.99 |
| India | 444 | 181.98 |
| USA | 826 | 180.83 |
| UK | 278 | 177.89 |
| Canada | 195 | 170.70 |

## 7. Repeat vs one-time customers

**Business question:** What share of buyers come back? Counts completed orders per customer, buckets them into one-time or repeat, and compares revenue from each group.

```sql
WITH per_customer AS (
  SELECT o.customer_id,
         COUNT(DISTINCT o.order_id) AS orders,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status = 'completed'
  GROUP BY o.customer_id
)
SELECT CASE WHEN orders = 1 THEN 'One-time' ELSE 'Repeat' END AS segment,
       COUNT(*) AS customers,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM per_customer), 1) AS pct_of_customers,
       ROUND(SUM(revenue), 2) AS revenue
FROM per_customer
GROUP BY segment;
```

**Result:**

| segment | customers | pct_of_customers | revenue |
|---|---|---|---|
| One-time | 26 | 6.70 | 4,919.63 |
| Repeat | 363 | 93.30 | 364,038.73 |

## 8. Churned customers

**Business question:** Who stopped buying? A customer counts as churned if their last completed order was more than 90 days before the data end date (2026-11-30). Shows how much each one used to spend, so we can prioritise win-back emails.

```sql
SELECT c.customer_id, c.name, c.country,
       MAX(o.order_date) AS last_order,
       COUNT(DISTINCT o.order_id) AS past_orders,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS past_revenue
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id AND o.status = 'completed'
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.customer_id
HAVING MAX(o.order_date) < date('2026-11-30', '-90 days')
ORDER BY past_revenue DESC
LIMIT 15;
```

**Result:**

| customer_id | name | country | last_order | past_orders | past_revenue |
|---|---|---|---|---|---|
| 47 | Customer 047 | India | 2026-04-25 | 13 | 2,677.42 |
| 154 | Customer 154 | USA | 2026-06-16 | 11 | 2,523.32 |
| 373 | Customer 373 | USA | 2026-07-26 | 10 | 2,496.36 |
| 298 | Customer 298 | USA | 2026-04-01 | 10 | 2,335.41 |
| 210 | Customer 210 | Canada | 2026-01-13 | 11 | 2,334.31 |
| 277 | Customer 277 | USA | 2026-03-20 | 11 | 2,325.14 |
| 125 | Customer 125 | USA | 2026-06-09 | 10 | 2,259.76 |
| 134 | Customer 134 | UK | 2026-08-08 | 11 | 1,971.40 |
| 198 | Customer 198 | India | 2026-04-27 | 11 | 1,938.74 |
| 388 | Customer 388 | Canada | 2026-05-27 | 12 | 1,931.08 |
| 9 | Customer 009 | USA | 2026-05-31 | 10 | 1,880.93 |
| 31 | Customer 031 | India | 2026-08-06 | 12 | 1,786.61 |
| 232 | Customer 232 | India | 2026-06-02 | 9 | 1,744.82 |
| 67 | Customer 067 | India | 2026-07-20 | 7 | 1,649.46 |
| 217 | Customer 217 | Canada | 2026-05-14 | 14 | 1,641.37 |

## 9. Churn rate summary (bonus)

**Business question:** What percent of our customer base has churned? The inner query flags each customer as active or churned; the outer query counts both groups.

```sql
WITH last_order AS (
  SELECT customer_id, MAX(order_date) AS last_order
  FROM orders WHERE status = 'completed'
  GROUP BY customer_id
)
SELECT CASE WHEN last_order < date('2026-11-30', '-90 days')
            THEN 'Churned' ELSE 'Active' END AS status,
       COUNT(*) AS customers,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM last_order), 1) AS pct
FROM last_order
GROUP BY status;
```

**Result:**

| status | customers | pct |
|---|---|---|
| Active | 169 | 43.40 |
| Churned | 220 | 56.60 |

## 10. New customers per month

**Business question:** Is acquisition growing? A customer's first completed order defines their acquisition month; we count how many customers started in each month.

```sql
WITH first_order AS (
  SELECT customer_id, MIN(order_date) AS first_date
  FROM orders WHERE status = 'completed'
  GROUP BY customer_id
)
SELECT strftime('%Y-%m', first_date) AS month,
       COUNT(*) AS new_customers
FROM first_order
GROUP BY month
ORDER BY month;
```

**Result (first 12 rows):**

| month | new_customers |
|---|---|
| 2025-01 | 12 |
| 2025-02 | 24 |
| 2025-03 | 11 |
| 2025-04 | 19 |
| 2025-05 | 21 |
| 2025-06 | 17 |
| 2025-07 | 16 |
| 2025-08 | 14 |
| 2025-09 | 14 |
| 2025-10 | 19 |
| 2025-11 | 28 |
| 2025-12 | 21 |

## 11. Top product in each category

**Business question:** What is the number-one product in every category? RANK() numbered within each category partition by revenue, and we keep rank 1.

```sql
SELECT category, name, revenue FROM (
  SELECT p.category, p.name,
         ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue,
         RANK() OVER (PARTITION BY p.category
                      ORDER BY SUM(oi.quantity * oi.unit_price) DESC) AS rnk
  FROM order_items oi
  JOIN orders o   ON o.order_id = oi.order_id
  JOIN products p ON p.product_id = oi.product_id
  WHERE o.status = 'completed'
  GROUP BY p.category, p.name
)
WHERE rnk = 1
ORDER BY revenue DESC;
```

**Result:**

| category | name | revenue |
|---|---|---|
| Tea | Oolong | 65,265.20 |
| Teaware | Teapot | 56,440.65 |
| Gifts | Gift set | 23,093.25 |
