**SQL vs NoSQL: Differences and Usage**

SQL (Structured Query Language) and NoSQL (Not Only SQL) are two broad categories of databases that differ in their design, architecture, and how they manage data. Below are the primary differences, along with examples of their usage:

### **1. Data Structure**

* **SQL**:

  * **Relational Database**: Data is stored in tables with rows and columns (like a spreadsheet).
  * **Schema-based**: Each table must have a defined schema (structure of columns and their data types).
* **NoSQL**:

  * **Non-Relational Database**: Data can be stored in various forms such as key-value pairs, documents, wide-columns, or graphs.
  * **Schema-less**: There is no fixed schema, allowing for more flexible data models.

### **2. Query Language**

* **SQL**:

  * Uses a standardized query language (SQL) for querying data.
  * Example query:

    ```sql
    SELECT * FROM Users WHERE age > 25;
    ```

* **NoSQL**:

  * No standard query language. Different NoSQL databases have their own query mechanisms, like MongoDB's query language or Cassandra's CQL.
  * Example query (MongoDB):

    ```javascript
    db.users.find({ age: { $gt: 25 } });
    ```

### **3. Scalability**

* **SQL**:

  * **Vertical Scaling**: SQL databases are typically scaled by adding more power (CPU, RAM) to the existing server (vertical scaling).
* **NoSQL**:

  * **Horizontal Scaling**: NoSQL databases are designed to scale out by adding more servers to handle the increased load (horizontal scaling).

### **4. Transaction Support**

* **SQL**:

  * **ACID Properties**: SQL databases ensure **Atomicity**, **Consistency**, **Isolation**, and **Durability**, making them ideal for applications where data integrity is critical (e.g., banking systems).
* **NoSQL**:

  * **Eventual Consistency**: Many NoSQL databases are designed for scalability and performance rather than strict consistency. They offer **BASE** (Basically Available, Soft state, Eventually consistent) consistency.

### **5. Use Cases**

* **SQL**:

  * Ideal for applications where data relationships are complex and consistent, such as:

    * Financial systems
    * Enterprise applications (HR, inventory systems)
    * Customer relationship management (CRM)

  * **Examples**: MySQL, PostgreSQL, Microsoft SQL Server, Oracle DB

* **NoSQL**:

  * Ideal for applications dealing with large amounts of unstructured or semi-structured data, requiring scalability and high availability, such as:

    * Big Data applications
    * Real-time web apps (e.g., social media, recommendation engines)
    * Content management systems
    * IoT (Internet of Things)

  * **Examples**: MongoDB, Cassandra, Couchbase, Redis, Firebase

### **6. Flexibility**

* **SQL**:

  * Fixed schema; any change to the database schema requires altering the structure of the tables, which can be difficult in large systems.
* **NoSQL**:

  * Schema-less design allows for flexible data storage, where you can easily change data types or structures without affecting the entire database.

### **Example Usage of SQL and NoSQL**

1. **SQL Example:**

   * **Use Case**: A banking system where it’s important to maintain ACID properties to ensure data integrity.
   * **Example**:

     ```sql
     CREATE TABLE accounts (
       id INT PRIMARY KEY,
       name VARCHAR(100),
       balance DECIMAL(10, 2)
     );
     ```

2. **NoSQL Example:**

   * **Use Case**: A social media platform that needs to handle large amounts of data and scale horizontally as users grow.
   * **Example** (MongoDB):

     ```javascript
     db.users.insert({ name: "Alice", posts: [{ title: "My First Post", date: new Date() }] });
     ```

### **When to Use SQL vs NoSQL:**

* **Use SQL** when:

  * Data is structured and has a defined relationship (e.g., e-commerce, banking).
  * Data integrity and consistency are critical.
  * You need complex joins or queries.
* **Use NoSQL** when:

  * The data is unstructured, semi-structured, or rapidly changing (e.g., social media feeds).
  * You need to scale horizontally.
  * Flexibility and speed are more important than strict consistency.

### **Conclusion**

SQL and NoSQL are both powerful tools for managing data, but they serve different purposes depending on the nature of the data and the requirements of the application. SQL is best for structured data with complex relationships, while NoSQL is more suited for scalable, flexible, and large-scale applications.

Let me know if you'd like further clarification on any specific database type!


**SQL Joins** are used to combine rows from two or more tables based on a related column. They allow you to retrieve data from multiple tables in a single query.

There are different types of joins in SQL:

