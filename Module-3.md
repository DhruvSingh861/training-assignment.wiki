# MYSQL
* MySQL is currently the most popular database management system software used for managing the relational database.
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.
* It is written in C and C++ programming language.
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:
1. MySQL Command Line Client
2. MySQL Workbench



## Keys in mysql
In MySQL, keys are used to uniquely identify records in a table and establish relationships between tables. Here are some common types of keys in MySQL:

### Unique Key:
* A unique key is a key that ensures that each value in a column or a combination of columns is unique.
* The syntax for creating a unique key is CREATE TABLE table_name (column1 datatype, column2 datatype, ..., unique key_name(key_column)).

### Primary Key:
* A primary key is a unique key that identifies each record in a table.
* A primary key cannot contain NULL values, and a table can have only one primary key.
* The syntax for creating a primary key is CREATE TABLE table_name (column1 datatype, column2 datatype, ..., primary key_name(key_column)).

### Foreign Key:
* A foreign key is a key that establishes a relationship between two tables.
* A foreign key in one table refers to the primary key in another table.
* The syntax for creating a foreign key is CREATE TABLE table_name (column1 datatype, column2 datatype, ..., foreign key_name(key_column) references other_table_name(other_key_column)).

### Composite Key:
* A composite key is a key that consists of two or more columns.
* A composite key can be used to ensure uniqueness based on a combination of values.
* The syntax for creating a composite key is CREATE TABLE table_name (column1 datatype, column2 datatype, ..., primary key_name(key_column1, key_column2)).


## Constraints in MySQL
In MySQL, constraints are used to define rules and restrictions on the data that can be stored in a table. Here are some common types of constraints in MySQL:

* PRIMARY KEY: A primary key constraint is used to uniquely identify each row in a table. It must contain a unique value for each record, and cannot be null.

* FOREIGN KEY: A foreign key constraint is used to link one table to another table. It ensures that the values in a specific column of one table match the values in a primary key column of another table.

* UNIQUE: A unique constraint ensures that the values in a specific column of a table are unique, i.e., no two rows can have the same value in that column.

* NOT NULL: A not null constraint ensures that a specific column in a table cannot have null values.

* CHECK: A check constraint is used to define a condition that must be true for a row to be inserted or updated in a table.

* DEFAULT: A default constraint is used to specify a default value for a column when a new row is inserted into the table and the value for that column is not provided.





## Normalization
* Normalization is the process of organizing data in a relational database to reduce redundancy and dependency. It is a technique used to eliminate data anomalies and improve database efficiency.
* Normalization helps to ensure data consistency and integrity in a database, as well as improving database performance and reducing storage requirements. However, excessive normalization can lead to increased complexity and decreased performance, so it is important to find the right balance between normalization and denormalization for each specific use case.
* There are several levels of normalization, with each level having a set of rules that define the requirements for a table to be considered normalized.
* The most commonly used levels of normalization are:
### First Normal Form (1NF):
* A table is in 1NF if it has a primary key and every column contains atomic (indivisible) values.
* This eliminates repeating groups of data in a single row and ensures that every row has a unique identifier.
### Second Normal Form (2NF):
* A table is in 2NF if it is in 1NF and every non-key column is fully dependent on the primary key.
* This eliminates partial dependencies in a table, where a non-key column depends on only a part of the primary key.
### Third Normal Form (3NF):
* A table is in 3NF if it is in 2NF and every non-key column is independent of each other.
* This eliminates transitive dependencies in a table, where a non-key column depends on another non-key column, rather than on the primary key.
### Boyce-Codd Normal Form (BCNF):
* A table is in BCNF if it is in 3NF and for every functional dependency A -> B, A is a superkey.
* This eliminates certain types of data anomalies that can occur in 3NF tables where a non-key attribute determines another non-key attribute.



## Data Types in Mysql
MySQL supports a wide range of data types to store various types of data. Here are the most commonly used data types in MySQL:

### Numeric Data Types:
* INT: a whole number from -2147483648 to 2147483647.
* BIGINT: a large whole number from -9223372036854775808 to 9223372036854775807.
* DECIMAL: a fixed-point decimal number, with a maximum of 65 total digits, and up to 30 digits after the decimal point.

### Date and Time Data Types:
* DATE: a date in the format YYYY-MM-DD.
* TIME: a time in the format HH:MM:SS.
* DATETIME: a date and time in the format YYYY-MM-DD HH:MM:SS.

