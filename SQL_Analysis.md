# SQL Analysis – Olist E-Commerce

This document contains 15 SQL business questions analyzed using MySQL.

Each section includes:
- Business question
- SQL query
- Query result
- Key business insight

The analysis covers sales performance, customer behavior, product performance,
delivery operations, and customer satisfaction.

---

## 1. Sales Performance Analysis

### Q1. What are the total revenue, total orders, and average order value?

**SQL Query:**

```sql
WITH te1 AS (
    SELECT
        SUM(price) AS total_revenue,
        COUNT(DISTINCT order_id) AS total_orders
    FROM a_order_item
)
SELECT
    *,
    ROUND((total_revenue / total_orders), 2) AS avg_order_value
FROM te1;
```

**Query Result:**

| Total Revenue | Total Orders | Average Order Value |
|---:|---:|---:|
| 13,591,643.70 | 98,666 | 137.75 |

**Business Insight:**
The analysis shows total product revenue of approximately R$ 13.59 million across 98,666
distinct orders recorded in the order item table. The average order value was approximately
R$ 137.75.

### Q2. How does revenue change month by month?

**SQL Query:**

```sql
SELECT
    DATE_FORMAT(
        STR_TO_DATE(o.order_purchase_timestamp, '%Y-%m-%d %H:%i:%s'),
        '%Y-%m'
    ) AS order_month,
    ROUND(SUM(oi.price), 2) AS monthly_revenue
FROM a_orderso AS o
JOIN a_order_item oi
    ON o.order_id = oi.order_id
GROUP BY order_month
ORDER BY order_month;
```

**Query Result – Monthly Revenue**

| Month | Revenue (R$) |
|---|---:|
| 2016-09 | 267.36 |
| 2016-10 | 49,507.66 |
| 2016-12 | 10.90 |
| 2017-01 | 120,312.87 |
| 2017-02 | 247,303.02 |
| 2017-03 | 374,344.30 |
| 2017-04 | 359,927.23 |
| 2017-05 | 506,071.14 |
| 2017-06 | 433,038.60 |
| 2017-07 | 498,031.48 |
| 2017-08 | 573,971.68 |
| 2017-09 | 624,401.69 |

**Business Insight:**

Monthly revenue generally increased during 2017, reaching R$ 624,401.69 in September.
There were some month-to-month fluctuations, such as the decline in April and June.


### Q3. Which product categories generate the highest revenue?

**SQL Query:**

```sql
SELECT
    COALESCE(pc.product_category_name_english, 'Unknown') AS product_category,
    ROUND(SUM(oi.price), 2) AS total_revenue
FROM a_order_item oi
JOIN a_products p
    ON oi.product_id = p.product_id
LEFT JOIN a_product_category_new pc
    ON p.product_category_name = pc.product_category_name
GROUP BY product_category
ORDER BY total_revenue DESC;
```

**Query Result – Top Revenue Categories**

| Product Category | Revenue (R$) |
|---|---:|
| Unknown | 9,679,763.23 |
| Cool Stuff | 635,290.85 |
| Auto | 592,720.11 |
| Toys | 483,946.60 |
| Baby | 409,830.89 |
| Perfumery | 399,124.87 |
| Telephony | 383,250.53 |
| Stationery | 230,943.23 |
| Computers | 222,963.13 |
| Pet Shop | 214,315.41 |
| Audio | 50,688.50 |

**Business Insight:**

Among the categories with successfully mapped English names, Cool 
Stuff generated the highest revenue, followed by Auto and Toys.

**Data Quality Note:** A large portion of revenue appears under Unknown
because some product category names could not be mapped to English names but there is category
in barzil name.Therefore, the category ranking should be interpreted with this limitation in mind.

### Q4. Which payment methods are most commonly used by customers?

**SQL Query:**

```sql
SELECT
    payment_type,
    COUNT(payment_type) AS times_used
FROM a_order_payment
GROUP BY payment_type
ORDER BY times_used DESC;
```