### 1. **INNER JOIN**

* **Definition**: Returns records that have matching values in both tables.
* **Example Use Case**: If you want to get data from two tables where there's a relationship, such as finding all orders placed by customers.

**Example**:

```sql
SELECT customers.name, orders.order_date
FROM customers
INNER JOIN orders
ON customers.customer_id = orders.customer_id;
```

This query will return all customers who have placed orders, along with the date of the order.

### 2. **LEFT JOIN (or LEFT OUTER JOIN)**

* **Definition**: Returns all records from the left table (the first one), and the matching records from the right table. If there is no match, the result is NULL on the right side.
* **Example Use Case**: If you want to find all customers and show their orders, including customers who have not placed any orders.

**Example**:

```sql
SELECT customers.name, orders.order_date
FROM customers
LEFT JOIN orders
ON customers.customer_id = orders.customer_id;
```

This query returns all customers, and if a customer has no orders, the `order_date` will be NULL.

### 3. **RIGHT JOIN (or RIGHT OUTER JOIN)**

* **Definition**: Returns all records from the right table (the second one), and the matching records from the left table. If there is no match, the result is NULL on the left side.
* **Example Use Case**: If you want to find all orders and the customers who placed them, including orders that don't have a corresponding customer (less common, but sometimes useful).

**Example**:

```sql
SELECT customers.name, orders.order_date
FROM customers
RIGHT JOIN orders
ON customers.customer_id = orders.customer_id;
```

This query returns all orders, and if an order is not associated with a customer, the `name` will be NULL.

### 4. **FULL JOIN (or FULL OUTER JOIN)**

* **Definition**: Returns all records when there is a match in either the left (first) table or the right (second) table. It returns NULL for non-matching rows from both sides.
* **Example Use Case**: If you want to find all customers and all orders, showing NULL for missing data from either side.

**Example**:

```sql
SELECT customers.name, orders.order_date
FROM customers
FULL OUTER JOIN orders
ON customers.customer_id = orders.customer_id;
```

This query returns all customers and all orders, showing NULL for either `name` or `order_date` where there is no match.

### 5. **CROSS JOIN**

* **Definition**: Returns the Cartesian product of the two tables. That means every record from the left table is combined with every record from the right table.
* **Example Use Case**: When you need all possible combinations of rows from both tables (often used for generating combinations or cross-products).

**Example**:

```sql
SELECT customers.name, products.product_name
FROM customers
CROSS JOIN products;
```

This query returns every possible combination of customer names and product names. Be careful, as this can result in very large result sets if the tables have many rows.

### 6. **SELF JOIN**

* **Definition**: A join where a table is joined with itself. It can be useful when comparing rows within the same table.
* **Example Use Case**: If you want to find pairs of employees who work in the same department.

**Example**:

```sql
SELECT A.name AS Employee1, B.name AS Employee2
FROM employees A, employees B
WHERE A.department_id = B.department_id
AND A.employee_id != B.employee_id;
```

This query will return pairs of employees who are in the same department, but not the same employee.

### **Summary of Join Types**:

| Join Type      | Description                                                                       | Result Example                                             |
| -------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **INNER JOIN** | Returns records that match in both tables.                                        | Only matching records from both tables.                    |
| **LEFT JOIN**  | Returns all records from the left table and matched records from the right table. | All left table rows, matched or NULL from the right table. |
| **RIGHT JOIN** | Returns all records from the right table and matched records from the left table. | All right table rows, matched or NULL from the left table. |
| **FULL JOIN**  | Returns all records when there is a match in either table.                        | All rows from both tables, with NULLs for unmatched rows.  |
| **CROSS JOIN** | Returns the Cartesian product of both tables.                                     | All combinations of rows from both tables.                 |
| **SELF JOIN**  | Joins a table with itself.                                                        | Pairing rows from the same table based on some condition.  |

### **When to Use Joins:**

* **INNER JOIN**: When you need records that have a matching relationship in both tables.
* **LEFT JOIN**: When you need all records from the left table, even if there’s no match in the right table.
* **RIGHT JOIN**: When you need all records from the right table, even if there’s no match in the left table.
* **FULL JOIN**: When you need all records from both tables, whether they match or not.
* **CROSS JOIN**: When you need all possible combinations of rows from two tables.
* **SELF JOIN**: When you need to compare rows within the same table.

Joins are essential for working with relational databases and combining data in a meaningful way. Let me know if you need help with any specific join scenario!


