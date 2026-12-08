# Case Study #7. Balanced Tree Clothing Co
## Part A. High Level Sales Analysis
Link to [DB Fiddle](https://www.db-fiddle.com/f/dkhULDEjGib3K58MvDjYJr/196) to execute the queries shown below

### 1. What was the total quantity sold for all products?
```sql
SELECT SUM(qty) AS total_quantity
FROM balanced_tree.sales;
```
<img width="929" height="75" alt="image" src="https://github.com/user-attachments/assets/41cf5511-d401-4c90-a8b2-28a45e1b12b1" />

### 2. What is the total generated revenue for all products before discounts?
```sql
SELECT TO_CHAR(SUM(qty * price), 'fm999,999,999') AS total_revenue
FROM balanced_tree.sales;
```
<img width="935" height="72" alt="image" src="https://github.com/user-attachments/assets/2dd5d4e7-9606-4642-bf4e-768716b5acd3" />

### 3. What was the total discount amount for all products?
```sql
WITH revenue_discount AS (
    SELECT ROUND((discount / 100.00), 2) AS discount_pct,
        qty,
        price
    FROM balanced_tree.sales
  )
SELECT TO_CHAR(SUM(qty * price), 'fm999,999,999') AS total_revenue,
    TO_CHAR(SUM(qty * price * (1-discount_pct)), 'fm999,999,999') AS total_discount_revenue,
    TO_CHAR(SUM(qty * price * (discount_pct)), 'fm999,999,999') AS discount_amount
FROM revenue_discount;
```
<img width="935" height="73" alt="image" src="https://github.com/user-attachments/assets/6aa20f94-93e0-4586-b811-f479398fe0f2" />