### String Data Types:
* CHAR: a fixed-length string up to 255 characters.
* VARCHAR: a variable-length string up to 65,535 characters.
* TEXT: a long text string up to 4GB.

### Boolean Data Type:
* BOOLEAN or BOOL: a true/false value.

### Binary Data Types:
* BLOB: a binary large object up to 4GB.
* BINARY: a fixed-length binary string up to 255 bytes.
* VARBINARY: a variable-length binary string up to 65,535 bytes.

### Enumerated Data Types:
* ENUM: a list of possible values.

### Set Data Types:
* SET: a list of possible values, where multiple values can be selected.


## Operators
MySQL supports a wide range of operators to manipulate and compare values in expressions. Here are the most commonly used operators in MySQL:

### Arithmetic Operators:
* Addition (+): adds two values together.
* Subtraction (-): subtracts one value from another.
* Multiplication (*): multiplies two values together.
* Division (/): divides one value by another.
* Modulo (%): returns the remainder of a division operation.

### Comparison Operators:
* Equal to (=): compares two values for equality.
* Not equal to (!= or <>): compares two values for inequality.
* Greater than (>): compares two values, returning true if the first value is greater than the second.
* Less than (<): compares two values, returning true if the first value is less than the second.
* Greater than or equal to (>=): compares two values, returning true if the first value is greater than or equal to the second.
* Less than or equal to (<=): compares two values, returning true if the first value is less than or equal to the second.

### Logical Operators:
* AND: returns true if both conditions are true.
* OR: returns true if either condition is true.
* NOT: negates a condition, returning true if the condition is false.

### Bitwise Operators:
* Bitwise AND (&): performs a bitwise AND operation on two values.
* Bitwise OR (|): performs a bitwise OR operation on two values.
* Bitwise XOR (^): performs a bitwise XOR operation on two values.
* Bitwise NOT (~): performs a bitwise NOT operation on a value.

### Assignment Operators:
* Assignment (=): assigns a value to a variable.
* Addition assignment (+=): adds a value to a variable and assigns the result.
* Subtraction assignment (-=): subtracts a value from a variable and assigns the result.
* Multiplication assignment (*=): multiplies a variable by a value and assigns the result.
* Division assignment (/=): divides a variable by a value and assigns the result.
* Modulo assignment (%=): performs a modulo operation on a variable and assigns the result.


## Mysql Databases
* We can create a new database in MySQL by using the CREATE DATABASE statement with the below syntax:
```
CREATE DATABASE [IF NOT EXISTS] database_name  
[CHARACTER SET charset_name]  
[COLLATE collation_name];  
```
Last options are optional by default character set is utf8mb4.  
Example:-
```
mysql> CREATE DATABASE module3;
```

* SELECT Database is used in MySQL to select a particular database to work with. This query is used when multiple databases are available with MySQL Server.
```
USE database_name;
```
* We can list all the databases available on the MySQL server host using the following command, as shown below:
```
mysql> SHOW DATABASES;
```
* We can drop an existing database in MySQL by using the DROP DATABASE statement with the below syntax:
```
DROP DATABASE [IF EXISTS] database_name;
```


## Tables
### Create Table
* MySql allows us to create a table into the database by using the CREATE TABLE command. Following is a generic syntax for creating a MySQL table in the database.
```
CREATE TABLE [IF NOT EXISTS] table_name(  
    column_definition1,  
    column_definition2,  
    ........,  
    table_constraints  
);  
```  
example :-
```
mysql> CREATE TABLE employee_table(  
    id int NOT NULL AUTO_INCREMENT,  
    name varchar(45) NOT NULL,  
    occupation varchar(35) NOT NULL,  
    age int NOT NULL,  
    PRIMARY KEY (id)  
);
```
### Inserting Data into Table.
Once a table is created, you can insert data into it using the INSERT INTO statement. Here's an example:
```
INSERT INTO employees (id, name, age, salary)
VALUES (1, 'John Smith', 25, 50000.00),
       (2, 'Jane Doe', 30, 60000.00),
       (3, 'Bob Johnson', 35, 70000.00);
```

### Updating Data in a Table
You can update existing data in a table using the UPDATE statement. Here's an example:
```
UPDATE employees
SET salary = 75000.00
WHERE name = 'Bob Johnson';
```