Improving query performance in SQL is crucial for maintaining the efficiency and responsiveness of your database, especially when dealing with large datasets. Here are several techniques and best practices you can apply to improve SQL query performance:

### **1. Use Indexes Effectively**

* **Indexes** help the database engine quickly locate the rows that match a query’s conditions.
* **Primary Key & Foreign Key**: Ensure that primary and foreign key constraints are indexed automatically.
* **Composite Indexes**: If you often query on multiple columns, consider creating a composite index that covers the columns involved in the WHERE clause.
* **Covering Indexes**: An index that contains all the columns needed for a query (including those in SELECT, WHERE, and ORDER BY clauses) can help avoid table scans.

**Example**:

```sql
CREATE INDEX idx_user_email ON users(email);
```

### \*\*2. Avoid Using SELECT \*\*\*

* \*\*SELECT \*\*\* retrieves all columns from a table. If you only need a subset of columns, explicitly specify them to avoid unnecessary I/O and processing.

**Example**:
Instead of:

```sql
SELECT * FROM users WHERE age > 25;
```

Use:

```sql
SELECT name, email FROM users WHERE age > 25;
```

### **3. Optimize Joins**

* **Use Proper Join Types**: Use **INNER JOIN** instead of **LEFT JOIN** or **RIGHT JOIN** when you only need rows that exist in both tables.
* **Minimize the Number of Joins**: Try to limit the number of tables involved in a query. Complex joins can increase the query time.
* **Join on Indexed Columns**: Ensure that the columns you're joining on are indexed.

### **4. Use WHERE Clauses Efficiently**

* Filter data as early as possible to minimize the amount of data being processed.
* Avoid using functions or complex expressions on columns in the WHERE clause, as this can prevent the database from using indexes effectively.

**Example**:
Instead of:

```sql
SELECT * FROM orders WHERE YEAR(order_date) = 2023;
```

Use:

```sql
SELECT * FROM orders WHERE order_date BETWEEN '2023-01-01' AND '2023-12-31';
```

### **5. Avoid Using Subqueries in SELECT or WHERE Clauses**

* **Subqueries** can often be replaced with **JOINs**, which are generally more efficient.
* In some cases, a subquery may lead to a table scan or multiple query executions, slowing down performance.

**Example**:
Instead of:

```sql
SELECT name FROM users WHERE user_id IN (SELECT user_id FROM orders WHERE order_amount > 100);
```

Use:

```sql
SELECT u.name
FROM users u
INNER JOIN orders o ON u.user_id = o.user_id
WHERE o.order_amount > 100;
```

### **6. Use Query Caching**

* Many database systems cache the results of frequently run queries. Ensure that caching is enabled for repeated queries.
* If you are running queries with similar patterns, caching can reduce execution time significantly.

### **7. Analyze and Optimize Query Execution Plans**

* Use the **EXPLAIN** command to analyze how your query is executed. This will show you if the database is using indexes, scanning the entire table, or performing costly operations.

**Example**:

```sql
EXPLAIN SELECT name FROM users WHERE age > 25;
```

Based on the execution plan, you may identify areas where indexes or query optimization can improve performance.

### **8. Use Proper Data Types**

* Use **appropriate data types** for your columns to reduce memory usage and improve query performance. For example, avoid using larger data types (e.g., `TEXT`, `VARCHAR` with long lengths) when smaller types (e.g., `CHAR`, `INT`) would suffice.
* If you're storing dates or times, use the correct date/time types rather than strings, as this will allow better indexing and faster querying.

### **9. Normalize or Denormalize Data**

* **Normalization**: For complex systems, ensuring that your database is normalized can help reduce redundancy and improve performance by eliminating unnecessary data.
* **Denormalization**: In some cases, denormalizing certain tables (e.g., storing frequently accessed data together) can improve performance by reducing the need for complex joins. This is especially useful in read-heavy systems.

### **10. Partition Large Tables**

* **Partitioning** large tables can help improve query performance by breaking them into smaller, more manageable chunks. For example, partitioning a large orders table by year or region can speed up queries that filter by those fields.

**Example** (partition by range):

```sql
CREATE TABLE orders (
    order_id INT,
    order_date DATE,
    amount DECIMAL(10, 2)
)
PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025)
);
```

### **11. Use Proper Indexing Strategies**

* **Partial Indexes**: In cases where only a subset of records is queried frequently, consider creating **partial indexes** that cover only the most commonly queried records.
* **Unique Indexes**: Use unique indexes where applicable to improve query performance and enforce data integrity.

