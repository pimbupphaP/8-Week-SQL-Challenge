# Case Study #7. Balanced Tree Clothing Co
## Part B. Transaction Analysis
Link to [DB Fiddle](https://www.db-fiddle.com/f/dkhULDEjGib3K58MvDjYJr/196) to execute the queries shown below

### 1. How many unique transactions were there?
```sql
SELECT COUNT(DISTINCT txn_id) AS txn_count
FROM balanced_tree.sales;
```
<img width="934" height="73" alt="image" src="https://github.com/user-attachments/assets/8ecde91f-c9a8-457c-8184-511023414772" />

### 2. What is the average unique products purchased in each transaction?
```sql
WITH unique_products AS (
    SELECT COUNT(DISTINCT prod_id) AS prod_count,
        txn_id
    FROM balanced_tree.sales
    GROUP BY txn_id
)
SELECT ROUND(AVG(prod_count),2) AS avg_unique_prod
FROM unique_products;
```
<img width="935" height="74" alt="image" src="https://github.com/user-attachments/assets/8287a071-cd95-407d-ac50-22acdafc3d64" />

### 3. What are the 25th, 50th and 75th percentile values for the revenue per transaction?
```sql
WITH revenue_txn AS (
    SELECT txn_id,
        ROUND(SUM(qty * price * (1-(discount/100.00))), 2) AS revenue
    FROM balanced_tree.sales
    GROUP BY txn_id
  )
SELECT ROUND(percentile_cont(0.25) WITHIN GROUP (ORDER BY revenue)::NUMERIC, 2) AS revenue_25,
    ROUND(percentile_cont(0.50) WITHIN GROUP (ORDER BY revenue)::NUMERIC, 2) AS revenue_50,
    ROUND(percentile_cont(0.75) WITHIN GROUP (ORDER BY revenue)::NUMERIC, 2) AS revenue_75
FROM revenue_txn;
```
<img width="933" height="74" alt="image" src="https://github.com/user-attachments/assets/3249cc82-194d-40fe-a060-00aa1c05cacd" />

### 4. What is the average discount value per transaction?
```sql
WITH discounts AS (
    SELECT txn_id,
        ROUND(SUM(qty * price * (discount/100.00)), 2) AS discount_value
    FROM balanced_tree.sales
    GROUP BY txn_id
  )
SELECT ROUND(AVG(discount_value), 2) AS avg_discount_value
FROM discounts;
```
<img width="929" height="77" alt="image" src="https://github.com/user-attachments/assets/eff52273-051d-48f8-9fdc-63c654cf4216" />

### 5. What is the percentage split of all transactions for members vs non-members?
```sql
WITH membership AS (
    SELECT txn_id,
        CASE WHEN member = 't' THEN 1 ELSE 0 END AS member_count,
        CASE WHEN member = 'f' THEN 1 ELSE 0 END AS nonmember_count
    FROM balanced_tree.sales
    GROUP BY txn_id, member
)
SELECT COUNT(txn_id) AS total_txn,
    SUM(member_count) AS member_txn,
    SUM(nonmember_count) AS nonmember_txn,
    ROUND(100.00 * SUM(member_count) / COUNT(txn_id), 1) as member_txn_pct,
    ROUND(100.00 * SUM(nonmember_count) / COUNT(txn_id), 2) AS nonmember_txn_pct
FROM membership;
```
<img width="938" height="75" alt="image" src="https://github.com/user-attachments/assets/fcb7461c-8cb3-4b5e-a32f-4bc6a5ea8a0a" />

### 6. What is the average revenue for member transactions and non-member transactions?
```sql
WITH membership AS (
    SELECT txn_id,
        CASE WHEN member = 't' THEN SUM(qty * price * (1-(discount/100.00))) ELSE 0 END AS member_txn,
        CASE WHEN member = 'f' THEN SUM(qty * price * (1-(discount/100.00))) ELSE 0 END AS nonmember_txn
    FROM balanced_tree.sales
    GROUP BY txn_id, member
)
SELECT ROUND(AVG(member_txn), 2) AS avg_member_txn,
    ROUND(AVG(nonmember_txn), 2) AS avg_nonmember_txn
FROM membership;
```
<img width="935" height="71" alt="image" src="https://github.com/user-attachments/assets/17c410cd-fe9f-418a-808d-dfd2c42acefa" />