### Deleting Data from a Table
You can delete data from a table using the DELETE statement. Here's an example:
```
DELETE FROM employees
WHERE age > 30;
```

### Alter Table
* MySQL ALTER statement is used when you want to change the name of your table or any table field. It is also used to add or delete an existing column in a table.
* The ALTER statement is always used with "ADD", "DROP" and "MODIFY" commands according to the situation.
 
* Syntax for adding column in table.
```
ALTER TABLE table_name  
ADD new_column_name column_definition  
[ FIRST | AFTER column_name ];
```
* The MODIFY command is used to change the column definition of the table.
```
ALTER TABLE table_name  
MODIFY column_name column_definition  
[ FIRST | AFTER column_name ];   
```
* RENAME column in table
```
ALTER TABLE table_name  
CHANGE COLUMN old_name new_name   
column_definition  
[ FIRST | AFTER column_name ]  
```
* RENAME table
```
ALTER TABLE table_name  
RENAME TO new_table_name; 
```

### Describe Table
* We use the DESCRIBE command to show the structure of our table, such as column names, constraints on column names, etc.
* The DESC command is a short form of the DESCRIBE command. Both DESCRIBE and DESC command are equivalent and case sensitive.
```
{DESCRIBE | DESC} table_name;  
```
### Delete table
* MYSQL uses a Drop Table statement to delete the existing table.
* This statement removes the complete data of a table along with the whole structure or definition permanently from the database.
* So, you must be very careful while removing the table because we cannot recover the lost data after deleting it.
```
mysql> DROP TABLE  table_name;  
OR,  
mysql> DROP TABLE  schema_name.table_name; 
```
### Table Locking
Table locking in MySQL is a mechanism used to ensure that only one transaction at a time can modify a particular table. When a transaction modifies a table, it acquires a lock on the table to prevent other transactions from modifying it at the same time. This is important to maintain data consistency and prevent conflicts between transactions.  
A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table. MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data. MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.

* MySQL provides two types of locks onto the table, which are:
1. READ LOCK: This lock allows a user to only read the data from a table.  
* At the same time, MySQL allows multiple sessions to acquire a READ lock for a table. And all other sessions can read the table without acquiring the lock.  
* If the session holds the READ lock on a table, they cannot perform a write operation on it. It is because the READ lock can only read data from the table. All other sessions that do not acquire a READ lock are not able to write data into the table without releasing the READ lock. The write operations go into the waiting states until we have not released the READ lock.  
```
mysql> LOCK TABLE info_table READ; 
```  

2. WRITE LOCK: This lock allows a user to do both reading and writing into a table.
* It is the session that holds the lock of a table and can read and write data both from the table.  
* It is the only session that accesses the table by holding a lock. And all other sessions cannot access the data of the table until the WRITE lock is released.  
```
mysql> LOCK TABLE info_table WRITE; 
```


### Read vs. Write Lock
* Read lock is similar to "shared" locks because multiple threads can acquire it at the same time.
* Write lock is an "exclusive" locks because another thread cannot read it.
* We cannot provide read and write locks both on the table at the same time.
* Read lock has a low priority than Write lock, which ensures that updates are made as soon as possible.






## Views
* MySQL views are virtual tables that are created by selecting data from one or more existing tables. Views can simplify complex queries, improve performance, and provide an additional layer of security by restricting access to sensitive data.
* Here's an example of how to create a view in MySQL:
```
CREATE VIEW employee_details AS
SELECT employees.name, employees.age, departments.name AS department
FROM employees
INNER JOIN departments ON employees.department_id = departments.id;
```
* Once a view is created, you can use it in the same way as a regular table.
* Here's an example of a query that uses the employee_details view:
```
SELECT * FROM employee_details WHERE department = 'Sales';
```


## MySQL Conditions
In MySQL, conditions are used to filter records from a table based on specific criteria. Here are some common conditions in MySQL:

### MySQL AND:
* The AND operator is used to combine two or more conditions, and all conditions must be true for the record to be included in the result set.
* The syntax for the AND operator is SELECT column_name(s) FROM table_name WHERE condition1 AND condition2.

### MySQL OR:
* The OR operator is used to combine two or more conditions, and at least one condition must be true for the record to be included in the result set.
* The syntax for the OR operator is SELECT column_name(s) FROM table_name WHERE condition1 OR condition2.

