# Case Study #7. Balanced Tree Clothing Co
## Part C. Product Analysis
Link to [DB Fiddle](https://www.db-fiddle.com/f/dkhULDEjGib3K58MvDjYJr/196) to execute the queries shown below

### 1. What are the top 3 products by total revenue before discount?
```sql
SELECT product_name,
    TO_CHAR(SUM(qty * balanced_tree.sales.price), 'fm999,999,999') AS revenue
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
GROUP BY product_name
ORDER BY SUM(qty * balanced_tree.sales.price) DESC LIMIT 3;
```
<img width="930" height="134" alt="image" src="https://github.com/user-attachments/assets/69eb3770-a9eb-4a0f-a353-2a08b9138034" />

### 2. What is the total quantity, revenue and discount for each segment?
```sql
SELECT segment_name,
    TO_CHAR(SUM(qty), 'fm999,999,999') AS total_quantity,
    TO_CHAR(SUM(qty * balanced_tree.sales.price), 'fm999,999,999') AS total_revenue,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2), 'fm999,999,999') AS total_revenue_discount,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (discount/100.00)), 2), 'fm999,999,999') AS discount_amount
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
GROUP BY segment_name
ORDER BY segment_name;
```
<img width="932" height="170" alt="image" src="https://github.com/user-attachments/assets/c647450e-3e7d-4e5d-bf17-4f3288aea6b2" />

### 3. What is the top selling product for each segment?
```sql
SELECT ROW_NUMBER() OVER (PARTITION BY segment_name ORDER BY ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00)))) DESC) AS ranking, 
    segment_name,
    product_name,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2), 'fm999,999,999') AS total_revenue_discount
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id    
GROUP BY segment_name, product_name;
```
<img width="932" height="435" alt="image" src="https://github.com/user-attachments/assets/82db5082-11d3-4399-b8f4-3a6c3f74ff35" />

### 4. What is the total quantity, revenue and discount for each category?
```sql
SELECT category_name,
    TO_CHAR(SUM(qty), 'fm999,999,999') AS total_quantity,
    TO_CHAR(SUM(qty * balanced_tree.sales.price), 'fm999,999,999') AS total_revenue,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2), 'fm999,999,999') AS total_revenue_discount,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (discount/100.00)), 2), 'fm999,999,999') AS discount_amount
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
GROUP BY category_name;
```
<img width="936" height="104" alt="image" src="https://github.com/user-attachments/assets/9a70c976-adf3-47f9-99f1-89c07dc57757" />

### 5. What is the top selling product for each category?
```sql
SELECT ROW_NUMBER() OVER (PARTITION BY category_name ORDER BY ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00)))) DESC) AS ranking, 
    category_name,
    product_name,
    TO_CHAR(ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2), 'fm999,999,999') AS total_revenue_discount
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id    
GROUP BY category_name, product_name;
```
<img width="931" height="436" alt="image" src="https://github.com/user-attachments/assets/2b180927-8bf2-4c2b-bea6-0569aedbd270" />

### 6. What is the percentage split of revenue by product for each segment?
```sql
WITH products AS (
    SELECT segment_name,
        product_name,
        ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2) AS product_revenue
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    GROUP BY product_name, segment_name
), segments AS (
    SELECT segment_name,
        ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2) AS segment_revenue
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    GROUP BY segment_name
)
SELECT segment_name,
    product_name,
    TO_CHAR(product_revenue, 'fm999,999,999') AS product_revenue,
    ROUND(100.00 * product_revenue / segment_revenue, 2) AS product_pct
FROM products 
    JOIN segments USING(segment_name)
GROUP BY segment_name, product_name, segment_revenue, product_revenue
ORDER BY segment_name, product_pct DESC;
```
<img width="932" height="436" alt="image" src="https://github.com/user-attachments/assets/4488ecc4-d5f0-4d94-9962-1de1724aa1df" />

### 7. What is the percentage split of revenue by segment for each category?
```sql
WITH segments AS (
    SELECT segment_name,
        category_name,
        ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2) AS segment_revenue
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    GROUP BY segment_name, category_name
), categories AS (
    SELECT category_name,
        ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2) AS category_revenue
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    GROUP BY category_name
)
SELECT category_name,
    segment_name,
    TO_CHAR(segment_revenue, 'fm999,999,999') AS segment_revenue,
    ROUND(100.00 * segment_revenue / category_revenue, 2) AS segment_pct
FROM segments
    JOIN categories USING(category_name)
GROUP BY category_name, segment_name, category_revenue, segment_revenue
ORDER BY category_name, segment_pct DESC;
```
<img width="933" height="170" alt="image" src="https://github.com/user-attachments/assets/caca48a5-f74b-4792-8837-c414f9667c91" />

### 8. What is the percentage split of total revenue by category?
```sql
WITH categories AS (
    SELECT category_name,
        ROUND(SUM(qty * balanced_tree.sales.price * (1-(discount/100.00))), 2) AS category_revenue
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    GROUP BY category_name
)
SELECT category_name,
    TO_CHAR(category_revenue, 'fm999,999,999') AS category_revenue,
    ROUND(100.00 * category_revenue / (SELECT SUM(qty * price * (1-(discount/100.00))) FROM balanced_tree.sales), 2) AS category_pct
FROM categories
GROUP BY category_name, category_revenue;
```
<img width="936" height="105" alt="image" src="https://github.com/user-attachments/assets/3a8cfe37-852e-4bb6-a235-5e4fad0cac09" />

### 9. What is the total transaction “penetration” for each product? (hint: penetration = number of transactions where at least 1 quantity of a product was purchased divided by total number of transactions)
```sql
SELECT product_name, 
    COUNT(prod_id) AS txn_count,
    ROUND(100.00 * COUNT(prod_id) / (SELECT COUNT(DISTINCT txn_id) FROM balanced_tree.sales), 1) AS penetration
FROM balanced_tree.sales
    JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
GROUP BY product_name
ORDER BY penetration DESC;
```
<img width="923" height="436" alt="image" src="https://github.com/user-attachments/assets/d23c64c5-15a2-4143-832b-0a2794abd817" />

### 10. What is the most common combination of at least 1 quantity of any 3 products in a 1 single transaction?
```sql
WITH txn_prod AS (
    SELECT txn_id,
        prod_id,
        product_name
    FROM balanced_tree.sales
        JOIN balanced_tree.product_details ON balanced_tree.sales.prod_id = balanced_tree.product_details.product_id
    ORDER BY txn_id, prod_id
), combos AS (
    SELECT txn_id,
        COUNT(prod_id) AS prod_count,
        string_agg(product_name, ', ') AS prod_combo
    FROM txn_prod
    GROUP BY txn_id
)
SELECT prod_combo,
    COUNT(DISTINCT txn_id) AS txn_count
FROM combos
    JOIN txn_prod USING(txn_id)
WHERE prod_count = 3
GROUP BY prod_combo
ORDER BY txn_count DESC;
```
<img width="929" height="204" alt="image" src="https://github.com/user-attachments/assets/b44bbc86-622e-4c79-b4a6-82dc49eb4d0f" />