### **12. Optimize Grouping and Sorting**

* Avoid using **ORDER BY** unless necessary, as sorting can be resource-intensive.
* If you need to group data, ensure that the columns used in **GROUP BY** are indexed for faster aggregation.

**Example**:
Instead of:

```sql
SELECT product_id, COUNT(*) FROM orders GROUP BY product_id ORDER BY COUNT(*) DESC;
```

If sorting is not needed, remove `ORDER BY`.

### **13. Limit the Number of Rows Retrieved**

* When testing queries or fetching large amounts of data, use `LIMIT` to restrict the number of rows returned, reducing the load on the server.

**Example**:

```sql
SELECT name FROM customers LIMIT 10;
```

### **14. Batch Operations**

* Instead of running large operations like inserts or updates in one large query, consider breaking them into smaller batches to avoid locking and improve overall performance.

### **15. Regular Database Maintenance**

* Regularly update database statistics and rebuild indexes to ensure the database is using the most efficient query plans.
* Perform **VACUUM** (in PostgreSQL) or **OPTIMIZE TABLE** (in MySQL) operations to reclaim storage and reorganize tables for improved performance.

### **16. Use Read-Write Splitting**

* In large systems, use **replication** and **read-write splitting**. The master database handles write operations, while replica databases handle read operations. This can help distribute the load.

---

### **Conclusion**

Optimizing SQL queries requires a combination of proper database design, efficient query writing, and leveraging database features like indexing and query analysis tools. Regular maintenance and fine-tuning based on query execution plans are also critical for sustaining performance over time.

If you have any specific queries or performance issues you'd like to dive into, let me know!




Certainly! Here are some sample table definitions and data that you can use to practice the SQL queries. These tables are relevant to the banking system and employee management, which you can refer to in the queries provided earlier.

### 1. **Employees Table**

This table contains employee details, such as their name, department, and salary.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10, 2),
    join_date DATE
);

-- Sample Data
INSERT INTO employees (employee_id, name, department, salary, join_date) VALUES
(1, 'Alice', 'Finance', 55000, '2018-01-15'),
(2, 'Bob', 'IT', 60000, '2019-03-10'),
(3, 'Charlie', 'HR', 50000, '2020-07-25'),
(4, 'David', 'Finance', 70000, '2021-04-20'),
(5, 'Eve', 'IT', 45000, '2022-09-18');
```

### 2. **Accounts Table**

This table holds information about customer bank accounts, including the balance and account type.

```sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    balance DECIMAL(10, 2),
    account_type VARCHAR(50)
);

-- Sample Data
INSERT INTO accounts (account_id, customer_name, balance, account_type) VALUES
(101, 'John Doe', 12000.50, 'Savings'),
(102, 'Jane Smith', 9000.00, 'Checking'),
(103, 'Mary Johnson', 150000.75, 'Savings'),
(104, 'James Brown', 2000.00, 'Checking'),
(105, 'Patricia Taylor', 25000.20, 'Savings');
```

### 3. **Transactions Table**

This table tracks transactions made on accounts, including the transaction type (Deposit or Withdrawal), amount, and transaction date.

```sql
CREATE TABLE transactions (
    transaction_id INT PRIMARY KEY,
    account_id INT,
    transaction_type VARCHAR(50),
    amount DECIMAL(10, 2),
    transaction_date DATE,
    FOREIGN KEY (account_id) REFERENCES accounts(account_id)
);

-- Sample Data
INSERT INTO transactions (transaction_id, account_id, transaction_type, amount, transaction_date) VALUES
(1, 101, 'Deposit', 2000.00, '2023-01-15'),
(2, 102, 'Withdrawal', 500.00, '2023-01-20'),
(3, 103, 'Deposit', 50000.00, '2023-02-01'),
(4, 101, 'Withdrawal', 1000.00, '2023-02-05'),
(5, 104, 'Deposit', 1500.00, '2023-03-10');
```

### 4. **Customers Table**

This table stores the basic information about the customers, such as their name and contact details.

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    contact_number VARCHAR(15),
    email VARCHAR(100)
);

-- Sample Data
INSERT INTO customers (customer_id, customer_name, contact_number, email) VALUES
(1, 'John Doe', '123-456-7890', 'johndoe@example.com'),
(2, 'Jane Smith', '987-654-3210', 'janesmith@example.com'),
(3, 'Mary Johnson', '555-555-5555', 'maryjohnson@example.com'),
(4, 'James Brown', '444-444-4444', 'jamesbrown@example.com'),
(5, 'Patricia Taylor', '333-333-3333', 'patriciataylor@example.com');
```