### MySQL LIKE:
* The LIKE operator is used to search for a pattern in a column.
* The syntax for the LIKE operator is SELECT column_name(s) FROM table_name WHERE column_name LIKE pattern.

### MySQL IN:
* The IN operator is used to specify multiple values for a column in a condition.
* The syntax for the IN operator is SELECT column_name(s) FROM table_name WHERE column_name IN (value1, value2, ...)

### MySQL ANY:
* The ANY operator is used to compare a value with multiple values returned by a subquery.
* The syntax for the ANY operator is SELECT column_name(s) FROM table_name WHERE column_name operator ANY (subquery).

### MySQL EXISTS:
* The EXISTS operator is used to check if a subquery returns any rows.
* The syntax for the EXISTS operator is SELECT column_name(s) FROM table_name WHERE EXISTS (subquery).

### MySQL NOT:
* The NOT operator is used to negate a condition.
* The syntax for the NOT operator is SELECT column_name(s) FROM table_name WHERE NOT condition.

### MySQL Not Equal:
* The != or <> operator is used to compare two values and returns true if they are not equal.
* The syntax for the Not Equal operator is SELECT column_name(s) FROM table_name WHERE column_name != value or SELECT column_name(s) FROM table_name WHERE column_name <> value.

### MySQL IS NULL:
* The IS NULL operator is used to check if a column value is NULL.
* The syntax for the IS NULL operator is SELECT column_name(s) FROM table_name WHERE column_name IS NULL.

### MySQL IS NOT NULL:
* The IS NOT NULL operator is used to check if a column value is not NULL.
* The syntax for the IS NOT NULL operator is SELECT column_name(s) FROM table_name WHERE column_name IS NOT NULL.

### MySQL BETWEEN:
* The BETWEEN operator is used to select values within a range.
* The syntax for the BETWEEN operator is SELECT column_name(s) FROM table_name WHERE column_name BETWEEN value1 AND value2.



## Clauses in mysql
MySQL clauses are keywords or statements that modify the behavior of SQL statements in MySQL. Here are some common MySQL clauses:

### MySQL WHERE:
The WHERE clause is used to filter records from a table based on a specific condition.
It is used in the SELECT, UPDATE, and DELETE statements.
The syntax for the WHERE clause is SELECT column_name(s) FROM table_name WHERE condition.

### MySQL DISTINCT:
The DISTINCT clause is used to select unique values from a column in a table.
It is used in the SELECT statement.
The syntax for the DISTINCT clause is SELECT DISTINCT column_name(s) FROM table_name.

### MySQL FROM:
* The FROM clause is used to specify the table(s) from which to retrieve data.
* It is used in the SELECT statement.
* The syntax for the FROM clause is SELECT column_name(s) FROM table_name.

### MySQL ORDER BY:
* The ORDER BY clause is used to sort the records in a table based on one or more columns.
* It is used in the SELECT statement.
* The syntax for the ORDER BY clause is SELECT column_name(s) FROM table_name ORDER BY column_name(s) ASC|DESC.

### MySQL GROUP BY:
* The GROUP BY clause is used to group records in a table based on one or more columns.
* It is used in the SELECT statement.
* The syntax for the GROUP BY clause is SELECT column_name(s) FROM table_name GROUP BY column_name(s).

### MySQL HAVING:
* The HAVING clause is used to filter records in a table based on a condition that involves an aggregate function, such as SUM, AVG, MIN, MAX, or COUNT.
* It is used in the SELECT statement with the GROUP BY clause.
* The syntax for the HAVING clause is SELECT column_name(s) FROM table_name GROUP BY column_name(s) HAVING condition.





## Control Flow Functions
In MySQL, control flow functions are used to execute different actions based on the results of logical conditions or comparisons. Here are some common control flow functions in MySQL:

### IF(): 
* The IF() function is used to execute different actions based on a specified condition.
* It takes three arguments: the condition to be evaluated, the action to be taken if the condition is true, and the action to be taken if the condition is false.
* The syntax for the IF() function is IF(condition, true_action, false_action).

### IFNULL():
* The IFNULL() function is used to return a specified value if an expression is NULL.
* It takes two arguments: the expression to be evaluated, and the value to be returned if the expression is NULL.
* The syntax for the IFNULL() function is IFNULL(expression, value).

