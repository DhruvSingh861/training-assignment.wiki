# MYSQL
* MySQL is currently the most popular database management system software used for managing the relational database.
* It is open-source database software, which is supported by Oracle Company. It is fast, scalable, and easy to use database management system in comparison with Microsoft SQL Server and Oracle Database.
* It is written in C and C++ programming language.
* MySql implements a database as a directory that stores all files in the form of a table. It allows us to create a database mainly in two ways:
1. MySQL Command Line Client
2. MySQL Workbench


## Mysql DataBases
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
* 