---

### **Practice SQL Queries**

Now that you have the table structures and sample data, you can practice the following queries:

1. **Find the Maximum Salary:**

   ```sql
   SELECT MAX(salary) AS max_salary
   FROM employees;
   ```

2. **Find Employees with a Salary Greater Than 50,000:**

   ```sql
   SELECT name, salary
   FROM employees
   WHERE salary > 50000;
   ```

3. **Find the Employee with the Highest Salary:**

   ```sql
   SELECT name, salary
   FROM employees
   WHERE salary = (SELECT MAX(salary) FROM employees);
   ```

4. **Find Employees Whose Salary Is Between 30,000 and 50,000:**

   ```sql
   SELECT name, salary
   FROM employees
   WHERE salary BETWEEN 30000 AND 50000;
   ```

5. **Find the Total Number of Employees:**

   ```sql
   SELECT COUNT(*) AS total_employees
   FROM employees;
   ```

6. **Find the Average Salary:**

   ```sql
   SELECT AVG(salary) AS average_salary
   FROM employees;
   ```

7. **Find Employees Whose Salary Is Greater Than the Average Salary:**

   ```sql
   SELECT name, salary
   FROM employees
   WHERE salary > (SELECT AVG(salary) FROM employees);
   ```

8. **Find Customers with a Balance Greater Than 10,000:**

   ```sql
   SELECT customer_name, balance
   FROM accounts
   WHERE balance > 10000;
   ```

9. **Find the Total Balance of All Accounts:**

   ```sql
   SELECT SUM(balance) AS total_balance
   FROM accounts;
   ```

10. **Find the Most Recent Transaction for Each Account:**

    ```sql
    SELECT account_id, MAX(transaction_date) AS most_recent_transaction
    FROM transactions
    GROUP BY account_id;
    ```

11. **Find the Total Deposit and Withdrawal for a Specific Account (e.g., Account ID 101):**

    ```sql
    SELECT account_id, 
           SUM(CASE WHEN transaction_type = 'Deposit' THEN amount ELSE 0 END) AS total_deposit,
           SUM(CASE WHEN transaction_type = 'Withdrawal' THEN amount ELSE 0 END) AS total_withdrawal
    FROM transactions
    WHERE account_id = 101
    GROUP BY account_id;
    ```

12. **Find Employees Who Joined After a Specific Date (e.g., After January 1, 2020):**

    ```sql
    SELECT name, join_date
    FROM employees
    WHERE join_date > '2020-01-01';
    ```

---

### **Conclusion**

You can practice these queries on your own by creating the tables and inserting the sample data into your database. Once the data is in place, you can start writing and executing the SQL queries to retrieve the information you need.

If you need help with specific queries or have more complex requirements, feel free to ask!



Certainly! Below are examples of **INSERT**, **UPDATE**, and **JOIN** operations based on the tables we have created earlier.

---

### **1. Insert Data into Tables**

**Inserting a New Employee into the `employees` Table:**

```sql
INSERT INTO employees (employee_id, name, department, salary, join_date) 
VALUES (6, 'Michael Scott', 'HR', 60000, '2023-05-01');
```

**Inserting a New Account into the `accounts` Table:**

```sql
INSERT INTO accounts (account_id, customer_name, balance, account_type) 
VALUES (106, 'Linda Grey', 12000.00, 'Checking');
```

**Inserting a New Transaction into the `transactions` Table:**

```sql
INSERT INTO transactions (transaction_id, account_id, transaction_type, amount, transaction_date) 
VALUES (6, 106, 'Deposit', 5000.00, '2023-08-15');
```

**Inserting a New Customer into the `customers` Table:**

```sql
INSERT INTO customers (customer_id, customer_name, contact_number, email) 
VALUES (6, 'Liam Neeson', '111-222-3333', 'liamneeson@example.com');
```

---

### **2. Update Data in Tables**

**Updating an Employee’s Salary:**

```sql
UPDATE employees 
SET salary = 75000 
WHERE employee_id = 4;
```

**Updating a Customer's Email Address:**

```sql
UPDATE customers 
SET email = 'linda.grey@newemail.com' 
WHERE customer_id = 6;
```