### NULLIF():
* The NULLIF() function is used to return NULL if two expressions are equal.
* It takes two arguments: the first expression and the second expression to be compared.
* If the two expressions are equal, NULL is returned. If the two expressions are not equal, the value of the first expression is returned.
* The syntax for the NULLIF() function is NULLIF(expression1, expression2).

### CASE:
* The CASE statement is used to execute different actions based on multiple conditions.
* It is similar to the IF() function but allows for more complex conditions and actions.
* The syntax for the CASE statement is CASE expression WHEN value1 THEN action1 WHEN value2 THEN action2 ELSE default_action END.







## Joins in mysql
Joins are used to combine data from two or more tables based on a related column between them. In MySQL, there are different types of joins, each with its own syntax and purpose.

* INNER JOIN:
The INNER JOIN keyword returns only the rows that have matching values in both tables based on the join condition specified after the ON keyword. Here's an example syntax:
```
SELECT table1.column1, table2.column2
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

* LEFT JOIN:
The LEFT JOIN keyword returns all the rows from the left table, and the matching rows from the right table. If there are no matching rows in the right table, the result set will contain NULL values for the columns of the right table. Here's an example syntax:
```
SELECT table1.column1, table2.column2
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

* RIGHT JOIN:
The RIGHT JOIN keyword returns all the rows from the right table, and the matching rows from the left table. If there are no matching rows in the left table, the result set will contain NULL values for the columns of the left table. Here's an example syntax:
```
SELECT table1.column1, table2.column2
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

* SELF JOIN:
A self-join in MySQL is a join where a table is joined with itself. This is useful when we want to compare two or more rows within the same table. 
To perform a self-join in MySQL, we need to use aliases to give different names to the same table within the same query. Here's an example syntax for a self-join:
```
SELECT a.column1, b.column2
FROM table a
JOIN table b ON a.related_column = b.related_column
WHERE a.some_condition = some_value
```
* CROSS JOIN:
The CROSS JOIN keyword returns the Cartesian product of the two tables, i.e., all possible combinations of rows from the two tables. Here's an example syntax:
```
SELECT table1.column1, table2.column2
FROM table1
CROSS JOIN table2;
```  

Joining tables can be a computationally expensive operation, especially if the tables being joined are large. To optimize performance, it's important to design the database schema and queries in a way that minimizes the need for joins, and to use indexes and query optimization techniques like query caching and query profiling.




##  Scenerios where mysql subqueries gives better performance than joins
* Filtering on aggregated data: If you need to filter data based on an aggregate function like SUM or COUNT, using a subquery can be more efficient. For example, if you want to find all customers who have placed more than 10 orders, you can use a subquery to first aggregate the number of orders per customer and then filter based on that value.

* Limiting the result set: If you only need to retrieve a small subset of data from a large table, using a subquery can be more efficient. For example, if you need to find the top 10 products based on their sales, you can use a subquery to first rank the products and then retrieve only the top 10.

* Complex queries: If you have a complex query that involves multiple conditions, subqueries can be more efficient than joins. This is because subqueries allow you to break down the query into smaller, more manageable pieces. For example, if you need to find all customers who have placed an order in the last 30 days and who have also purchased a product in the last 60 days, you can use subqueries to filter on each condition separately.

* Non-relational data: If you need to retrieve data from non-relational data sources, such as flat files or other non-SQL databases, using subqueries can be more efficient. This is because subqueries allow you to integrate the data from these sources into your SQL queries.



## (where on cartesian product) VS (on with joins).
* in general, using an explicit join with the ON keyword is more efficient than performing a Cartesian product and then filtering the results with a WHERE clause. This is because the ON keyword allows the database engine to optimize the join operation, whereas the WHERE clause is applied after the Cartesian product has already been generated, potentially resulting in a much larger result set that needs to be filtered.
```
-- Using an explicit join with ON
SELECT *
FROM table1
JOIN table2 ON table1.column = table2.column
WHERE table1.some_column = 'some_value';


-- Using a Cartesian product and filtering with WHERE
SELECT *
FROM table1, table2
WHERE table1.column = table2.column
AND table1.some_column = 'some_value';
```

* In the first query, the join condition is specified explicitly with the ON keyword, allowing the database engine to optimize the join operation. Then, the WHERE clause is applied to the result set, further filtering the results.

* In the second query, a Cartesian product is generated with a comma-separated list of tables, and then the WHERE clause is used to filter the results. This can result in a much larger intermediate result set, especially if the tables being joined are large.