**Query Result – Payment Method Usage**

| Payment Method | Number of Uses |
|---|---:|
| Credit Card | 76,795 |
| Boleto | 19,784 |
| Voucher | 5,775 |
| Debit Card | 1,529 |
| Not Defined | 3 |

**Business Insight:**

Credit cards are the most commonly used payment method, accounting for the majority of payment records.
Boleto is the second most popular payment method, followed by vouchers and debit cards.

### Q5. Which states have the highest number of orders?

**SQL Query:**

```sql
SELECT
    cust.customer_state,
    COUNT(DISTINCT os.order_id) AS number_of_orders
FROM a_order_item AS os
JOIN a_orderso AS ord
    ON os.order_id = ord.order_id
JOIN a_customer_table AS cust
    ON ord.customer_id = cust.customer_id
GROUP BY
    cust.customer_state
ORDER BY
    number_of_orders DESC;
```

**Query Result – Top 10 States by Orders**

| State | Number of Orders |
|---|---:|
| SP | 41,375 |
| RJ | 12,762 |
| MG | 11,544 |
| RS | 5,432 |
| PR | 4,998 |
| SC | 3,612 |
| BA | 3,358 |
| DF | 2,125 |
| ES | 2,025 |
| GO | 2,007 |

**Business Insight:**

São Paulo (SP) has the highest number of orders, with 41,375, followed 
by Rio de Janeiro (RJ) and Minas Gerais (MG). These three states account 
for a substantial share of the orders in the analysis.

### Q6. Which states generate the highest product revenue?

**SQL Query:**

```sql
SELECT
    cut.customer_state,
    SUM(od.price) AS total_revenue
FROM a_orderso AS ord
JOIN a_customer_table AS cut
    ON ord.customer_id = cut.customer_id
JOIN a_order_item AS od
    ON ord.order_id = od.order_id
GROUP BY cut.customer_state
ORDER BY total_revenue DESC;
```

**Query Result – Revenue by State**

| State | Product Revenue (R$) |
|---|---:|
| SP | 5,202,955.05 |
| RJ | 1,824,092.67 |
| MG | 1,585,308.03 |
| RS | 750,304.02 |
| PR | 683,083.76 |
| SC | 520,553.34 |
| BA | 511,349.99 |
| DF | 302,603.94 |
| GO | 294,591.95 |
| ES | 275,037.31 |

**Business Insight:**

São Paulo (SP) generates the highest product revenue at approximately R$ 5.20 million, 
followed by Rio de Janeiro (RJ) and Minas Gerais (MG). This indicates that sales revenue
is concentrated in these major Brazilian states.

### Q7. How many customers are repeat customers compared to one-time customers?

**SQL Query:**

```sql
WITH customer_orders AS (
    SELECT
        cust.customer_unique_id,
        COUNT(DISTINCT ord.order_id) AS number_of_orders
    FROM a_customer_table AS cust
    JOIN a_orderso AS ord
        ON cust.customer_id = ord.customer_id
    GROUP BY cust.customer_unique_id
)
SELECT
    SUM(CASE WHEN number_of_orders > 1 THEN 1 ELSE 0 END)
        AS repeat_customers,
    SUM(CASE WHEN number_of_orders = 1 THEN 1 ELSE 0 END)
        AS one_time_customers
FROM customer_orders;
```

**Query Result:**

| Customer Type | Number of Customers |
|---|---:|
| Repeat Customers | 2,997 |
| One-Time Customers | 93,099 |
| Total | 96,096 |

**Business Insight:**

Approximately 3.12% of unique customers made repeat purchases, while 96.88% placed only one order.
This indicates a low repeat-purchase rate and an opportunity to improve customer retention.

### Q8. Which are the top 10 best-selling product categories by revenue?

**SQL Query:**