**Updating the Balance of a Specific Account:**

```sql
UPDATE accounts 
SET balance = 15000 
WHERE account_id = 102;
```

**Changing an Employee’s Department:**

```sql
UPDATE employees 
SET department = 'Operations' 
WHERE employee_id = 2;
```

---

### **3. SQL Joins**

**a) INNER JOIN (Retrieve Employees with Their Account Balances)**

**Query:**
You want to find all employees and their associated bank account balances. Assume that each employee has an `account_id` in the `employees` table.

```sql
SELECT e.name AS employee_name, a.customer_name, a.balance
FROM employees e
INNER JOIN accounts a ON e.employee_id = a.account_id;
```

This query retrieves only the employees who have corresponding accounts in the `accounts` table.

---

**b) LEFT JOIN (Retrieve All Employees and Their Account Balances)**

**Query:**
You want to retrieve all employees, even those who do not have an account.

```sql
SELECT e.name AS employee_name, a.customer_name, a.balance
FROM employees e
LEFT JOIN accounts a ON e.employee_id = a.account_id;
```

This query returns all employees, including those who do not have an account (with `NULL` for the account details).

---

**c) RIGHT JOIN (Retrieve All Accounts and Their Employees)**

**Query:**
You want to find all accounts and their associated employees (if any). This includes accounts that do not have any associated employee.

```sql
SELECT e.name AS employee_name, a.customer_name, a.balance
FROM employees e
RIGHT JOIN accounts a ON e.employee_id = a.account_id;
```

This query returns all accounts, with employee names where applicable. If an account has no associated employee, the employee name will be `NULL`.

---

**d) FULL JOIN (Retrieve All Employees and All Accounts)**

**Query:**
You want to retrieve all employees and all accounts, whether or not they have a corresponding match.

```sql
SELECT e.name AS employee_name, a.customer_name, a.balance
FROM employees e
FULL OUTER JOIN accounts a ON e.employee_id = a.account_id;
```

This query returns all employees and all accounts. If an employee does not have an associated account, the account columns will be `NULL`, and vice versa.

---

**e) JOIN with Aggregation (Find Total Deposit and Withdrawal for Each Account)**

**Query:**
Find the total deposit and withdrawal amounts for each account.

```sql
SELECT a.account_id, 
       SUM(CASE WHEN t.transaction_type = 'Deposit' THEN t.amount ELSE 0 END) AS total_deposit,
       SUM(CASE WHEN t.transaction_type = 'Withdrawal' THEN t.amount ELSE 0 END) AS total_withdrawal
FROM accounts a
LEFT JOIN transactions t ON a.account_id = t.account_id
GROUP BY a.account_id;
```

This query calculates the total deposit and withdrawal for each account, showing `NULL` for accounts without any transactions.

---

**f) Self JOIN (Find Employees in the Same Department)**

**Query:**
You want to find pairs of employees who work in the same department. This can be done using a self-join.

```sql
SELECT e1.name AS employee1, e2.name AS employee2, e1.department
FROM employees e1
INNER JOIN employees e2 ON e1.department = e2.department AND e1.employee_id != e2.employee_id;
```

This query returns pairs of employees who work in the same department.

---

### **4. Delete Operations**

**a) Delete an Employee Record:**

```sql
DELETE FROM employees
WHERE employee_id = 5;
```

This query deletes the employee with `employee_id` 5 from the `employees` table.

---

**b) Delete All Transactions for a Specific Account:**

```sql
DELETE FROM transactions
WHERE account_id = 103;
```

This query deletes all transactions associated with the account `account_id` 103.

---

### **5. Combining INSERT, UPDATE, and JOINs**

Let's say we need to update the balance of an account after a transaction.

**Query:**
Assume that a deposit has been made to a customer's account, and we need to update their balance accordingly. Here, we use a `JOIN` to get the relevant account.

```sql
UPDATE accounts a
SET a.balance = a.balance + 5000
FROM transactions t
WHERE a.account_id = t.account_id AND t.transaction_id = 6;
```

This query updates the balance of the account associated with transaction `transaction_id` 6 by adding 5000 to it.

---

### Conclusion

These queries are foundational for practicing **INSERT**, **UPDATE**, and **JOIN** operations in SQL. Working with these examples will help you get a better understanding of how to interact with relational databases. Feel free to modify the queries or add more tables and data to further practice.

If you need help with any of the queries or want more complex examples, let me know!
