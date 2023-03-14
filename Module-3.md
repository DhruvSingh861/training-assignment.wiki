# MYSQL
* MySQL is currently the most popular database management system software used for managing the relational database.
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.
* It is written in C and C++ programming language.
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:
1. MySQL Command Line Client
2. MySQL Workbench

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

* There are two types of table locks in MySQL:
1. shared locks - Shared locks are used when a transaction wants to read from a table
2. exclusive locks - exclusive locks are used when a transaction wants to modify a table.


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

##  Scenerios where mysql subqueries gives better performance than joins
* Filtering on aggregated data: If you need to filter data based on an aggregate function like SUM or COUNT, using a subquery can be more efficient. For example, if you want to find all customers who have placed more than 10 orders, you can use a subquery to first aggregate the number of orders per customer and then filter based on that value.

* Limiting the result set: If you only need to retrieve a small subset of data from a large table, using a subquery can be more efficient. For example, if you need to find the top 10 products based on their sales, you can use a subquery to first rank the products and then retrieve only the top 10.

* Complex queries: If you have a complex query that involves multiple conditions, subqueries can be more efficient than joins. This is because subqueries allow you to break down the query into smaller, more manageable pieces. For example, if you need to find all customers who have placed an order in the last 30 days and who have also purchased a product in the last 60 days, you can use subqueries to filter on each condition separately.

* Non-relational data: If you need to retrieve data from non-relational data sources, such as flat files or other non-SQL databases, using subqueries can be more efficient. This is because subqueries allow you to integrate the data from these sources into your SQL queries.