```sql
SELECT
    pro.product_category_name,
    SUM(ord.price) AS total_revenue
FROM a_order_item AS ord
JOIN a_products AS pro
    ON ord.product_id = pro.product_id
GROUP BY
    pro.product_category_name
ORDER BY total_revenue DESC
LIMIT 10;
```

**Query Result – Top 10 Categories by Revenue**

| Product Category | Revenue (R$) |
|---|---:|
| beleza_sau | 1,258,681.34 |
| relogios_p | 1,205,005.68 |
| cama_mesa | 1,036,988.68 |
| esporte_la | 988,048.97 |
| informatic | 911,954.32 |
| moveis_dec | 729,762.49 |
| cool_stuff | 635,290.85 |
| utilidades | 632,248.66 |
| automotivo | 592,720.11 |
| ferramenta | 485,256.46 |

**Business Insight:**

The `beleza_sau` category generated the highest product revenue at approximately R$ 1.26 million,
followed by `relogios_p` and `cama_mesa`. These were the top three revenue-generating categories in
the analysis.

### Q9. Which 10 sellers generate the highest product revenue?

**SQL Query:**

```sql
SELECT
    seller_id,
    SUM(price) AS total_revenue
FROM a_order_item
GROUP BY seller_id
ORDER BY total_revenue DESC
LIMIT 10;
```

**Query Result – Top 10 Sellers by Revenue**

| Seller ID | Revenue (R$) |
|---|---:|
| 4869f7a5dfa277a7dca6462dcf3b52b2 | 229,472.63 |
| 53243585a1d6dc2643021fd1853d8905 | 222,776.05 |
| 4a3ca9315b744ce9f8e9374361493884 | 200,472.92 |
| fa1c13f2614d7b5c4749cbc52fecda94 | 194,042.03 |
| 7c67e1448b00f6e969d365cea6b010ab | 187,923.89 |
| 7e93a43ef30c4f03f38b393420bc753a | 176,431.87 |
| da8622b14eb17ae2831f4ac5b9dab84a | 160,236.57 |
| 7a67c85e85bb2ce8582c35f2203ad736 | 141,745.53 |
| 1025f0e2d44d7041d6cf58b6550e0bfa | 138,968.55 |
| 955fee9216a65b617aa5c0531780ce60 | 135,171.70 |

**Business Insight:**

The highest-revenue seller generated approximately R$229,472.63 in product sales.
The top 10 sellers each generated more than R$135,000, indicating that these sellers
are significant contributors to marketplace revenue.

### Q10. Which product categories receive the highest and lowest average customer review scores?

**SQL Query:**

```sql
WITH te AS (
    SELECT
        pro.product_category_name,
        (SUM(rev.review_score) / COUNT(rev.review_score)) AS avg_review_scores
    FROM a_order_item AS ord
    JOIN a_reviews AS rev
        ON ord.order_id = rev.order_id
    JOIN a_products AS pro
        ON ord.product_id = pro.product_id
    GROUP BY
        pro.product_category_name
)
SELECT *
FROM te
WHERE
    avg_review_scores = (SELECT MAX(avg_review_scores) FROM te)
    OR avg_review_scores = (SELECT MIN(avg_review_scores) FROM te);
```

**Query Result:**

| Product Category | Average Review Score |
|---|---:|
| cds_dvds_m | 4.6429 |
| seguros_e_ | 2.5000 |

**Business Insight:**

The `cds_dvds_m` category received the highest average review score of 4.64, 
indicating strong customer feedback. In contrast, `seguros_e_` received the lowest 
average score of 2.50, suggesting an area that may require further investigation.

### Q11. What percentage of orders were successfully delivered compared to the total number of orders?

**SQL Query:**

```sql
SELECT
    ROUND(
        COUNT(DISTINCT CASE
            WHEN order_status = 'delivered' THEN order_id
        END) * 100.0 /
        COUNT(DISTINCT order_id),
    2) AS delivery_percentage
FROM a_orderso;
```

