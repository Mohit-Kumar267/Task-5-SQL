 1.Create two related tables (e.g., Customers, Orders)
 2.Use INNER, LEFT, RIGHT, FULL JOIN
 
Step 1: Create Related Tables

In a relational database, we often have one-to-many relationships. For example:
One customer can place many orders.
Therefore, we create:
A Customers table (parent)
An Orders table (child) that references Customers via a foreign key.
Step 2: Insert Sample Data

JOIN Theory 
1. INNER JOIN
Returns only rows that match in both tables.
Ignores unmatched rows.

2. LEFT JOIN (LEFT OUTER JOIN)
Returns all rows from the left table (Customers).
If no match is found in the right table (Orders), returns NULL for right-side columns.

3. RIGHT JOIN (RIGHT OUTER JOIN)
Returns all rows from the right table (Orders).
If no match is found in the left table (Customers), returns NULL for left-side columns.

4. FULL JOIN (FULL OUTER JOIN – Simulated)
Returns all rows from both tables.
Shows matched data when available, otherwise fills with NULL.

⚠️ MySQL does not support FULL OUTER JOIN directly, but we can simulate it using UNION.
 
