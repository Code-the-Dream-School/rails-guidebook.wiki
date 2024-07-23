| Week | Topic | Learning Objectives | Key Resources |
|-------|-------|--------------------|-------------|
| 1 | SQL Part 1 | <ul><li>Understand what relational databases are</li><li>Learn what SQL is</li><li>Understand why this is important to the back-end developer</li><li>Know the CRUD operations</li><li>Learn the SQL used in query operations: SELECT, constraints, ordering</li><li>Understand primary and foreign keys</li><li>Learn the SQL needed for joins</li></ul> | [Lesson Materials](https://github.com/Code-the-Dream-School/sqlintro/blob/main/lessons/Lesson-1-SQL-Part-1.md) <br/><br/> [Coding Assignment](https://github.com/Code-the-Dream-School/sqlintro/blob/main/lessons/Assignment-1-SQL-Part-1.md) |

# Overview

  * Database Structure:
    * Tables: Customers, Orders, Products, OrderDetails.
  * Ambiguous Column Names:
    * Qualifying column names with table names when doing joins.
    * Using aliases for brevity.

## Examples of SQL Queries

Simple join:

```sql
SELECT Customers.CustomerID, CustomerName, OrderID 
FROM Customers 
JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
```

With alias: 
```sql
SELECT c.CustomerID, CustomerName, OrderID 
FROM Customers c 
JOIN Orders o ON c.CustomerID = o.CustomerID;
```

Compound join:
```sql
SELECT o.OrderID, Quantity, ProductName 
FROM Orders o 
JOIN OrderDetails od ON o.OrderID = od.OrderID 
JOIN Products p ON od.ProductID = p.ProductID;
```

One to many associations: 
```sql
SELECT CustomerName, COUNT(OrderID) AS OrderCount 
FROM Customers c 
JOIN Orders o ON c.CustomerID = o.CustomerID 
GROUP BY c.CustomerID;
```

Many to many associations:
```sql
SELECT o.OrderID, ProductName, Quantity 
FROM Orders o 
JOIN OrderDetails od ON o.OrderID = od.OrderID 
JOIN Products p ON od.ProductID = p.ProductID 
ORDER BY o.OrderID;
```
## Concepts to Understand

Ambiguous Column Names:
Qualifying references to avoid ambiguity.
Compound Joins:
Joining multiple tables in a single query.
One to Many Associations:
Foreign keys and their role in relationships.
Many to Many Associations:
Use of join tables to handle complex relationships.

# Assignment Rubric

## Sample Student Response for Assignment 1

Question 1:
Retrieve the first 10 rows of the Customer table, ordered by CustomerName.

```sql
SELECT * FROM Customers ORDER BY CustomerName LIMIT 10;
```

Question 2: 
Retrieve the names and prices for all products that cost less than $20.

```sql
SELECT ProductName, Price FROM Products WHERE Price < 20;
```

Question 3: 
Retrieve all employees whose last name starts with C.

```sql
SELECT * FROM Employees WHERE LastName LIKE 'C%';
```

Question 4: 
Retrieve the order ID and customer name for all orders where the customer name starts with A.

```sql
SELECT Orders.OrderID, Customers.CustomerName 
FROM Orders 
JOIN Customers ON Orders.CustomerID = Customers.CustomerID 
WHERE Customers.CustomerName LIKE 'A%';
```

Question 5:
Retrieve the list of customers, ordered by customer name, along with their order IDs. Include customers without orders.

```sql
SELECT Customers.CustomerName, Orders.OrderID 
FROM Customers 
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID 
ORDER BY Customers.CustomerName;
```

Question 6:
Retrieve the list of customer names for customers that have no orders using a left join.

```sql
SELECT Customers.CustomerName 
FROM Customers 
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID 
WHERE Orders.OrderID IS NULL;
```

Question 7:
Retrieve the OrderID and ProductName of every order for a product with Tofu in the name.

```sql
SELECT Orders.OrderID, Products.ProductName 
FROM Orders 
JOIN OrderDetails ON Orders.OrderID = OrderDetails.OrderID 
JOIN Products ON OrderDetails.ProductID = Products.ProductID 
WHERE Products.ProductName LIKE '%Tofu%';
```