**Query Result:**

| Delivery Percentage |
|---:|
| 97.02% |

**Business Insight:**

Approximately 97.02% of all orders were successfully delivered, indicating a high 
order fulfillment rate. The remaining 2.98% consisted of orders that were not marked as delivered.

### Q12. What percentage of orders were delivered before the estimated delivery date?

**SQL Query:**

```sql
SELECT
    (SELECT COUNT(DISTINCT order_id)
     FROM a_orderso
     WHERE order_status = 'delivered'
       AND order_delivered_customer_date < order_estimated_delivery_date) * 100 /
    (SELECT COUNT(DISTINCT order_id)
     FROM a_orderso
     WHERE order_status = 'delivered') AS percentage;
```

**Query Result:**

| Percentage |
|---:|
| 91.88% |

**Business Insight:**

Approximately 91.88% of delivered orders arrived before their estimated delivery dates.

### Q13. What is the average delivery time (in days) for Olist orders?

**SQL Query:**

```sql
SELECT
    ROUND(
        AVG(
            DATEDIFF(
                order_delivered_customer_date,
                order_purchase_timestamp
            )
        ), 2
    ) AS average_delivery_days
FROM a_orderso
WHERE order_status = 'delivered'
  AND order_delivered_customer_date IS NOT NULL;
```

**Query Result:**

| Average Delivery Time |
|---:|
| 12.50 days |

**Business Insight:**

On average, Olist orders took approximately 12.5 days to reach customers after purchase.

### Q14. Which states have the longest average delivery times?

**SQL Query:**

```sql
SELECT
    cust.customer_state,
    ROUND(
        AVG(DATEDIFF(
            order_delivered_customer_date,
            order_purchase_timestamp
        )), 2
    ) AS avg_time
FROM a_orderso AS ord
JOIN a_customer_table AS cust
    ON ord.customer_id = cust.customer_id
WHERE
    ord.order_status = 'delivered'
    AND order_delivered_customer_date IS NOT NULL
GROUP BY cust.customer_state
ORDER BY avg_time DESC;
```

**Query Result – Top 10 States by Average Delivery Time**

| State | Average Delivery Time (Days) |
|---|---:|
| RR | 29.34 |
| AP | 27.18 |
| AM | 26.36 |
| AL | 24.50 |
| PA | 23.73 |
| MA | 21.51 |
| SE | 21.46 |
| CE | 21.20 |
| AC | 21.00 |
| PB | 20.39 |

**Business Insight:**

Roraima (RR) recorded the longest average delivery time at 29.34 days, followed by Amapá (AP) at 27.18 days and Amazonas (AM) at 26.36 days. These states may require further investigation to identify delivery challenges.

## 5. Customer Satisfaction Analysis

### Q15. What is the distribution of customer review scores?

**SQL Query:**
```sql
WITH te AS (
    SELECT
        review_score,
        COUNT(review_score) AS number_of_reviews
    FROM a_reviews
    GROUP BY review_score
    ORDER BY number_of_reviews DESC
)
SELECT
    review_score,
    ROUND(
        number_of_reviews * 100 /
        (SELECT COUNT(review_score) FROM a_reviews),
        2
    ) AS review_percentage
FROM te;
```

**Query Result:**

| Review Score | Review Percentage (%) |
|---:|---:|
| 5 | 57.78 |
| 4 | 19.29 |
| 1 | 11.51 |
| 3 | 8.24 |
| 2 | 3.18 |

**Key Business Insight:**

- 5-star reviews account for the largest share, representing 57.78% of all reviews.
- 4-star reviews contribute another 19.29%.
- Together, 77.07% of reviews are positive (4 or 5 stars).
- 1-star reviews account for 11.51%, indicating an area where customer experience could be improved.

Overall, the review distribution suggests that most customers had a positive shopping experience.
