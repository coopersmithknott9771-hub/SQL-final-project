# SQL-final-project
SQL final project using Northwind as a dataset doing basic functions to show I understand them.

What I wanted to find in this data adventure was some simple questions.
I wanted to see the order details for a certain customer and draw conclusions from.
Do a join on that same data to see more results I could draw more conclusions from and then do a different kind of join to see any errors the company might have done.
I was curious to what the average price, discount, quantity and productid were as well and wanted to see if anything could be drawn from them. 
I also wanted to see some information about the employees, mainly their age and their hire date to see how old the people working at Northwind were.

All the explanations

Query 1 — SELECT statements
query selects all orders that happened in 2017.
filters for orders handled by employee 8 and placed by customer WARTH.
returns the order ID, customer ID, employee ID, order date, and package weight.
Insight: WARTH placed 4 orders in 2017 with employee 8.
The package weight increased significantly over time, with the last order being much heavier.
This suggests the customer gained trust in both employee 8 and the company.
The first order may have been a test, followed by small purchases, and finally a large order once trust was established.

Query 2 INNER JOIN
This query joins the Orders table with Order Details using the order ID.
It shows order information along with unit price and order weight.
It filters for WARTH’s orders in 2017.
Insight: WARTH had 10 total orders in 2017.
The first 4 were handled by employee 8, and the remaining 6 were handled by other employees.
WARTH spent more money later in the year, showing increased trust in Northwind.

Query 3 LEFT JOIN
query performs a left join between Orders and Order Details.
A left join includes all rows from Orders and matching rows from Order Details.
If any orders had missing details, they would appear with NULL values.
Insight: There were no NULL values, meaning WARTH never canceled an order and all orders had complete details.

Query 4 Aggregation Functions
This query calculates average unit price, average discount, average quantity, and average product ID.
The averages are rounded for readability.
Insight:
Average product price is 26.22, meaning customers typically spend around that amount.
Average discount is 0.06, which equals about $1.57 off per item.
Average quantity purchased is 23.81, meaning customers buy a moderate amount — not too little, not too much.
Average product ID is 41, but this number isn’t meaningful because product IDs are identifiers, not values.

Query 5 CTE
This query creates a CTE containing employee birthdates, hire dates, and names.
It then unions the CTE with the same data from the employees table.
Insight: Northwind has many older employees and fewer younger ones.
This could help Northwind plan future hiring.
They may want to recruit younger employees to train before older employees retire.
The data also helps predict when employees might retire so the company can prepare


