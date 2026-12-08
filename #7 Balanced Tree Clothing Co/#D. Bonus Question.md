# Case Study #7. Balanced Tree Clothing Co
## Part B. Transaction
Link to [DB Fiddle](https://www.db-fiddle.com/f/dkhULDEjGib3K58MvDjYJr/196) to execute the queries shown below

Use a single SQL query to transform the `product_hierarchy` and `product_prices` datasets to the `product_details` table.

```sql
SELECT product_id,
    price,
    CONCAT(ph1.level_text, ' ', ph2.level_text, ' - ', ph3.level_text) AS product_name,
    ph2.parent_id AS category_id,
    ph1.parent_id AS segment_id,
    ph1.id AS style_id,
    ph3.level_text AS category_name,
    ph2.level_text AS segment_name,
    ph1.level_text AS style_name
FROM balanced_tree.product_hierarchy ph1
JOIN balanced_tree.product_hierarchy ph2 ON ph1.parent_id = ph2.id
JOIN balanced_tree.product_hierarchy ph3 ON ph2.parent_id = ph3.id
JOIN balanced_tree.product_prices pp ON ph1.id = pp.id;
```
<img width="931" height="434" alt="image" src="https://github.com/user-attachments/assets/44ec3c29-687c-4c6d-b564-9a96a1b3f36b" />
